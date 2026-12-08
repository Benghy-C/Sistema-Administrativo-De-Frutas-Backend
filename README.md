# Sistema Administrativo de Frutas · Backend

API REST para administrar un negocio mayorista de frutas: compras a proveedores, ventas, envíos, maduración, mermas y caja chica. Centraliza en un sistema web lo que antes se llevaba en cuadernos y hojas de cálculo.

Frontend: [Sistema-Administrativo-De-Frutas](https://github.com/Benghy-C/Sistema-Administrativo-De-Frutas)

## Tecnologías

| Área | Herramientas |
| --- | --- |
| Lenguaje y framework | PHP 8.2, Laravel 12 |
| Datos | PostgreSQL, migraciones de Laravel y funciones en PL/pgSQL |
| Seguridad | Laravel Sanctum (tokens de acceso), roles y permisos con spatie/laravel-permission |
| Pruebas | PHPUnit |
| Despliegue | Railway |

## Módulos de la API

| Módulo | Qué gestiona |
| --- | --- |
| Compras y proveedores | Ingreso de mercadería por proveedor, cantidades y precios. |
| Ventas y clientes | Pedidos de clientes, edición de pedidos y calidad vendida. |
| Envíos | Despachos con trazabilidad y estado de cada operación. |
| Cámara de maduración | Control de la fruta en proceso de maduración. |
| Mermas | Registro de pérdidas por categoría. |
| Caja chica | Gastos del día por categoría. |
| Reportes | Datos para el dashboard: ventas, pérdidas, cajas por proveedor y gastos. |
| Usuarios | Inicio de sesión, cambio de contraseña, roles y permisos. |

## Ejecución local

Requisitos: PHP 8.2, Composer y PostgreSQL.

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

Configura la conexión a la base de datos en `.env` (`DB_CONNECTION=pgsql`, `DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`). La API queda en `http://localhost:8000/api`.

Pruebas:

```bash
php artisan test
```

## Autor

Benghy Castilla · Desarrollador Full Stack
