# GNS3_Kitty_Telnet

Con esta documentación el objetivo es abrir consolas Telnet de equipos GNS3 en pestañas de la terminal Kitty.

## Configuración en `~/.config/kitty/kitty.conf`

Edita:

```bash
nano ~/.config/kitty/kitty.conf
```

Agrega:

```bash
allow_remote_control yes
listen_on unix:/tmp/kitty
```

## Script para no abrir Kitty manualmente

```bash
#!/bin/bash
SOCKET=/tmp/kitty

if ! kitty @ --to unix:$SOCKET ls > /dev/null 2>&1; then
    kitty --listen-on unix:/tmp/kitty &
    sleep 0.5
fi

kitty @ --to unix:$SOCKET launch --type=tab --tab-title "$1" telnet "$2" "$3"
```

Guardar como `/usr/local/bin/gns3_kitty.sh` y dar permisos:

```bash
sudo chmod +x /usr/local/bin/gns3_kitty.sh
```

## Configurar GNS3

En Edit -> Preferences -> General -> Console applications pon:

```bash
/usr/local/bin/gns3_kitty.sh %d %h %p
```

![Imagen de la configuración de GNS3](img/Config_GNS3.png)
