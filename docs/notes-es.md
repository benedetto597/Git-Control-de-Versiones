# Git | Control de versiones (Apuntes originales)

> Apuntes prácticos de Git redactados originalmente en enero de 2022 (con actualización en junio de 2022). Conservados aquí en su idioma original (español) sin datos personales ni imágenes externas. Para el resumen y referencia en inglés, consulta [README.md](../README.md).

## Definición

* Git es un **software de control de versiones** diseñado por Linus Torvalds, pensando en la eficiencia, la confiabilidad y compatibilidad del mantenimiento de versiones de aplicaciones cuando estas tienen un gran número de archivos de código fuente.

## Funciones

* Controlar y administrar las distintas versiones de un programa
* Contribuir con varios desarrolladores en cualquier parte del mundo
* Revertir cualquier cambio hecho por cualquier desarrollador en una rama específica
* Se puede trabajar con repositorios locales o remotos

## Estados

| Estado | Descripción |
| :--- | :--- |
| Working Directory | Donde se trabaja con todos los archivos |
| Staging Area | Donde se agregan los archivos a guardar en Git |
| Repository | Donde se guardan los archivos en formato Git |

## Credenciales | Git User y Git Email

* `git config user.name` : Nombre del usuario
* `git config user.email` : Correo del usuario
* `git config --global user.name "<Nombre Usuario>"` : Cambiar nombre del usuario
* `git config --global user.email "<correo-usuario>"` : Cambiar correo del usuario

## Comandos básicos

* `git init` : Inicializa un repositorio Git
* `git status` : Muestra el estado de los archivos (si están en el working directory, staging area o repositorio)
* `git add <files>` : Agregar un archivo al staging area
* `git add .` : Agregar todos los archivos al staging area
* `git commit` : Guardar los archivos del staging area al repositorio (crear un snapshot)
  * Luego de ejecutar `git commit` sin `-m`:
    1. Presionar la tecla **i** para insertar el mensaje del commit en el editor de texto **Vim**
    2. Al finalizar el mensaje, presionar **Esc**
    3. Escribir `:wq` (`w` para guardar y `q` para salir del editor)
  * `git commit -m "<mensaje>"` : Agregar un mensaje directamente al commit
* `git checkout -- <file>` : Deshacer los cambios no preparados en el working directory restaurando el archivo desde el staging area
* `git branch` : Listar o crear una rama
* `git checkout <branch>` : Cambiar de una rama a otra
* `git diff` : Muestra las diferencias entre el working directory y el staging area
* `git push` : Enviar los commits locales a un repositorio remoto
* `git pull` : Recibir e integrar los cambios de un repositorio remoto
* `git log` : Muestra los commits hechos en el repositorio
* `git merge` : Unir dos ramas
* `git clone` : Clonar un repositorio
* `git log --stat` : Muestra el historial con el resumen de archivos modificados en cada commit

## Git Ignore — No tomar en cuenta archivos

1. Crear un archivo llamado `.gitignore` en el directorio del proyecto
2. Escribir el nombre o ruta de los archivos que no se quieren subir al repositorio:

```text
Practica Git/Test
```

## Bibliografía

* [Git Página Oficial](https://git-scm.com/)
* [Git Documentación](https://git-scm.com/docs)
