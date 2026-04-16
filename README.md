# Backend - Carrito de Compras (NestJS + Prisma + PostgreSQL)

Microservicio backend para el sistema de carrito de compras, desarrollado con NestJS, Prisma ORM y PostgreSQL. Provee una API REST para la gestion de usuarios, productos y carritos de compra.

## Descripcion

Este repositorio contiene el backend del proyecto **carrito-compras-grupo3**, construido con el framework NestJS y Prisma como ORM. Gestiona las entidades principales del carrito de compras: usuarios, productos y carritos con sus items.

## Estructura del Proyecto

```
backend/
├── src/
│   ├── carrito/      # Modulo de gestion de carritos y sus items
│   ├── productos/    # Modulo de gestion de productos
│   ├── prisma/       # Servicio de conexion a Prisma
│   ├── app.module.ts # Modulo raiz de la aplicacion
│   └── main.ts       # Punto de entrada
├── prisma/
│   ├── schema.prisma # Esquema de la base de datos
│   └── migrations/   # Migraciones de la base de datos
└── test/             # Pruebas end-to-end
```

## Modelos de Datos

- **Usuario** - Usuarios del sistema (email, nombre)
- **Producto** - Catalogo de productos (nombre, descripcion, precio, stock, categoria, imagen)
- **Carrito** - Carritos de compra por usuario (estado: ACTIVO / ABANDONADO / CONVERTIDO)
- **CarritoItem** - Items dentro de un carrito (cantidad, precio unitario)

## Tecnologias Utilizadas

- **NestJS** - Framework Node.js para aplicaciones escalables
- **TypeScript** - Tipado estatico
- **Prisma** - ORM moderno para Node.js y TypeScript
- **PostgreSQL** - Base de datos relacional (via Supabase)
- **Jest** - Testing unitario y e2e

## Requisitos Previos

- Node.js >= 18
- PostgreSQL (o cuenta de Supabase)
- npm

## Instalacion

```bash
npm install
```

## Configuracion

Crear un archivo `.env` en la raiz del proyecto:

```env
DATABASE_URL="postgresql://usuario:password@host:puerto/base_de_datos"
```

## Migraciones

```bash
# Generar cliente de Prisma
npx prisma generate

# Aplicar migraciones
npx prisma migrate dev

# Explorar la base de datos
npx prisma studio
```

## Ejecucion

```bash
# Desarrollo
npm run start:dev

# Produccion
npm run start:prod

# Modo watch
npm run start
```

El servidor estara disponible en `http://localhost:3000`

## Endpoints Principales

### Productos
- `GET /productos` - Listar todos los productos activos
- `POST /productos` - Crear un producto
- `PATCH /productos/:id` - Actualizar un producto
- `DELETE /productos/:id` - Eliminar un producto

### Carrito
- `GET /carrito/:usuarioId` - Obtener el carrito activo del usuario
- `POST /carrito` - Crear o agregar item al carrito
- `PATCH /carrito/:id` - Actualizar cantidad de un item
- `DELETE /carrito/:id` - Eliminar item del carrito

## Tests

```bash
# Pruebas unitarias
npm run test

# Pruebas end-to-end
npm run test:e2e

# Cobertura
npm run test:cov
```

## Parte del Proyecto

Este backend es parte del proyecto **carrito-compras-grupo3**:
- [carrito-compras-grupo3](https://github.com/JuanPar063/carrito-compras-grupo3) - Repositorio principal del proyecto

## Autor

Juan Sebastian Pardo Anzola - [@JuanPar063](https://github.com/JuanPar063)
