# Hoja de ruta

Cada versión añade un ataque o una parte de la infraestructura, y se cierra cuando está probada y documentada. El orden puede cambiar.

## v1 - Ataques a Active Directory

Con las cinco máquinas actuales.

| Versión | Ataque | MITRE ATT&CK | Qué aporta | Estado |
|---|---|---|---|---|
| v1.0 | [Kerberoasting](kerberoasting.md) | T1558.003 | Detección por el cifrado del ticket | Probado |
| v1.1 | AS-REP Roasting | T1558.004 | Cuentas sin preautenticación de Kerberos, y detección del Kerberoasting con AES | Planificado |
| v1.2 | Password Spraying | T1110.003 | Detección que agrupa varios eventos | Planificado |
| v1.3 | Movimiento lateral a WS01 | TA0008 | Uso de Sysmon en un equipo de empleado, y reglas YARA para los archivos que deje el ataque | Planificado |
| v1.4 | DCSync | T1003.006 | Abuso de los permisos de replicación | Planificado |

Pendiente de la v1.0: comprobar en Wazuh los eventos de Sysmon de WS01. Se hará como tarde en la v1.3, que los necesita.

## v1.5 - Servidor SQL y cuentas de servicio

- `SQL01`, con SQL Server y carpetas compartidas por SMB. Dará un servicio real al SPN de `svc_sql`.
- Cuentas gMSA como mitigación del Kerberoasting, y abuso de los permisos para leer su contraseña.
- Delegaciones de Kerberos y sus riesgos.

Requiere ampliar el almacenamiento del host.

## v1.6 - Certificados y enumeración

- Autoridad de certificación con AD CS, y abuso de plantillas mal configuradas para suplantar a otro usuario.
- Enumeración del dominio por ADWS, una vía distinta a LDAP, y cómo detectarla.

## v2 - Ataque desde el exterior

- Red DMZ con `WEB01`, un servidor Linux con web y FTP.
- Ataque encadenado: de la DMZ al dominio, combinando técnicas de la v1.

## v3 - Ampliaciones

- Controlador de dominio con Windows Server 2025, cuentas dMSA y su abuso.
- Raspberry Pi como sede remota por VPN, con Samba4.
- Inteligencia de amenazas (CTI) y asistente de SOC con IA.
- Segmentación con VLAN 802.1Q.

## Límites del host

El equipo tiene 32 GB de RAM y las cinco máquinas suman 23 GB, así que no se mantienen más de cinco encendidas a la vez. Las nuevas se encienden solo en los ejercicios que las usan.
