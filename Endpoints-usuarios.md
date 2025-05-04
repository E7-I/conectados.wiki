# CRUD Usuarios

## POST /api/users/register

### Descripción

Registra un nuevo usuario en el sistema. El tipo de cuenta se determina mediante el campo `role`. Si el rol es `professional`, se pueden incluir datos adicionales opcionales relacionados con su perfil profesional.

### Parámetros de entrada

**Tipo:** `application/json`

| Nombre         | Tipo     | Descripción                                                               | Opcional |
|----------------|----------|---------------------------------------------------------------------------|----------|
| `id`           | number   | Identificador único del usuario (RUT)                                     | No       |
| `username`     | string   | Nombre de usuario único                                                   | No       |
| `name`         | string   | Nombre completo del usuario                                               | No       |
| `email`        | string   | Correo electrónico único                                                  | No       |
| `password`     | string   | Contraseña del usuario (será hasheada antes de guardar)                   | No       |

### Ejemplo de solicitud

```json
{
  "id": 12345678,
  "username": "juanperez",
  "name": "Juan Pérez",
  "email": "juan@example.com",
  "password": "secreta123"
}
```

### Respuesta

**Código:** `201 Created`  
**Tipo:** `application/json`

```json
{
  "message": "User registered successfully",
  "user": {
    "id": 12345678,
    "username": "juanperez",
    "name": "Juan Pérez",
    "email": "juan@example.com",
    "role": "client",
    "profile": {
      "bio": "",
      "photoUrl": "",
      "contactInfo": []
    },
    "location": {
      "lat": 0,
      "lng": 0
    }
  }
}
```

### Errores comunes

* `400 Bad Request`: Faltan campos requeridos o datos inválidos.
* `409 Conflict`: El nombre de usuario o correo ya están registrados.