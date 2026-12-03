# Sistema de inventario — Backend API

API REST para un sistema de gestión de inventario, desarrollada con **Node.js, Express y MongoDB**. Este repositorio contiene el servidor, los modelos de datos, la lógica de negocio y las rutas de la API.

## Arquitectura del proyecto

El sistema está separado en dos repositorios:

| Componente | Tecnología | Repositorio |
|---|---|---|
| Backend | Node.js, Express, MongoDB, Mongoose | [INVENTARIO](https://github.com/CarlosEduardoNino/INVENTARIO) |
| Frontend | Vue 3, Vite, Axios, Pinia | [INVENTARIOF](https://github.com/CarlosEduardoNino/INVENTARIOF) |

El frontend utiliza Axios para consumir la API bajo el prefijo `/api`. El cliente agrega el token de autenticación mediante el encabezado `x-token`.

## Recursos de la API

- **Artículos:** crear, consultar, actualizar y cambiar el estado de los artículos; consultar por categoría y nivel de stock.
- **Categorías:** crear, consultar, actualizar y activar o inactivar categorías.
- **Movimientos:** registrar y actualizar movimientos; consultar por tipo, estado, identificador y rango de fechas.
- **Terceros:** gestionar clientes y proveedores, consultar por tipo y actualizar su estado.
- **Usuarios:** registro, inicio de sesión, actualización de datos y contraseña, consulta y cambio de estado.
- **Validación y acceso:** Express Validator y protección de rutas mediante JSON Web Tokens.

## Tecnologías

- Node.js y Express 4.
- MongoDB y Mongoose.
- JSON Web Token.
- bcryptjs.
- express-validator.
- dotenv y CORS.

## Estructura

```text
INVENTARIO/
├── controllers/
├── helpers/
├── middleware/
├── models/
├── public/
├── routes/
├── app.js
├── package.json
└── .gitignore
```

## Requisitos

- Node.js y npm.
- Una instancia de MongoDB accesible.

## Instalación

```bash
git clone https://github.com/CarlosEduardoNino/INVENTARIO.git
cd INVENTARIO
npm install
```

Crea un archivo local `.env` en la raíz:

```env
PORT=3000
MONGODB_CNX=mongodb://127.0.0.1:27017/nombre_de_tu_base
JWT_SECRET=pon_aqui_un_secreto_largo_y_aleatorio
```

No publiques el archivo `.env` ni compartas sus valores. Usa un secreto fuerte y único.

Inicia el servidor:

```bash
npm start
```

## Rutas principales

| Recurso | Prefijo |
|---|---|
| Artículos | `/api/Articulos` |
| Categorías | `/api/Categorias` |
| Movimientos | `/api/Movimientos` |
| Terceros | `/api/Terceros` |
| Usuarios | `/api/Usuarios` |

Las rutas protegidas esperan el token JWT en el encabezado `x-token`. Consulta los archivos de `routes/` para ver métodos, parámetros y validaciones.

## Estado

Backend en desarrollo. La documentación refleja las rutas y la estructura identificadas en el código. El script de pruebas actual es un marcador de posición, no una suite automatizada. La integración completa debe validarse mediante pruebas de ejecución de extremo a extremo.

## Autor

**Carlos Eduardo Niño Ferreira**

- [Perfil de GitHub](https://github.com/CarlosEduardoNino)
- [Frontend INVENTARIOF](https://github.com/CarlosEduardoNino/INVENTARIOF)
