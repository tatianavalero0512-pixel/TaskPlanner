# TaskPlanner – Organizador de actividades

## 1. Descripción del proyecto

TaskPlanner es una aplicación web diseñada para ayudar a los usuarios a organizar y administrar sus actividades personales y académicas. Permite crear, editar, eliminar y clasificar tareas, asignarles fechas, horarios y niveles de prioridad, además de consultar su organización mediante un calendario mensual.

La aplicación cuenta con un sistema de registro e inicio de sesión que permite que cada usuario gestione sus propias actividades de manera independiente.

## 2. Objetivo

Desarrollar una aplicación web intuitiva y funcional que facilite la planificación, organización y seguimiento de actividades, contribuyendo a una mejor administración del tiempo.

## 3. Funcionalidades principales

- Registro de nuevos usuarios.
- Inicio y cierre de sesión.
- Almacenamiento seguro de contraseñas mediante hash.
- Creación, edición y eliminación de actividades.
- Marcación de tareas como pendientes o completadas.
- Asignación de fechas y horarios.
- Clasificación por categorías y prioridades.
- Visualización de actividades en un calendario mensual.
- Organización de tareas por fecha.
- Panel con resumen de actividades.
- Almacenamiento de información independiente para cada usuario.

## 4. Tecnologías utilizadas

| Tecnología | Utilidad |
| --- | --- |
| HTML5 | Estructura de la aplicación |
| CSS3 | Diseño y estilos |
| JavaScript | Interactividad y funcionamiento del frontend |
| Python | Lógica del servidor |
| Flask | Framework para desarrollar el backend |
| SQLite | Almacenamiento de usuarios y actividades |

## 5. Requisitos para ejecutar el proyecto

- Python instalado.
- Visual Studio Code o un editor de código.
- Navegador web actualizado.
- Conexión a internet para instalar las dependencias.

## 6. Instalación y ejecución

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/anushkaasarraf/web-dev-projects.git
   ```

2. Ingresar a la carpeta del proyecto:

   ```bash
   cd web-dev-projects/todoList
   ```

3. Crear un entorno virtual:

   ```bash
   python -m venv .venv
   ```

4. Activar el entorno virtual en Windows PowerShell:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

5. Instalar Flask:

   ```bash
   pip install -r requirements.txt
   ```

6. Ejecutar la aplicación:

   ```bash
   python app.py
   ```

7. Abrir el navegador e ingresar a:

   http://127.0.0.1:5000

## 7. Estructura del proyecto
todoList/
├── app.py
├── database.py
├── requirements.txt
├── CREDITOS.md
├── README.md
├── templates/
│   └── index.html
└── static/
    ├── style.css
    └── script.js

## 8. Base de datos

TaskPlanner utiliza SQLite para almacenar la información.

La base de datos contiene dos tablas principales:

- **usuarios:** almacena los datos de registro de cada usuario y su contraseña protegida mediante hash.
- **tareas:** almacena las actividades asociadas a cada usuario, incluyendo título, descripción, fecha, hora, prioridad, categoría y estado de finalización.

## 9. Licencia y créditos

Este proyecto es una adaptación y ampliación del proyecto To-Do List perteneciente al repositorio [Web Dev Projects](https://github.com/anushkaasarraf/web-dev-projects), desarrollado originalmente por Anushka Sarraf.

Se conserva la licencia MIT original, ubicada en la carpeta raíz del repositorio web-dev-projects.

Las modificaciones y funcionalidades adicionales de TaskPlanner se documentan en `CREDITOS.md`.

## 10. Autora de las modificaciones

Tatiana Valero

Proyecto académico desarrollado como adaptación y ampliación de un proyecto de código abierto.