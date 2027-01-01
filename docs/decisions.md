# Decisiones técnicas

Una entrada por decisión importante: qué se decidió, por qué y qué inconveniente tiene.

## 001 - VirtualBox como hipervisor

- **Fecha:** 2026-12-28
- **Decisión:** usar VirtualBox sobre Windows 10.
- **Alternativas:** VMware, Proxmox.
- **Motivo:** ya está instalado y permite redes internas aisladas.
- **Inconveniente:** el soporte de VLAN etiquetadas hacia una red física depende del adaptador y su driver.

## 002 - Segmentación con OPNsense

- **Fecha:** 2026-12-28
- **Decisión:** una red virtual por zona, con OPNsense como router y firewall.
- **Alternativas:** una sola red plana; VLAN 802.1Q desde el principio.
- **Motivo:** permite practicar routing y filtrado sin hardware adicional.
- **Inconveniente:** FW01 necesita siete interfaces, y a partir de la quinta se configuran con VBoxManage.

## 003 - MGMT en modo Host-only

- **Fecha:** 2026-12-28
- **Decisión:** usar Host-only para MGMT e Internal Network para el resto de zonas.
- **Motivo:** el host necesita acceder a las interfaces web de administración.
- **Inconveniente:** el host queda conectado a esa zona, así que su acceso debe restringirse.

## 004 - Monitorización antes que ataques

- **Fecha:** 2026-12-28
- **Decisión:** instalar Wazuh y Sysmon antes de ejecutar el primer ataque.
- **Motivo:** cada ataque debe dejar telemetría desde el primer intento.
- **Inconveniente:** la parte ofensiva empieza más tarde.

## 005 - Sin switch físico en la v1

- **Fecha:** 2026-12-28
- **Decisión:** mantener toda la red de la v1 virtualizada.
- **Motivo:** el tráfico entre las VMs no sale del host.
- **Inconveniente:** no se practica cableado ni switching real.

## 006 - Assumed breach como escenario de la v1

- **Fecha:** 2026-12-28
- **Decisión:** el atacante parte con las credenciales de un usuario normal del dominio.
- **Alternativas:** ataque externo completo a través de un servidor web en la DMZ.
- **Motivo:** permite centrarse en Active Directory con las cinco máquinas de la v1.
- **Inconveniente:** no cubre el acceso inicial, que queda para la v2.

## 007 - Red ATTACK separada

- **Fecha:** 2026-12-28
- **Decisión:** conectar Kali a una zona propia de FW01.
- **Motivo:** permite aislarlo, controlar qué puertos alcanza y registrar su tráfico hacia CORP.
- **Inconveniente:** es una simplificación de laboratorio; una empresa real no tendría una red para el atacante.

## 008 - Dominio adlab.test

- **Fecha:** 2026-12-29
- **Decisión:** crear un bosque nuevo con el dominio `adlab.test`.
- **Alternativas:** `.local` o un dominio público propio.
- **Motivo:** `.test` está reservado para pruebas y no puede coincidir con un dominio real de Internet.
- **Inconveniente:** no permite obtener certificados públicos.

## 009 - CORP aislada de las redes privadas

- **Fecha:** 2026-12-29
- **Decisión:** permitir a CORP la salida a Internet y bloquear el resto de redes privadas.
- **Motivo:** separa las zonas del laboratorio y protege la red doméstica del host.
- **Inconveniente:** cada comunicación nueva entre zonas, como la de Wazuh, necesitará su propia regla.

## 010 - OU propias bajo ADLAB

- **Fecha:** 2026-12-29
- **Decisión:** crear una OU raíz `ADLAB` con usuarios, equipos y grupos separados.
- **Alternativas:** usar los contenedores `Users` y `Computers`.
- **Motivo:** las OU permiten aplicar políticas distintas a cada tipo de cuenta o equipo.
- **Inconveniente:** los equipos nuevos aparecen en `Computers` y hay que moverlos.

## 011 - DHCP en DC01

- **Fecha:** 2026-12-29
- **Decisión:** repartir las direcciones de CORP desde DC01.
- **Alternativas:** DHCP en OPNsense o IP fijas.
- **Motivo:** integra DHCP, DNS y dominio, como en muchas redes de empresa con Windows.
- **Inconveniente:** si DC01 está apagado, los equipos no reciben configuración.

## 012 - Mantener el hypervisor de Windows en el host

- **Fecha:** 2026-12-29
- **Decisión:** no desactivarlo, y asignar 3 vCPU a WS01 para evitar el fallo de arranque.
- **Motivo:** desactivarlo dejaría sin funcionar WSL2.
- **Inconveniente:** VirtualBox funciona más lento.

## 013 - SIEM en una red separada

- **Fecha:** 2026-12-30
- **Decisión:** colocar Wazuh en SOC y abrir desde CORP solo el puerto 1517.
- **Alternativas:** instalarlo dentro de CORP.
- **Motivo:** un equipo comprometido en CORP no puede llegar al panel ni a la administración del SIEM.
- **Inconveniente:** el host necesita una ruta estática y cada servicio nuevo, su regla.

## 014 - Disco de SIEM01 sin cifrar

- **Fecha:** 2026-12-30
- **Decisión:** no usar LUKS ni LVM.
- **Motivo:** son datos ficticios, y LUKS pediría una clave en cada arranque.
- **Inconveniente:** en una empresa real, un SIEM guarda registros sensibles y convendría cifrarlo.

## 015 - Imagen oficial de Kali

- **Fecha:** 2026-12-30
- **Decisión:** usar la máquina preparada por Kali para VirtualBox.
- **Alternativas:** instalar desde la ISO o reutilizar una máquina existente.
- **Motivo:** es rápida de desplegar, fácil de reproducir y parte de un estado limpio.
- **Inconveniente:** trae credenciales públicas que hay que cambiar antes de usarla.

## 016 - Auditoría por GPO en los controladores de dominio

- **Fecha:** 2026-12-31
- **Decisión:** crear una GPO propia vinculada a `Domain Controllers`, sin modificar la que trae Windows.
- **Motivo:** se puede desvincular si da problemas, y se aplicará a cualquier controlador nuevo.
- **Inconveniente:** sustituye la auditoría anterior, así que debe incluir también las categorías básicas.

## 017 - Misma configuración de Sysmon en todos los equipos

- **Fecha:** 2026-12-31
- **Decisión:** usar la plantilla de SwiftOnSecurity en DC01 y WS01, verificada por hash.
- **Alternativas:** Sysmon sin configuración o una propia desde cero.
- **Motivo:** es pública, está comentada y reduce el ruido.
- **Inconveniente:** es genérica y puede necesitar ajustes para cada ejercicio.

## 018 - Reglas temporales para los ataques

- **Fecha:** 2026-12-31
- **Decisión:** abrir desde ATTACK solo los puertos de cada ejercicio, con prefijo `TEMP`, y desactivarlos al terminar.
- **Alternativas:** permitir todo el acceso de ATTACK a CORP.
- **Motivo:** muestra qué necesita realmente cada ataque y mantiene el aislamiento el resto del tiempo.
- **Inconveniente:** hay que preparar el firewall antes de cada ejercicio.

## 019 - Regla de detección propia

- **Fecha:** 2026-12-31
- **Decisión:** escribir la regla de Kerberoasting a partir del evento obtenido en el laboratorio.
- **Alternativas:** copiar la de SigmaHQ o usar solo las de Wazuh.
- **Motivo:** la de SigmaHQ exige un valor de `TicketOptions` distinto al de este ataque, y la de Wazuh avisa con cualquier ticket.
- **Inconveniente:** no cubre el ataque con cifrado AES.

## 020 - DC01 sin las actualizaciones de 2026

- **Fecha:** 2026-12-31
- **Decisión:** mantener DC01 en la compilación `20348.587` durante la v1.
- **Motivo:** las actualizaciones de 2026 cambian el uso de RC4, y el ejercicio dejaría de ser reproducible.
- **Inconveniente:** no representa un servidor al día. Solo es aceptable en un laboratorio aislado.

## 021 - Una versión por ataque

- **Fecha:** 2027-01-01
- **Decisión:** publicar cada ataque terminado como una versión, de la v1.0 a la v1.4.
- **Alternativas:** una única v1 con todos los ataques.
- **Motivo:** cada versión queda completa por sí sola, y se ve el avance del proyecto.
- **Inconveniente:** hay que mantener al día el README y la hoja de ruta en cada versión.
