# Arquitectura

Diseño previsto. Se actualizará cuando cada parte esté montada y probada.

## Topología

```mermaid
flowchart TB
    NET[Internet / NAT de VirtualBox] --> FW01[FW01 - OPNsense]
    FW01 --> CORP[CORP<br/>DC01, WS01]
    FW01 --> RED[RED<br/>ATTACK01]
    FW01 --> SOC[SOC<br/>SIEM01]
    FW01 --> MGMT[MGMT<br/>Host-only]
    FW01 -.-> CTI[CTI<br/>futuro]
    FW01 -.-> DMZ[DMZ<br/>futuro]
```

## Redes

| Zona | Subred | Gateway | Modo en VirtualBox |
|---|---|---|---|
| WAN | DHCP | - | NAT |
| CORP | 10.10.10.0/24 | 10.10.10.1 | Internal Network |
| RED | 10.10.20.0/24 | 10.10.20.1 | Internal Network |
| SOC | 10.10.30.0/24 | 10.10.30.1 | Internal Network |
| CTI | 10.10.40.0/24 | 10.10.40.1 | Internal Network |
| DMZ | 10.10.50.0/24 | 10.10.50.1 | Internal Network |
| MGMT | 10.10.60.0/24 | 10.10.60.1 | Host-only |
| Sede remota (reservada) | 10.10.70.0/24 | Por definir | VPN |

## Máquinas de la v1

| VM | Sistema | RAM | vCPU | Disco |
|---|---|---|---|---|
| FW01 | OPNsense | 3 GB | 2 | 20 GB |
| DC01 | Windows Server 2022 | 4 GB | 2 | 80 GB |
| WS01 | Windows 11 | 4 GB | 2 | 80 GB |
| SIEM01 | Ubuntu Server + Wazuh | 8 GB | 4 | 150 GB |
| ATTACK01 | Kali Linux | 4 GB | 2 | 60 GB |

## Política entre zonas

Todo bloqueado por defecto. Cada permiso se añade a esta tabla al crearlo.

| Origen | Destino | Puerto | Motivo |
|---|---|---|---|
| | | | |
