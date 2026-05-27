## NFS

### Server

DHCP Temporário para instalar o pacote:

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
apt-get install nfs-kernel-server -y
systemctl status nfs-kernel-server
```

```bash
mkdir -p /srv/nfs/vendas
mkdir -p /srv/nfs/compras
mkdir -p /srv/nfs/marketing
chmod 777 -R /srv/nfs
ls -l /srv/nfs 
```

Configurar IP Estático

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
/srv/nfs/vendas 192.168.50.1(rw,sync,no_subtree_check)
/srv/nfs/compras 192.168.50.1(rw,sync,no_subtree_check)
/srv/nfs/marketing 192.168.50.1(rw,sync,no_subtree_check)
```

```bash
exportfs -a
systemctl restart nfs-kernel-server
systemctl status nfs-kernel-server
```

---

### Client

Instalar pacote nfs-common:

```bash
sudo su
apt-get install nfs-common -y
```

IP Estático (Rede Interna):

```bash
cd /etc/netplan
cp 50-clout-init.yaml 50-clout-init.yaml.bck
nano 50-clout-init.yaml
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
mount 192.168.50.2:/srv/nfs/vendas  /mnt/dir1
mount 192.168.50.2:/srv/nfs/compras  /mnt/dir2
mount 192.168.50.2:/srv/nfs/marketing  /mnt/dir3
df -h
```

Criação de arquivos no diretório montado:

```bash
touch /mnt/dir2/compras
touch /mnt/dir2/compras2
touch /mnt/dir2/compras3
touch /mnt/dir3/marketing
touch /mnt/dir3/marketing2
touch /mnt/dir3/marketing3
```

Verificação dos arquivos no Server:

No Server:

```bash
ls /srv/nfs/compras
ls /srv/nfs/vendas
ls /srv/nfs/marketing
```

Criação de arquivo no server e verificação no Client:

No Server:

```bash
touch /srv/nfs/compras/compras_srv
```

No Client:

```bash
ls /mnt/dir2
```
