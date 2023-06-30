# LOG
Esperimentos y log de aprendizaje del libro "Ensamblador para ZX Spectrum ¿Hacemos un juego?", de [Juan Antonio Rubio García](https://espamatica.com/)


![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/images/portada.jpg) 

## 2023-06-30

Empezamos por el Hola mundo de la página 31. Lo primero es instalar las herramientas

* **Ensamblador cruzado**: [Pasmo](https://pasmo.speccy.org/). También en [Github](https://github.com/jounikor/pasmo)
* **Emulador**: [ZesarUX](https://github.com/chernandezba/zesarux)

El ensamblador pasmo se puede instalar directamente desde ubuntu (la versión 0.5.3)

```
sudo apt install pasmo
```

Ahora lo probamos:

```bash
obijuan@Hoth:~/Develop/Learn-zx-spectrum-asm
$ pasmo
Pasmo v. 0.5.3 (C) 2004-2005 Julian Albo

Usage:

	pasmo [options] source object [symbol]

See the README file for details.
obijuan@Hoth:~/Develop/Learn-zx-spectrum-asm
$
```

Para instalarlo me he bajado el paquete [ZEsarUX_linux-10.3-ubuntu22_x86_64.tar.gz](https://github.com/chernandezba/zesarux/releases/download/ZEsarUX-10.3/ZEsarUX_linux-10.3-ubuntu22_x86_64.tar.gz)

Lo he decomprimido y ejecutado el `install.sh`

```
obijuan@Hoth:~/Bin/ZEsarUX-10.3
$ sudo ./install.sh
Installing ZEsarUX under /usr ...
Install done
obijuan@Hoth:~/Bin/ZEsarUX-10.3
$ 
```
Ahora ya se puede arrancar zesaurx desde la línea de comandos



