## SMB

### Server

```bash
apt install samba -y
```

Criação dos diretórios

```
mkdir -p /srv/samba/publico /srv/samba/privado
chmod 755 /srv/samba/publico
chmod 700 /srv/samba/privado
```

Adicionar usuário

```bash
adduser smbuser
chown smbuser:smbuser //srv/samba/privado
smbpasswd -a smbuser
```

Configurar IP Estático
```yaml
  network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.1.100/24]
```

```
netplan apply
```

Configurar o SMB

```bash
nano /etc/samba/smb.conf
```

```
[publico]
path = /srv/samba/publico
guest ok = yes
read only = yes

[privado]
path = /srv/samba/privado
valid users = smbuser
read only = no
```

```bash
systemctl restart smbd
```

---

### Client

Instalar os pacotes smbclient e cifs-utils

```
sudo su
apt-get install smbclient cifs-utils -y
```

Configurar IP Estático
```yaml
  network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.1.200/24]
```

```bash
netplan apply
```

Criação dos diretórios

```bash
smkdir -p /mnt/publico /mnt/privado
```

Montagem

```bash
mount -t cifs //192.168.1.100/publico /mnt/publico -o guest

mount -t cifs //192.168.1.100/privado /mnt/privado -o username=smbuser
```

Ver montagens ativas:

```bash
df -h | grep -E "(publico|privado)"
mount | grep cifs
```

Criação de arquivos locais e fazer o PUT:

```bash
echo "Arquivo 1" > arquivo1.txt
echo "Arquivo 2" > arquivo2.txt
echo "Arquivo 3" > arquivo3.txt
cp arquivo1.txt /mnt/privado/
cp arquivo2.txt /mnt/privado/
cp arquivo3.txt /mnt/privado/
```

Verificação dos arquivos criados no Server:

No Server1:

```bash
ls /samba/privado/
```

Obter 2 arquivos do compartilhamento (GET) — Verificação no Cliente:

```bash
cp /mnt/privado/arquivo1.txt ./download1.txt
cp /mnt/privado/arquivo2.txt ./download2.txt
ls -la download*.txt
```


