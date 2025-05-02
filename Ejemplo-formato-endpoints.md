
# CRUD Usuarios

## GET /api/products

### Descripción

Obtiene una lista de todos los productos disponibles en el sistema.

### Parámetros de entrada

| Nombre     | Tipo   | Descripción                        | Opcional |
|------------|--------|------------------------------------|----------|
| `limit`    | int    | Número máximo de resultados        | Sí       |
| `category` | string | Filtra por categoría del producto  | Sí       |

### Respuesta

**Código:** `200 OK`  
**Tipo:** `application/json`

```json
[
  {
    "id": 1,
    "name": "Camiseta",
    "price": 19.99,
    "category": "ropa"
  }
]
```

### Errores comunes

* `400 Bad Request`: Parámetros de entrada inválidos.
* `401 Unauthorized`: No autorizado para acceder a este recurso.
* `500 Internal Server Error`: Error del servidor al obtener productos.
