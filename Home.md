# Repositorio para Prueba Técnica - Delivery App

## Jorge Iván Puyo - Delivery Dynamics - Desarrollador Fullstack

---

### Índice de Contenidos

### 1. [Instrucciones para Desplegar la Aplicación en Local](#instrucciones-para-desplegar-la-aplicaci%C3%B3n-en-local)
### 2. [Enunciado](https://github.com/JorgeIvanPuyo/pt_dd_jip/wiki/Enunciado)
### 3. [Tablero Kanban](https://github.com/JorgeIvanPuyo/pt_dd_jip/wiki/Tablero)
### 4. [Funcionalidades y Alcance](https://github.com/JorgeIvanPuyo/pt_dd_jip/wiki/Funcionalidades-y-alcance)
### 5. [Vistas de Arquitectura](https://github.com/JorgeIvanPuyo/pt_dd_jip/wiki/Vistas-de-arquitectura)
### 6. [Consideraciones de Arquitectura](https://github.com/JorgeIvanPuyo/pt_dd_jip/wiki/Consideraciones-de-arquitectura)
### 7. [Selección de Tecnologías](https://github.com/JorgeIvanPuyo/pt_dd_jip/wiki/Tecnologias)
### 8. [UX/UI Mockups y Paleta de Colores](https://github.com/JorgeIvanPuyo/pt_dd_jip/wiki/UX-UI)
### 9. [Documentación de la API](https://github.com/JorgeIvanPuyo/pt_dd_jip/wiki/Documentacion-de-la-API)
---

## Instrucciones para Desplegar la Aplicación en Local

1. **Requisitos previos:**
   Asegúrate de tener instaladas las siguientes herramientas:
   - [Docker](https://www.docker.com/) versión 4.24.2 o superior.
   - [Git](https://git-scm.com/) para clonar el repositorio.

2. **Clonar el repositorio:**
   Ejecuta los siguientes comandos:
   ```bash
   git clone https://github.com/JorgeIvanPuyo/pt_dd_jip.git
   cd pt_dd_jip
   ```

3. **Levantar la aplicación con Docker Compose:**
   Navega a la raíz del proyecto y ejecuta:
   ```bash
   docker compose up --build
   ```

4. **Acceder a los servicios:**
   - **Frontend:** [http://localhost:3000](http://localhost:3000)
   - **Backend (API):** [http://localhost:5000](http://localhost:5000)

5. **Base de datos:**
   - Se incluye una instancia de PostgreSQL que se configura automáticamente al iniciar los contenedores.
   - La base de datos se pobla automáticamente al crear las tablas por primera vez, por lo que al arrancar la aplicación ya habrá datos disponibles.
   - También se proporciona un archivo `db_dump.sql` en caso de que sea necesario importar manualmente la base de datos.

---

## Estructura del Archivo Comprimido

Se incluye en el archivo `prueba_tecnica_JIP.zip` los siguientes elementos:

```plaintext
  |-- backend/
  |-- frontend/
  |-- json-server/
  |-- db_dump.sql
  |-- .git/
  |-- docker-compose.yml
  |-- README.md
```

### Detalles del `docker-compose.yml`:
- Configura y levanta los siguientes servicios:
  - **Frontend:** Aplicación web en [http://localhost:3000](http://localhost:3000).
  - **Backend:** API en [http://localhost:5000](http://localhost:5000).
  - **JSON Server:** Servidor mock para datos externos.
  - **Base de datos PostgreSQL:** Instancia en `localhost:5432`.

---

## Notas Adicionales

1. **Automatización de la base de datos:**
   El backend incluye una automatización que puebla la base de datos automáticamente al crear las tablas por primera vez. No es necesario importar manualmente la base de datos, pero se incluye el archivo `db_dump.sql` en caso de ser requerido.


## Instrucciones para correr pruebas unitarias

1. Con la aplicación corriendo entrar al contenedor del backend: 
 ```bash
 docker exec -it delivery-app-app-1 bash
 ```

2. Dentro del contenedor ingresar al entorno virtual de pipenv:
 ```bash
 pipenv shell
 ```
3. Dentro de la shell de pipenv ejecutar:
 ```bash
 pytest
 ```



