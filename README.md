# ADResearchLab

Laboratorio de Active Directory donde ejecuto ataques reales, los detecto con reglas propias y compruebo cómo se mitigan.

**Tecnologías:** Active Directory · OPNsense · Wazuh · Sysmon · Sigma · Kali Linux · VirtualBox

## Ataques

| Versión | Ataque | Resultado | Detección | Mitigación probada |
|---|---|---|---|---|
| **v1.0** ✅ | [**Kerberoasting**](docs/kerberoasting.md) | Contraseña de un servicio en menos de 1 s, desde una cuenta sin privilegios | [Regla Sigma propia](detections/kerberoasting-rc4.yml) | Contraseña aleatoria y solo AES |
| v1.1 | AS-REP Roasting | Planificado | | |
| v1.2 | Password Spraying | Planificado | | |
| v1.3 | Movimiento lateral | Planificado | | |
| v1.4 | DCSync | Planificado | | |

Cada ataque incluye la ejecución, los logs, la regla, la mitigación y **lo que la detección no cubre**.

**Ejemplo:** Wazuh mostraba el Kerberoasting igual que la actividad normal (`informational`). Con la regla propia, destaca como `high`:

![Aviso de la regla propia](docs/screenshots/kerberoasting/13-finding-after.png)

## Laboratorio

```mermaid
flowchart LR
    ATTACK01[ATTACK01<br/>Kali Linux] --> FW01{FW01<br/>OPNsense}
    FW01 --> CORP[DC01 y WS01<br/>Dominio adlab.test]
    CORP -->|eventos| FW01
    FW01 --> SIEM01[SIEM01<br/>Wazuh]
```

Cinco máquinas en redes separadas. El atacante está aislado, y el firewall abre solo los puertos que necesita cada ejercicio.

## Hoja de ruta

| Versión | Objetivo | Estado |
|---|---|---|
| **v1.0 a v1.4** | Cinco ataques a Active Directory, detectados y mitigados | En curso: 1 de 5 |
| **v1.5** | Servidor SQL, cuentas gMSA y delegaciones de Kerberos | Planificado |
| **v1.6** | Certificados con AD CS y enumeración por ADWS | Planificado |
| **v2** | Ataque encadenado desde fuera, a través de una DMZ | Planificado |
| **v3** | Windows Server 2025, dMSA, sede remota por VPN e inteligencia de amenazas | Planificado |

[Hoja de ruta detallada](docs/roadmap.md)

## Documentación

| Tema | Enlaces |
|---|---|
| Diseño | [Arquitectura](docs/architecture.md) · [Decisiones técnicas](docs/decisions.md) |
| Máquinas | [FW01](docs/fw01.md) · [DC01](docs/dc01.md) · [WS01](docs/ws01.md) · [SIEM01](docs/siem01.md) · [ATTACK01](docs/attack01.md) |
| Proceso | [Diario](docs/devlog/) · [Plantilla de ataque](docs/attack-template.md) |

> Todo se ejecuta en un entorno propio y aislado, con fines educativos.
