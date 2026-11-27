- **Alumno:** Ismael Mulas Salinas
- **Bloque:** B1 — Prerrequisitos
- **Fase / ejercicio:** Fase 0.4
- **Fecha de inicio:** 27/11/2026
- **Fecha de entrega:** 027/11/2026

---

## 🎯 # Fase 0.4.a — Bajar el material del curso

## 📋 Qué se pedía
En este ejercicio se pedía **actualizar completamente el repositorio del Bloque 1, crear una bitácora explicando el proceso y grabar un vídeo demostrando que has realizado todos los pasos.**

## ⌨️ Comandos y pasos importantes

cd ~

git clone git@github.com:TU-USUARIO/bloque-1-entorno.git B1_Entorno

cd B1_Entorno

ls

git log --oneline -1

git add .

git commit -m "Actualización del material del Bloque 1"

git push
    

## 🛠️ Qué he hecho

1. Has accedido a tu carpeta personal con `cd ~`.
    
2. Has clonado el repositorio nuevo de GitHub, guardándolo localmente con el nombre `B1_Entorno`.
    
3. Has entrado en la carpeta del repositorio.
    
4. Has comprobado qué archivos y carpetas contiene con `ls`.
    
5. Has comprobado el último commit con `git log --oneline -1` para verificar que estaba actualizado.
    
6. Has preparado los archivos para subirlos con `git add .`.
    
7. Has creado un commit con el mensaje «Actualización del material del Bloque 1».
    
8. Has subido los cambios a GitHub con `git push`.
    

## 🚩 Qué me ha fallado y cómo lo he resuelto

nada

## 🤔 Respuestas a las preguntas

*Pregunta 1.** ¿Qué tres carpetas tiene el repositorio nuevo y qué guarda cada una?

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
## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/kjDlmouF060
    
- **Playlist:** B1_Entorno
    

## 💭 Dudas / a repasar
ninguna