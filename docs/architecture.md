# Arquitectura

WAN, MGMT, CORP y ATTACK ya están configuradas en FW01. El resto es diseño previsto.

## Topología

```mermaid
flowchart TB
    NET[Internet / NAT de VirtualBox] --> FW01[FW01 - OPNsense]
    FW01 --> CORP[CORP<br/>DC01, WS01]
    FW01 --> ATTACK[ATTACK<br/>ATTACK01]
    FW01 -.-> SOC[SOC<br/>SIEM01, pendiente]
    FW01 --> MGMT[MGMT<br/>Host-only]
    FW01 -.-> CTI[CTI<br/>futuro]
    FW01 -.-> DMZ[DMZ<br/>futuro]
```

## Redes

| Zona | Subred | Gateway | Adaptador | Red en VirtualBox | Estado |
|---|---|---|---|---|---|
| WAN | DHCP | - | 1 | NAT | Activa |
| MGMT | 10.10.60.0/24 | 10.10.60.1 | 2 | Host-only | Activa |
| CORP | 10.10.10.0/24 | 10.10.10.1 | 3 | `ADLAB_CORP` | Activa |
| ATTACK | 10.10.20.0/24 | 10.10.20.1 | 4 | `ADLAB_ATTACK` | Activa |
| SOC | 10.10.30.0/24 | 10.10.30.1 | 5 | `ADLAB_SOC` | Pendiente |
| DMZ | 10.10.50.0/24 | 10.10.50.1 | 6 | `ADLAB_DMZ` | Después de la v1 |
| CTI | 10.10.40.0/24 | 10.10.40.1 | 7 | `ADLAB_CTI` | Después de la v1 |
| Sede remota | 10.10.70.0/24 | Por definir | - | VPN | Después de la v1 |

El host usa la IP 10.10.60.2 dentro de MGMT.

## Máquinas de la v1

| VM | Sistema | RAM | vCPU | Disco |
|---|---|---|---|---|
| FW01 | OPNsense | 3 GB | 2 | 20 GB |
| DC01 | Windows Server 2022 | 4 GB | 2 | 80 GB |
| WS01 | Windows 11 | 4 GB | 3 | 80 GB |
| SIEM01 | Ubuntu Server + Wazuh | 8 GB | 4 | 150 GB |
| ATTACK01 | Kali Linux | 4 GB | 2 | 60 GB |

## Direcciones de CORP

| Equipo | IP | Asignación |
|---|---|---|
| FW01 | 10.10.10.1 | Fija |
| DC01 | 10.10.10.10 | Fija |
| Equipos de empleados | 10.10.10.100 a 199 | DHCP desde DC01 |

## Política entre zonas

ATTACK no tiene reglas, así que su tráfico está bloqueado por defecto. MGMT conserva la regla de acceso que crea OPNsense para su LAN. Cada permiso se añade a esta tabla al crearlo.

| Origen | Destino | Puerto | Motivo |
|---|---|---|---|
| CORP | FW01 | 53 TCP/UDP | Resolución DNS |
| CORP | FW01 | ICMP | Comprobar conexión |
| CORP | Internet | Todos | Actualizaciones y activación |

CORP tiene bloqueado y registrado el acceso a cualquier otra red privada.

## Resolución DNS

```mermaid
flowchart LR
    WS01 --> DC01[DC01<br/>adlab.test]
    DC01 -->|nombres externos| FW01[FW01<br/>Unbound]
    FW01 --> NET[Internet]
```

Los equipos del dominio deben usar solo a DC01 como servidor DNS.
