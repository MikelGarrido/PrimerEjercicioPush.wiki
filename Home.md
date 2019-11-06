# Comandos
## Básicos
- Git init - Inicializar carpeta como repositorio Git
- cd NombreDeCarpeta - Cambiar a esa carpeta
- ls -a - Ver archivos/carpetas ocultas
- git clone (link GitHub) - Copiar repositorio GitHub
- git add . - Agregar todos los cambios
- git status - El estado del proyecto
- git status -s - Estado simplificado
- git commit -m "NombreDelCommit" - Se realiza un commit
- git commit -am "NombreDelCommit" - Añade todos los cambios y realiza el commit
- git config --global user.name 'Tu nombre' - Añadir nombre de usuario
- git config --global user.email tumail@algundominio.com - Añadir correo de usuario
- nano hola.txt - crear el archivo "hola.txt" y abrirlo en el editor de texto
- git reset – deshace cambios y commits
- git reset HEAD - deshacer el último commit y sacar del staging area
los archivos modificados
- git reset –soft - deshacer el último commit (no saca del los archivos
del staging)
- git reset –hard - deshace el último commit, saca del stage los cambios y
pisa los cambios del directorio de trabajo 
- git rm - remueve archivos del staging area
- git stash – Los cambios añadidos se guardan en una rama alternativa
- git stash pop - Vuelven a aparecer los cambios que había al usar el git stash
## Ramas
- git branch - Visualizar todas las ramas
- git branch NombreDeLaRama - Crea la rama con ese nombre
- git checkout NombreDeLaRama - Cambiar a esa rama
- git branch -d NombreDeLaRama - Borrar esa rama
- git add remote origin (link del repositorio GitHub) - Añadir el repositorio como link
- git push origin (rama) - Subir los cambios al repositorio GitHub
- git pull origin (rama) - Bajar cambios de repositorio GitHub y hacer un merge
- git merge (rama) - Fusionar la rama actual con la indicada (A veces hay que solucionar conflictos)
- git log - Mostrar historial de commits
- git log --oneline - Mostrar historial de commits de forma más cómoda
- git fetch - Bajar de GitHub sin hacer un merge automáticamente