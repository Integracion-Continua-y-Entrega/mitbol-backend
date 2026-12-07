# 🍔 MITBOL — Backend

**API REST para un menú digital con código QR, gestión de pedidos y programa de fidelización, integrada con Loyverse.**

MITBOL es una plataforma web que busca facilitar la atención en restaurantes mediante un menú digital al que los clientes pueden acceder desde su celular, sin necesidad de crear una cuenta.

Este repositorio contiene el **backend del sistema**, desarrollado con FastAPI. La interfaz para clientes y personal del restaurante se desarrolla por separado utilizando React.

## ✨ Funcionalidades principales

- 🍽️ **Menú digital público:** permite consultar productos, categorías, precios en MXN, variantes, modificadores y complementos. También incluye búsqueda y filtros por categoría o etiquetas.
- 🔄 **Sincronización con Loyverse:** importa productos, variantes, categorías, modificadores y descuentos comerciales. La sincronización conserva la información personalizada de MITBOL, como descripciones, fotografías, etiquetas y disponibilidad local.
- 🖼️ **Gestión de imágenes:** permite almacenar y mostrar fotografías de los productos mediante Cloudflare R2.
- 🔐 **Cuentas y control de acceso:** incluye registro e inicio de sesión de clientes, recuperación de contraseña mediante SMTP/Brevo y acceso administrativo protegido por roles (`Admin` y `Staff`).
- 🛒 **Carrito, pedidos y pagos:** permite validar el carrito, calcular resúmenes con descuentos y cupones, enviar solicitudes de pedido (como invitado o cuenta registrada) para consumo en el establecimiento o para recoger, dar seguimiento a su estado y verificar pagos manualmente desde el panel de personal.
- 🎟️ **Fidelización y billetera digital:** genera códigos QR temporales para identificar visitas presenciales, registra visitas diarias, permite configurar metas y recompensas, y deja consultar el progreso, los cupones y la billetera del cliente.

## 🧭 Arquitectura y funcionamiento

El backend está desarrollado con **FastAPI** y sigue una arquitectura de monolito modular organizado por capas. Esto permite separar las rutas HTTP, la validación de datos, la lógica de negocio y el acceso a la base de datos.

El sistema se comunica con los siguientes servicios:

| Proceso                    | Flujo                                                                 |
| :------------------------- | :-------------------------------------------------------------------- |
| Consulta y operación       | `Frontend (React) ↔ API REST (FastAPI en Render) ↔ PostgreSQL (Neon)` |
| Sincronización comercial   | `GitHub Actions → API de Loyverse → PostgreSQL (Neon)`                |
| Almacenamiento de imágenes | `FastAPI ↔ Cloudflare R2`                                             |

La responsabilidad de cada componente se divide de la siguiente manera:

- **Loyverse:** es la fuente principal de información comercial, como el catálogo de productos, los precios base y los descuentos.
- **MITBOL:** administra la información propia del menú digital, el carrito, los pedidos, la confirmación de pagos, los cupones, la fidelización y el historial de visitas y recompensas.
- **GitHub Actions:** ejecuta los procesos programados de sincronización con Loyverse mediante los comandos CLI del backend.

## ⚙️ Stack tecnológico

| Tecnología                          | Uso principal                                                               |
| :---------------------------------- | :-------------------------------------------------------------------------- |
| **Python 3.13 · FastAPI · Uvicorn** | Desarrollo y ejecución de la API REST.                                      |
| **PostgreSQL · Neon**               | Base de datos relacional alojada en la nube.                                |
| **SQLAlchemy · psycopg2**           | Modelado de datos, consultas y manejo de transacciones.                     |
| **Pydantic · Alembic**              | Validación de datos y control de versiones del esquema de la base de datos. |
| **HTTPX · Tenacity**                | Comunicación con la API de Loyverse y gestión de reintentos.                |
| **Cloudflare R2 · boto3 · Pillow**  | Almacenamiento y validación de imágenes.                                    |
| **GitHub Actions · pytest**         | Automatización de tareas y ejecución de pruebas.                            |
| **Render**                          | Despliegue del servicio backend.                                            |

## 🗂️ Estructura del proyecto

La estructura principal del repositorio está organizada de la siguiente manera:

```text
mitbol-backend/
├── app/
│   ├── api/             # Endpoints públicos, de autenticación y administrativos
│   ├── services/        # Lógica de negocio: menú, pedidos, pagos, lealtad y sincronización
│   ├── models/          # Modelos relacionales de SQLAlchemy
│   ├── schemas/         # Esquemas de entrada y salida con Pydantic
│   ├── repositories/    # Consultas y acceso especializado a los datos
│   ├── core/            # Configuración, seguridad, sesiones y permisos
│   ├── db/              # Conexión y manejo de sesiones de PostgreSQL
│   └── cli/             # Comandos de sincronización y mantenimiento
├── migrations/          # Migraciones de base de datos con Alembic
├── tests/               # Pruebas automatizadas con pytest
├── .github/workflows/   # Flujos de integración y tareas programadas
└── requirements.txt     # Dependencias del proyecto
```

## 🌐 Endpoints principales

La API está organizada por dominio funcional. Todos los importes se devuelven como cadenas decimales exactas en MXN. A continuación se agrupan los endpoints más relevantes; la lista completa, con parámetros y respuestas, está disponible en `/docs`.

### Menú público (sin autenticación)

| Método | Ruta                                                            | Descripción                                                                                                                      |
| :----- | :-------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------- |
| `GET`  | `/api/menu`                                                     | Catálogo público, con búsqueda por nombre (`q`) y filtros por etiqueta (`tag_id`) o categoría (`category_id` / `uncategorized`). |
| `GET`  | `/api/menu/{product_id}`                                        | Detalle de un producto: variantes, modificadores, complementos y galería de imágenes.                                            |
| `GET`  | `/api/menu/{product_id}/selection`                              | Valida una variante y sus complementos, y calcula el importe de una unidad con precios vigentes.                                 |
| `GET`  | `/api/categories`                                               | Categorías activas con productos visibles.                                                                                       |
| `GET`  | `/api/menu/tags`                                                | Etiquetas disponibles para filtrar el menú.                                                                                      |
| `GET`  | `/api/menu/config`                                              | URL pública del menú, usada por el frontend para generar el código QR.                                                           |
| `GET`  | `/media/products/{product_id}/variants/{variant_id}/{filename}` | Sirve las fotografías publicadas de cada variante.                                                                               |

### Cuenta y autenticación

| Método        | Ruta                                                       | Descripción                                                          |
| :------------ | :--------------------------------------------------------- | :------------------------------------------------------------------- |
| `POST`        | `/api/auth/register`                                       | Registra una cuenta de cliente (sin iniciar sesión automáticamente). |
| `POST`        | `/api/auth/login`                                          | Inicia sesión y entrega el token CSRF de la sesión.                  |
| `POST`        | `/api/auth/logout` / `/api/auth/logout-all`                | Cierra la sesión actual o todas las sesiones activas.                |
| `GET`         | `/api/auth/me`                                             | Consulta la sesión vigente.                                          |
| `GET / PATCH` | `/api/auth/profile`                                        | Consulta o actualiza nombre y teléfono propios.                      |
| `POST`        | `/api/auth/change-password`                                | Cambia la contraseña con sesión activa.                              |
| `POST`        | `/api/auth/password-recovery` / `/api/auth/reset-password` | Flujo de recuperación de contraseña por token temporal.              |
| `GET`         | `/api/auth/csrf`                                           | Obtiene el token CSRF vigente para operaciones de escritura.         |

### Carrito y pedidos (clientes e invitados)

| Método | Ruta                              | Descripción                                                                                                      |
| :----- | :-------------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| `POST` | `/api/order-modality/validate`    | Valida los datos del solicitante según modalidad (`dine_in` o `pickup`).                                         |
| `POST` | `/api/cart/validate`              | Revalida disponibilidad y precios de las líneas del carrito.                                                     |
| `POST` | `/api/cart/summary`               | Calcula subtotal, descuentos comerciales y total aplicando un cupón opcional.                                    |
| `POST` | `/api/orders`                     | Envía una solicitud de pedido (requiere header `Idempotency-Key`). Disponible como invitado o cuenta registrada. |
| `GET`  | `/api/orders/{order_id}/tracking` | Seguimiento privado de un pedido invitado mediante token `Bearer`.                                               |
| `POST` | `/api/orders/{order_id}/cancel`   | Cancela una solicitud propia aún pendiente de aceptación.                                                        |
| `GET`  | `/api/auth/orders`                | Historial de pedidos de la cuenta autenticada.                                                                   |
| `GET`  | `/api/auth/orders/{order_id}`     | Detalle histórico de un pedido propio.                                                                           |

### Cupones y fidelización (clientes)

| Método | Ruta                               | Descripción                                                  |
| :----- | :--------------------------------- | :----------------------------------------------------------- |
| `GET`  | `/api/auth/coupons`                | Consulta los cupones propios.                                |
| `POST` | `/api/auth/coupons/select`         | Valida y preselecciona un cupón sobre el carrito actual.     |
| `POST` | `/api/auth/loyalty/identification` | Emite o renueva el código QR temporal de identificación.     |
| `GET`  | `/api/auth/loyalty/progress`       | Progreso del cliente en el programa de fidelización.         |
| `GET`  | `/api/auth/wallet`                 | Billetera digital con los cupones y recompensas disponibles. |

### Operación interna (personal: `Admin` / `Staff`)

| Método       | Ruta                                                                                        | Descripción                                                   |
| :----------- | :------------------------------------------------------------------------------------------ | :------------------------------------------------------------ |
| `GET`        | `/api/admin/orders`                                                                         | Lista las solicitudes del restaurante (pendientes primero).   |
| `GET`        | `/api/admin/orders/{order_id}`                                                              | Detalle de un pedido con su historial de estados.             |
| `POST`       | `/api/admin/orders/{order_id}/accept` \| `/reject`                                          | Acepta o rechaza una solicitud pendiente.                     |
| `POST`       | `/api/admin/orders/{order_id}/prepare` \| `/ready` \| `/serve` \| `/deliver` \| `/complete` | Transiciones del flujo de preparación y entrega del pedido.   |
| `GET / POST` | `/api/admin/orders/{order_id}/payment`                                                      | Consulta y registra la verificación manual de un pago.        |
| `POST`       | `/api/admin/loyalty/identifications/validate`                                               | Comprueba el QR de identificación presentado por un cliente.  |
| `POST`       | `/api/admin/loyalty/visits`                                                                 | Registra una visita presencial validada (máximo una por día). |

### Administración de catálogo y fidelización

| Método               | Ruta                                                 | Descripción                                                              |
| :------------------- | :--------------------------------------------------- | :----------------------------------------------------------------------- |
| `GET / POST`         | `/api/admin/loyalty/goals`                           | Consulta o crea metas de fidelización.                                   |
| `GET / PUT`          | `/api/admin/loyalty/goals/{goal_id}`                 | Consulta o actualiza una meta (con control de versión).                  |
| `POST`               | `/api/admin/loyalty/goals/{goal_id}/deactivate`      | Desactiva una meta existente.                                            |
| `GET / PATCH`        | `/api/admin/products/{product_id}/availability`      | Consulta o actualiza la disponibilidad local de un producto.             |
| `GET / PATCH`        | `/api/admin/variants/{variant_id}/availability`      | Consulta o actualiza la disponibilidad local de una variante.            |
| `GET / PATCH`        | `/api/admin/products/{product_id}/description`       | Consulta o actualiza la descripción local de un producto.                |
| `GET / PUT`          | `/api/admin/products/{product_id}/highlights`        | Consulta o actualiza si un producto es destacado y/o novedad.            |
| `GET / POST`         | `/api/admin/variants/{variant_id}/images`            | Consulta o sube fotografías (JPEG/PNG/WebP, hasta 5 MB) de una variante. |
| `PATCH / DELETE`     | `/api/admin/variants/{variant_id}/images/{image_id}` | Reordena o elimina una fotografía.                                       |
| `GET / POST`         | `/api/admin/tags`                                    | Consulta o crea etiquetas normalizadas.                                  |
| `GET / PUT / DELETE` | `/api/admin/variants/{variant_id}/tags(/{tag_id})`   | Consulta, asocia o retira etiquetas de una variante.                     |
| `GET`                | `/api/admin/discounts`                               | Consulta los descuentos comerciales sincronizados desde Loyverse.        |

> **Notas de uso:** las operaciones de escritura con sesión (cookie) requieren `Origin` autorizado y el header `X-CSRF-Token` (obtenido en `/api/auth/csrf` o al iniciar sesión). El envío de pedidos (`POST /api/orders`) además requiere un header `Idempotency-Key` (UUID v4) para evitar duplicados ante reintentos.

**Documentación de la API:** con el servidor en ejecución, puedes consultar todos los endpoints, sus parámetros y sus respuestas desde Swagger UI en `/docs`.

## 🚀 Instalación y ejecución local

Para ejecutar el backend en un entorno local necesitas:

- Git.
- Python 3.13.
- PostgreSQL.
- PowerShell (Windows).

### 1. Clonar el repositorio

```powershell
git clone https://github.com/Integracion-Continua-y-Entrega/mitbol-backend.git
cd mitbol-backend
```

### 2. Crear el entorno virtual e instalar dependencias

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 3. Configurar las variables de entorno

Crea tu archivo `.env` a partir del ejemplo incluido en el repositorio:

```powershell
Copy-Item .env.example .env
```

Abre el archivo `.env` y configura las variables necesarias. En particular, asegúrate de que `DATABASE_URL` apunte a una base de datos PostgreSQL local y nueva.

### 4. Aplicar las migraciones

Una vez configurada la conexión a la base de datos, ejecuta:

```powershell
.\.venv\Scripts\python.exe -m alembic upgrade head
```

### 5. Iniciar el servidor

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

El backend estará disponible en:

- **API:** http://127.0.0.1:8000
- **Menú público:** http://127.0.0.1:8000/api/menu
- **Documentación interactiva:** http://127.0.0.1:8000/docs

### 6. Ejecutar las pruebas

Para ejecutar la suite de pruebas automatizadas:

```powershell
.\.venv\Scripts\python.exe -m pytest
```

> **Importante:** antes de ejecutar migraciones o pruebas, verifica que `DATABASE_URL` apunte a tu entorno local. No ejecutes migraciones de desarrollo contra la base de datos productiva de Neon ni compartas archivos `.env` en el repositorio.

## 🛡️ Seguridad e integridad

El backend incorpora mecanismos para proteger las cuentas, controlar el acceso y mantener la consistencia de la información.

- **Autenticación y sesiones:** utiliza sesiones persistentes almacenadas en PostgreSQL, cookies `HttpOnly`, contraseñas protegidas mediante Argon2id y protección CSRF (`X-CSRF-Token`) en operaciones de escritura.
- **Control de permisos:** separa los roles de aplicación (`Admin` y `Staff`) y aplica permisos específicos de lectura y escritura en PostgreSQL.
- **Integridad transaccional:** utiliza bloqueos, transacciones atómicas y claves de idempotencia (en el envío de pedidos) para evitar registros duplicados o inconsistencias durante la actualización de pedidos, la confirmación de pagos, el registro de visitas y los procesos de sincronización.

---

**MITBOL · Proyecto integrador de Ingeniería de Software**  
Universidad Veracruzana
