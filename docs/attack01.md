# ATTACK01: Kali Linux

ATTACK01 es la máquina desde la que se lanzan los ataques controlados. Está en una red propia, y FW01 decide a qué puede llegar.

| Dato | Valor |
|---|---|
| Sistema | Kali Linux 2026.4, imagen oficial para VirtualBox |
| RAM / CPU | 4 GB / 2 vCPU, sin UEFI |
| Red | `ADLAB_ATTACK`, un solo adaptador |
| IP | `10.10.20.10/24` |
| Gateway y DNS | `10.10.20.1` (FW01) |
| Estado | Instalado, con el aislamiento probado |

**Requisito:** [FW01](fw01.md) encendido.

## 1. Imagen

Se usa la máquina ya preparada por Kali, que no requiere instalación. La descarga puede reanudarse si se corta, repitiendo el mismo comando:

```powershell
curl.exe -L -C - -O https://cdimage.kali.org/kali-2026.4/kali-linux-2026.4-virtualbox-amd64.7z
```

El hash se compara con el publicado por Kali antes de extraerla:

```powershell
Get-FileHash kali-linux-2026.4-virtualbox-amd64.7z -Algorithm SHA256
curl.exe -sL https://cdimage.kali.org/kali-2026.4/SHA256SUMS | Select-String "virtualbox"
```

| Dato | Valor |
|---|---|
| Archivo | `kali-linux-2026.4-virtualbox-amd64.7z` |
| SHA-256 | `133e7bd4c10b2b8999f13258972e403088c3af2c16e9fd13aefc75074d8b0e4e` |

## 2. Máquina virtual

1. Extraer el archivo en la carpeta de las máquinas.
2. En VirtualBox, **Máquina > Añadir** y elegir el `.vbox`.
3. Cambiar la red a `ADLAB_ATTACK` **antes de arrancarla**. La imagen viene conectada a NAT, y así nunca queda fuera del laboratorio.

![Memoria](screenshots/attack01/01-attack01-memory.png)
![Procesador](screenshots/attack01/02-attack01-cpu.png)
![Red](screenshots/attack01/03-attack01-network.png)

## 3. Configuración inicial

La imagen trae credenciales públicas, así que lo primero es cambiar la contraseña. También se cambia el nombre del equipo:

```bash
passwd
sudo hostnamectl set-hostname attack01
```

La red ATTACK no tiene DHCP. La IP se configura en **Edit Connections > IPv4 Settings**, con el método **Manual**:

![Configuración IP](screenshots/attack01/04-attack01-ip.png)

## 4. Prueba de aislamiento

### Sin reglas en FW01

ATTACK01 no llega a FW01, ni a DC01, ni a Internet:

```bash
ping -c 4 10.10.20.1
ping -c 4 10.10.10.10
ping -c 4 1.1.1.1
```

![Aislamiento completo](screenshots/attack01/05-attack01-isolated.png)

Un ping fallido no basta como prueba, porque una red mal configurada daría el mismo resultado. El registro de FW01 confirma que el tráfico llega y lo descarta el firewall:

![Bloqueo por defecto](screenshots/fw01/26-attack-default-deny.png)

### Con las reglas de ATTACK

| Destino | Resultado |
|---|---|
| FW01, `10.10.20.1` | Responde |
| Internet, `kali.org` | Responde |
| DC01, `10.10.10.10` | Bloqueado |

![Internet sí, dominio no](screenshots/attack01/06-attack01-internet.png)

El acceso a DC01 se abrirá solo para cada ejercicio y en los puertos necesarios.

## 5. Punto de restauración

Snapshot `01-base`, con la máquina apagada.

![Snapshot](screenshots/attack01/07-attack01-snapshot.png)

## 6. Problema: el teclado vuelve al inglés

Al reiniciar se perdía la distribución española, aunque se cambiara en `/etc/default/keyboard`. Se aplica en cada inicio de sesión:

```bash
mkdir -p ~/.config/autostart
printf '[Desktop Entry]\nType=Application\nName=Teclado\nExec=sh -c "sleep 3; setxkbmap es"\n' > ~/.config/autostart/teclado.desktop
```

## 7. Ajustes para los ejercicios

La zona horaria se cambia para poder comparar las horas con Wazuh, y el nombre del equipo se añade a `/etc/hosts`. Sin esto último, `sudo` muestra `unable to resolve host attack01`:

```bash
sudo timedatectl set-timezone Europe/Madrid
echo "127.0.1.1 attack01" | sudo tee -a /etc/hosts
```

## 8. Ejercicios

- [Kerberoasting](kerberoasting.md)
