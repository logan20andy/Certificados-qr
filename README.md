
# Luna Certificados (MVP)

Sistema de **certificados digitales con QR** en **Laravel 12**, usando **MoonShine v4** para el panel administrativo y **Tailwind CSS v4** para la interfaz pública. Permite gestionar cursos, participantes y firmantes; emitir certificados en PDF con plantillas; y verificar validez mediante un endpoint público.

- Laravel 12 (mantenimiento anual, starter kits nuevos, PHP ≥ 8.2)  
- MoonShine v4 (admin panel compatible con Laravel 10/11/12)  
- Tailwind CSS v4 (motor ultra-rápido, configuración CSS-first y plugin Vite)

> Referencias:  
> - Laravel 12 (release & soporte): https://laravel-news.com/laravel-12 • https://laravel.com/docs/12.x/releases  
> - MoonShine v4 (quick start + paquete): https://moonshine-laravel.com/en/docs/4.x/quick-start • https://packagist.org/packages/moonshine/moonshine  
> - Tailwind v4 (anuncio + upgrade guide): https://tailwindcss.com/blog/tailwindcss-v4 • https://tailwindcss.com/docs/upgrade-guide

---

## 🚀 Características (MVP)

- CRUD de **Cursos**, **Participantes**, **Firmantes** y **Plantillas** (MoonShine v4).
- **Asignación** de participantes y firmantes a cursos (N:N).
- **Emisión de certificados**: genera PDF con QR y guarda `url_pdf`.
- **Verificación pública**: `/verify/{codigo_qr}` muestra datos clave y estado.
- **Libro de registro**: correlativo por certificado.

> Próximas mejoras (post-MVP): firmas HMAC/JWS en QR, hashes del PDF, logs de verificación/descarga, revocaciones y versionado de plantillas.

---

## 🧱 Modelo de datos (resumen)

- USUARIO (admin/gestor)  
- CATEGORIA  
- CURSOS ↔ PARTICIPANTES (**CURSO_PARTICIPANTES**)  
- CURSOS ↔ FIRMANTES (**CURSO_FIRMANTES**)  
- PLANTILLAS  
- CERTIFICADO (con `codigo_qr`, `numero_registro`, `url_pdf`)  
- LIBRO_REGISTRO (1:1 con CERTIFICADO)

> Este esquema está alineado con tu documento base y permite generar y verificar certificados de forma inmediata.

---

## 📦 Requisitos

- PHP **8.2+**
- Composer **2.x**
- Node.js **20+** (para Tailwind v4 y Vite)
- MySQL/MariaDB o PostgreSQL
- Opcional: Redis (colas), S3 (almacenamiento de PDFs)

---

## ⚙️ Instalación

```bash
# Clonar
git clone https://github.com/tu-usuario/luna-certificados.git
cd luna-certificados

# Dependencias PHP
composer install

# Variables de entorno
cp .env.example .env
php artisan key:generate

# Base de datos (configura .env antes)
php artisan migrate --seed

# Dependencias Frontend
npm install
npm run dev   # o npm run build en producción

# Servidor local
php artisan serve
```

---

## 📝 Licencia

MIT License - [MIT License](https://choosealicense.com/licenses/mit/)

---

## 📄 Notas

- MoonShine v4 es compatible con Laravel 10/11/12, por lo que puedes usar la versión más reciente de Laravel que desees.
- Tailwind v4 es compatible con Node.js 20+.
- La documentación completa de MoonShine v4 se encuentra en https://moonshine-laravel.com/en/docs/4.x/quick-start.
- La documentación completa de Tailwind v4 se encuentra en https://tailwindcss.com/docs/upgrade-guide.
