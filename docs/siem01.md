# SIEM01: Wazuh

SIEM01 recoge y analiza los eventos de los equipos del laboratorio. Está en la red SOC, separada de CORP.

| Dato | Valor |
|---|---|
| Sistema | Ubuntu Server 24.04.5 LTS |
| SIEM | Wazuh 5.0.0, todo en una máquina |
| RAM / CPU / disco | 8 GB / 4 vCPU / 120 GB dinámico |
| Red | `ADLAB_SOC`, un solo adaptador virtio-net |
| IP | `10.10.30.10/24` |
| Panel web | `https://10.10.30.10`, desde MGMT |
| Agentes | [DC01](dc01.md) y [WS01](ws01.md) |
| Estado | Recibe eventos de Windows y Sysmon |

**Requisito:** la red SOC configurada en [FW01](fw01.md).

## 1. Máquina virtual

- Tipo Ubuntu de 64 bits, **sin EFI**.
- Instalación desatendida desmarcada.
- Adaptador virtio-net en la red interna `ADLAB_SOC`.

![Sistema](screenshots/siem01/01-siem01-os.png)
![Hardware](screenshots/siem01/02-siem01-hardware.png)
![Disco](screenshots/siem01/03-siem01-disk.png)
![Red](screenshots/siem01/04-siem01-network.png)

## 2. Ubuntu Server

Imagen `ubuntu-24.04.5-live-server-amd64.iso`, desde [releases.ubuntu.com](https://releases.ubuntu.com/noble/).

La red SOC no tiene DHCP, así que la IP se configura a mano en el instalador:

| Campo | Valor |
|---|---|
| Subnet | `10.10.30.0/24` |
| Address | `10.10.30.10` |
| Gateway | `10.10.30.1` |
| Name servers | `10.10.30.1` |

![Configuración IP](screenshots/siem01/05-siem01-ip.png)

Otras opciones:

- Disco entero, **sin LVM**. Con LVM, el instalador reserva solo una parte del disco para el sistema.
- **OpenSSH server** activado, para administrarlo desde el host.
- Sin Ubuntu Pro ni snaps.

## 3. Acceso desde el host

El host está en MGMT y necesita una ruta para llegar a SOC a través de FW01. En PowerShell, como administrador:

```powershell
route -p add 10.10.30.0 mask 255.255.255.0 10.10.60.1
```

Después se accede por SSH:

```powershell
ssh siemadmin@10.10.30.10
```

Comprobación de red, disco, memoria e Internet:

```bash
ip a
df -h /
free -h
ping -c 3 ubuntu.com
```

![Comprobación](screenshots/siem01/06-siem01-check.png)

Se actualiza el sistema y se crea el snapshot `01-ubuntu-base`:

```bash
sudo apt update && sudo apt upgrade -y
```

![Snapshot de Ubuntu](screenshots/siem01/07-siem01-snapshot.png)

## 4. Instalación de Wazuh

```bash
curl -fsSO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh
sudo bash ./wazuh-install-5.0.0.sh -a -id
```

- `-a` instala los tres componentes en la misma máquina.
- `-id` instala las dependencias que falten.

| Componente | Función |
|---|---|
| Manager | Recibe y analiza los eventos |
| Indexer | Los almacena y permite buscarlos |
| Dashboard | Interfaz web |

Al terminar, el instalador muestra la contraseña del usuario `admin`. No debe publicarse.

La zona horaria se iguala a la del resto del laboratorio para poder comparar eventos:

```bash
sudo timedatectl set-timezone Europe/Madrid
```

Snapshot `02-wazuh-installed`:

![Snapshot de Wazuh](screenshots/siem01/08-siem01-snapshot-wazuh.png)

Estado de los servicios:

```bash
systemctl is-active wazuh-indexer wazuh-manager wazuh-dashboard
```

![Servicios](screenshots/siem01/09-wazuh-services.png)
![Panel sin agentes](screenshots/siem01/10-wazuh-dashboard.png)

## 5. Agentes

En Wazuh 5, los agentes usan el puerto **1517/TCP** para registrarse y enviar eventos. FW01 debe permitirlo desde CORP. Los puertos 1514 y 1515 son de la versión 4.

1. En el panel, **Agents management > Summary > Deploy new agent**.
2. Elegir el paquete **MSI** y la dirección `10.10.30.10`.
3. Generar un token por equipo. Es una credencial: caduca en un día y no debe publicarse.
4. Asignar el nombre del agente, `DC01` o `WS01`. No se puede cambiar después.
5. Comprobar en qué equipo se está trabajando:

```powershell
hostname
```

6. Ejecutar, en PowerShell como administrador, los dos comandos que genera el panel.
7. Verificar el servicio y la conexión:

```powershell
Get-Service WazuhSvc
Test-NetConnection 10.10.30.10 -Port 1517
```

En WS01 se autoriza con la cuenta local `localadmin`, para no exponer credenciales de administración del dominio en un equipo de empleado.

![Agentes conectados](screenshots/siem01/11-wazuh-agents.png)

Snapshot `03-agents-connected`, creado a la vez que los de FW01, DC01 y WS01 para poder restaurar todo el laboratorio en el mismo punto.

## 6. Recogida de Sysmon

De fábrica, el agente solo lee los canales Application, Security y System. Sysmon se añade una vez para todo el grupo, en **Agents management > Groups > default > Edit group configuration**:

```xml
<agent_config os="Windows">
  <localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
</agent_config>
```

El bloque va debajo del comentario de ejemplo. Dentro de él no tendría efecto.

![Configuración del grupo](screenshots/siem01/12-sysmon-group-config.png)

Los agentes la reciben en unos minutos, o al reiniciar el servicio. Comprobación en DC01:

```powershell
Restart-Service WazuhSvc
Get-Content "C:\Program Files (x86)\ossec-agent\shared\agent.conf" -Tail 8
Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.log" -Pattern "Sysmon"
```

El registro debe mostrar `Analyzing event log: 'Microsoft-Windows-Sysmon/Operational'`.

## 7. Prueba de extremo a extremo

En DC01 se ejecuta `whoami /groups` y se busca en **Explore > Discover**:

```text
event.dataset: sysmon and process.executable: *whoami.exe
```

| Campo | Valor |
|---|---|
| `host.name` | `DC01.adlab.test` |
| `process.command_line` | `"C:\Windows\system32\whoami.exe" /groups` |
| `process.parent.name` | `powershell.exe` |
| `process.parent.user.name` | `ADLAB\Administrator` |

![Evento de Sysmon](screenshots/siem01/13-wazuh-sysmon-whoami.png)

Los tickets de Kerberos se buscan con:

```text
event.code: 4769
```

| Dato | Campo en Wazuh | Valor normal |
|---|---|---|
| Quién lo pide | `user.name` | `DC01$@ADLAB.TEST` |
| Servicio | `service.name` | `DC01$` |
| Origen | `source.ip` | `::1` |
| Cifrado | `event.reason` | `AES256-CTS-HMAC-SHA1-96` |

![Evento 4769 en Wazuh](screenshots/siem01/14-wazuh-4769.png)

Estos campos son la base de la detección de [Kerberoasting](kerberoasting.md).

## 8. Problemas encontrados

### El instalador no avanza al descargar el indexer

**Diagnóstico:** el proceso `curl` del instalador tenía un límite de 600 segundos por intento. La conexión daba unos 70 KB/s, insuficiente para descargar 637 MB en ese tiempo.

**Prueba:** el host, sin pasar por el laboratorio, tenía la misma velocidad con otro servidor. Eso descartó a FW01 y VirtualBox.

**Solución:** usar otra conexión a Internet. También se amplió el límite de tiempo en la copia local del instalador:

```bash
sed -i 's/--max-time 600/--max-time 21600/g' wazuh-install-5.0.0.sh
```

### El agente funciona, pero no aparece en Wazuh

**Síntoma:** `WazuhSvc` estaba en `Running`, sin agentes en el panel.

**Diagnóstico:** el registro del agente mostraba un tiempo de espera agotado:

```text
/cacerts adr_unreachable -- could not reach the manager to fetch the certificate authority:
(28) Timeout was reached: Connection timed out
```

Un *timeout* apunta a un firewall que descarta el tráfico. Si el servicio estuviera parado, la conexión se rechazaría al momento.

**Causa:** la regla del puerto 1517 estaba guardada en FW01, pero sin aplicar.

**Solución:** pulsar **Apply**. El agente se registró solo, sin reinstalarlo.

### Agente registrado desde el equipo equivocado

**Causa:** los comandos de DC01 se ejecutaron por error en el host.

**Solución:** desinstalar el agente del host, restaurar el snapshot `02-wazuh-installed` y repetir el proceso con un token nuevo. Desde entonces se ejecuta `hostname` antes de cada instalación.

## 9. Reglas propias

Wazuh separa el contenido en espacios: **Standard** contiene el que trae de serie, y el propio pasa por **Draft**, **Test** y **Custom**. Una regla solo genera avisos cuando un detector la ejecuta.

| Regla | Integración y detector | Archivo |
|---|---|---|
| Possible Kerberoasting | `adlab-kerberos` | [`kerberoasting-rc4.yml`](../detections/kerberoasting-rc4.yml) |

El proceso completo está en [Kerberoasting](kerberoasting.md). El snapshot `04-kerberoast-rule` incluye la regla y su detector.
