## Endereçamento IP Estático

### Server
> IP: 192.168.50.10/24
>
> DNS: 8.8.8.8 e 8.8.4.4
>
> Gateway: 192.168.50.254

```bash
sudo su
cd /etc/netplan/
cp 50-cloud-init.yaml 50-cloud-init.yaml.bck
nano 50-cloud-init.yaml
```

Conteúdo do .yaml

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

### Client - 192.168.50.20/24

> IP: 192.168.50.20/24
>
> DNS: 8.8.8.8 e 8.8.4.4
>
> Gateway: 192.168.50.254

```bash
sudo su
cd /etc/netplan/
cp 50-cloud-init.yaml 50-cloud-init.yaml.bck
nano 50-cloud-init.yaml
```

Conteúdo do .yaml:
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
```

### Teste de Ping
No Server:
```bash
ping -c3 192.168.50.20
```

No Client:
```bash
ping -c3 192.168.50.10
```