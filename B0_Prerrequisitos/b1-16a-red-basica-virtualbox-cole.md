# b1-16a-red-basica-virtualbox · Red básica entre dos Windows 11 en VirtualBox

- **Alumno:** Daniel Garcia Moya
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** B1.16a — Red básica entre dos Windows 11 en VirtualBox (Opción D: desde ISO)
- **Fecha de inicio:** 11/12/2026
- **Fecha de entrega:** 11/12/2026

---

## 🎯 Qué se pedía

Crear la Red NAT `B1_LAB` (`192.168.100.0/24` con DHCP) en VirtualBox y crear e instalar desde cero mediante ISO dos máquinas virtuales Windows 11 Pro (`B1-W11-SRV` y `B1-W11-CLI`) con EFI, TPM 2.0 y sin cable de red durante la instalación para crear usuarios locales (`b1w11srv` y `b1w11cli`). Después, conectar ambas a `B1_LAB`, verificar nombres y SID distintos, leer sus parámetros de red (IP, máscara, puerta de enlace, DNS, DHCP y MAC), configurar perfil privado y regla de `ping` en el firewall, comprobar conectividad bidireccional y asignar IP fija (`192.168.100.10`) al servidor verificando su persistencia tras reiniciar.

## ⌨️ Comandos y pasos importantes

- `start ms-cxh:localonly` — Permite crear una cuenta de usuario local durante la configuración inicial de Windows 11 sin conexión a red (desde la consola abierta con `Shift + F10`).
- `Rename-Computer -NewName "W11-SRV" -Restart` (y `"W11-CLI"` en el cliente) — Cambia el nombre de red del equipo y reinicia para aplicar el cambio.
- `hostname` — Muestra el nombre actual del equipo (`W11-SRV` o `W11-CLI`).
- `whoami /user` — Muestra el usuario actual y su SID completo (los tres bloques numéricos largos intermedios corresponden al SID del equipo).
- `ipconfig /all` — Muestra toda la configuración de red del adaptador Ethernet (Dirección física/MAC, DHCP habilitado, IPv4, máscara, puerta de enlace, servidor DHCP y servidor DNS).
- `ping <IP>` — Comprueba la conectividad IP enviando paquetes ICMP (por ejemplo, hacia el otro equipo o para comprobar que `192.168.100.10` está libre).
- `Get-NetConnectionProfile` — Consulta el perfil de red actual (`Public` o `Private`) del adaptador.
- `Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private` — Cambia el perfil de red a Privado (PowerShell como administrador).
- `New-NetFirewallRule -DisplayName "LAB Ping entrante (ICMPv4)" -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -Action Allow -Profile Private` — Crea una regla de entrada en el firewall para permitir `ping` entrante solo en redes privadas.
- `arp -a` — Muestra la tabla ARP con la correspondencia entre direcciones IP de vecinos/puerta de enlace y sus direcciones MAC.
- `Get-NetRoute -DestinationPrefix 0.0.0.0/0` — Muestra la ruta por defecto y el `NextHop` (puerta de enlace hacia redes externas).
- `$dns = (Get-DnsClientServerAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4).ServerAddresses` — Guarda en una variable el servidor DNS recibido por DHCP antes de desactivarlo.
- `Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Disabled` — Deshabilita DHCP en el adaptador `Ethernet` del servidor.
- `New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.100.10 -PrefixLength 24 -DefaultGateway 192.168.100.1` — Asigna la IP fija `192.168.100.10/24` y la puerta de enlace `192.168.100.1`.
- `Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses $dns` — Configura el servidor DNS guardado previamente en la interfaz con IP estática.
- `nslookup www.google.es` — Verifica la resolución de nombres DNS y la salida hacia Internet.

## 🛠️ Qué he hecho

1. Creé la entrada de apuntes vacía, comprobé la disponibilidad de la ISO de Windows 11 Pro y arranqué OBS presentándome y mostrando mi identificación.
2. En VirtualBox, creé primero la Red NAT **`B1_LAB`** con prefijo **`192.168.100.0/24`** y **DHCP habilitado**.
3. Creé la máquina **`B1-W11-SRV`** marcando **«Omitir instalación desatendida»**, con `4096 MB` de RAM, `4` procesadores, disco dinámico de `64 GB`, **EFI** y **TPM 2.0** habilitados, ajustes gráficos para evitar lentitud (`128 MB`, `VBoxSVGA`, sin aceleración 3D) y el adaptador en `Red NAT` → `B1_LAB` con **«Cable conectado» desmarcado**.
4. Instalé Windows 11 Pro en `B1-W11-SRV` y, al llegar a la pantalla de red, abrí la consola (`Shift + F10`) y ejecuté `start ms-cxh:localonly` para crear el usuario local **`b1w11srv`**.
5. Repetí el proceso completo desde cero creando e instalando la segunda máquina **`B1-W11-CLI`** con su usuario local **`b1w11cli`** (sin clonar, para garantizar SID distintos).
6. Cambié el nombre interno de cada equipo a **`W11-SRV`** y **`W11-CLI`**, comprobé con `whoami /user` que sus SID eran diferentes, apagué ambas máquinas y tomé la instantánea inicial (`B1.16a Cole 00 Recién instaladas` o `Casa`).
7. Conecté el cable de red en ambas VM, arranqué, comprobé el acceso a Internet, leí la configuración de red (`ncpa.cpl` → Detalles / `ipconfig /all`) y rellené la tabla de datos de red.
8. Configuré el perfil de red como **Privado** en ambas máquinas, abrí la regla de entrada para **ICMPv4 (Solicitud de eco)** únicamente en perfil privado, probé `ping` en ambos sentidos (`0%` perdidos) y comprobé `arp -a` y `Get-NetRoute -DestinationPrefix 0.0.0.0/0`.
9. Comprobé que `192.168.100.10` estaba libre, configuré esa IP fija en `W11-SRV` (`192.168.100.10`, máscara `255.255.255.0`, puerta de enlace `192.168.100.1` y su DNS), reinicié el servidor, verifiqué que conservaba la IP fija, el `ping` bidireccional y `nslookup`, apagué ambas VM y guardé la instantánea final (`B1.16a Cole Red OK` o `Casa`).

### Tabla de datos de red (Paso 0 / Paso 5 / Paso 6)

| Dato | `W11-SRV` | `W11-CLI` |
| :--- | :--- | :--- |
| **SID del equipo** | *(tres números largos de `whoami /user`)* | *(tres números largos de `whoami /user`)* |
| **Dirección IP** | `192.168.100.x` (luego fija `192.168.100.10`) | `192.168.100.y` |
| **Máscara** | `255.255.255.0` | `255.255.255.0` |
| **Puerta de enlace** | `192.168.100.1` | `192.168.100.1` |
| **Servidor DNS** | *(DNS asignado por DHCP)* | *(DNS asignado por DHCP)* |
| **Servidor DHCP** | *(IP DHCP Red NAT, p. ej. `192.168.100.x`)* | *(IP DHCP Red NAT, p. ej. `192.168.100.x`)* |
| **Dirección física (MAC)** | *(MAC de `W11-SRV`)* | *(MAC de `W11-CLI`)* |

## 🚩 Qué me ha fallado y cómo lo he resuelto

- **Bloqueo inicial del `ping` entrante y perfil de red público:** Al probar el primer `ping` hacia el servidor aparecía *«Tiempo de espera agotado»* porque Windows bloquea por defecto las peticiones ICMP entrantes y el adaptador estaba en perfil Público. Lo resolví cambiando el perfil a **Red privada** en ambas VM y creando la regla de entrada en el firewall solo para `ICMPv4` (Solicitud de eco) en el perfil Privado.
- **Otros fallos habituales documentados (adapta a tu caso real si te ocurrieron):**
  - Si al ejecutar `start ms-cxh:localonly` en el asistente inicial no abre la ventana, hay que asegurarse de que la consola está situada en `C:\Windows\system32` (y no en `X:\sources`) estando en la pantalla de conexión a red.
  - Si VirtualBox muestra la tortuga verde (hipervisor de Windows activo), configurar `4` procesadores (nunca exactamente `2`), `128 MB` de memoria de vídeo, controlador `VBoxSVGA` y desactivar la aceleración 3D evita pantallas negras durante el arranque.

## 🤔 Respuestas a las preguntas

1. **¿Por qué Windows 11 exige EFI y TPM, y qué pasaría si no los activas?**
   Windows 11 exige **EFI** porque de él depende el arranque seguro (*Secure Boot*), que verifica que el software cargado al iniciar esté firmado para frenar malware previo al sistema operativo. Exige **TPM 2.0** porque es el chip de seguridad encargado de proteger credenciales y claves de cifrado (como BitLocker). Si no los activas en VirtualBox, Windows 11 no arranca o el instalador detiene el proceso indicando que *«Este equipo no puede ejecutar Windows 11»*.
2. **¿Por qué se instala Windows con el cable desconectado? ¿Qué te ahorras?**
   Se desconecta el cable de red durante la instalación para que Windows 11 no intente conectarse a Internet en la configuración inicial (OOBE) y obligue a iniciar sesión con una cuenta de Microsoft. Con ello te ahorras tiempo y la obligación de vincular una cuenta en la nube, pudiendo crear directamente un usuario local (`b1w11srv` / `b1w11cli`).
3. **Explica con tus palabras los cinco datos de red, con el ejemplo de tu tabla.**
   - **Dirección IP (`192.168.100.x` / `192.168.100.10`):** Es el identificador único de cada máquina dentro de la red para poder comunicarse con ella.
   - **Máscara de subred (`255.255.255.0`):** Define qué equipos forman parte de la misma red local (`192.168.100.0/24`) para hablar directamente sin pasar por el router.
   - **Puerta de enlace (`192.168.100.1`):** Es la dirección del router virtual de `B1_LAB` a la que se envía todo el tráfico dirigido fuera de la subred local (hacia Internet).
   - **Servidor DNS:** Es el servicio que traduce nombres de dominio (como `www.google.es`) a direcciones IP.
   - **Servidor DHCP:** Es el servicio de la Red NAT que entrega automáticamente la IP, máscara, puerta de enlace y DNS a las máquinas configuradas en modo automático.
4. **¿Por qué la puerta de enlace es la `.1` en esta red?**
   Porque al crear la Red NAT `B1_LAB` con el prefijo `192.168.100.0/24`, VirtualBox asigna por defecto la primera dirección utilizable del rango (`192.168.100.1`) al router virtual que da salida hacia el exterior.
5. **Has clonado una máquina en vez de instalar dos veces. ¿Qué comprobación lo detecta, y qué fallará después?**
   Se detecta ejecutando `whoami /user` en ambos equipos y comprobando que los tres bloques numéricos largos intermedios del **SID** son idénticos. Aunque el `ping` funcione, en prácticas posteriores (como `B1.16b` al acceder a carpetas compartidas) fallará la autenticación entre ambos equipos y Windows devolverá el error *«la contraseña no es válida»* aunque esté bien escrita.
6. **¿Por qué el ping falla la primera vez, si las dos máquinas están bien conectadas?**
   Porque el Firewall de Windows Defender descarta por defecto las solicitudes de eco entrantes (`ICMPv4`) no solicitadas y, además, la red suele estar en perfil **Público** (restrictivo) hasta que se cambia a **Privado** y se habilita la regla de entrada correspondiente.
7. **¿Qué cambia en la tarjeta del servidor después del Paso 8? Mira las líneas «DHCP habilitado» y «Servidor DHCP».**
   La línea **«DHCP habilitado»** cambia de `Sí` a **`No`**, y la línea **«Servidor DHCP»** desaparece de los detalles del adaptador, ya que la dirección IP pasa a estar configurada de forma estática y no asignada por ningún servidor DHCP.
8. **¿Por qué el servidor lleva IP fija y el cliente no?**
   Porque el servidor ofrece recursos compartidos o servicios a los que otros equipos deben conectarse siempre en la misma dirección; si su IP cambiara por DHCP al reiniciar, los clientes perderían el acceso. El cliente, en cambio, es quien inicia las conexiones y no necesita mantener siempre la misma IP para trabajar.
9. **En una empresa, ¿qué equipos llevarían IP fija y cuáles DHCP? Explícalo con el caso de la gestoría.**
   En la gestoría llevaría **IP fija** el ordenador de la jefa (que actúa como servidor con las carpetas de clientes) y cualquier impresora en red o servidor dedicado, para que todos sepan siempre dónde conectarse sin que cambie su dirección. En cambio, llevarían **DHCP** el ordenador de la administrativa y otros puestos cliente o portátiles, ya que solo consumen servicios y reciben automáticamente su configuración de red al encenderse.

## 🔗 Enlaces

- **Vídeo de esta fase:**https://youtu.be/h-h1JmQy_vc, https://www.youtube.com/playlist?list=PLYojXmET_8Wc
- **Playlist:** B1_Entorno

## 💭 Dudas / a repasar

- Continuar con `B1.16b` partiendo de la instantánea `Red OK` para compartir carpetas entre ambos equipos.