## FTP via vsftpd

### Server

DHCP temporário para instalar o pacote:

```bash
sudo su
cd /etc/netplan/
cp 50-cloud-init.yaml 50-cloud-init.yaml.bck
nano 50-cloud-init.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
      dhcp-identifier: mac
```

```bash
netplan apply
apt-get install vsftpd -y
systemctl start vsftpd
systemctl status vsftpd
```

IP Estático

```
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      #dhcp-identifier: mac
      addresses: [172.22.8.50/24]
```

```bash
netplan apply
```

Editar vsftpd.conf

```bash
cd /etc/
cp vsftpd.conf vsftpd.conf.bck
nano vsftpd.conf
```

Parâmetros a definir no `vsftpd.conf`:
```
listen=YES
listen_ipv6=NO
anonymous_enable=YES
local_enable=YES
anon_mkdir_write_enable=YES
dirmessage_enable=YES
use_localtime=YES
```

```bash
systemctl restart vsftpd
systemctl status vsftpd
```

Criar arquivos para teste:

```bash
cd /home/ifsp01/
touch arq1
cp arq1 arq2
ls
```

---

### Client

```
sudo su
cd /etc/netplan/
nano 50-cloud-init.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [172.22.8.100/24]
```

```bash
netplan apply
ip a
ftp 172.22.8.50
```

Dentro do FTP - Baixar arquivo do server:

```
dir
get arq2
bye
```

Criar arquivo para envio:

```bash
touch arq_cliente.txt
ftp 172.22.8.50
```

Dentro do FTP - Enviar arquivo para o server:

```
put arq_cliente.txt
dir
bye
```
