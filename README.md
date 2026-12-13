# Prueba 3 Laravel: consulta de vuelos

Prueba técnica en Laravel: una aplicación web que consulta vuelos en una API externa (la API de pruebas de Viva Air) y muestra los resultados en una tabla.

## Funcionalidades

- Registro e inicio de sesión de usuarios.
- Formulario de búsqueda por origen, destino y fecha.
- Consulta de la API externa con el cliente HTTP de Laravel.
- Resultados en una tabla: estación de salida y llegada, fecha, transporte, precio y moneda.

## Tecnologías

PHP 7 / 8 · Laravel 7 · MySQL · Blade · Bootstrap

## Cómo ejecutarlo

Requisitos: PHP, Composer, Node.js y MySQL (por ejemplo con XAMPP).

```bash
composer install
npm install && npm run dev
cp .env.example .env
php artisan key:generate
```

Configura la base de datos en `.env` (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`) y luego:

```bash
php artisan migrate
php artisan serve
```

Abre `http://localhost:8000/`.

La API de pruebas de Viva Air puede no estar disponible hoy.

## Autora

Yasmin Montoya · [GitHub](https://github.com/yasminmontoya)
