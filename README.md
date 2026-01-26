# Flomind 🧠📋

**Flomind** es una aplicación *Full Stack* de gestión de tareas basada en la metodología Kanban. Este proyecto ha sido desarrollado en practicas de la empresa Zaitec SL, permitiendo a los usuarios organizar flujos de trabajo de manera eficiente mediante una interfaz dinámica y un backend robusto.

## 🚀 Sobre el Proyecto

La aplicación permite la creación de tableros, gestión de tarjetas y persistencia de datos en tiempo real, conectando una interfaz moderna con un servidor escalable.

## 🛠️ Stack Tecnológico

El proyecto se divide en una arquitectura desacoplada:

* **Frontend (Cliente):** Desarrollado en **Visual Studio Code**.
    * **Framework:** **React** (JavaScript).
    * **Estilos:** CSS3 para un diseño responsivo y moderno.
* **Backend (Servidor):** Desarrollado en **IntelliJ IDEA**.
    * **Framework:** **Java Spring Boot** (Java).
    * **Gestión de Dependencias:** Maven / Gradle.
* **Base de Datos:**
    * **Lenguaje:** **SQL**.
    * **Uso:** Diseño de esquemas, creación de tablas y consultas complejas para la persistencia de tareas y usuarios.

## 📋 Requisitos Previos

Necesitarás tener instalado:

1.  **Node.js & npm** (para ejecutar el entorno de React).
2.  **JDK 11 o superior** (para el servidor Spring Boot).
3.  **Gestor de Base de Datos** (MySQL, PostgreSQL o similar para ejecutar los scripts SQL).

## 🔧 Instalación y Configuración

1.  **Clonar el repositorio:**
    ```bash
    git clone [https://github.com/javierGimbo/trelloMedac.git](https://github.com/javierGimbo/trelloMedac.git)
    ```

2.  **Configurar el Backend (Spring Boot):**
    - Importa el proyecto en IntelliJ IDEA.
    - Configura el archivo `application.properties` con tus credenciales de SQL.
    - Ejecuta la aplicación (Spring Boot App).

3.  **Configurar el Frontend (React):**
    - Ve a la carpeta del front: `cd client` (o el nombre de tu carpeta).
    - Instala las dependencias: `npm install`.
    - Inicia la aplicación: `npm start`.

4.  **Base de Datos:**
    - Localiza los archivos `.sql` en el proyecto.
    - Ejecuta los scripts en tu gestor para crear las tablas y datos iniciales.

## 👥 Autores

Este proyecto ha sido desarrollado por:

* **[Javier Giménez Borrego](https://github.com/javierGimbo) (Autor de este repositorio)**
* **Nilva Lisex Bonilla Gutiérrez**
* **Álvaro García Lamuda**
* **Sandra Jiménez Falcón**
* **Jonathan Pedro Lobo Marrozos**
* **Sergio Lorente Bogas**

---
*Este proyecto es una entrega académica para la realización de las practicas en el ciclo formativo en **MEDAC**.*
