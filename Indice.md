#EmulOS-Setup wiki!

### Instalación limpia de EmulOS en PC con Debian/Ubuntu guía rápida para noobs.
NOTA: Para usar EmulOS-Setup en PC se recomienda un sistema limpio para su instalación como UBUNTU SERVER [Sever](http://releases.ubuntu.com/xenial/ubuntu-16.04.4-server-amd64.iso) o [Desktop](http://releases.ubuntu.com/xenial/ubuntu-16.04.4-desktop-amd64.iso).Esos sistemas son de 64bit si solo tienen 32bit pueden bajar la imagen desde [Ubuntu Release](http://releases.ubuntu.com) ,las versiones compatibles son de la 14.04 a 18.04 ,se recomienda usar la 18.04 en cualquier sabor de ubuntu como:Lubuntu ,Xubuntu ,Kubuntu ,Ubuntu MATE o derivados.
------------------------------------------
### Instalación limpia de EmulOS en PC con Debian/Ubuntu paso a paso
@ **Después de instalar ubuntu y entrar en el sistema con su usuario y contraseña procedemos a seguir el tuto. Hay que escribir el comando exactamente como es!**
------------------------------------------

1º sudo apt-get update && sudo apt-get upgrade

2º sudo apt-get install -y git dialog unzip xmlstarlet

3º cd

4º git clone --depth=1 https://github.com/Moriggy/EmulOS-Setup.git

5º sudo chmod -R +x EmulOS-Setup/

6º cd EmulOS-Setup

7º sudo ./emulos_setup.sh

8º .......... Reiniciar sistema. Nota: antes de reiniciar pueden ir a ... configuration / Herramientas ,luego a ... autostart y activar el inicio automático de emulationstation. También pueden instalar y configurar samba para añadir ficheros en carpetas compartidas.
-----------------------------------------------------------------------------------