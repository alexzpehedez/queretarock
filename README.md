# QuerétaRock 🎸

Tienda en línea de guitarras eléctricas, acústicas y electroacústicas, desarrollada como proyecto final en la Universidad Autónoma de Querétaro (Facultad de Informática). El sitio permite explorar un catálogo de más de 60 guitarras de marcas como Fender, Gibson y Jackson, filtrarlas por marca, modelo y precio, agregarlas al carrito y completar una compra con cuenta de usuario.

![Página de inicio](docs/capturas/inicio.jpg)

## Capturas

| Catálogo con filtros | Detalle de producto |
|---|---|
| ![Catálogo](docs/capturas/catalogo.jpg) | ![Producto](docs/capturas/producto.jpg) |

| Inicio de sesión | Registro |
|---|---|
| ![Login](docs/capturas/login.jpg) | ![Registro](docs/capturas/registro.jpg) |

<details>
<summary>Ver la página de inicio completa</summary>

![Inicio completo](docs/capturas/inicio-completo.jpg)

</details>

## Funcionalidades

El catálogo se carga desde una base de datos MySQL y se puede filtrar por marca, modelo, categoría y precio máximo, además de buscar por nombre y ordenar los resultados. Cada guitarra tiene su página de detalle con imagen, precio y botón para agregarla al carrito, que conserva los productos mientras el usuario navega.

Los usuarios pueden registrarse e iniciar sesión (las contraseñas se guardan cifradas con `password_hash`), consultar y editar su perfil, y revisar el historial de sus pedidos. El proceso de compra (checkout) registra el pedido y sus artículos dentro de una transacción, de modo que no quedan pedidos a medias si algo falla. También incluye una página de administración.

## Tecnologías

| Capa | Herramientas |
|---|---|
| Frontend | HTML5, CSS3 (organizado por componentes y páginas), JavaScript con módulos |
| Backend | PHP (mysqli con consultas preparadas) |
| Base de datos | MySQL / MariaDB |
| Entorno local | XAMPP (Apache + MySQL) |
| Recursos | Google Fonts (Bebas Neue, Poppins), Font Awesome, Remix Icon |

## Estructura del proyecto

```
QueretaRock/
├── index.html              Página de inicio
├── pages/                  Catálogo, producto, login, registro, usuario, checkout, admin
├── assets/
│   ├── css/                global/ · components/ · pages/
│   ├── js/modules/         products, product-detail, cart, checkout, auth, user, menu
│   ├── data/products.json  Catálogo base para importar a MySQL
│   └── img/                Imágenes del sitio y del catálogo
└── backend/
    ├── config/database.php Conexión a MySQL
    ├── auth/               login, registro, logout, perfil
    ├── products/           listar, detalle e importación del catálogo
    └── orders/             crear pedido e historial
```

## Cómo ejecutarlo en local

1. Instala [XAMPP](https://www.apachefriends.org/) e inicia **Apache** y **MySQL**.
2. Clona el repositorio y copia la carpeta `QueretaRock` dentro de `htdocs/Proyecto_Final/`, de forma que quede en `htdocs/Proyecto_Final/QueretaRock` (el sitio usa esa ruta base, definida en `BASE_URL` dentro de los módulos JS).
3. En phpMyAdmin crea la base de datos `queretarock` con las tablas `users`, `products`, `orders` y `order_items`.
4. Revisa los datos de conexión en `backend/config/database.php` para que coincidan con tu MySQL local.
5. Abre una vez `http://localhost/Proyecto_Final/QueretaRock/backend/products/importProducts.php` para cargar el catálogo desde `products.json`.
6. Entra a `http://localhost/Proyecto_Final/QueretaRock/`.

## Autores

- Alejandro Peralta Hernández — carrera de Software, UAQ.
- Raúl Isaac Balderas García
