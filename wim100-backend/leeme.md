# WIM 100 - Backend

Microservicio Spring Boot (Java 17) + MySQL para la app móvil WIM 100.

App móvil: https://github.com/vvv120605/wim100-app.git

## Ejecutar

Requisitos: JDK 17 y MySQL en el puerto 3307 (`root` / `root123`, configurable en `src/main/resources/application.properties`).

```powershell
cd wim100-backend
.\mvnw spring-boot:run
```

Queda en `http://localhost:8080`. La base `wim100`, las tablas y los datos de prueba se crean solos. Usuarios de prueba: `evaluadora1`, `evaluadora2` y `direccion`, todos con contraseña `wim2026`.

## Endpoints

| Método | Endpoint | Descripción | Respuesta |
|--------|----------|-------------|-----------|
| POST | `/api/auth/login` | Inicia sesión | 200, 401 |
| GET | `/api/postulantes` | Lista postulantes | 200 |
| GET | `/api/postulantes/{id}` | Obtiene un postulante | 200, 404 |
| POST | `/api/postulantes` | Crea un postulante | 201, 400, 409 (correo duplicado) |
| PUT | `/api/postulantes/{id}` | Actualiza un postulante | 200, 400, 404 |
| PATCH | `/api/postulantes/{id}/estado` | Cambia el estado | 200, 404 |
| DELETE | `/api/postulantes/{id}` | Elimina un postulante | 204, 404 |

Estados válidos: `POSTULADA`, `EN_EVALUACION`, `EVALUADA`, `SELECCIONADA`, `NO_SELECCIONADA`.

Los errores responden `{ "status", "mensaje", "errores" }`, con un mensaje por campo cuando falla la validación.

Hay una colección de Postman para probar todo: `WIM100.postman_collection.json`