## FTP via FileZilla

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

### Client via FileZilla (Fora da VMBox)

No FileZilla, preencher:

- **Host:** IP do Server (ex: 10.100.10.59)
- **Nome de usuário:** ifsp01
- **Senha:** senha do usuário
- **Porta:** (deixar vazio para padrão)
- Clicar em **Conexão rápida**

Copiar arquivo do Server para Client: arrastar da lista remota para local.

Copiar arquivo do Client para Server: arrastar da lista local para remota.