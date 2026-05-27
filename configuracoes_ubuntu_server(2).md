# Configurações Ubuntu Server — Serviços e Servidores de Rede

- Não use os IPs mencionados aqui, veja os IPs da prova
- Verifique o modo de rede do VirtualBox:
  - Precisa instalar pacote: Use modo Bridge
  - Precisa configurar: use rede Interna (com exceção do exercicio do apache e FileZilla)
- 

---

## Tema 1 — Endereçamento IP Estático

### Server1 — 192.168.50.10/24

```bash
sudo su -
cd /etc/netplan/
cp 50-cloud-init.yaml 50-cloud-init.yaml.bck
nano 50-cloud-init.yaml
```

Conteúdo do yaml:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.50.10/24]
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
      routes:
        - to: default
          via: 192.168.50.254
```

```bash
netplan apply
ip a
ip route
```

---

### Client1 — 192.168.50.20/24

```bash
sudo su -
cd /etc/netplan/
cp 50-cloud-init.yaml 50-cloud-init.yaml.bck
nano 50-cloud-init.yaml
```

Conteúdo do yaml:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.50.20/24]
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
      routes:
        - to: default
          via: 192.168.50.254
```

```bash
netplan apply
ip a
ip route
ping -c3 192.168.50.10
```

---

## Tema 2 — Servidor DHCP

### Server1 — Instalação e configuração do isc-dhcp-server

DHCP temporário para instalar o pacote:

```bash
sudo su -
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
apt-get install isc-dhcp-server
```

IP estático (Rede Interna):

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      #dhcp-identifier: mac
      addresses: [192.168.10.10/24]
      routes:
        - to: default
          via: 192.168.10.254
```

```bash
netplan apply
ip a
ip route
```

Backup e configuração do DHCP:

```bash
cd /etc/dhcp
cp dhcpd.conf dhcpd.conf.bck
nano dhcpd.conf
```

Trecho a editar no `dhcpd.conf`:

```
subnet 192.168.10.0 netmask 255.255.255.0 {
    range 192.168.10.100 192.168.10.119;
    option routers 192.168.10.254;
    option domain-name-servers 8.8.8.8, 8.8.4.4;
}
```

```bash
systemctl restart isc-dhcp-server
systemctl status isc-dhcp-server
```

---

### Client1 — Configurar para receber IP via DHCP

```bash
sudo su -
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
```

```bash
netplan apply
ip a
ip route
ping -c3 192.168.10.10
```

---

## Tema 3 — DNS com BIND9

### Server1

DHCP temporário para instalar os pacotes:

```bash
sudo su -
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
apt-get install bind9 bind9utils bind9-doc -y
```

IP estático com DNS apontando para si mesmo:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      #dhcp-identifier: mac
      addresses: [192.168.50.10/24]
      routes:
        - to: default
          via: 192.168.50.1
      nameservers:
        addresses: [192.168.50.10]
```

```bash
netplan apply
ip a
ip route
systemctl restart bind9
systemctl status bind9
```

Configurar zona no BIND9:

```bash
cd /etc/bind
cp named.conf.local named.conf.local.bck
nano named.conf.local
```

Adicionar ao `named.conf.local`:

```
zone "ifempresa.com.br" {
  type master;
  file "/etc/bind/zones/zona-ifempresa";
};
```

Criar arquivo de zona:

```bash
mkdir zones
cd zones/
cp /etc/bind/db.local zona-ifempresa
cp zona-ifempresa zona-ifempresa.bck
nano zona-ifempresa
```

Conteúdo do arquivo de zona:

```
$TTL    604800
@       IN      SOA     localhost. root.localhost. (
                        2         ; Serial
                   604800         ; Refresh
                    86400         ; Retry
                  2419200         ; Expire
                   604800 )       ; Negative Cache TTL
;
@       IN      NS      localhost.
@       IN      A       127.0.0.1
@       IN      AAAA    ::1
www     IN      A       200.100.50.10
mail    IN      A       150.10.10.20
ftp     IN      A       201.55.70.30
espaco  IN      A       180.200.90.40
```

```bash
systemctl restart bind9
systemctl status bind9
```

Editar resolv.conf:

```bash
cd /etc
cp resolv.conf resolv.conf.bck
nano resolv.conf
```

Adicionar:

```
nameserver 192.168.50.10
```

Testes com nslookup:

```bash
nslookup
> ifempresa.com.br
> ftp.ifempresa.com.br
> mail.ifempresa.com.br
> espaco.ifempresa.com.br
```

---

### Client1

```bash
sudo su -
cd /etc/netplan/
cp 50-cloud-init.yaml 50-cloud-init.yaml.bck
nano 50-cloud-init.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.50.20/24]
      routes:
        - to: default
          via: 192.168.50.1
      nameservers:
        addresses: [192.168.50.10]
```

```bash
netplan apply
ip a
ip route
nslookup
> ifempresa.com.br
> ftp.ifempresa.com.br
> mail.ifempresa.com.br
> espaco.ifempresa.com.br
```

---

## Tema 4 — FTP com vsftpd

### Server1

DHCP temporário (modo Bridge) para instalar o pacote:

```bash
sudo su -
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

IP estático (Rede Interna):

```yaml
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

Editar vsftpd.conf:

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
write_enable=YES
anon_upload_enable=YES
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
cp arq1 arq2
ls
```

---

### Client1 — via CLI (AA8)

```bash
sudo su -
cd /etc/netplan/
cp 50-cloud-init.yaml 50-cloud-init.yaml.bck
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

Dentro do FTP — baixar arquivo do server:

```
dir
get arq2
bye
```

Dentro do FTP — enviar arquivo para o server:

```
put arq_cliente.txt
dir
```

---

### Client1 — via FileZilla (AA9)

No FileZilla, preencher:

- **Host:** IP do Server (ex: 10.100.10.59)
- **Nome de usuário:** ifsp01
- **Senha:** senha do usuário
- **Porta:** (deixar vazio para padrão)
- Clicar em **Conexão rápida**

Copiar arquivo do Server para Client: arrastar da lista remota para local.

Copiar arquivo do Client para Server: arrastar da lista local para remota.

---

## Tema 5 — Servidor Web Apache2

### Server1

```bash
sudo su -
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
apt-get install apache2 apache2-utils
systemctl start apache2
systemctl status apache2
```

Permitir acesso externo:

```bash
ufw allow 80/tcp
ufw reload
```

Verificar IP:

```bash
ip a
```

Editar página padrão:

```bash
nano /var/www/html/index.html
```

Conteúdo do `index.html`:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Pagina Personalizada</title>
</head>
<body>
    <h1>Servidor Configurado com Sucesso!</h1>
    <p>Nome: Leonardo Gutierrez</p>
    <p>Servidor: Linux</p>
</body>
</html>
```

Acessar pelo navegador: `http://<IP-do-servidor>`

---

## Tema 6 — NFS

### Server1

DHCP temporário (modo Bridge) para instalar o pacote:

```bash
sudo su -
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
apt-get install nfs-kernel-server -y
systemctl status nfs-kernel-server
```

Criação dos diretórios compartilhados:

```bash
mkdir -p /srv/nfs/vendas
mkdir -p /srv/nfs/compras
mkdir -p /srv/nfs/marketing
chmod 777 -R /srv/nfs
ls -l /srv/nfs/
```

IP estático (Rede Interna):

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.50.2/24]
```

```bash
netplan apply
ip a
```

Editar arquivo de exports:

```bash
cp /etc/exports /etc/exports.bck
nano /etc/exports
```

Adicionar ao `/etc/exports`:

```
/srv/nfs/vendas    192.168.50.1(rw,sync,no_subtree_check)
/srv/nfs/compras   192.168.50.1(rw,sync,no_subtree_check)
/srv/nfs/marketing 192.168.50.1(rw,sync,no_subtree_check)
```

```bash
exportfs -a
systemctl restart nfs-kernel-server
systemctl status nfs-kernel-server
```

---

### Client1

Instalar pacote nfs-common:

```bash
sudo su -
apt-get install nfs-common -y
```

IP estático (Rede Interna):

```bash
cd /etc/netplan/
cp 50-cloud-init.yaml 50-cloud-init.yaml.bck
nano 50-cloud-init.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.50.1/24]
```

```bash
netplan apply
ip a
```

Criar 3 diretórios de montagem:

```bash
mkdir -p /mnt/dir1
mkdir -p /mnt/dir2
mkdir -p /mnt/dir3
ls -l /mnt
```

Realizar a montagem dos 3 compartilhamentos:

```bash
mount 192.168.50.2:/srv/nfs/vendas   /mnt/dir1
mount 192.168.50.2:/srv/nfs/compras  /mnt/dir2
mount 192.168.50.2:/srv/nfs/marketing /mnt/dir3
df -h
```

Criação de arquivos no diretório montado:

```bash
touch /mnt/dir1/vendas
touch /mnt/dir1/vendas2
touch /mnt/dir1/vendas3
touch /mnt/dir2/compras
touch /mnt/dir2/compras2
touch /mnt/dir2/compras3
touch /mnt/dir3/marketing
touch /mnt/dir3/marketing2
touch /mnt/dir3/marketing3
```

Verificação dos arquivos no Server:

No Server1:

```bash
ls /srv/nfs/compras/
ls /srv/nfs/vendas/
ls /srv/nfs/marketing/
```

Criação de arquivo no server e verificação no Client:

No Server1:

```bash
touch /srv/nfs/compras/compras_srv
```

No Client1:

```bash
ls /mnt/dir2
```

---

## Tema 7 — SMB (Samba)

### Server1

Instalação do protocolo smb (samba):

```bash
sudo su -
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
apt install samba -y
```

Criação dos diretórios publico e privado:

```bash
mkdir -p /samba/publico
mkdir -p /samba/privado
chmod -R 755 /samba/publico
chmod -R 700 /samba/privado
```

Criação do usuário:

```bash
adduser smbuser
chown smbuser:smbuser /samba/privado
```

Configurar rede interna e IP estático:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.1.10/24]
      routes:
        - to: default
          via: 192.168.1.1
```

```bash
netplan apply
ip a
systemctl restart smbd
systemctl status smbd
```

Configurar o SMB (`/etc/samba/smb.conf`):

```bash
cd /etc/samba/
cp smb.conf smb.conf.bck
nano smb.conf
```

Adicionar ao final do arquivo:

```
[publico]
path = /samba/publico
browsable = yes
read only = yes
guest ok = yes
create mask = 0644
directory mask = 0755

[privado]
path = /samba/privado
browsable = yes
valid users = smbuser
writable = yes
guest ok = no
create mask = 0664
directory mask = 0775
```

```bash
smbpasswd -a smbuser
systemctl restart smbd
systemctl status smbd
```

---

### Client1

Instalar pacote SMB client:

```bash
sudo su -
apt install smbclient cifs-utils -y
```

Configuração rede interna:

```bash
cd /etc/netplan/
cp 50-cloud-init.yaml 50-cloud-init.yaml.bck
nano 50-cloud-init.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.1.20/24]
      routes:
        - to: default
          via: 192.168.1.1
```

```bash
netplan apply
ip a
```

Criação dos diretórios de montagem:

```bash
mkdir -p /mnt/publico /mnt/privado
chmod 755 /mnt/privado
```

Listar compartilhamentos disponíveis:

```bash
smbclient -L 192.168.1.10 -N
```

Testar acesso público:

```bash
mount -t cifs //192.168.1.10/publico /mnt/publico -o guest,uid=1000,gid=1000,file_mode=0644,dir_mode=0755
ls -la /mnt/publico
```

Testar acesso privado:

```bash
mount -t cifs //192.168.1.10/privado /mnt/privado -o username=smbuser,uid=1000,gid=1000,file_mode=0664,dir_mode=0775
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
