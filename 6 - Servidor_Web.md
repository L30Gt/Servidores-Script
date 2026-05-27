## Servidor Web Apache2

### Server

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
    <p>Nome: </p>
    <p>Servidor: Linux</p>
</body>
</html>
```

Acessar pelo navegador: `http://<IP-do-servidor>`

> [!IMPORTANT]
> Desativar o proxy de rede