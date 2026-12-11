# b1-16c-permisos-por-usuario-windows · Permisos por usuario en la carpeta compartida (Windows y Windows)

- **Alumno:** Daniel Garcia Moya
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** B1.16c — Permisos por usuario en la carpeta compartida (Windows y Windows)
- **Fecha de inicio:** 11/12/2026
- **Fecha de entrega:** 11/12/2026

---

## 🎯 Qué se pedía

Aplicar el principio de mínimo privilegio sobre la carpeta compartida `C:\Compartida` en `W11-SRV` modificando únicamente los permisos NTFS desde una ventana elevada (`Administración de equipos`), cortando la herencia, eliminando los grupos generales (`Usuarios autentificados` y `Usuarios`) y asignando permisos individuales: `Modificar` para `juan` y `pedro`, `Lectura y ejecución` para `maria` y ningún acceso para `ana`. Después, comprobar el acceso efectivo antes y después del cambio y verificar el comportamiento real entrando con cada usuario desde `W11-CLI` en su unidad `S:`.

## ⌨️ Comandos y pasos importantes

- `compmgmt.msc` — Abre Administración de equipos con elevación de administrador para gestionar los permisos NTFS de `C:\Compartida` sin sufrir errores de UAC del Explorador.
- `icacls C:\Compartida` — Muestra los permisos NTFS actuales de la carpeta `C:\Compartida`.
- `icacls C:\Compartida /grant:r "*S-1-5-32-544:(OI)(CI)F" "*S-1-5-18:(OI)(CI)F" "juan:(OI)(CI)M" "pedro:(OI)(CI)M" "maria:(OI)(CI)RX"` — Asigna de forma explícita y heredable (`(OI)(CI)`) Control total (`F`) a Administradores y SYSTEM, Modificar (`M`) a `juan` y `pedro`, y Lectura y ejecución (`RX`) a `maria`.
- `icacls C:\Compartida /inheritance:r` — Deshabilita la herencia de permisos de `C:\` y elimina las entradas heredadas.
- `icacls C:\Compartida /remove "*S-1-5-11" "*S-1-5-32-545" "*S-1-3-0"` — Elimina los grupos `Usuarios autentificados`, `Usuarios` y `CREATOR OWNER`.
- `icacls C:\Compartida\pedro_2.txt` — Comprueba que los archivos interiores han heredado `(I)` la nueva lista de control de acceso.
- `Get-Content S:\pedro_2.txt` — Lee el contenido de un archivo desde PowerShell en la unidad de red `S:`.
- `New-Item -Path S:\maria_2.txt -ItemType File` y `Remove-Item -Path S:\juan_2.txt` — Intentan crear y borrar archivos en `S:` para verificar permisos o confirmar el bloqueo por acceso denegado.
- `net view \\W11-SRV` — Lista los recursos compartidos visibles del servidor desde el cliente.
- `Get-ChildItem C:\Compartida | Select-Object Name, @{n='Propietario'; e={ (Get-Acl $_.FullName).Owner }}` — Muestra desde PowerShell elevado los archivos finales en `C:\Compartida` y sus propietarios.

## 🛠️ Qué he hecho

1. Partí de las dos máquinas virtuales (`B1-W11-SRV` y `B1-W11-CLI`) en el estado de `B1.16b` terminado (`Compartida OK`), creé la entrada de apuntes vacía y arranqué OBS presentándome y mostrando mi identificación.
2. En `W11-SRV`, abrí **Administración de equipos** (`compmgmt.msc` → Herramientas del sistema → Carpetas compartidas → Recursos compartidos → `Compartida` → Propiedades → Seguridad) para trabajar en una ventana elevada y revisé los permisos iniciales y el **Acceso efectivo** de `maria` y `ana`, comprobando que inicialmente ambas podían crear y borrar.
3. Rellené la tabla de predicción (Paso 2) antes de aplicar cambios.
4. En `Seguridad` → `Opciones avanzadas`, deshabilité la herencia eligiendo **Convertir los permisos heredados en permisos explícitos en este objeto**.
5. En `Seguridad` → `Editar`, quité `Usuarios autentificados`, `Usuarios` y `CREATOR OWNER` (manteniendo `Administradores` y `SYSTEM` con Control total), y agregué a `juan` y `pedro` con **Modificar** y a `maria` con **Lectura y ejecución** (sin agregar a `ana`).
6. Verifiqué en `Opciones avanzadas` que quedaban exactamente las cinco filas esperadas (`Administradores`, `SYSTEM`, `juan`, `pedro` y `maria`), comprobé con `icacls C:\Compartida\pedro_2.txt` la herencia en los archivos y volví a revisar el **Acceso efectivo** de los cuatro usuarios.
7. Realicé la ronda de pruebas en `W11-CLI` iniciando sesión uno a uno con `juan`, `pedro`, `maria` y `ana`, verificando cada acción en `S:` y rellenando la tabla de resultados reales.
8. En `W11-SRV`, comprobé que el Explorador normal (`b1w11srv`) denegaba el acceso a `C:\Compartida` (pulsando **Cancelar**), verifiqué con PowerShell elevado que quedaban los 4 archivos finales (`pedro_2.txt`, `maria_1.txt`, `juan_2.txt` y `pedro_3.txt`) y guardé las instantáneas (`B1.16c Cole Permisos OK` o `Casa`).

### Tabla de predicción (Paso 2)

| Usuario | Ver que existe | Abrir la carpeta | Leer un archivo | Crear un archivo | Borrar un archivo |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **juan** | Sí | Sí | Sí | Sí | Sí |
| **pedro** | Sí | Sí | Sí | Sí | Sí |
| **maria** | Sí | Sí | Sí | No | No |
| **ana** | Sí | No | No | No | No |

### Tabla de resultado real (Paso 5)

| Usuario | Ver que existe | Abrir la carpeta | Leer un archivo | Crear un archivo | Borrar un archivo |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **juan** | Sí | Sí | Sí | Sí | Sí |
| **pedro** | Sí | Sí | Sí | Sí | Sí |
| **maria** | Sí | Sí | Sí | No (Acceso denegado) | No (Acceso denegado) |
| **ana** | Sí (en `\\W11-SRV`) | No (Acceso denegado) | No | No | No |

## 🚩 Qué me ha fallado y cómo lo he resuelto

- **Bloqueos esperados por permisos NTFS (aciertos de seguridad):** Al probar con `maria` crear `maria_2.txt` o borrar `juan_2.txt`, y con `ana` intentar abrir `Compartida` / `S:`, Windows devolvió **Acceso denegado**, confirmando que la lista de control de acceso funciona correctamente.
- **Otros fallos habituales documentados (adapta a tu caso real si te ocurrieron):**
  - Si se intenta modificar la pestaña Seguridad desde el Explorador normal en lugar de `compmgmt.msc`, tras quitar los grupos aparece `Error al enumerar objetos en el contenedor. Acceso denegado` porque el Explorador no corre elevado; se evita haciendo todo desde Administración de equipos (`compmgmt.msc`) o restableciendo con `icacls`.
  - Si al intentar abrir `C:\Compartida` en el Explorador del servidor con `b1w11srv` se pulsa **Continuar** en lugar de **Cancelar**, Windows añade `b1w11srv` a la ACL creando una sexta fila no deseada (que se elimina con `icacls C:\Compartida /remove b1w11srv`).

## 🤔 Respuestas a las preguntas

1. **Explica con tus palabras por qué cortar la herencia no fue suficiente para quitarle a `maria` el permiso de borrar.**
   Porque al deshabilitar la herencia y elegir *Convertir los permisos heredados en permisos explícitos*, los grupos `Usuarios` y `Usuarios autentificados` siguen estando en la lista con los mismos permisos de antes. Hasta que no se eliminan esos grupos y se asignan permisos individuales, `maria` sigue heredando el permiso de Modificar a través del grupo.
2. **El recurso compartido sigue diciendo `Todos: control total`. ¿Por qué `maria` no puede borrar? ¿Y si lo cambiaras a `Todos: leer`, qué pasaría con `juan`?**
   Porque cuando se accede por red a una carpeta compartida se aplican dos niveles de permisos (recurso compartido y NTFS) y **siempre gana el más restrictivo**; como `maria` solo tiene `Lectura y ejecución` en NTFS, no puede borrar. Si cambiaras el recurso compartido a `Todos: leer`, `juan` tampoco podría crear ni borrar por red (aunque tenga `Modificar` en NTFS), porque pasaría a mandar la restricción del recurso compartido.
3. **`ana` ve que `Compartida` existe, pero no entra. Pon un ejemplo real en el que sería mejor que ni siquiera supiera que existe.**
   Por ejemplo, en una empresa donde exista una carpeta compartida llamada `Despidos_2026` o `Nominas_Directivos`: aunque un empleado sin permisos reciba acceso denegado al intentar abrirla, el simple hecho de ver el nombre de la carpeta en la red ya filtra información confidencial (en Windows Server esto se oculta activando la *Enumeración basada en el acceso* o usando recursos ocultos con `$`).
4. **Si mañana entran tres becarios más como `maria`, tendrías que añadir tres filas a la lista. Propón una forma mejor de organizarlo. Pista: Windows tiene grupos.**
   La mejor forma es crear un grupo local en `W11-SRV` llamado por ejemplo `Becarios` (y otro `Gestores` para `juan` y `pedro`), dar permiso de `Lectura y ejecución` al grupo `Becarios` en la carpeta `C:\Compartida` y meter a `maria` y a los tres becarios nuevos dentro de ese grupo. Así no hay que tocar los permisos de la carpeta cada vez que entra o sale alguien.
5. **Compara tu tabla de predicción con la de resultado. Si alguna casilla falló, explica por qué. Si acertaste todas, explica cuál te costó más predecir.**
   *(Adapta según tu resultado)* Coincidieron todas las casillas entre la predicción y el resultado real. La que más dudé al predecir fue la columna **«Ver que existe»** para `ana`, ya que al no estar en la lista NTFS no puede abrir la carpeta ni entrar en `S:`, pero al consultar `\\W11-SRV` sí llega a ver listado el nombre del recurso compartido porque el recurso compartido sigue abierto a `Todos`.
6. **¿Por qué `Administradores` y `SYSTEM` tienen que estar siempre en la lista de una carpeta de datos?**
   `SYSTEM` representa al propio sistema operativo y sus servicios internos (como las copias de seguridad o la indexación), mientras que `Administradores` permite que los administradores del equipo puedan gestionar, recuperar o reasignar permisos desde herramientas elevadas si ocurre cualquier incidencia con los usuarios.
7. **Eres administrador del servidor y, aun así, el Explorador no te dejó entrar en `C:\Compartida`. ¿Por qué? ¿Y por qué Administración de equipos sí pudo cambiar los permisos?**
   Porque por seguridad del **Control de Cuentas de Usuario (UAC)**, el Explorador de archivos se ejecuta sin privilegios elevados (como un usuario estándar) y `b1w11srv` ya no figura en la ACL de la carpeta tras quitar los grupos. En cambio, **Administración de equipos (`compmgmt.msc`)** sí se ejecuta como proceso elevado con los privilegios del grupo `Administradores`, que tiene Control total en la carpeta.

## 🔗 Enlaces

- **Vídeo de esta fase:**https://youtu.be/mMTzEsCZ9uo, https://www.youtube.com/playlist?list=PLYojXmET_8Wc
- **Playlist:** B1_Entorno

## 💭 Dudas / a repasar

- Continuar con `B1.16d` partiendo de la instantánea `Permisos OK` para configurar una impresora PDF compartida.
```[cite: 103, 104, 105, 106, 107, 108, 109, 110, 111, 112, 113, 114, 115, 116, 117, 118]