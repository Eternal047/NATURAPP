# NaturApp 🌿

Aplicación móvil de comercio electrónico de productos naturales, inspirada en [Santa Natura](https://santanatura.com.pe/).

Stack: **Express.js + MongoDB Atlas** (backend) · **React Native con Expo Router** (frontend)

---

## Arquitectura general

El proyecto sigue una arquitectura cliente-servidor de dos capas con organización modular estricta: cada carpeta agrupa archivos por responsabilidad única y los módulos pueden desarrollarse, probarse y mantenerse de forma independiente.

```
naturapp-backend/          naturapp-mobile/
├── models/                ├── app/          ← rutas (Expo Router)
├── routes/                ├── src/services/ ← consumo de API
└── middleware/            ├── src/hooks/    ← lógica de negocio
                           └── src/components/
```

---

## Backend — Express.js + MongoDB Atlas

### Base de datos

Se usó **MongoDB Atlas** como base de datos en la nube. La conexión se configura mediante la URI de Atlas en `server.js`. Para poblar la base de datos con datos iniciales (categorías y productos) se ejecutó un **script de seed** antes de levantar el servidor.

### Modelos (Mongoose)

Se definieron cuatro modelos: `Product`, `Category`, `User` y `Order`. Los puntos clave de cada uno:

- **Product**: incluye validaciones de precio/stock mínimo, referencia a `Category` por ObjectId, campo `nutritionalInfo` anidado, índice de texto para búsqueda eficiente, y eliminación lógica con `isActive`.
- **Category**: modelo simple reutilizado como referencia en productos.
- **User**: implementa hash automático de contraseñas con `bcryptjs` mediante un hook `pre('save')`, y un método `comparePassword` para el login. Soporta roles `customer` / `admin`.
- **Order**: usa un subdocumento `orderItemSchema` para los ítems, con un campo `status` restringido por enum (`pending`, `confirmed`, `shipped`, `delivered`, `cancelled`).

### Middleware de autenticación

El archivo `middleware/auth.js` centraliza toda la seguridad con tres funciones reutilizables:

- `authenticate`: extrae y verifica el token JWT del header `Authorization: Bearer <token>`, e inyecta `userId` y `userRole` en el request.
- `authorize(...roles)`: verifica que el rol del usuario tenga permiso para la acción.
- `generateToken`: genera un JWT con expiración de 7 días.

### Endpoints RESTful

Cinco grupos de rutas, cada uno en su propio módulo:

| Prefijo | Módulo | Acceso |
|---|---|---|
| `/api/products` | CRUD completo de productos | GET público · escritura solo admin |
| `/api/categories` | CRUD de categorías | GET público · escritura solo admin |
| `/api/users` | Registro, login y perfil | Mixto |
| `/api/orders` | Crear, listar, cancelar pedidos | Autenticado |
| `/api/cart` | Carrito por sesión en memoria | Autenticado |

Todas las respuestas siguen el formato `{ success: true/false, data/message }` con códigos HTTP estándar (200, 201, 400, 401, 404, 500).

**Lógica de negocio destacada en `orderRoutes`:** al crear un pedido, el servidor valida el stock de cada producto, calcula el total, descuenta el inventario y persiste el pedido en una sola operación. Al cancelar, restaura el stock automáticamente.

**Carrito:** se implementó como almacenamiento en memoria (`Map` por `userId`) para simplificar la sesión, sin persistencia en base de datos.

---

## Frontend — React Native + Expo Router

### Servicio de API (`apiService.js`)

Módulo central que centraliza **toda** la comunicación con el backend. Una función genérica `request()` se encarga de:

- Construir la URL completa.
- Adjuntar el header `Content-Type: application/json` y `Authorization: Bearer <token>` cuando hay sesión activa.
- Serializar el body a JSON y deserializar la respuesta.
- Lanzar errores con el mensaje del servidor si `response.ok` es falso.

Sobre esta función se construyen sub-módulos (`ProductAPI`, `CartAPI`, `AuthAPI`, `OrderAPI`) que exponen métodos con nombres semánticos. Si cambia la URL base del servidor, solo se modifica este archivo.

### Custom Hooks

Cada hook gestiona su propio estado (`loading`, `error`, `data`) y separa la lógica de negocio de las pantallas:

- **`useProducts`**: carga productos y categorías en paralelo con `Promise.all`, implementa filtrado por categoría, búsqueda, paginación incremental y pull-to-refresh.
- **`useCart`**: sincroniza el carrito con el servidor después de cada operación (agregar, actualizar cantidad, eliminar, vaciar).
- **`useAuth`**: maneja el ciclo completo de sesión — login, registro, logout — y persiste el token con `AsyncStorage` para restaurar la sesión al reabrir la app.
- **`useOrders`**: encapsula crear, listar y cancelar pedidos.

### Navegación (Expo Router)

Se usa **file-based routing**: la estructura de carpetas dentro de `app/` define automáticamente las rutas.

- `_layout.js` raíz: Stack global con rutas de detalle (`product/[id]`), modales de autenticación (`auth/login`, `auth/register`) y checkout.
- `(tabs)/_layout.js`: Tab Navigator con 5 pestañas — Inicio, Buscar, Carrito, Pedidos, Perfil.

### Pantallas y componentes

Cada pantalla consume un hook y delega el rendering en componentes reutilizables:

- **`HomeScreen`**: lista de productos en grid con `FlatList`, chips de categorías, spinner inicial, paginación infinita (`onEndReached`) y pull-to-refresh (`RefreshControl`).
- **`ProductDetailScreen`**: ruta dinámica `[id]`, consume `GET /products/:id` al montar.
- **`CartScreen`**: operaciones CRUD del carrito desde la UI.
- **`CheckoutScreen`**: flujo completo — formulario de dirección → `POST /orders` → `DELETE /cart` → navegación a pedidos.
- **`SearchScreen`**: búsqueda dinámica que lanza `GET /products?search=` con cada cambio de texto.
- **`OrdersScreen`**: historial con badge de estado visual por color e ícono.
- **`ProfileScreen`**: muestra datos del perfil si hay sesión, o botones de login/registro si no.

**Componentes reutilizables:** `ProductCard` (usado en Home y Search), `CartItemRow`, `CategoryChips`.


## Cómo ejecutar el proyecto

### Requisitos previos

- Node.js 
- Instalar todas las dependencias en el backend y frontend (`npm install`)
- Cuenta en MongoDB Atlas con un cluster activo

### Backend

```bash
cd naturapp-backend
npm install

# Configurar la URI de MongoDB Atlas en un .env
# MONGO_URI=mongodb+srv://<usuario>:<password>@cluster.mongodb.net/naturapp

# Poblar la base de datos con datos iniciales
node seed.js

# Iniciar el servidor (puerto 9090)
npm run dev
```

### Frontend

```bash
cd naturapp-mobile
npm install

# Se coloca un BASE_URL en src/services/apiService.js
# con la IP local de la máquina (ej: http://192.168.1.100:9090/api)

npx expo start
```
