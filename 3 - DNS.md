## DNS com BIND9

### Server
DHCP temporário para instalar os pacotes:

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

```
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
zp zona-ifempresa zona-ifempresa.bck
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
cd /etc/
cp resolv.conf resolv.conf.bck
nano resolv.conf
```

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

### Client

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
