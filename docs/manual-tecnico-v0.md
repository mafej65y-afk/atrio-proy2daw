# Manual Técnico v0 — Atrio (Hito H1)

**Proyecto:** Atrio — Guías visuales para alojamientos turísticos  
**Equipo:** Grupo 4 (José Luis Martínez Fernández, Antonio Jesús Cejudo Valero, Antonio Chacón Durán)  
**Versión:** `v0.2-diseno` (Hito H1 · Diseño aprobado)  
**Repositorio:** [github.com/mafej65y-afk/atrio-proy2daw](https://github.com/mafej65y-afk/atrio-proy2daw)

---

## 1. Arquitectura general

Atrio sigue una arquitectura cliente-servidor desacoplada en tres contenedores orquestados con Docker Compose:

1. **`web` (Frontend — Vue 3 + Vite):** Aplicación SPA *mobile-first* que sirve tanto la guía visual pública/privada para el huésped como el panel de gestión para anfitriones y administradores.
2. **`api` (Backend — Laravel 11 / PHP 8.3):** API REST que implementa la lógica de negocio, autenticación (Sanctum para anfitriones/administradores y validación temporal por código de reserva para huéspedes), control de acceso por roles (RBAC) y almacenamiento de imágenes.
3. **`db` (Base de datos — MySQL 8.0):** Persistencia relacional de las 10 entidades del dominio.

## 2. Pila tecnológica y requisitos del entorno

| Componente | Tecnología elegida | Versión objetivo | Motivo |
| --- | --- | --- | --- |
| Backend / API | Laravel (PHP) | Laravel 11 / PHP 8.3 | Pila estándar del módulo, migraciones, *seeders*, validación y Sanctum integrados |
| Base de datos | MySQL | 8.0 | Estabilidad, soporte relacional completo y compatibilidad con el servidor del centro |
| Frontend | Vue.js | Vue 3 (Composition API) | Ligero, reactivo, curva de aprendizaje rápida y buen rendimiento en móvil |
| Contenedores | Docker + Docker Compose | Compose v2 | Un solo comando (`docker compose up`) levanta todo el entorno sin configuración manual |

## 3. Estructura prevista del repositorio (H2)

```text
atrio-proy2daw/
├── docker-compose.yml
├── .env.example
├── api/                     # Proyecto Laravel (API REST)
│   ├── app/Models/          # 10 modelos Eloquent
│   ├── app/Http/Controllers/
│   ├── database/migrations/ # Esquema relacional
│   ├── database/seeders/    # Datos sintéticos (sin datos reales)
│   └── tests/               # PHPUnit / Pest (>= 50 % lógica de negocio)
├── web/                     # Proyecto Vue 3
│   ├── src/views/           # Guía pública, acceso reserva, recorrido, panel
│   └── src/components/
└── docs/
    ├── H0/                  # Propuesta inicial
    ├── H1/                  # Análisis, diseño, diagramas y especificaciones
    ├── actas/               # Entrevistas y reuniones
    └── manual-tecnico-v0.md # Este documento
```

## 4. Arranque del entorno (previsto para H2)

1. Clonar el repositorio y copiar `.env.example` a `.env` (sin credenciales reales en el repositorio).
2. Ejecutar `docker compose up -d --build`.
3. Ejecutar migraciones y datos sintéticos: `docker compose exec api php artisan migrate --seed`.
4. Acceder a la web en `http://localhost:5173` y a la API en `http://localhost:8000/api/v1`.

## 5. Seguridad y privacidad

- **Credenciales:** prohibido subir archivos `.env` con claves reales o contraseñas de producción al repositorio.
- **Datos sensibles del alojamiento:** el código de acceso al portal/llaves, la contraseña del wifi y el teléfono directo del anfitrión solo se devuelven desde la API cuando el huésped presenta un `reservation_code` válido cuya fecha actual esté comprendida entre `check_in` y `check_out`.
- **Protección básica:** consultas parametrizadas mediante Eloquent (prevención de inyección SQL), escape de salida en Vue (prevención de XSS), validación de formularios en servidor, contraseñas cifradas con Bcrypt/Argon2 y control de acceso por propiedad del recurso (*Policy* en Laravel para que cada anfitrión solo acceda a sus alojamientos).
