# Teslo Shop

Aplicación web de comercio electrónico desarrollada con **React + TypeScript**, inspirada en una tienda de ropa moderna y minimalista.

El proyecto cuenta con una tienda para clientes y un panel administrativo para gestionar productos. La aplicación consume una **API REST** conectada a una base de datos, utilizando **Axios** para las peticiones y **TanStack Query** para la gestión del estado del servidor.

Mi principal enfoque en este proyecto fue la implementacion de la interfaz, navegación, autenticación, filtros, paginación, formularios, manejo de estado e integración con la API.

---
## 🔗 Demo

**Aplicación desplegada:** https://teslo-api-frontend-3.netlify.app/

> La aplicación está desplegada y funcional. Permite explorar productos, aplicar filtros, consultar detalles, gestionar el carrito y realizar el proceso de autenticación desde el frontend.


## Capturas del proyecto

### Tienda

![Teslo Shop - Productos](screenshots/home.png)
![Teslo Shop - Productos](screenshots/home2.png)

### Autenticación

![Teslo Shop - Login](screenshots/login.png)

### Panel administrativo

![Teslo Shop - Administración](screenshots/admin.png)

### Gestión de productos

![Teslo Shop - Crear Producto](screenshots/admin-crear.png)
![Teslo Shop - Actualizar Producto](screenshots/admin-actualizar.png)

> Las imágenes anteriores muestran algunas de las principales vistas de la aplicación.

---

## Características

### Cliente

- Registro e inicio de sesión.
- Autenticación mediante API.
- Visualización de productos.
- Filtrado de productos por género.
- Filtrado por rango de precios.
- Filtrado por tallas.
- Paginación de productos.
- Vista en formato de cuadrícula o lista.
- Visualización del detalle de cada producto.
- Navegación mediante rutas protegidas.
- Cierre de sesión.

### Administrador

Los usuarios con permisos de administrador tienen acceso a un panel administrativo independiente.

Desde el panel es posible:

- Visualizar productos.
- Crear nuevos productos.
- Actualizar productos existentes.
- Consultar información como:
  - Nombre
  - Precio
  - Categoría
  - Inventario
  - Tallas
  - Imagen

- Navegar por diferentes secciones administrativas.

---

## Tecnologías utilizadas

### Frontend

- **React**
- **TypeScript**
- **Vite**
- **React Router**
- **TanStack Query**
- **Zustand**
- **Axios**
- **React Hook Form**
- **Tailwind CSS**
- **shadcn/ui**

### API y datos

- API REST
- Consumo de endpoints mediante Axios
- Gestión de peticiones y caché con TanStack Query
- NestJS
- PostgreSQL

### Herramientas

- Git
- GitHub
- Postman
- ESLint
- Prettier

---

## Arquitectura del proyecto

El frontend está organizado por funcionalidades y responsabilidades, buscando mantener una estructura escalable y fácil de mantener.

```text
src/
├── admin/
│   ├── actions/
│   ├── components/
│   ├── hooks/
│   ├── layouts/
│   └── pages/
│
├── api/
│   └── tesloApi.ts
│
├── assets/
│
├── auth/
│   ├── actions/
│   ├── interfaces/
│   ├── layouts/
│   ├── pages/
│   └── store/
│
├── components/
│   ├── custom/
│   ├── routes/
│   └── ui/
│
├── interfaces/
│
├── lib/
│
├── mocks/
│
├── shop/
│
├── app.router.tsx
├── index.css
├── main.tsx
└── TesloShopApp.tsx
```

Esta organización permite separar las funcionalidades relacionadas con:

- Tienda.
- Autenticación.
- Administración.
- Comunicación con la API.
- Componentes reutilizables.
- Interfaces TypeScript.
- Estado global.

---

## Consumo de API

La aplicación se encuentra conectada a una API REST que proporciona los datos de usuarios y productos.

Las peticiones HTTP se realizan mediante **Axios** y la gestión del estado del servidor se realiza utilizando **TanStack Query**.

Ejemplo conceptual del flujo:

```text
React
  │
  ▼
Componentes / Hooks
  │
  ▼
TanStack Query
  │
  ▼
Axios
  │
  ▼
API REST
  │
  ▼
Base de datos
```

Para comprobar y probar los diferentes endpoints de la API se utilizó **Postman** durante el desarrollo.

---

## Autenticación y autorización

La aplicación diferencia entre usuarios normales y usuarios administradores.

```text
                    ┌──────────────┐
                    │    Login     │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │    Usuario   │
                    └──────┬───────┘
                           │
                 ┌─────────┴─────────┐
                 │                   │
              Cliente             Admin
                 │                   │
                 ▼                   ▼
          Tienda / Shop       Panel administrativo
                                     │
                              ┌──────┴──────┐
                              ▼             ▼
                           Crear        Actualizar
                         productos       productos
```

Las rutas administrativas se encuentran protegidas para que únicamente los usuarios autorizados puedan acceder a ellas.

---

## Filtros y paginación

La tienda permite a los usuarios encontrar productos de forma más rápida mediante diferentes filtros.

### Filtros disponibles

- Género.
- Talla.
- Rango de precio.

Además, los productos se muestran mediante **paginación**, evitando cargar todos los registros simultáneamente.

---

## Formularios

Para la creación y actualización de productos se utiliza **React Hook Form**, facilitando:

- Manejo de formularios.
- Validación.
- Control de campos.
- Gestión de errores.
- Envío de información a la API.

Esto permite mantener los formularios organizados y reducir la lógica necesaria para manejar manualmente cada campo.

---

### TanStack Query

Utilizado principalmente para el **estado proveniente del servidor**:

- Productos.
- Usuarios.
- Consultas a la API.
- Mutaciones.
- Caché.
- Estados de carga.
- Estados de error.

### Zustand

Utilizado para manejar **estado global de la aplicación** cuando es necesario compartir información entre diferentes componentes.

Esta separación permite diferenciar entre el estado que proviene de la API y el estado propio de la interfaz.

---

## Interfaz de usuario

La interfaz está construida utilizando:

- **Tailwind CSS** para los estilos.
- **shadcn/ui** para componentes reutilizables.
- Diseño responsive.
- Componentes reutilizables.
- Layouts independientes para la tienda y el panel administrativo.

El diseño busca mantener una estética minimalista y moderna, inspirada en el estilo visual de Tesla.

---

## Instalación

### 1. Clonar el repositorio

### 2. Instalar dependencias

`npm install`

### 3. Crear un archivo `.env` tomando como referencia:

`.env.template`

### 4. Verificar que el backend este corriendo en el puerto 3000

### 5. Ejecutar el proyecto

`npm run dev`

La aplicación estará disponible en la URL proporcionada por Vite.

---

## Herramientas utilizadas durante el desarrollo

### Postman

Se utilizó **Postman** para probar y verificar los diferentes endpoints de la API antes de integrarlos en el frontend.

Esto permitió comprobar:

- Autenticación.
- Obtención de productos.
- Filtrado.
- Paginación.
- Creación de productos.
- Actualización de productos.
- Respuestas y errores de la API.

---

## Objetivos del proyecto

Este proyecto fue desarrollado con el objetivo de poner en práctica conceptos fundamentales del desarrollo frontend moderno, especialmente:

- Desarrollo de aplicaciones con React.
- Uso de TypeScript.
- Consumo de APIs REST.
- Manejo de estado del servidor.
- Manejo de estado global.
- Autenticación y autorización.
- Rutas protegidas.
- Formularios.
- Validaciones.
- Paginación.
- Filtrado de información.
- Componentización.
- Diseño responsive.
- Arquitectura de proyectos frontend.

---

## Tecnologías principales

```text
React
TypeScript
Vite
React Router
TanStack Query
Zustand
Axios
React Hook Form
Tailwind CSS
shadcn/ui
Postman
Git
GitHub
```
