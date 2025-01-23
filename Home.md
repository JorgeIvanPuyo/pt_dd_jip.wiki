# Repositorio para Prueba Técnica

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

1. Asegúrate de tener instaladas las siguientes herramientas:
   - [Docker](https://www.docker.com/) versión 4.24.2 o superior.
   - [Git](https://git-scm.com/) para clonar el repositorio.

2. Clona este repositorio ejecutando:
   ```bash
   git clone https://github.com/JorgeIvanPuyo/pt_dd_jip.git
   cd pt_dd_jip
   ```

3. Navega a la raíz del proyecto y ejecuta el siguiente comando:
   ```bash
   docker compose up --build
   ```

4. Accede a la aplicación en [http://localhost:3000](http://localhost:3000).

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



