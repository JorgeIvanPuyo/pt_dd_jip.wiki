# API Documentation

## **Endpoints para Rutas**

### 1. Crear una nueva ruta
**Endpoint:** `POST /rutas/`  
**Data esperada:**
```json
{
  "notas": "string",
  "fecha_programada": "YYYY-MM-DD",
  "conductor": {
    "id": "integer"
  }
}
```
**Respuestas:**
- **201 Created:**
```json
{
  "id": "integer",
  "notas": "string",
  "fecha_programada": "YYYY-MM-DD",
  "conductor": {
    "id": "integer",
    "nombre": "string"
  }
}
```
- **400 Bad Request:** Campos obligatorios faltantes.
- **404 Not Found:** Conductor no encontrado.
- **400 Bad Request:** La ruta con el ID ya existe.

---

### 2. Obtener todas las rutas
**Endpoint:** `GET /rutas/`  
**Respuestas:**
- **200 OK:**
```json
[
  {
    "id": "integer",
    "notas": "string",
    "fecha_programada": "YYYY-MM-DD",
    "conductor": "string"
  }
]
```

---

### 3. Obtener una ruta por ID
**Endpoint:** `GET /rutas/<id>`  
**Respuestas:**
- **200 OK:**
```json
{
  "id": "integer",
  "notas": "string",
  "fecha_programada": "YYYY-MM-DD",
  "conductor": "string"
}
```
- **404 Not Found:** Ruta no encontrada.

---

### 4. Editar una ruta
**Endpoint:** `PUT /rutas/<id>`  
**Data esperada:**
```json
{
  "notas": "string",
  "fecha_programada": "YYYY-MM-DD",
  "conductor": {
    "id": "integer"
  },
  "ordenes": [
    {
      "id": "integer",
      "prioridad": "boolean",
      "valor": "number"
    }
  ]
}
```
**Respuestas:**
- **200 OK:**
```json
{
  "id": "integer",
  "notas": "string",
  "fecha_programada": "YYYY-MM-DD",
  "conductor": {
    "id": "integer",
    "nombre": "string"
  },
  "ordenes": [
    {
      "id": "integer",
      "prioridad": "boolean",
      "valor": "number"
    }
  ]
}
```
- **404 Not Found:** Ruta o conductor no encontrados.

---

### 5. Eliminar una ruta
**Endpoint:** `DELETE /rutas/<id>`  
**Respuestas:**
- **200 OK:**
```json
{
  "message": "Ruta eliminada correctamente"
}
```
- **404 Not Found:** Ruta no encontrada.

---

### 6. Obtener las órdenes asociadas a una ruta
**Endpoint:** `GET /rutas/<id>/ordenes`  
**Respuestas:**
- **200 OK:**
```json
{
  "id": "integer",
  "notas": "string",
  "fecha_programada": "YYYY-MM-DD",
  "conductor": {
    "id": "integer",
    "nombre": "string"
  },
  "ordenes": [
    {
      "id": "integer",
      "ruta_id": "integer",
      "prioridad": "boolean",
      "valor": "number"
    }
  ]
}
```
- **404 Not Found:** Ruta no encontrada.

---

## **Endpoints para Ordenes**

### 1. Crear una nueva orden
**Endpoint:** `POST /ordenes/`  
**Data esperada:**
```json
{
  "ruta_id": "integer",
  "prioridad": "boolean",
  "valor": "number"
}
```
**Respuestas:**
- **201 Created:**
```json
{
  "id": "integer",
  "ruta_id": "integer",
  "prioridad": "boolean",
  "valor": "number"
}
```
- **400 Bad Request:** Campos obligatorios faltantes.
- **404 Not Found:** Ruta no encontrada.

---

### 2. Obtener todas las órdenes
**Endpoint:** `GET /ordenes/`  
**Respuestas:**
- **200 OK:**
```json
[
  {
    "id": "integer",
    "ruta_id": "integer",
    "prioridad": "boolean",
    "valor": "number"
  }
]
```

---

### 3. Obtener una orden por ID
**Endpoint:** `GET /ordenes/<id>`  
**Respuestas:**
- **200 OK:**
```json
{
  "id": "integer",
  "ruta_id": "integer",
  "prioridad": "boolean",
  "valor": "number"
}
```
- **404 Not Found:** Orden no encontrada.

---

### 4. Editar una orden
**Endpoint:** `PUT /ordenes/<id>`  
**Data esperada:**
```json
{
  "ruta_id": "integer",
  "prioridad": "boolean",
  "valor": "number"
}
```
**Respuestas:**
- **200 OK:**
```json
{
  "id": "integer",
  "ruta_id": "integer",
  "prioridad": "boolean",
  "valor": "number"
}
```
- **404 Not Found:** Orden o ruta no encontrada.

---

### 5. Eliminar una orden
**Endpoint:** `DELETE /ordenes/<id>`  
**Respuestas:**
- **200 OK:**
```json
{
  "message": "Orden eliminada correctamente"
}
```
- **404 Not Found:** Orden no encontrada.

---

## **Endpoints para Conductores**

### 1. Crear un nuevo conductor
**Endpoint:** `POST /conductores/`  
**Data esperada:**
```json
{
  "id": "integer",  // Opcional
  "nombre": "string"
}
```
**Respuestas:**
- **201 Created:**
```json
{
  "id": "integer",
  "nombre": "string"
}
```
- **400 Bad Request:** Campos obligatorios faltantes o ID duplicado.

---

### 2. Obtener todos los conductores
**Endpoint:** `GET /conductores/`  
**Respuestas:**
- **200 OK:**
```json
[
  {
    "id": "integer",
    "nombre": "string"
  }
]
```

---

### 3. Obtener un conductor por ID
**Endpoint:** `GET /conductores/<id>`  
**Respuestas:**
- **200 OK:**
```json
{
  "id": "integer",
  "nombre": "string"
}
```
- **404 Not Found:** Conductor no encontrado.

---

### 4. Editar un conductor
**Endpoint:** `PUT /conductores/<id>`  
**Data esperada:**
```json
{
  "nombre": "string"
}
```
**Respuestas:**
- **200 OK:**
```json
{
  "id": "integer",
  "nombre": "string"
}
```
- **404 Not Found:** Conductor no encontrado.

---

### 5. Eliminar un conductor
**Endpoint:** `DELETE /conductores/<id>`  
**Respuestas:**
- **200 OK:**
```json
{
  "message": "Conductor eliminado correctamente"
}
```
- **404 Not Found:** Conductor no encontrado.

---

## **Endpoint: Obtener detalles de una ruta (Base de datos o JSON Server)**

### Descripción
Este endpoint permite buscar una ruta por su ID en la base de datos. Si no se encuentra en la base de datos, intenta buscar la información en un servicio externo (JSON Server). Retorna los detalles de la ruta en un formato estándar, incluyendo datos del conductor y órdenes asociadas.

### Ruta
`GET /fetch/<int:id>`

### Parámetros
- `id` (en la URL): ID de la ruta que se desea consultar.

### Respuesta esperada
#### Si la ruta existe en la base de datos:
```json
{
    "id": 3,
    "notas": "Ruta de ejemplo 3",
    "fecha_programada": "2025-01-21",
    "conductor": {
        "id": 10,
        "nombre": "José N."
    },
    "ordenes": [
        {
            "id": 4,
            "prioridad": true,
            "valor": 97.69
        },
        {
            "id": 1,
            "prioridad": false,
            "valor": 284.38
        }
    ]
}
```

#### Si la ruta no existe en la base de datos pero existe en el JSON Server:
```json
{
    "id": 234258,
    "notas": null,
    "fecha_programada": "2024-10-28T00:00:00",
    "conductor": {
        "id": 10,
        "nombre": null
    },
    "ordenes": [
        {
            "id": 3777161,
            "prioridad": false,
            "valor": 20.54
        },
        {
            "id": 3777166,
            "prioridad": false,
            "valor": 48.27
        }
    ]
}
```

#### Si la ruta no existe en ninguna fuente:
Código de estado: `404`
```json
{
    "error": "Ruta no encontrada en la base de datos ni en el servicio externo"
}
```

#### Si ocurre un error al comunicarse con el JSON Server:
Código de estado: `500`
```json
{
    "error": "Error al comunicarse con el JSON Server",
    "details": "<detalles del error>"
}
```

### Notas adicionales
- El campo `conductor.nombre` se completa solo si el conductor está registrado en la base de datos.
- Los datos provenientes del JSON Server son formateados para seguir el mismo estándar que la base de datos interna.

---

## **Utilidades**

### Poblar base de datos
**Endpoint:** `POST /utilidades/poblar`  
**Descripción:** Pobla la base de datos con datos de ejemplo, incluyendo conductores, rutas y órdenes.

**Respuestas:**
- **201 Created:**
```json
{
    "message": "Base de datos poblada con éxito",
    "conductores": 12,
    "rutas": 10,
    "ordenes": 10
}
```
- **200 OK:** Si la base de datos ya estaba poblada.
```json
{
    "message": "La base de datos ya está poblada"
}
```
- **500 Internal Server Error:**
```json
{
    "error": "<detalles del error>"
}
```

