# b1-actualizacion-material-cole · Actualización de material (Bloque 1)

- **Alumno:** Daniel Garcia Moya
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** Actualización de material · Bloque 1 (Cole)
- **Fecha de inicio:** 27/11/2026
- **Fecha de entrega:** 27/11/2026

---

## 🎯 Qué se pedía

Sustituir por completo la versión antigua del repositorio del Bloque 1 por la nueva versión reorganizada del profesor, eliminando tanto el repositorio anterior en GitHub como la carpeta local. Después, generar una nueva copia propia mediante `Use this template`, clonarla en local con su nombre exacto (`B1_Entorno`) y verificar que contiene las tres nuevas carpetas de laboratorio y el commit del `2026-11-26`.

## ⌨️ Comandos y pasos importantes

- `cd ~` — Sitúa la terminal en el directorio personal del usuario (o en la ruta correspondiente de la bóveda antes de clonar).
- `git clone git@github.com:TU-USUARIO/bloque-1-entorno.git B1_Entorno` — Clona por SSH el nuevo repositorio desde tu cuenta de GitHub asignándole obligatoriamente el nombre de carpeta local `B1_Entorno`.
- `ls` — Lista el contenido de la carpeta clonada para comprobar que aparecen las tres nuevas carpetas (`B1_Lab_VirtualBox`, `B1_Lab_HyperV` y `B1_Lab_Comun`).
- `git log --oneline -1` — Muestra el último commit del repositorio en una sola línea para confirmar que estamos en la versión actualizada del `2026-11-26`.
- `git add .` — Añade la nueva entrada de bitácora al área de preparación (*staging*).
- `git commit -m "B1: Actualización de material del Bloque 1"` — Guarda la entrada en el historial local de apuntes.
- `git push` — Sube la entrada de bitácora a GitHub para que quede registrada y evaluable.

## 🛠️ Qué he hecho

1. Revisé la carpeta local `B1_Entorno` para asegurarme de que no había ningún archivo o nota mía sin guardar antes de borrarla.
2. Inicié la grabación en OBS presentándome y enseñando mi perfil y repositorio antiguo.
3. Accedí a mi repositorio viejo `bloque-1-entorno` en GitHub (`Settings → Danger Zone → Delete this repository`) y lo eliminé confirmando su nombre completo.
4. Cerré cualquier editor o terminal abierta dentro de `B1_Entorno` y borré la carpeta entera de mi ordenador.
5. Entré en el repositorio actualizado del profesor (`https://github.com/sor-iesjj/bloque-1-entorno`), pulsé `Use this template → Create a new repository` y creé mi nueva copia pública llamada `bloque-1-entorno`.
6. Abrí Git Bash y cloné mi nuevo repositorio mediante SSH forzando el nombre de carpeta local `B1_Entorno`.
7. Entré en la carpeta clonada y ejecuté `ls` y `git log --oneline -1` para verificar que estaban las tres carpetas nuevas y el commit del `2026-11-26`.
8. Redacté esta entrada de bitácora (`b1-actualizacion-material-cole.md`) y la subí a GitHub con `git add`, `git commit` y `git push` antes de finalizar el vídeo.

## 🚩 Qué me ha fallado y cómo lo he resuelto

*(Elige la opción que corresponda a tu caso real antes de hacer push)*:

- **Opción A (si todo salió bien a la primera):** Nada.
- **Opción B (si al borrar la carpeta local Windows te dijo que estaba en uso):** Al intentar borrar `B1_Entorno`, el sistema indicaba que la carpeta estaba abierta en otro programa; cerré VS Code / Obsidian y la ventana de terminal que estaba dentro de esa ruta y ya me dejó eliminarla sin problemas.

## 🤔 Respuestas a las preguntas

1. **¿Qué tres carpetas tiene el repositorio nuevo y qué guarda cada una?**
   - `B1_Lab_VirtualBox`: Guarda las fichas de laboratorio y prácticas específicas para realizar con VirtualBox.
   - `B1_Lab_HyperV`: Guarda las fichas de laboratorio adaptadas para trabajar con Hyper-V.
   - `B1_Lab_Comun`: Guarda el material y las fichas de laboratorio comunes independientemente del hipervisor utilizado.
2. **¿Por qué el segundo argumento de `git clone` es obligatorio? ¿Qué habría pasado sin él?**
   Porque por defecto Git nombra la carpeta local igual que el repositorio remoto (`bloque-1-entorno`), y en nuestra estructura de trabajo la carpeta debe llamarse exactamente `B1_Entorno`. Sin ese segundo argumento se habría creado una carpeta llamada `bloque-1-entorno`, rompiendo la organización y las rutas de la bóveda.
3. **¿Qué se puede deshacer: borrar la carpeta local o borrar el repositorio de GitHub?**
   Se puede deshacer **borrar la carpeta local**, porque el repositorio sigue estando en la nube (en GitHub) y basta con volver a clonarlo. En cambio, borrar el repositorio de GitHub desde la *Danger Zone* es permanente y no se puede deshacer (habría que volver a generarlo desde la plantilla del profesor).
4. **¿Con qué comando compruebas que estás en la versión nueva? ¿Qué tiene que decir la respuesta?**
   Se comprueba con el comando `git log --oneline -1` (acompañado de `ls` para ver las carpetas). La salida del último commit debe mostrar la fecha `2026-11-26`.
5. **¿Qué es `Use this template` y en qué se diferencia de un fork?**
   `Use this template` crea en tu cuenta un repositorio nuevo e independiente con los archivos actuales de la plantilla, pero con un historial limpio y propio desde cero. Un *fork*, en cambio, crea una copia vinculada al repositorio original arrastrando todo su historial de commits anterior y pensada para colaborar o enviar cambios de vuelta (*pull requests*).
6. **¿Había algo tuyo en el repositorio viejo? Si lo había, ¿dónde lo guardaste?**
   *(Adapta esto a tu caso)* No había nada mío dentro del repositorio viejo porque todos mis apuntes y bitácoras los guardo siempre en el repositorio `apuntes-sor-t1` (`00_Apuntes`). *(Si tenías algo, pon: "Tenía un archivo con notas personales y lo copié previamente dentro de mi carpeta de apuntes en `00_Apuntes` antes de borrar el repositorio").*

## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/Ot3XWMts7nY *(Título: `0120.1_1 Cole · Actualización de material`)*
- **Playlist:** https://www.youtube.com/playlist?list=PLYojXmET_8Wc
- Mi repositorio nuevo:https://github.com/dangarmoy2/bloque-1-entorno

## 💭 Dudas / a repasar

- Revisar cómo se estructuran ahora las opciones A a D de la práctica `B1.16a` dentro de las nuevas carpetas de laboratorio.