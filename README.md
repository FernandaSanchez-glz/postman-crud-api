# CRUD API REST con Postman

## Descripción

Este proyecto tiene como objetivo demostrar el uso de **Postman** para realizar pruebas sobre una API REST utilizando las operaciones básicas del protocolo HTTP (CRUD). Para ello se utilizó la API pública **JSONPlaceholder**, la cual permite simular peticiones sin afectar una base de datos real.

Durante la práctica se realizaron las siguientes operaciones:

- Obtener todos los registros (GET).
- Obtener un registro específico (GET).
- Crear un nuevo registro (POST).
- Actualizar un registro existente (PUT).
- Eliminar un registro (DELETE).

Todas las peticiones fueron almacenadas en una colección de Postman y posteriormente exportadas en formato JSON.

---

# Características

- Consumo de una API REST.
- Pruebas de los métodos HTTP principales.
- Uso de Postman para automatizar solicitudes.
- Exportación de la colección en formato JSON.
- Evidencia mediante capturas de pantalla.

---

# Requisitos

Antes de ejecutar la práctica es necesario contar con:

- Postman (versión 11 o superior)
- Conexión a Internet
- Cuenta de Postman (opcional)
- Sistema operativo Windows, Linux o macOS

---

# Instalación

## 1. Clonar el repositorio

```bash
git clone https://github.com/FernandaSanchez-glz/postman-crud-api.git
```

## 2. Entrar al proyecto

```bash
cd postman-crud-api
```

## 3. Importar la colección

Abrir Postman.

Seleccionar **Import**.

Elegir el archivo:

```text
CRUD_API_REST.postman_collection.json
```

La colección aparecerá automáticamente en el panel izquierdo.

---

# Ejecución

Ejecutar cada una de las peticiones de la colección:

### GET

Obtiene todos los registros disponibles.

```
GET https://jsonplaceholder.typicode.com/posts
```

---

### GET por ID

Obtiene un registro específico.

```
GET https://jsonplaceholder.typicode.com/posts/1
```

---

### POST

Crea un nuevo registro.

```
POST https://jsonplaceholder.typicode.com/posts
```

Body:

```json
{
    "title": "Mi post",
    "body": "Contenido de prueba",
    "userId": 1
}
```

---

### PUT

Actualiza un registro existente.

```
PUT https://jsonplaceholder.typicode.com/posts/1
```

Body:

```json
{
    "id": 1,
    "title": "Post actualizado",
    "body": "Nuevo contenido",
    "userId": 1
}
```

---

### DELETE

Elimina un registro.

```
DELETE https://jsonplaceholder.typicode.com/posts/1
```

---

# Resultado esperado

Al ejecutar correctamente las peticiones se obtienen respuestas con códigos HTTP exitosos:

| Método | Código esperado |
|---------|-----------------|
| GET | 200 OK |
| GET por ID | 200 OK |
| POST | 201 Created |
| PUT | 200 OK |
| DELETE | 200 OK |

---

# Evidencias

## GET Todos

![GET Todos](GET_TODOS.png)

---

## GET por ID

![GET por ID](GET_1.png)

---

## POST

![POST](POST.png)

---

## PUT

![PUT](PUT.png)

---

## DELETE

![DELETE](DELETE.png)

---

# Archivos del proyecto

```
postman-crud-api/
│
├── README.md
├── CRUD_API_REST.postman_collection.json
├── GET_TODOS.png
├── GET_1.png
├── POST.png
├── PUT.png
└── DELETE.png
```

---

# Tecnologías utilizadas

- Postman
- API REST
- JSON
- HTTP
- Git
- GitHub

---

# Autor

**Belem Fernanda Sánchez González**

Ingeniería en Redes Inteligentes y Ciberseguridad

Universidad Tecnológica de Aguascalientes

---

# Licencia

Este proyecto se distribuye bajo la **Licencia MIT**.

Copyright (c) 2026 Belem Fernanda Sánchez González
