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




# COMANDOS
- git init
- git pull (link) master
- nano .gitignore
- git status
- git add .gitignore
- git add .
- git commit -m “Primer commit de archivos y .gitignore”
- git branch modheroes
- git checkout modheroes
- git log --oneline
- nano heroes.md
- git add .
- git commit -m “Cambiando algunos héroes”
- nano ciudades.md
- git add .
- git commit -m “Añadiendo el fichero ciudades”
- git checkout master
- nano heroes.md
- git add .
- git branch modmisiones
- git checkout modmisiones
- nano misiones.md
- git add .
- git commit -m “Actualizando las misiones”
- git checkout modheroes
- git merge modmisiones
- nano heores.md
- git add .
- git commit -m “Uniendo las ramas modheroes y modmisiones”
- git push (link) modheroes
- git push (link) modmisiones
- git push (link) master
- git checkout master
- git merge modmisiones
- git commit -m “Uniendo las ramas modheroes y modmisiones”
- git commit --amend -m “Uniendo las ramas master y modmisiones” (Arreglando confusión con el nombre)
- git merge modheroes
- git commit --amend -m “Uniendo las ramas master y modheroes” (Arreglando nombre)
- git branch -d modheroes
- git branch -d modmisiones
- git push (ink) master
- git reset --soft 0aa5545   (Código de referencia del commit “Cambiando algunos héroes”)


# ExplicaciónEjercicio
1. Primero he creado el repositiorio privado en githum y he creado el README.md y el .gitignore
2. Después he descargado el repositorio a mi ordenador
3. He copiado los ficheros de Moodle y los he guardado en el repositorio local
4. He modificado el archivo .gitignore ya creado para que ignore todos los archivos .png (*.png) y la carpeta historia (historia/)
5. He hecho un commit con estos cambios
6. He creado una nueva rama llamada modheroes y me he colocado en ella para después modificar el archivo heroes.md
7. He hecho un nuevo commit con estos cambios
8. He creado un nuevo fichero con ciudades
9. He hecho un nuevo commit con estos cambios
10. He vuelto a la rama master para modificar en esta el fichero heroes.md
11. He hecho un nuevo commit con estos cambios
12. He creado una nueva rama llamada modmisiones y me he colocado en ella para modifical el fichero misiones.md
13. He hecho un nuevo commit con estos cambios
14. En este paso debía hacer un merge desde la rama modmisiones con la de modheroes pero lo hice al revés, este error lo soluciono más tarde
15. He solucionado los conflictos y he hecho un nuevo commit con estos cambios
16. He subido los cambios a GitHub
17. Ahora había que hacer un merge de la rama master con modmisiones, pero dado el error anterior he tenido que hacerlo en dos pasos, un commit para hacer merge con modmisiones y otro para hacerlo con modheroes y que de esta manera la rama master quedara totalmente actualizada respecto a las otras ramas
18. He borrado las ramas modheroes y modmisiones
19. He subido los cambios a GitHub
20. He creado un nuevo Issue en GitHub con la etiqueda “Help wanted”
21. He vuelto a un commit anterior utilizando el codigo de referencia de este
22. He cerrado el Issue en GitHub
