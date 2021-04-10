# Procedimiento de la práctica 1
## Creación de un repositorio
Para este práctica, se inició por crear un nuevo repositorio y agregándole un README.md, el cual es un archivo que permite introducir texto y este es mostrado cuando un usuario abre el proyecto.

![](https://media.discordapp.net/attachments/788259871765823509/830324786638618674/1.png?width=953&height=494)

## Consola de Git (GitBash)
En mi caso, utilicé una emulación de GitBash para realizar los pasos establecidos en la práctica. Lo primero que hice fue descargar la versión de mi repositorio usando el comando `git clone`, lo que me permitió hacer una copia exacta del contenido de mi repositorio en GitHub.

![](https://cdn.discordapp.com/attachments/788259871765823509/830325384117616670/2.png)

## Manipulación de los archivos
Para la mayor comodidad, antes de editar cualquier archivo me encargué de definir el editor de texto predeterminado, el cual en mi caso es *Notepad++*. Para facilitar el estar abriendo y cerrando el programa, corrí el comando `alias` junto con la ruta para llegar al programa. Después, establecí un nuevo archivo `hello-world.txt` y le puse un texto bastante breve. Y para revisar el estado actual del proyecto y confirmar que este archivo se encontraba en mi repositorio, usé el comando `git status`.

![](https://media.discordapp.net/attachments/788259871765823509/830326484870627359/4.png)

Como se puede apreciar, en la foto anterior me indicaba que no había algún **commit**, así que agregué uno para dar un poco de contexto en los cambios que estoy realizando.

![](https://media.discordapp.net/attachments/788259871765823509/830327042125201438/5.png)

Fue aquí cuando me dí cuenta de que, tras haber editado otro archivo, no había agregado estos archivos con el comando `git add`, así que agregué ambos y a su vez hice un `commit` nuevo con un mensaje para dar contexto a ambos.

![](https://media.discordapp.net/attachments/788259871765823509/830327618975957062/11.png)

Tras esto, ejecuté el comando `pull` para enviar esta versión a mi repositorio en GitHub.

## Branches

En esta práctica también se vieron los branches, los cuales sirven para hacer sub-versiones de la rama principal (en este caso llamada **main**), y estos permiten hacer modificaciones a los archivos sin necesidad de afectar a la versión principal, pero a su vez sin necesidad de crear más archivos.
Teniendo esto en cuenta, definí un branch nuevo llamado *feature*.

![](https://media.discordapp.net/attachments/788259871765823509/830329043592806450/6.png)

Teniendo este branch y seleccionando desde la consola para trabajar desde el mismo, edité uno de los archivos que venía en la rama principal y comparé ambas ramas usando `git diff`, obtuve los siguientes resultados...

![](https://media.discordapp.net/attachments/788259871765823509/830330279629553674/10.png)

Lo anterior me muestra que, a pesar de haber manipulado el mismo archivo, existe una diferencia entre la rama principal y la rama *feature*, y estas ramas después harán *merge* en la página web.

# Branch, pull request y merge.

Una vez hecho `pull` de la rama *feature* en la consola, accedí a la página web para poder combinar estas ramas con sus respectivos cambios. Para lograr esto, nada más entrar al repositorio me salía la siguiente notificación.

![](https://cdn.discordapp.com/attachments/788259871765823509/830331730812600340/Branches1.png)

Tras dar click, revisé los cambios que había entre branches junto con un pull request.

![](https://media.discordapp.net/attachments/788259871765823509/830331963377713192/Branches2.png?width=953&height=279)

Estos eran los mismos cambios mostrados por el `git diff main` que había obtenido en la consola, así que acepté el pull request.

![](https://media.discordapp.net/attachments/788259871765823509/830332157951737876/Branches3.png?width=953&height=475)

GitHub revisó rápidamente si es que la rama creaba algún conflicto con la rama principal, pero no tuvo ningún problema, por lo que me ofreció hacerle `merge` a las ramas de mi repositorio.

![](https://media.discordapp.net/attachments/788259871765823509/830332157951737876/Branches3.png?width=953&height=475)

Acepté el merge, fusionando ambas ramas y con la posibilidad de borrar la rama *feature*, puesto que esta última ya no tenía utilidad, debido a que ya formaba parte de la rama principal. Aún con esto claro, decidí no borrarla y dejarla como material para futuras revisiones.

![](https://cdn.discordapp.com/attachments/788259871765823509/830332801223753728/Branches4.png)

## Conclusiones
Está práctica fue verdaderamente buena, ha sido una grandiosa introducción al sistema Git y al entorno que ofrece GitHub. Estoy bastante contento con el procedimiento realizado y me han quedado bastante claro los conceptos clave de este sistema, y no puedo esperar a ser un usuario frecuente del mismo.