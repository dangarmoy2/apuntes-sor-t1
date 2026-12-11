# b1-16b-carpeta-compartida-para-todos-windows · Carpeta compartida para todos (Windows y Windows)

- **Alumno:** Daniel Garcia Moya
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** B1.16b — Carpeta compartida para todos (Windows y Windows)
- **Fecha de inicio:** 11/12/2026
- **Fecha de entrega:** 11/12/2026

---

## 🎯 Qué se pedía

Crear los cuatro usuarios locales (`juan`, `pedro`, `maria` y `ana`) tanto en el servidor (`W11-SRV`) como en el cliente (`W11-CLI`), compartir la carpeta `C:\Compartida` de `W11-SRV` abriendo tanto los permisos del recurso compartido como los permisos NTFS, y conectar la unidad de red `S:` en el cliente para que cada usuario cree y borre los archivos indicados comprobando sesiones, archivos restantes y propietarios.

## ⌨️ Comandos y pasos importantes

- `ping -4 W11-SRV` — Comprueba desde el cliente que el servidor responde por su dirección IPv4 en la red local.
- `New-LocalUser` / `Add-LocalGroupMember` (o `lusrmgr.msc`) — Crea cuentas de usuario locales y las añade al grupo de `Usuarios`.
- `Get-LocalUser` — Lista los usuarios locales existentes en el equipo para verificar su creación.
- `New-Item -Path C:\Compartida -ItemType Directory` y `New-Item -Path "C:\Compartida\servidor_$_.txt" -ItemType File` — Crea la carpeta compartida y los cinco archivos iniciales `servidor_1.txt` a `servidor_5.txt`.
- `New-SmbShare -Name Compartida -Path C:\Compartida -FullAccess Todos` — Comparte la carpeta por red mediante SMB otorgando acceso completo a `Todos` en el recurso.
- `icacls C:\Compartida /grant "*S-1-5-11:(OI)(CI)M"` — Asigna el permiso NTFS de Modificar (`M`) de forma heredable a `Usuarios autentificados` (`S-1-5-11`).
- `Get-SmbShareAccess -Name Compartida` e `icacls C:\Compartida` — Permiten comprobar los permisos configurados en el recurso compartido y en NTFS.
- `net view \\W11-SRV` — Muestra los recursos compartidos visibles del servidor desde la línea de comandos.
- `Get-SmbSession` (o `compmgmt.msc` → Carpetas compartidas → Sesiones) — Muestra las sesiones activas y qué usuario está conectado desde qué equipo.
- `net use S: \\W11-SRV\Compartida /persistent:yes` — Conecta la ruta UNC como unidad de red persistente `S:`.
- `New-Item`, `Remove-Item` y `Get-ChildItem S:\` — Crean, eliminan y listan elementos dentro de la unidad de red `S:`.
- `Get-ChildItem C:\Compartida | Select-Object Name, @{n='Propietario'; e={ (Get-Acl $_.FullName).Owner }}` — Muestra cada archivo y su propietario real en el servidor.

## 🛠️ Qué he hecho

1. Partí de las dos máquinas virtuales (`B1-W11-SRV` y `B1-W11-CLI`) en el estado de `B1.16a` completado, creé la entrada de apuntes vacía y arranqué OBS presentándome y mostrando mi identificación.
2. Activé en ambos equipos la **Detección de redes** y el **Uso compartido de archivos e impresoras** para redes privadas (dejando redes públicas desactivadas y el uso compartido con protección por contraseña activado), y comprobé con `ping -4 W11-SRV` desde `W11-CLI` que resolvía la IP del servidor.
3. Creé en ambos equipos (`W11-SRV` y `W11-CLI`) los usuarios `juan`, `pedro`, `maria` y `ana` dentro del grupo de `Usuarios` con la contraseña de laboratorio (sin marcar cambio obligatorio en el siguiente inicio y marcando que nunca expire).
4. En `W11-SRV`, creé la carpeta `C:\Compartida` y los archivos `servidor_1.txt` a `servidor_5.txt` (con extensiones visibles para evitar dobles extensiones `.txt.txt`).
5. Compartí `C:\Compartida` configurando ambas cerraduras: permiso de **Control total** para `Todos` en el recurso compartido y permiso de **Modificar** para `Usuarios autentificados` en los permisos NTFS.
6. Desde `W11-CLI` (con `b1w11cli`), accedí a `\\W11-SRV`, introduje las credenciales de una cuenta del servidor (`W11-SRV\b1w11srv` sin guardar credenciales) y comprobé la sesión activa en `W11-SRV` antes de cerrar sesión.
7. Realicé la ronda de inicio de sesión en `W11-CLI` con `juan`, `pedro`, `maria` y `ana`, conectando la unidad `S:` hacia `\\W11-SRV\Compartida`, comprobando en cada turno las sesiones en el servidor y ejecutando las creaciones y borrados correspondientes.
8. En `W11-SRV`, comprobé que quedaban los cuatro archivos esperados (`servidor_5.txt`, `pedro_2.txt`, `maria_1.txt` y `ana_1.txt`), revisé sus propietarios, guardé las instantáneas (`B1.16b Cole Compartida OK` o `Casa`) y cerré la grabación.

### Tabla de ronda de usuarios (Paso 0 / Paso 6)

| Usuario | Qué hace | ¿Le ha dejado? |
| :--- | :--- | :--- |
| **juan** | Crea `juan_1.txt` y borra `servidor_1.txt` en `S:` | Sí |
| **pedro** | Crea `pedro_1.txt` y `pedro_2.txt`; borra `servidor_2.txt`, `servidor_3.txt` y `servidor_4.txt` en `S:` | Sí |
| **maria** | Crea `maria_1.txt` y borra `juan_1.txt` en `S:` | Sí |
| **ana** | Crea `ana_1.txt` y borra `pedro_1.txt` en `S:` | Sí |

## 🚩 Qué me ha fallado y cómo lo he resuelto

- **Bloqueo inicial al intentar acceder por red sin uso compartido habilitado:** Sin activar la detección de redes y el uso compartido de archivos e impresoras para el perfil privado en el servidor, el acceso por ruta UNC (`\\W11-SRV`) falla por el firewall (`0x80070035`). Lo resolví activando las opciones de red privada en el uso compartido avanzado.
- **Otros fallos habituales documentados (adapta a tu caso real si te ocurrieron):**
  - Si se intenta conectar una unidad de red con otro usuario teniendo ya abierta otra sesión distinta contra el mismo servidor, aparece el error `1219` (múltiples conexiones con distintos usuarios); se evita cerrando la sesión en el cliente antes de entrar con el siguiente usuario.
  - Al borrar un archivo en `S:`, no va a la Papelera del equipo local sino que se elimina directamente, por lo que hay que comprobar bien antes de borrar.

## 🤔 Respuestas a las preguntas

1. **En el Paso 5 el servidor te pidió contraseña y en el Paso 6, con `juan`, no. Explica con tus palabras por qué. ¿Qué tendrías que hacer para que `b1w11cli` entrara en `W11-SRV` sin que se la pidiera?**
   En el Paso 5 entré con `b1w11cli`, una cuenta que solo existía en el cliente y no en el servidor, por lo que `W11-SRV` no la reconocía y pidió credenciales de una cuenta válida del servidor. En el Paso 6, `juan` existía en ambos equipos con el mismo nombre y la misma contraseña, así que Windows envió sus credenciales automáticamente sin preguntar. Para que `b1w11cli` entrara sin que se la pidiera, habría que crear en `W11-SRV` una cuenta llamada `b1w11cli` con exactamente la misma contraseña.
2. **Explica para qué sirve el `juan` del cliente y para qué sirve el `juan` del servidor. ¿Cuál de los dos tiene los permisos sobre la carpeta?**
   El `juan` de `W11-CLI` sirve para iniciar sesión y trabajar en el equipo cliente. El `juan` de `W11-SRV` es quien autentica el acceso sobre el recurso del servidor y es sobre el que se aplican los permisos en `W11-SRV` (por eso los archivos creados por red quedan a nombre de `W11-SRV\juan`).
3. **Explica la diferencia entre permisos del recurso compartido y permisos NTFS. Inventa un ejemplo en el que una deje pasar y la otra no.**
   Los permisos del recurso compartido controlan el acceso cuando se entra por red (`Compartir` → `Uso compartido avanzado`), mientras que los permisos NTFS (`Seguridad`) controlan qué se puede hacer sobre los archivos y carpetas en el disco, tanto por red como en local; cuando difieren, prima la restricción más severa. Por ejemplo, si el recurso compartido permite `Control total` a `Todos` pero NTFS deniega o no da permiso de escritura a un usuario, podrá ver la carpeta por red pero no podrá crear ni modificar archivos dentro.
4. **María ha borrado un archivo de Juan, y Ana uno de Pedro. Pon un ejemplo real de oficina en el que esto sea un problema serio. ¿Qué cambiarías?**
   En una gestoría, si alguien borra por error el archivo de la declaración o factura de un cliente justo antes de presentarla —y además sin pasar por la Papelera en una unidad de red—, se pierde un documento clave y se genera un retraso o un problema legal/administrativo. Para evitarlo, restringiría los permisos para que no todos puedan borrar cualquier archivo (por ejemplo, separando carpetas o asignando permisos más ajustados por usuario/rol en la siguiente práctica `B1.16c`) y mantendría copias de seguridad periódicas.
5. **En la empresa de tu tío hay 15 ordenadores en grupo de trabajo y 15 empleados. Una empleada cambia su contraseña. ¿Qué hay que hacer para que siga entrando en la carpeta compartida? ¿Qué te sugiere eso?**
   Habría que actualizar su contraseña tanto en su equipo cliente como en el servidor (y en cualquier otro equipo donde exista su cuenta local) para que sigan coincidiendo. Eso demuestra que gestionar usuarios de forma manual en un grupo de trabajo no escala bien cuando crecen los equipos y las personas, y por eso en redes mayores se utiliza un dominio centralizado.
6. **¿Por qué un tutorial que comparte la carpeta con la cuenta de invitado no funciona en Windows 11 actual? Explícalo sin copiar el Fundamento.**
   Porque las versiones actuales de Windows 11 exigen firma en las conexiones SMB por seguridad y las sesiones de invitado no cumplen ese requisito, por lo que el sistema bloquea el acceso anónimo/invitado. Hay que autenticarse con cuentas de usuario que tengan contraseña.

## 🔗 Enlaces

- **Vídeo de esta fase:**https://youtu.be/h-h1JmQy_vc, https://www.youtube.com/playlist?list=PLYojXmET_8Wc
- **Playlist:** B1_Entorno

## 💭 Dudas / a repasar

- Repasar cómo restringir y ajustar permisos por usuario en `B1.16c` para evitar que cualquier usuario borre archivos de otros.
```[cite: 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61]