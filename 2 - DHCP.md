## Servidor DHCP

### Server - Instalação e configuração do dhcp-server
DHCP temporário para instalar o pacote:

```bash
sudo su
cd /etc/netplan/
cp 50-cloud.init.yaml 50-cloud.init.yaml.bck
nano 50-cloud.init.yaml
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

Configurar IP Estático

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

Backup e configuração do DHCP

```bash
cd /etc/dhcp
cp dhcpd.conf dhcpd.conf.back
nano dhcpd.conf
```

```bash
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

### Cliente 1 - Configurar IP para receber IP via DHCP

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
```

```bash
netplan apply
ip a
ip route
ping -c3 192.168.10.10
```
