# FerreGest - Frontend

Interfaz web de **FerreGest**, sistema de gestión de inventario para ferretería desarrollado como parte del Trabajo Final Integrador (TPI) de la Tecnicatura Universitaria en Programación de la UTN - Facultad Regional Bahía Blanca.

La aplicación está construida en **React + TypeScript + Vite** y consume la API RESTful del backend (`/api/v1`), incorporando control de acceso basado en roles (RBAC), búsqueda y paginado en tiempo real, alertas visuales de reposición y exportación de listados a **Excel** y **PDF**.

---

## Despliegue en Producción

* **Frontend (Vercel):** https://ferreteria-fronted-ts6q.vercel.app
* **Backend API (Render):** https://ferreteria-backend-4p18.onrender.com

---

## Tecnologías utilizadas

- **React 19 + TypeScript** – Desarrollo de componentes tipados.
- **Vite** – Empaquetador y servidor de desarrollo con HMR.
- **React Router DOM** – Enrutamiento de vistas públicas y privadas protegidas por sesión.
- **Lucide React** – Iconografía de interfaz.
- **XLSX / jsPDF** – Exportación de tablas a hojas de cálculo (`.xlsx`) y documentos (`.pdf`).

---

## Funcionalidades principales

- **Dashboard en tiempo real (`HomePage`):** Indicadores de artículos activos, alertas de stock mínimo, conteo de entradas/salidas y monitoreo de estado de conexión con la API.
- **Control de Acceso por Roles (RBAC):** Lógica centralizada en `src/utils/permisos.ts` que adapta dinámicamente la navegación lateral, los accesos rápidos y las acciones disponibles (`crear`, `editar`, `eliminar`) según el rol (`Administrador`, `Encargado` o `Empleado`).
- **Módulo de Productos:** Catálogo paginado con búsqueda por código o nombre, filtro por categoría, ordenamiento por columnas, badges de alerta (`BAJO STOCK` / `OK`) y exportación a Excel/PDF.
- **Módulo de Categorías:** Administración completa de rubros y familias de artículos.
- **Módulo de Proveedores:** Directorio comercial con datos de contacto, teléfono, email y dirección (restringido a `Administrador` y `Encargado`).
- **Módulo de Movimientos de Stock:** Historial trazable de ingresos y egresos con etiquetas visuales (`ENTRADA` / `SALIDA`), resolución automática de nombres de producto, búsqueda combinada por motivo o artículo y registro con actualización directa de inventario.
- **Perfil y Autenticación:** Inicio de sesión, registro, recuperación de contraseña y visualización de datos del usuario autenticado.

---

## Estructura del proyecto

```text
ferreteria-fronted/
│
├── public/
├── src/
│   ├── api/
│   │   ├── apiClient.ts           # Cliente HTTP base (Fetch) apuntando a VITE_API_URL
│   │   ├── categoriaApi.ts        # Servicios específicos del módulo Categorías
│   │   └── productoApi.ts         # Servicios específicos del módulo Productos
│   │
│   ├── components/
│   │   └── layout/
│   │       └── MainLayout.tsx     # Estructura principal (Sidebar dinámico, Topbar y Footer)
│   │
│   ├── context/
│   │   └── AuthContext.tsx        # Estado global de sesión, usuario activo y persistencia
│   │
│   ├── hooks/
│   │   └── useAuth.ts             # Hook personalizado para consumir AuthContext
│   │
│   ├── pages/
│   │   ├── auth/                  # Vistas de Login, Registro y Recuperación de clave
│   │   ├── categorias/            # CategoriaListPage y CategoriaDetailPage
│   │   ├── movimientos/           # MovimientosListPage y MovimientoDetailPage
│   │   ├── productos/             # ProductoListPage y ProductoDetailPage
│   │   ├── proveedores/           # ProveedoresListPage y ProveedorDetailPage
│   │   ├── HomePage.tsx           # Panel general de métricas y accesos rápidos
│   │   └── ProfilePage.tsx        # Perfil del usuario logueado
│   │
│   ├── types/                     # Interfaces TypeScript (api, categoria, movimiento, producto, proveedor)
│   │
│   ├── utils/
│   │   ├── exportCategorias.ts    # Exportación Excel/PDF de Categorías
│   │   ├── exportMovimientos.ts   # Exportación Excel/PDF de Movimientos
│   │   ├── exportProductos.ts     # Exportación Excel/PDF de Productos
│   │   ├── exportProveedores.ts   # Exportación Excel/PDF de Proveedores
│   │   └── permisos.ts            # Matriz centralizada de permisos por rol y módulo
│   │
│   ├── App.css
│   ├── App.tsx                    # Definición de rutas públicas y privadas
│   ├── index.css
│   └── main.tsx
│
├── sample.env                     # Plantilla de variables de entorno
├── package.json
├── tsconfig.json
└── vite.config.ts
```

---

## Instalación y ejecución

### Requisitos previos

- **Node.js** (v18 o superior)
- **npm**
- Servidor backend de **FerreGest** en ejecución

### 1. Clonar el repositorio e instalar dependencias

```bash
git clone [https://github.com/JuanBraun/ferreteria-fronted.git](https://github.com/JuanBraun/ferreteria-fronted.git)
cd ferreteria-fronted
npm install
```

### 2. Configurar variables de entorno

Crear un archivo `.env` en la raíz del proyecto tomando como base `sample.env`:

```env
VITE_API_URL=http://localhost:3000/api/v1
```

*(Para entornos desplegados, reemplazar por la URL pública de la API en Render).*

### 3. Comandos disponibles

- **Modo desarrollo** (inicia en `http://localhost:5173`):
  ```bash
  npm run dev
  ```
- **Verificar reglas de código (ESLint):**
  ```bash
  npm run lint
  ```
- **Compilar para producción** (verificación TypeScript + bundle en `dist/`):
  ```bash
  npm run build
  ```

---

## Matriz de permisos por rol (RBAC)

La interfaz adapta automáticamente sus vistas y controles según el rol del usuario autenticado:

| Módulo | Administrador | Encargado | Empleado (Mostrador) |
|---|---|---|---|
| **Productos** | Ver · Crear · Editar · Eliminar | Ver · Crear · Editar | Solo lectura (Ver y Exportar) |
| **Categorías** | Ver · Crear · Editar · Eliminar | Ver · Crear · Editar | Solo lectura (Ver y Exportar) |
| **Proveedores** | Ver · Crear · Editar · Eliminar | Ver · Crear · Editar · Eliminar | Sin acceso (oculto en menú) |
| **Movimientos** | Ver · Crear · Editar · Eliminar | Ver · Crear · Editar · Eliminar | Ver · Exportar · Registrar nuevos |