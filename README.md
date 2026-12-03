# Sistema de inventario y gestión comercial

API REST para administrar información de inventario y operaciones comerciales. El proyecto está desarrollado con **Node.js, Express y MongoDB**, organizado por rutas, controladores, modelos y middleware.

> Proyecto de desarrollo personal. Consulta el código y configura las variables de entorno antes de ejecutarlo en un entorno local.

## Funcionalidades implementadas en la API

- **Artículos:** crear, consultar, actualizar y cambiar el estado de los artículos; consultar por categoría y por nivel de stock.
- **Categorías:** crear, consultar, actualizar y activar o inactivar categorías.
- **Movimientos:** registrar y actualizar movimientos; consultar por tipo, estado, identificador y rango de fechas.
- **Terceros:** gestionar clientes y proveedores, consultar por tipo y actualizar su estado.
- **Usuarios:** registro, inicio de sesión, actualización de datos y contraseña, consulta y cambio de estado.
- **Validación y acceso:** validación de datos con Express Validator y protección de rutas mediante JSON Web Tokens.

## Tecnologías

| Tecnología | Uso |
|---|---|
| Node.js | Entorno de ejecución |
| Express 4 | Servidor y API REST |
| MongoDB / Mongoose | Persistencia de datos y modelos |
| JSON Web Token | Autenticación basada en tokens |
| bcryptjs | Hash de contraseñas |
| express-validator | Validación de entradas |
| dotenv | Variables de entorno |
| CORS | Configuración de acceso entre orígenes |

## Estructura del proyecto

```text
INVENTARIO/
├── controllers/    # Lógica de las operaciones
├── helpers/        # Funciones auxiliares
├── middleware/     # Validación de datos y JWT
├── models/         # Modelos de MongoDB
├── public/         # Recursos estáticos
├── routes/         # Endpoints de la API
├── app.js          # Configuración y arranque del servidor
├── package.json
└── .gitignore
```

## Requisitos

- Node.js y npm.
- Una instancia de MongoDB accesible desde el equipo.

## Instalación y ejecución local

1. Clona el repositorio:

   ```bash
   git clone https://github.com/CarlosEduardoNino/INVENTARIO.git
   cd INVENTARIO
   ```

2. Instala las dependencias:

   ```bash
   npm install
   ```

3. Crea un archivo `.env` en la raíz del proyecto con tus propios valores:

   ```env
   PORT=3000
   MONGODB_CNX=mongodb://127.0.0.1:27017/nombre_de_tu_base
   JWT_SECRET= reemplaza_esto_por_un_secreto_largo_y_aleatorio
   ```

   No publiques este archivo ni compartas sus valores. Usa un secreto fuerte y único para `JWT_SECRET`.

4. Inicia el servidor:

   ```bash
   npm start
   ```

La API quedará escuchando en el puerto configurado (por defecto, **3000**).

## Rutas principales

Las rutas están agrupadas bajo estos prefijos:

| Recurso | Prefijo |
|---|---|
| Artículos | `/api/Articulos` |
| Categorías | `/api/Categorias` |
| Movimientos | `/api/Movimientos` |
| Terceros | `/api/Terceros` |
| Usuarios | `/api/Usuarios` |

Las rutas protegidas esperan el token JWT en la cabecera `x-token`. Revisa los archivos de `routes/` para conocer los métodos HTTP, parámetros y validaciones de cada endpoint.

## Estado del proyecto

Este repositorio contiene una API en desarrollo. El script de pruebas configurado actualmente es un marcador de posición; todavía no representa una suite automatizada de pruebas. La documentación describe la estructura y las rutas identificadas en el código.

## Autor

**Carlos Eduardo Niño Ferreira**

- GitHub: [@CarlosEduardoNino](https://github.com/CarlosEduardoNino)
- Perfil profesional: [github.com/CarlosEduardoNino](https://github.com/CarlosEduardoNino)
