# ADResearchLab

Laboratorio virtual de Active Directory para ejecutar ataques controlados, detectarlos y documentar cómo mitigarlos.

> Todo se ejecuta en un entorno propio y aislado, con fines educativos.

## Objetivo de la v1

Un ataque documentado de principio a fin: ejecución, logs, regla Sigma probada y mitigación.

## Estado

| Módulo | Estado |
|---|---|
| Comprobación del host | Probado |
| FW01 (OPNsense): red base | Probado |
| FW01: reglas de CORP, SOC y ATTACK | Probado |
| DC01 y dominio `adlab.test` | Probado |
| OU, usuarios, grupos y DHCP | Probado |
| WS01 unido al dominio | Probado |
| SIEM01 (Wazuh) con DC01 y WS01 | Probado |
| Auditoría y Sysmon en DC01, visibles en Wazuh | Probado |
| Sysmon en WS01 | En curso |
| ATTACK01 aislado en su red | Probado |
| Primer ataque: Kerberoasting | Probado |

Estados: Pendiente, En curso, Probado.

## Primer ejercicio: Kerberoasting

Desde una cuenta sin privilegios se obtuvo la contraseña de una cuenta de servicio en menos de un segundo. Wazuh lo registraba como actividad normal, así que se creó una regla propia y se comprobaron dos mitigaciones repitiendo el ataque.

- [Ejercicio completo](docs/kerberoasting.md)
- [Regla de detección](detections/kerberoasting-rc4.yml)

![Aviso de la regla propia](docs/screenshots/kerberoasting/13-finding-after.png)

## Documentación

- [Arquitectura](docs/architecture.md)
- [FW01: instalación, red y reglas](docs/fw01.md)
- [DC01: dominio, usuarios, DHCP y auditoría](docs/dc01.md)
- [WS01: equipo de empleado](docs/ws01.md)
- [SIEM01: Wazuh](docs/siem01.md)
- [ATTACK01: Kali Linux](docs/attack01.md)
- [Kerberoasting](docs/kerberoasting.md)
- [Decisiones técnicas](docs/decisions.md)
- [Diario](docs/devlog/)
- [Plantilla de ataque](docs/attack-template.md)

## Más adelante

Raspberry Pi como sede remota por VPN, Samba4, CTI, asistente SOC con IA, DMZ y VLAN 802.1Q.
