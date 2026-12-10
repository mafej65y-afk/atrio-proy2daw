# Especificación de la API REST — Atrio (v1)

Base URL: `/api/v1` · Formato: `application/json` · Autenticación: Bearer Token (Laravel Sanctum) para Administrador/Anfitrión y cabecera/parámetro de código de reserva para Huésped.

## 1. Guía pública y acceso de huésped

| Método | Endpoint | Rol | Descripción |
| --- | --- | --- | --- |
| `GET` | `/guides/{slug}` | Público | Devuelve la parte pública de la guía: datos generales del alojamiento, estancias, elementos, pasos de instrucciones, imágenes y lugares de interés. Omite código de puerta, wifi y contacto directo. |
| `POST` | `/guides/{slug}/access` | Huésped | Valida `{ "code": "ATR-XXXX" }`. Si la reserva existe y está activa en fechas (`check_in <= hoy <= check_out`), devuelve un token temporal de huésped y los datos sensibles de acceso. |
| `GET` | `/guides/{slug}/incidents` | Huésped | Lista las incidencias abiertas por la reserva autenticada. |
| `POST` | `/guides/{slug}/incidents` | Huésped | Crea una nueva incidencia asociada a la reserva y estancia/elemento afectado. |

## 2. Autenticación de gestión

| Método | Endpoint | Rol | Descripción |
| --- | --- | --- | --- |
| `POST` | `/auth/login` | Público | Inicia sesión de Administrador o Anfitrión y devuelve token Sanctum. |
| `POST` | `/auth/logout` | Auth | Revoca el token actual. |
| `GET` | `/auth/me` | Auth | Devuelve el perfil y rol del usuario autenticado. |

## 3. Panel del Anfitrión (CRUD completo sobre sus recursos)

| Método | Endpoint | Rol | Descripción |
| --- | --- | --- | --- |
| `GET` / `POST` | `/accommodations` | Anfitrión | Lista los alojamientos propios o crea uno nuevo. |
| `GET` / `PUT` / `DELETE` | `/accommodations/{id}` | Anfitrión | Consulta, actualiza o elimina un alojamiento propio. |
| `GET` / `POST` | `/accommodations/{id}/rooms` | Anfitrión | Lista o añade estancias ordenadas al alojamiento. |
| `PUT` / `DELETE` | `/rooms/{id}` | Anfitrión | Edita o elimina una estancia. |
| `GET` / `POST` | `/rooms/{id}/elements` | Anfitrión | Lista o añade elementos/aparatos a una estancia. |
| `PUT` / `DELETE` | `/elements/{id}` | Anfitrión | Edita o elimina un elemento. |
| `POST` / `PUT` / `DELETE` | `/elements/{id}/steps` | Anfitrión | Gestiona los pasos numerados de instrucciones de un elemento. |
| `GET` / `POST` / `PUT` / `DELETE` | `/accommodations/{id}/pois` | Anfitrión | Gestiona los lugares de interés cercanos. |
| `GET` / `POST` / `DELETE` | `/accommodations/{id}/reservations` | Anfitrión | Gestiona reservas y genera códigos de acceso únicos. |
| `GET` / `PATCH` | `/incidents` / `/incidents/{id}` | Anfitrión | Lista incidencias de sus alojamientos y actualiza su estado (`abierta`, `en_curso`, `resuelta`). |

## 4. Panel de Administración (Atrio)

| Método | Endpoint | Rol | Descripción |
| --- | --- | --- | --- |
| `GET` / `POST` | `/admin/hosts` | Administrador | Lista o da de alta cuentas de anfitriones. |
| `PATCH` / `DELETE` | `/admin/hosts/{id}` | Administrador | Activa, desactiva o elimina una cuenta de anfitrión. |
| `GET` | `/admin/stats` | Administrador | Resumen global de alojamientos, reservas activas e incidencias. |
