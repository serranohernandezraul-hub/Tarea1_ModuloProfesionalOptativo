# AJ Informática - Proyecto web

Proyecto web sencillo desarrollado únicamente con HTML para practicar el control de versiones con Git y la gestión de repositorios colaborativos con GitHub.

## Índice

- [Instalación y visualización](#instalación-y-visualización)
- [Estructura](#estructura)
- [Mejoras implementadas](#mejoras-implementadas)
- [Control de versiones](#control-de-versiones)

## Instalación y visualización

1. Clonar el repositorio:

   ```bash
   git clone URL_DEL_REPOSITORIO
   ```

2. Entrar en la carpeta del proyecto:

   ```bash
   cd Proyecto_Git
   ```

3. Abrir el archivo `index.html` con un navegador web. No es necesario instalar dependencias ni ejecutar un servidor.

## Estructura

```text
Proyecto_Git/
├── index.html
├── .gitignore
└── README.md
```

El archivo `index.html` contiene toda la página web. El archivo `.gitignore` indica a Git qué archivos o carpetas debe excluir del seguimiento. Este proyecto excluye la carpeta `.vscode/`. Este archivo README documenta el proyecto.

## Mejoras implementadas

- **Menú de navegación:** incorpora enlaces internos a las secciones «Nuestros servicios» y «Contacto». Cada enlace apunta al identificador de su sección correspondiente.
- **Tabla de información:** incorpora una tabla con cabecera y tres filas de datos para mostrar los servicios, su descripción y la modalidad de prestación.

## Control de versiones

Git es un sistema de control de versiones que permite registrar los cambios realizados en los archivos, consultar su historial y recuperar versiones anteriores. También facilita que varias personas trabajen sobre un mismo proyecto de forma ordenada.

Git y GitHub no son lo mismo. Git es la herramienta que gestiona las versiones en el equipo local. GitHub es una plataforma en Internet que permite alojar repositorios Git y colaborar con otras personas mediante ramas, revisiones y Pull Requests.

Trabajar mediante ramas permite desarrollar una mejora sin modificar directamente la versión principal del proyecto. Cuando la mejora está terminada, se puede revisar mediante un Pull Request y fusionarla con `main`. Así se mantiene un historial de cambios más claro y se reducen los riesgos de introducir errores en la versión principal.
