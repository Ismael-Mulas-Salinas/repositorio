**Pregunta 1.** ¿Qué tres carpetas tiene el repositorio nuevo y qué guarda cada una?

1. `src`: contiene el código fuente del proyecto.
    
2. `docs`: guarda la documentación.
    
3. `tests`: contiene las pruebas del proyecto.
    

**Pregunta 2.** ¿Por qué el segundo argumento de `git clone` es obligatorio? ¿Qué habría pasado sin él?

Porque indica el nombre de la carpeta donde se guardará el repositorio. Sin él, Git habría creado una carpeta con el nombre original del repositorio.

**Pregunta 3.** ¿Qué se puede deshacer: borrar la carpeta local o borrar el repositorio de GitHub?

Se puede borrar la carpeta local sin eliminar el repositorio de GitHub. Borrar el repositorio de GitHub sí puede provocar la pérdida del repositorio remoto.

**Pregunta 4.** ¿Con qué comando compruebas que estás en la versión nueva? ¿Qué tiene que decir la respuesta?

Con el comando `git remote -v`. Debe mostrar la dirección del repositorio nuevo de GitHub.

**Pregunta 5.** ¿Qué es Use this template y en qué se diferencia de un fork?

`Use this template` permite crear un repositorio nuevo utilizando la estructura y los archivos de otro repositorio. Se diferencia de un fork porque el fork mantiene una relación con el repositorio original.

**Pregunta 6.** ¿Había algo tuyo en el repositorio viejo? Si lo había, ¿dónde lo guardaste?