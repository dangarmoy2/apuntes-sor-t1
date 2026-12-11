# b1-16a-red-basica-dos-windows-11 · Red básica entre dos Windows 11

- **Alumno:** Daniel Garcia Moya
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** B1.16a — Red básica entre dos Windows 11 (VirtualBox)
- **Fecha de inicio:** 04/12/2026
- **Fecha de entrega:** 04/12/2026

---

## 🎯 Qué se pedía

Crear la Red NAT `B1_LAB` (`192.168.100.0/24` con DHCP) en VirtualBox y disponer de dos máquinas Windows 11 Pro (`B1-W11-SRV` y `B1-W11-CLI`) conectadas a dicha red con nombres y SID distintos. Leer e interpretar su configuración de red (IP, máscara, puerta de enlace, DNS, DHCP y MAC), configurar perfil de red privado y regla de ping en el firewall, verificar conectividad bidireccional y asignar IP fija (`192.168.100.10`) al servidor manteniendo la configuración tras reiniciar.

## ⌨️ Comandos y pasos importantes

- `hostname` — Muestra el nombre del equipo en la red (`W11-SRV` o `W11-CLI`).
- `whoami /user` — Muestra el usuario actual y su SID completo (los tres números largos intermedios corresponden al SID del equipo).
- `ipconfig /all` — Muestra la configuración detallada de red de todos los adaptadores (IPv4, máscara, puerta de enlace, DNS, DHCP y dirección física/MAC).
- `Get-NetRoute -DestinationPrefix 0.0.0.0/0` — Muestra la ruta por defecto y su `NextHop` (la puerta de enlace hacia redes externas).
- `nslookup www.google.es` — Consulta al servidor DNS para resolver el nombre de dominio a su dirección IP.
- `ping <IP>` — Envía paquetes ICMP para comprobar conectividad de red (por ejemplo, `ping 192.168.100.10` para verificar si la IP fija está libre o comprobar el ping en ambos sentidos).
- `Get-NetConnectionProfile` — Consulta el perfil de red actual (`Public` o `Private`) de los adaptadores.
- `Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private` — Cambia el perfil de red de la interfaz a Privada (PowerShell como administrador).
- `New-NetFirewallRule -DisplayName "LAB Ping entrante (ICMPv4)" -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -Action Allow -Profile Private` — Crea una regla de entrada en el firewall para permitir `ping` entrante solo en el perfil privado.
- `arp -a` — Muestra la tabla ARP que relaciona direcciones IP de equipos vecinos o de la puerta de enlace con sus direcciones MAC.
- `$dns = (Get-DnsClientServerAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4).ServerAddresses` — Guarda en una variable el servidor DNS asignado por DHCP antes de pasar a IP estática.
- `Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Disabled` — Deshabilita DHCP en el adaptador `Ethernet` antes de asignar IP fija por comandos.
- `New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.100.10 -PrefixLength 24 -DefaultGateway 192.168.100.1` — Configura la IP fija `192.168.100.10/24` y la puerta de enlace `192.168.100.1`.
- `Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses $dns` — Aplica el servidor DNS guardado previamente en la interfaz configurada con IP fija.

## 🛠️ Qué he hecho

1. Creé en VirtualBox la Red NAT **`B1_LAB`** con prefijo **`192.168.100.0/24`** y **DHCP habilitado**.
2. Preparé las dos máquinas virtuales (`B1-W11-SRV` y `B1-W11-CLI`) conectadas a `Red NAT` → `B1_LAB` con direcciones MAC distintas y guardé la instantánea inicial con ambas apagadas.
3. Inicié sesión en ambos equipos con sus usuarios locales (`b1w11srv` y `b1w11cli`), comprobé los nombres (`W11-SRV` y `W11-CLI`) y verifiqué con `whoami /user` que cada equipo tiene su propio SID distinto.
4. Leí la configuración de red (`ncpa.cpl` → Detalles / `ipconfig /all`), completé la tabla de datos de red y comprobé la ruta por defecto (`Get-NetRoute -DestinationPrefix 0.0.0.0/0`) y la resolución DNS (`nslookup www.google.es`).
5. Cambié el perfil de red a **Red privada** en ambas VM, creé la regla de entrada para permitir **ICMPv4 (Solicitud de eco)** únicamente en el perfil privado, realicé `ping` en ambos sentidos (`0%` perdidos) y revisé la tabla de vecinos con `arp -a`.
6. Comprobé que `192.168.100.10` estaba libre, asigné esa IP fija al servidor (`192.168.100.10`, máscara `255.255.255.0`, puerta de enlace `192.168.100.1` y su DNS), reinicié `W11-SRV`, verifiqué persistencia de la IP fija, `ping` en ambos sentidos, `nslookup` e Internet, y guardé la instantánea final.

### Tabla de datos de red

| Dato | `W11-SRV` | `W11-CLI` |
| :--- | :--- | :--- |
| **SID del equipo** | *(tres números largos de `whoami /user`)* | *(tres números largos de `whoami /user`)* |
| **Dirección IP** | `192.168.100.4` (luego fija `192.168.100.10`) | `192.168.100.3` |
| **Máscara** | `255.255.255.0` | `255.255.255.0` |
| **Puerta de enlace** | `192.168.100.1` | `192.168.100.1` |
| **Servidor DNS** | *(DNS asignado por DHCP)* | *(DNS asignado por DHCP)* |
| **Servidor DHCP** | *(IP DHCP Red NAT, p. ej. `192.168.100.2`)* | *(IP DHCP Red NAT, p. ej. `192.168.100.2`)* |
| **Dirección física (MAC)** | *(MAC de `W11-SRV`)* | *(MAC de `W11-CLI`)* |

## 🚩 Qué me ha fallado y cómo lo he resuelto

- **Bloqueo inicial del `ping` entrante y red en perfil público:** Al probar el primer `ping` hacia el servidor, Windows bloqueaba los paquetes entrantes por defecto y el perfil de red aún no estaba ajustado como privado. Lo resolví configurando ambas VM como **Red privada** y creando una regla de entrada en el firewall solo para `ICMPv4` (Solicitud de eco / tipo 8) en el perfil Privado.

## 🤔 Respuestas a las preguntas

1. **¿Por qué Windows 11 exige EFI y TPM, y qué pasaría si no los activas?**
   Windows 11 exige arranque **EFI (UEFI)** (con arranque seguro) y **TPM 2.0** (módulo de plataforma segura) como requisitos mínimos de seguridad hardware para proteger el proceso de arranque frente a malware y cifrar credenciales o claves del sistema. Si no los activas en la configuración de la máquina virtual, el instalador de Windows 11 bloquea la instalación mostrando el mensaje de que *«Este equipo no cumple los requisitos mínimos del sistema para instalar esta versión de Windows»*.

2. **¿Por qué se instala Windows con el cable desconectado? ¿Qué te ahorras?**
   Se desconecta el cable de red durante la instalación inicial (OOBE) para evitar que Windows 11 busque actualizaciones en mitad del asistente y obligue a iniciar sesión con una cuenta en la nube de Microsoft. Con ello te ahorras tener que usar una cuenta Microsoft vinculada a Internet, permitiéndote crear directamente una **cuenta local** sin contraseña en la nube ni sincronizaciones innecesarias.

3. **Explica con tus palabras los cinco datos de red, con el ejemplo de tu tabla.**
   - **Dirección IP (`192.168.100.3` en `W11-CLI` / `192.168.100.10` en `W11-SRV`):** Es el identificador único de cada equipo dentro de la red local para poder enviar y recibir paquetes.
   - **Máscara de subred (`255.255.255.0`):** Indica qué parte de la IP identifica a la red (`192.168.100`) y qué parte al equipo, permitiendo saber que ambos equipos son vecinos directos en la misma red local.
   - **Puerta de enlace (`192.168.100.1`):** Es la dirección del router virtual de `B1_LAB` al que se envían todos los paquetes destinados fuera de nuestra red local (como Internet).
   - **Servidor DNS:** Es el servidor encargado de traducir nombres de dominio legibles (como `www.google.es`) a direcciones IP numéricas.
   - **Servidor DHCP:** Es el servicio dentro de la Red NAT que asigna automáticamente a los clientes una IP libre, su máscara, la puerta de enlace y el DNS al conectarse.

4. **¿Por qué la puerta de enlace es la `.1` en esta red?**
   Porque al crear la Red NAT `B1_LAB` con el prefijo `192.168.100.0/24`, VirtualBox asigna por convención la primera dirección utilizable de la subred (`192.168.100.1`) al router virtual que hace de salida hacia el exterior.

5. **Has clonado una máquina en vez de instalar dos veces. ¿Qué comprobación lo detecta, y qué fallará después?**
   Se detecta ejecutando el comando `whoami /user` en ambos equipos y comparando los tres bloques numéricos largos intermedios del **SID** (si se clonó sin pasar `Sysprep`, ambos equipos tendrán exactamente el mismo SID). Aunque el `ping` funcione, fallará más adelante la **autenticación en red** entre ambos equipos (al acceder a carpetas compartidas en `B1.16b`, impresoras o escritorio remoto), devolviendo un error engañoso de *«la contraseña no es válida»* aunque esté bien escrita.

6. **¿Por qué el ping falla la primera vez, si las dos máquinas están bien conectadas?**
   Porque el Firewall de Windows Defender bloquea por defecto las solicitudes de eco entrantes (`ICMPv4`) y, además, la red suele estar configurada inicialmente con el perfil **Público** (más restrictivo), descartando los paquetes `ping` hasta que se cambia a perfil **Privado** y se habilita la regla de entrada correspondiente.

7. **¿Qué cambia en la tarjeta del servidor después del Paso 8? Mira las líneas «DHCP habilitado» y «Servidor DHCP».**
   La línea **«DHCP habilitado»** cambia de `Sí` a **`No`**, y la línea **«Servidor DHCP»** desaparece por completo de los detalles del adaptador, ya que el servidor deja de recibir su configuración de forma dinámica y pasa a utilizar parámetros estáticos introducidos manualmente.

8. **¿Por qué el servidor lleva IP fija y el cliente no?**
   Porque el servidor ofrece recursos y servicios (carpetas compartidas, impresoras, etc.) a los que los demás equipos necesitan conectarse siempre en la misma dirección; si su IP cambiara por DHCP al reiniciar, los clientes dejarían de encontrarlo. En cambio, un cliente solo inicia conexiones hacia fuera y no necesita una dirección fija para navegar o acceder al servidor.

9. **En una empresa, ¿qué equipos llevarían IP fija y cuáles DHCP? Explícalo con el caso de la gestoría.**
   En la gestoría llevarían **IP fija** el equipo de la jefa (que actúa como servidor donde están las carpetas compartidas de los clientes), las impresoras en red, servidores NAS o puntos de acceso, para que nunca cambien de dirección y nadie pierda el acceso a esos recursos. En cambio, llevarían **DHCP** el ordenador de la administrativa, los portátiles de otros empleados y los teléfonos móviles o equipos invitados, ya que son puestos cliente que solo consumen servicios y resulta mucho más cómodo y libre de errores que reciban su IP automáticamente.

## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/_9vhJ2u1S9Q, https://youtu.be/79eJJFDPLOI,https://youtu.be/PtLnyxsHjy4
- **Playlist:** B1_Entorno

## 💭 Dudas / a repasar

- Repasar las prácticas `B1.16b` a `B1.16f` partiendo de la instantánea `Red OK` (carpetas compartidas, permisos, impresoras y escritorio remoto).