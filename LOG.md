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

Este es el hola mundo:

```asm
org $8000
ret
end $8000
```

Lo compilamos con esta línea

```
pasmo --name HolaMundo --tapbas holamundo.asm holamundo.tap --log
```

Se genera el ejecutable holanumdo.tap y lo abrimos con el emulador


```
obijuan@Hoth:~/Develop/Learn-zx-spectrum-asm/01-Hello-world
$ zesarux holamundo.tap 
ZEsarUX - ZX Second-Emulator And Released for UniX
https://github.com/chernandezba/zesarux

Copyright (C) 2013 Cesar Hernandez Bano

ZEsarUX is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.

Please read the other licenses used in ZEsarUX, from the menu Help->Licenses or just open files from folder licenses/


ZEsarUX v.10.3 - La Abadia del Crimen edition. 10 May 2023

Uncompressing Linux... done, booting the kernel ... Just kidding ;)

```

Y nos aparece esta pantalla

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/00-hello-world.png?raw=true)

En realidad me aparece la pantalla de inicio (que sólo debe aparecer la primera vez) pero no consigo que se quita. Al volver a arrancar siempre aparece... es molesto

Con esto ha mejorado un poco...

```bash
zesarux --disable-all-first-aid holamundo.tap
```

Pero todavía sale el mensaje bienvenida (que se quita a los pocos segundos)

OK!!! Ya he dado con la tecla:

```bash
zesarux --disable-all-first-aid --nowelcomemessage  holamundo.tap
```

He añadido los scripts `build.sh` y `run.sh` para hacerlo más sencillo. Estamos listos para seguir con los ejemplos!!!

### Escritura en la memoria de pantalla

Este es el programa `holamundo2.asm` que escribe el valor `0xFF` en la dirección `0x4000` y por tanto se encienden 8 pixeles con los atributos actuales (color negro sobre fondo blanco) 

```asm
;-- Programa hola mundo

;--- Comienzo de la RAM
    org $8000

    ld hl, $4000   ;--- Direccion de comienzo de la memoria de video
    ld (hl), $FF   ;--- Activar 8 pixeles
    ret

    end $8000
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/01-hello-world.png?raw=true)

## 2023-07-01

### Impresión de caracteres

Para imprimir caracteres en la pantalla usamos una rutina almacenada en la memoria ROM, a la que accedemos usando la instrucción `rst $10`. El caracter almacenado en el acumulador se imprime en la posición actual de la pantalla

* **holamundo3.asm**:

```asm
    org $8000

    ;----- Escribir el caracter 'A' en la posicion actual
    ;----- de la pantalla
    ld a, 'A'
    rst $10
    ret

    end $8000
``` 

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/03-hello-world.png)

* **holamundo4.asm**:

```asm
;--------------------------------------
;-- Ejemplo para imprimir el mensaje HI
;-- en la pantalla, caracter a caracter
;-- Cada caracter se lee de memoria y se imprime

    org $8000

    ;-- Direccion de la cadena en HL
    ld hl, msg

    ;-- Imprimir el primer caracter
    ld a, (hl)  ;-- Leer caracter
    rst $10     ;-- Imprimirlo!

    ;-- Apuntar al siguiente caracter
    inc hl

    ;-- Imprimir el siguiente carcter
    ld a, (hl)
    rst $10

    ;-- Terminar
    ret


msg:  defm 'HI'

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/04-hello-world.png?raw=true)

* **holamundo5.asm**

```asm
;------------------------------------------------------------------------------
;-- Impresión de una cadena en la pantalla
;------------------------------------------------------------------------------
    org $8000

    ;-- Cargar la direccion de la cadena
    ld hl, msg

bucle:
    ;-- Leer caracter
    ld a, (hl)

    ;-- Si es 0, terminar
    or a    ;-- Evaluar z
    jr z, fin  

    ;-- Imprimir caracter
    rst $10

    ;-- Apuntar al siguiente caracter
    inc hl

    ;-- Repetir
    jr bucle

fin:
    ret

      ;--- Cadena terminada en 0
msg:  defm 'Holi...',$00

    end $8000   
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/05-hello-world.png)

### Subrutinas en ROM

#### LOCATE

Cuando se trabaja en Basic, la esquina superior izuierda tiene las coordenadas 0,0. Usando el print AT podemos situar caracteres en las diferentes posiciones. El primer parametro es Y (Filas) y el segundo X las columnas. Las filas van de 0 a 21 y las columnas de 0 a 31. Este programa en basic sirve para imprimir una "A" en cada esquina. Se cambia el borde a otro color para visualizar los límites

```basic
5 BORDER 1
10 PRINT AT 0,0;"A"
20 PRINT AT 21,0;"A"
30 PRINT AT 0,31;"A"
40 PRINT AT 21,31;"A"
```

Para introducir el programa es necesario tener a mano un teclado del spectrum:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/images/spectrum%2B48k-Spanish.jpg)

La tecla Symbol-shift es el "Control". Para introducir `PRINT` hay que dar a la `P`. Para el comando `AT` hay que pulsar Ctrl-I. Para el punto y coma `;` Ctrl-O y para las comillas `"` Ctrl-P

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/06-hello-world.png)

Esto es lo que sale al ejecutarlo:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/07-hello-world.png)

Vamos a hacerlo en ensamblador. Lo primero es aprender a cambiar el borde. Eso se hace escribiendo el color en el puerto 0xFE

* **holamundo6.asm**

```asm
;-----------------------------------------------------------------------------
;-- Ejemplo para cambiar el borde a otro color
;-----------------------------------------------------------------------------

    ;--- Puerto a escribir para cambiar el color
    ;--- del borde
BORDER: EQU $FE

    org $8000

    ld a, 1  ;-- Color azul

    ;-- Escribir en el puerto
    out (BORDER), a

    ;-- Terminar
    ret

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/08-hello-world.png)

Ahora ya podemos usar la rutina de locate para la ROM. Esta rutina usa un sistema de coordenadas diferentes. La esquina superior izquierda se encuentra en la posición (24, 33), la que nosotros llamamos (0,0) en Basic con Print-AT

Este es el programa que escribe 4 Aes en las esquinas. Vemos que las As inferiores no están abajo del todo: esa es la parte que usa el spectrum para comunicarse con el usuario. Si imprimimos ahí se produce un scroll de la pantalla

```asm
;-----------------------------------------------------------------------------
;-- Impresion del caracter 'A' en cada esquina de la pantalla, usando
;-- la rutina ROM de locate
;-----------------------------------------------------------------------------

    ;--- Puerto a escribir para cambiar el color
    ;--- del borde
BORDER: EQU $FE

;-------------------------------------------------------------
;-- RUTINAS DE LA MEMORIA ROM
;-------------------------------------------------------------

;-------------------------------------------------------
;-- LOCATE: Posicionar el cursor (x,y)
;--
;-- ENTRADA: 
;--    B : Coordenada y
;-     C : Coordenada X
;--
;--  Esquina superior izquierda: (y=24, x=33)
;--  Esquina superior derecha: (y=24, x=2)
;--  Esquina inferior izquierda (y=3, x=33)
;--  Esquina inferior derecha: (y=3, x=2)
;-------------------------------------------------------
LOCATE: EQU $0DD9


;-----------------------------------
;-- MAIN
;-----------------------------------
    org $8000

    ;-- Poner borde Azul
    ld a, 1
    out (BORDER), a

    ;-- Caracter en la esquina superior izquierda (24, 33)
    ld b, 24
    ld c, 33
    call LOCATE

    ld a, 'A'
    rst $10

    ;-- Esquina superior derecha (24, 2)
    ld b, 24
    ld c, 2
    call LOCATE

    ld a, 'A'
    rst $10

    ;-- Esquina inferior izquierda (3, 33)
    ld b, 3
    ld c, 33
    call LOCATE

    ld a, 'A'
    rst $10

    ;-- Esquina inferior derecha (3, 2)
    ld b, 3
    ld c, 2
    call LOCATE

    ld a, 'A'
    rst $10


    ;-- Terminar
    ;-- (bucle infinito)
inf: jr inf

    end $8000
```


![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/09-hello-world.png)

Para podemos escribir en las mismas coordenadas que con el `PRINT AT`, hay que hacer una pequeña transformación. Este es el nuevo programa:

```asm
;-----------------------------------------------------------------------------
;-- Impresion del caracter 'A' en cada esquina de la pantalla, usando
;-- la rutina ROM de locate
;-----------------------------------------------------------------------------

    ;--- Puerto a escribir para cambiar el color
    ;--- del borde
BORDER: EQU $FE

;-------------------------------------------------------------
;-- RUTINAS DE LA MEMORIA ROM
;-------------------------------------------------------------

;-------------------------------------------------------
;-- LOCATE: Posicionar el cursor (x,y)
;--
;-- ENTRADA: 
;--    B : Coordenada y
;-     C : Coordenada X
;--
;--  Esquina superior izquierda: (y=24, x=33)
;--  Esquina superior derecha: (y=24, x=2)
;--  Esquina inferior izquierda (y=3, x=33)
;--  Esquina inferior derecha: (y=3, x=2)
;-------------------------------------------------------
LOCATE: EQU $0DD9


;-----------------------------------
;-- MAIN
;-----------------------------------
    org $8000

    ;-- Poner borde Azul
    ld a, 1
    out (BORDER), a

    ;-- Caracter en la esquina superior izquierda (0, 0)
    ld b, 24 - 0
    ld c, 33 - 0
    call LOCATE

    ld a, 'A'
    rst $10

    ;-- Esquina superior derecha (0, 31)
    ld b, 24 - 0
    ld c, 33 - 31
    call LOCATE

    ld a, 'A'
    rst $10

    ;-- Esquina inferior izquierda (21, 0)
    ld b, 24 - 21
    ld c, 33 - 0
    call LOCATE

    ld a, 'A'
    rst $10

    ;-- Esquina inferior derecha (21, 31)
    ld b, 24 - 21
    ld c, 33 - 31
    call LOCATE

    ld a, 'A'
    rst $10


    ;-- Terminar
    ;-- (bucle infinito)
inf: jr inf

    end $8000
```

El resultado es el mismo que antes

#### CLS

Vamos a probar la rutina de CLS de la ROM. Lo que hace es eliminar todos los caracteres que haya y poner los atributos que hay almacenados en la variable del sistema `ATTR_S`

```asm
;-----------------------------------------------------------------------------
;-- Ejemmplo de borrado de la pantalla llamando a la rutina ROM CLS
;-----------------------------------------------------------------------------

;------------------------------------
;--- VARIABLES DEL SISTEMA
;------------------------------------

;-- Atributos permanentes del sistema. Es lo que se usa cuando se llama 
;-- a CLS
;-- Formato:  Flash, Bright, paper (3-bits), ink (3-bits)
ATTR_S: EQU $5C8D

;-------------------------------------------------
;-- Rutina de CLS
;-- Altera el valor de los registros AF, BC, DE Y HL
;----------------------------------------------------
CLS: EQU $0DAF


    org $8000

    ;-- Establecer los atributos permanentes
    ld a, $0e      ;-- Paper=1 (azul) ink = 6 (amarillo?)
    ld hl, ATTR_S
    ld (hl), a 

    ;-- Borrar la pantalla
    CALL CLS

    ;-- Terminar
    ret

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/10-hello-world.png)

### Hola mundo final

```asm
;-----------------------------------------------------------------------------
;-- Hola mundo final: Se cambia el color de la pantalla y se imprime
;-- un mensaje en la parte central
;-----------------------------------------------------------------------------

    ;--- Puerto a escribir para cambiar el color
    ;--- del borde
BORDER: EQU $FE


;------------------------------------
;--- VARIABLES DEL SISTEMA
;------------------------------------

;-- Atributos permanentes del sistema. Es lo que se usa cuando se llama 
;-- a CLS
;-- Formato:  Flash, Bright, paper (3-bits), ink (3-bits)
ATTR_S: EQU $5C8D

;-- Atributos de las impresiones actuales
ATTR_T: EQU $5C8F


;-------------------------------------------------------------
;-- RUTINAS DE LA MEMORIA ROM
;-------------------------------------------------------------

;-------------------------------------------------
;-- Rutina de CLS
;-- Altera el valor de los registros AF, BC, DE Y HL
;----------------------------------------------------
CLS: EQU $0DAF

;-------------------------------------------------------
;-- LOCATE: Posicionar el cursor (x,y)
;--
;-- ENTRADA: 
;--    B : Coordenada y
;-     C : Coordenada X
;--
;--  Esquina superior izquierda: (y=24, x=33)
;--  Esquina superior derecha: (y=24, x=2)
;--  Esquina inferior izquierda (y=3, x=33)
;--  Esquina inferior derecha: (y=3, x=2)
;-------------------------------------------------------
LOCATE: EQU $0DD9



    org $8000

    ;--- Cambiar el borde a color azul
    ld a, 1
    out (BORDER), a

    ;-- Establecer atributos del sistema y actuales
    ld a, $0e
    ld hl, ATTR_T
    ld (hl), a

    ld hl, ATTR_S
    ld (hl), a

    ;-- Limpiar la pantalla
    CALL CLS

    ;-- Situarse en (10, 2)
    ld b, 24 - 10
    ld c, 33 - 2
    call LOCATE

    ;-- Imprimir el mensaje en la pantalla
    ld hl, msg

bucle:
    ld a, (hl)    ;-- Leer caracter
    or a          ;-- Comprobar si a = 0
    jr z, fin     ;-- Si es 0, terminar

    ;--Imprimir caracter
    rst $10

    ;-- Apuntar al siguiente
    inc hl

    ;-- Repetir
    jr bucle

fin:

    ;-- Terminar
inf: jr inf

msg: defm "Hola ensamblador zx Spectrum", $00


    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/11-hello-world.png)

### Experimentos

Antes de seguir con los siguientes capítulos del libo voy a hacer algunos experimentos por mi cuenta... El primero va a ser rellenar la memoria de vídeo... para ver las diferentes secciones

* **01-fill.asm**
```asm
;-----------------------------------------------------------------------------
;-- Rellenar toda la memoria de video con unos para encender todos
;-- los pixeles
;-----------------------------------------------------------------------------

;-- Puerto para el borde
BORDER: EQU $FE

    org $8000

    ;--- Poner el borde amarillo
    ld a, 6
    out (BORDER), a

    ld hl, $4000   ;-- Apuntar a la memoria de video

bucle:
    ;-- Activar los 8 pixeles
    ld a, $ff
    ld (hl), a

    ;-- Condicion de terminacion
    ld a, h
    cp $57
    jr nz, next

    ;-- Comprobar si l=0xFF
    ld a, l
    cp $FF
    jr z, fin 

next:
    ;-- Incrementar la direccion
    inc hl

    ;-- Hacer una pausa para ver cómo se rellena
    ;-- la pantalla
    call wait

    ;-- Repetir
    jr bucle

fin:
    jr fin

;-------------------------------
;-- Realizar un pausa
;--------------------------------
wait:
    ld a,$ff
loop:
    dec a
    nop
    jr nz, loop
    ret


    end $8000
```
Se ha añadido una rutina de pausa para ver el relleno

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/11-test.gif)

* **02-two-lines.asm**

En este ejemplo se dibujan dos lineas horizontales,uno justo debajo de la otra. Para ello hay que sumar 0x100 a la dirección de HL

```asm
;----------------------------------------------------------------------------
;-- Programa para dibujar dos líneas horizontales, una debajo de la otra
;----------------------------------------------------------------------------

;-- Puerto para el borde
BORDER: EQU $FE

    org $8000

    ;--- Cambiar color del fondo
    ld a, 6
    out (BORDER), a

    ;-- Puntero a la memoria de video
    ld hl, $4000

    ;-- Numero de lineas horizontales a dibujar
    ;-- Entre 1 y 8
    ld b,2
    
loop:
    call lineah

    ;-- Incrementar en 0x100 (256 bytes)
    ;-- Ahí empieza la linea justo debajo
    inc h

    ;-- Una linea menos
    dec b
    jr nz, loop 

    ret


;------------------------------------------------------------
;-- LINEAH: Pintar una linea horizontal
;--
;-- ENTRADAS:
;--   * HL: Puntero a la memoria de video
;-- MODIFICA:
;--   * Registros AF, B
;------------------------------------------------------------
lineah:
    ;-- Guardar direccion inicial
    push hl

    ;-- Guardar bc
    push bc

    ;-- Numero de bytes para completar una linea horizontal 
    ld b, $20

lineah_loop:
    ld a, $ff
    ld (hl), a

    ;-- Pausa para ver la linea dibujarse
    halt

    ;-- Apuntar a la siguiente posicion
    inc hl

    ;-- Decrementar contador de bytes
    dec b

    ld a, b
    or a

    jr nz, lineah_loop

    ;-- Recuperar bc
    pop bc

    ;-- Recuperar direccion inicial
    pop hl

    ;-- Retornar
    ret

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/12-test.png)

## 2023-07-02

En paralelo con el libro del zx-spectrum, voy a leer y practicar con los ejemplos que vienen en el libro "**Lenguaje Máquina avanzado para zx spectrum**", de David Webb

### Webb: Direccionamiento de pantalla

La pantalla del espectrum está formada por celdas de 8x8. En total hay 24 verticales y 32 horizontales (24x32 celdas)
Por el término línea nos referimos a la coordenada y de la celda (0-23). Y por el término `Scanline` a las 24x8 sublíneas que componen las celdas. Cada celda tiene 8 Scanlines

Una de las claves para pintar en cualquier posición es calcular la dirección de la memoria de vídeo a partir de las coordenadas en pantalla. Para ello necesitamos saber cómo avanzar desde una scanline a la siguiente, y a la inversa. Esta operación NO ES TRIVIAL en el Spectrum, ya que la relación NO ES LINEAL

* Dirección memoria vídeo: 0x4000 - 0x5FFF. En total 6KB (de pixeles, más 2Kb para los atributos)

La pantalla está dividida en 3 `tercios`. Cada tercio tiene 8 líneas (64 scanlines), y ocupa 2KB (0x800)

| Tercio | Direccion | Dir binaria |
|--------|-----------|-------------|
|  0     | 0x4000    | 0100 0000 0000 0000 |
|  1     | 0x4800    | 0100 1000 0000 0000 |
|  2     | 0x5000    | 0101 0000 0000 0000 |

Analizando las direcciones en binario vemos que todos los tercios comienzan por `010` (bits 15,14 y 13). Los bits 12 y 11 son los que indican el Tercio en el que estamos

| Bit 15,14,13 | Bit 12,11 |
|-----------|-----------|
| 101       | TT        |
| Valor fijo| Tercio    |

Para ir fijando ideas voy a hacer programas de pruebas. En este programa se ha creado la rutina `dir_tercio` que devuelve la dirección de memoria correspondiente al comienzo de cada tercio. El programa dibuja las scanlines iniciales de los tercios 0, 1 y 2

* **03-tercios.asm**

```asm
;----------------------------------------------------------------------------
;-- Dibujar la primera scanline de cada tercio
;----------------------------------------------------------------------------

;--- Puerto para establecer el color del Borde
BORDER: EQU $FE


    org $8000

    ;--- Poner borde amarillo
    ld a, 6
    out (BORDER), a

    ;-- Dibujar la scanline inicial del primer tercio
    ld a,0  ;-- Tercio: 0
    call dir_tercio
    call lineah

    ;-- Dibujar scanline incial del segundo tercio
    ld a,1
    call dir_tercio
    call lineah

    ;-- Dibujar scanline inicial del tercer tercio
    ld a,2
    call dir_tercio
    call lineah

    ret

;------------------------------------------------------------
;-- DIR_TERCIO: Obtener la direccion de memoria de un tercio
;--
;-- ENTRADA:
;--   * A: Numero de tercio (0-2)
;-- DEVUELVE:
;--   * HL: Direccion de memoria
;------------------------------------------------------------
dir_tercio:
    ;-- Desplazar A 3 bits a la izquierda, para colocar el tercio
    add a,a  ; A = 2*A (Desplazamiento de 1 bit a la izquierda)
    add a,a
    add a,a

    ;-- Añadir a A los 3 bits de mayor peso correspondientes
    ;-- a la direccion de la memoria de video (010)
    ld b,a
    ld a, $40
    or b   

    ;-- Meter en HL la direccion de video
    ld h,a
    ld l,0

    ret

;------------------------------------------------------------
;-- LINEAH: Pintar una linea horizontal
;--
;-- ENTRADAS:
;--   * HL: Puntero a la memoria de video
;-- MODIFICA:
;--   * Registros AF, B
;------------------------------------------------------------
lineah:
    ;-- Guardar direccion inicial
    push hl

    ;-- Guardar bc
    push bc

    ;-- Numero de bytes para completar una linea horizontal 
    ld b, $20

lineah_loop:
    ld a, $ff
    ld (hl), a

    ;-- Pausa para ver la linea dibujarse
    halt

    ;-- Apuntar a la siguiente posicion
    inc hl

    ;-- Decrementar contador de bytes
    dec b

    ld a, b
    or a

    jr nz, lineah_loop

    ;-- Recuperar bc
    pop bc

    ;-- Recuperar direccion inicial
    pop hl

    ;-- Retornar
    ret


    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/13-test-tercios.png)

Se aprecian perfectamente los 3 tercios. Con esta rutina ya se puede obtener la dirección base de cada tercio, y trabajar de manera independiente con ellos. 

Ahora lo siguiente es obtener la dirección base (o el offset) correspondiente al número de línea del tercio actual. Vamos a suponer que estamos en el tercio inicial (0). Como hay 32 celdas (0x20), si sumamos 0x20 pasamos a la siguiente línea. Pero OJO! La linea siguiente está 8 scanlines por debajo de la actual

Necesitamos una rutina para obtener el offset a partir del número de linea. El siguiente programa dibuja lineas horizontales en el comienzo de las líneas indicadas del primer tercio

El numero de linea está codificado en la palabra de memoria en los bits 7,6 y 5:

| Bit 7,6,5 | Bit 4,3,2,1,0 |
|-----------|-----------|
| LLL       | CCCCC     |
| Numero linea| Columna |

Es decir, que dentro del tercio actual, el byte bajo de HL contiene el numero de linea, desplazado 5 bits a la izquierda. Por tanto el cálculo que hay que hacer es desplazar L 5 bits a la izquierda

* **04-tercio-linea.asm**

```asm
;-------------------------------------------------------------
;-- Dibujar las lineas indicadas dentro del tercio actual
;-------------------------------------------------------------

;--- Puerto para establecer el color del Borde
BORDER: EQU $FE


    org $8000

    ;--- Poner borde amarillo
    ld a, 6
    out (BORDER), a

    ;-- Dibujar lineas de separacion entre los tercios, para
    ;-- comprobar que las lineas siguientes estan ok
    call split_tercios

    ;-- HL: Obtener la direccion del tercio en cuestion
    ld a,0  ;-- Tercio: 0
    call dir_tercio

    ;-- Pintar en diferentes lineas    

    ;-- Indicar linea a pintar (0-7)
    ld a,1
    call offset_linea
    call lineah

    ld a,7
    call offset_linea
    call lineah

    ld a,2
    call offset_linea
    call lineah
    ret

;---------------------------------------------------------
;-- Dibujar las 3 lineas de separacion de los tercios 
;---------------------------------------------------------
split_tercios:

    ;--- Linea de tercio 0
    ld a,0
    call dir_tercio
    call lineah

    ;-- Linea de tercio 1
    ld a,1
    call dir_tercio
    call lineah

    ;-- Linea de tercio 2
    ld a,2
    call dir_tercio
    call lineah

    ret

;------------------------------------------------------------
;-- OFFSET_LINEA: Obtener la nueva direccion correspondiente 
;-- a la linea indicada en el tercio actual
;--
;-- ENTRADAS:
;--   HL: Direccion base del tercio actual
;--   A: Linea a dibujar (0-7)
;--
;-- SALIDA:
;--   HL: Nueva direccion de la memoria de video
;------------------------------------------------------------
offset_linea:

    ;-- Hay que desplazarlo 5 bits a la izquierda
    add a,a
    add a,a
    add a,a
    add a,a
    add a,a

    ;-- Esto es el nuevo byte bajo de HL
    ld l,a

    ret

;------------------------------------------------------------
;-- DIR_TERCIO: Obtener la direccion de memoria de un tercio
;--
;-- ENTRADA:
;--   * A: Numero de tercio (0-2)
;-- DEVUELVE:
;--   * HL: Direccion de memoria
;------------------------------------------------------------
dir_tercio:
    ;-- Desplazar A 3 bits a la izquierda, para colocar el tercio
    add a,a  ; A = 2*A (Desplazamiento de 1 bit a la izquierda)
    add a,a
    add a,a

    ;-- Añadir a A los 3 bits de mayor peso correspondientes
    ;-- a la direccion de la memoria de video (010)
    ld b,a
    ld a, $40
    or b   

    ;-- Meter en HL la direccion de video
    ld h,a
    ld l,0

    ret

;------------------------------------------------------------
;-- LINEAH: Pintar una linea horizontal
;--
;-- ENTRADAS:
;--   * HL: Puntero a la memoria de video
;-- MODIFICA:
;--   * Registros AF, B
;------------------------------------------------------------
lineah:
    ;-- Guardar direccion inicial
    push hl

    ;-- Guardar bc
    push bc

    ;-- Numero de bytes para completar una linea horizontal 
    ld b, $20

lineah_loop:
    ld a, $ff
    ld (hl), a

    ;-- Pausa para ver la linea dibujarse
    halt

    ;-- Apuntar a la siguiente posicion
    inc hl

    ;-- Decrementar contador de bytes
    dec b

    ld a, b
    or a

    jr nz, lineah_loop

    ;-- Recuperar bc
    pop bc

    ;-- Recuperar direccion inicial
    pop hl

    ;-- Retornar
    ret


    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/14-test-tercios-lineas.png)

Para poder acceder a las scanlines independientemente nos queda el último paso. En total hay 8 scanlines (3 bits) dentro de cada fila, pero por la disposicion extraña que tienen, estos 3 bits de scanlines están codificados en los bits 8,9 y 10. Por ello, el formato completo de la dirección es el siguiente:

| Bit 15,14,13 | Bit 12,11 | Bit 10,9,8 | Bit 7,6,5 | Bit 4,3,2,1,0 |
|--------------|-----------|------------|-----------|---------------|
| 101          | TT        | SSS        | LLL       | CCCCC         |
| Valor fijo   | Tercio    | Scanline   | Linea     | Columna       |

Hay que hacer una rutina que establezca en HL el valor del scanline actual, dejando lo demás intacto
La operación no es muy coplicada. Basta con poner a 0 los 3 bits de menor peso de H, y hacer un or con el numero de scanline

En este ejemplo dibujamos 3 scanlines consecutivas correspondientes a la linea 1 del tercio 0

* ***05-tercio-linea-scanline.asm***

```asm
;-------------------------------------------------------------
;-- Dibujar las lineas indicadas dentro del tercio actual
;-------------------------------------------------------------

;--- Puerto para establecer el color del Borde
BORDER: EQU $FE


    org $8000

    ;--- Poner borde amarillo
    ld a, 6
    out (BORDER), a

    ;-- Dibujar lineas de separacion entre los tercios, para
    ;-- comprobar que las lineas siguientes estan ok
    call split_tercios

    ;-- HL: Obtener la direccion del tercio en cuestion
    ld a,0  ;-- Tercio: 0
    call dir_tercio

    ;-- Pintar en diferentes lineas    

    ;-- Indicar linea a pintar (0-7)
    ld a,1
    call offset_linea
    call lineah   ;-- Se pinta el primer scanline (0)

    ;-- Pintar varios scanlines consecutivos

    ;-- Establecer la scanline a pintar
    ld a,1  ;-- Scanline 1
    call offset_scanline
    call lineah

    ld a,2 ;-- Scanline 2
    call offset_scanline
    call lineah

    ret

;---------------------------------------------------------
;-- Dibujar las 3 lineas de separacion de los tercios 
;---------------------------------------------------------
split_tercios:

    ;--- Linea de tercio 0
    ld a,0
    call dir_tercio
    call lineah

    ;-- Linea de tercio 1
    ld a,1
    call dir_tercio
    call lineah

    ;-- Linea de tercio 2
    ld a,2
    call dir_tercio
    call lineah

    ret

;-------------------------------------------------------------
;-- OFFSET_SCANLINE: Obtener la nueva direccion correspondiente
;-   al scanline indicado de la linea actual en el tercio actual
;--
;-- ENTRADAS:
;--   HL: Direccion base del tercio actual
;--   A: Scanline a dibujar
;--
;-- SALIDAS:
;--   HL: Nueva direccion de la memoria de video
;----------------------------------------------------------------
offset_scanline:

    ;-- El scanline lo metemos en b para no perderlo
    ld b,a

    ;-- Borrar los 3 bits de menor peso de H (SSS)
    ;-- El resultado en A
    ld a,$f8
    and h

    ;-- Añadir el scanline a A
    or b

    ;-- Llevarlo a H
    ld h,a

    ret

;------------------------------------------------------------
;-- OFFSET_LINEA: Obtener la nueva direccion correspondiente 
;-- a la linea indicada en el tercio actual
;--
;-- ENTRADAS:
;--   HL: Direccion base del tercio actual
;--   A: Linea a dibujar (0-7)
;--
;-- SALIDA:
;--   HL: Nueva direccion de la memoria de video
;------------------------------------------------------------
offset_linea:

    ;-- Hay que desplazarlo 5 bits a la izquierda
    add a,a
    add a,a
    add a,a
    add a,a
    add a,a

    ;-- Esto es el nuevo byte bajo de HL
    ld l,a

    ret

;------------------------------------------------------------
;-- DIR_TERCIO: Obtener la direccion de memoria de un tercio
;--
;-- ENTRADA:
;--   * A: Numero de tercio (0-2)
;-- DEVUELVE:
;--   * HL: Direccion de memoria
;------------------------------------------------------------
dir_tercio:
    ;-- Desplazar A 3 bits a la izquierda, para colocar el tercio
    add a,a  ; A = 2*A (Desplazamiento de 1 bit a la izquierda)
    add a,a
    add a,a

    ;-- Añadir a A los 3 bits de mayor peso correspondientes
    ;-- a la direccion de la memoria de video (010)
    ld b,a
    ld a, $40
    or b   

    ;-- Meter en HL la direccion de video
    ld h,a
    ld l,0

    ret

;------------------------------------------------------------
;-- LINEAH: Pintar una linea horizontal
;--
;-- ENTRADAS:
;--   * HL: Puntero a la memoria de video
;-- MODIFICA:
;--   * Registros AF, B
;------------------------------------------------------------
lineah:
    ;-- Guardar direccion inicial
    push hl

    ;-- Guardar bc
    push bc

    ;-- Numero de bytes para completar una linea horizontal 
    ld b, $20

lineah_loop:
    ld a, $ff
    ld (hl), a

    ;-- Pausa para ver la linea dibujarse
    halt

    ;-- Apuntar a la siguiente posicion
    inc hl

    ;-- Decrementar contador de bytes
    dec b

    ld a, b
    or a

    jr nz, lineah_loop

    ;-- Recuperar bc
    pop bc

    ;-- Recuperar direccion inicial
    pop hl

    ;-- Retornar
    ret


    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/15-test-tercios-lineas-scanlines.png)

Para dejar esta parte ya coprendida, voy a reorganizar las rutinas para trabajar de manera aislada con cada uno de los campos. Estas rutinas no están optimizadas. Se parte de una dirección en HL válida (ya inicializada) y se pueden establecer de manera independiente los diferentes campos:

* C: Posicion horizontal de la Celda (columna): 0 - 31
* L: Linea de la Celda: 0 - 23
* S: Scanline dentro de la liena actual (0-7
* T: Tercio (0-2)

Mediante llamadas a diferentes rutinas se establecen de forma independiente estos campos

* **set_tercio(A)**: Establer el tercio actual
* **set_fila(A)**: Establcer la fila dentor del tercio actual
* **set_scanline(A)**: Establecer la scanline dentro de la fila y tercio actual
* **set_col(A)**: Establecer la columna

Este es el programa de ejemplo:
* ***06-video-set-subr.asm***

```asm
;----------------------------------------------------------------------------
;-- Subrutinas para acceso a las diferentes zonas de la memoria de video
;-- Se parte siempre de una dirección ya inicializada en HL 
;-- (por ejemplo HL = 0x4000)
;----------------------------------------------------------------------------

;--- Puerto para establecer el color del Borde
BORDER: EQU $FE


    org $8000

    ;-- Poner el borde amarillo
    ld a, 6
    out (BORDER), a

    ;-- HL Apunta a la memoria de video
    ld hl, $4000

    ;-- Establecer tercio 2
    ld a, 2
    call set_tercio

    ;-- Pintar
    ld a,$FF
    ld (hl), a

    ;-- Establecer linea 1
    ld a,1
    call set_linea

    ;-- Pintar
    ld a,$FF
    ld (hl), a

    ;- Establecer el scanline 1
    ld a,1
    call set_scanline

    ;-- Pintar
    ld a,$FF
    ld (hl), a

    ;-- Establecer la columna 1
    ld a,1
    call set_col

    ;-- Pintar
    ld a,$FF
    ld (hl), a


    ret



;------------------------------------------------------------
;-- set_tercio: Establecer el tercio a usar
;--
;-- ENTRADA:
;--   * A: Numero de tercio (0-2)
;--   * HL: Direccion de video (cualquiera valida)
;-- DEVUELVE:
;--   * HL: Direccion de memoria
;--
;-- Esta funcion SOLO cambia el campo del tercio, dejando el resto
;-- de los componentes de HL como estaban (scanline, linea, col...)
;-- PPPT TSSS LLLC CCCC
;--
;------------------------------------------------------------
set_tercio:
    ;-- Desplazar A 3 bits a la izquierda, para colocar el tercio
    add a,a  ; A = 2*A (Desplazamiento de 1 bit a la izquierda)
    add a,a
    add a,a

    ;-- B: Numero de tercio ya colocado en su posicion
    ld b, a

    ;-- Dejar en A lo que hay en H pero con los bits T a 0
    ld a,$E7  ;-- Mascara para poner a 0 los bits T de HL
    and h     ;-- A= PPP0 0SSS

    ;-- Añadir a A el numero de tercio
    or b

    ;-- Actualizar la direccion de video
    ;-- L se queda como esta
    ;-- H tiene los nuevos bits de T
    ld h,a

    ret

;------------------------------------------------------------
;-- set_linea: Establecer a linea a usar
;--
;-- ENTRADA:
;--   * A: Numero de linea (0-7)
;--   * HL: Direccion de video (cualquiera valida)
;-- DEVUELVE:
;--   * HL: Direccion de memoria
;--
;-- Esta funcion SOLO cambia el campo de la liena, dejando el resto
;-- de los componentes de HL como estaban (tercio,scanline, col...)
;-- PPPT TSSS LLLC CCCC
;--
;------------------------------------------------------------
set_linea:

    ;-- Hay que desplazarlo 5 bits a la izquierda
    add a,a
    add a,a
    add a,a
    add a,a
    add a,a

    ;-- Esto es el nuevo byte bajo de HL
    ld l,a

    ret


;------------------------------------------------------------
;-- set_scanline: Establecer el scanline a usar
;--
;-- ENTRADA:
;--   * A: Numero de scanline (0-7)
;--   * HL: Direccion de video (cualquiera valida)
;-- DEVUELVE:
;--   * HL: Direccion de memoria
;--
;-- Esta funcion SOLO cambia el campo del scanline, dejando el resto
;-- de los componentes de HL como estaban (tercio,linea, col...)
;-- PPPT TSSS LLLC CCCC
;--
;------------------------------------------------------------
set_scanline:

    ;-- El scanline lo metemos en b para no perderlo
    ld b,a

    ;-- Borrar los 3 bits de menor peso de H (SSS)
    ;-- El resultado en A
    ld a,$f8
    and h

    ;-- Añadir el scanline a A
    or b

    ;-- Llevarlo a H
    ld h,a

    ret

;------------------------------------------------------------
;-- set_col: Establecer la columna a usar
;--
;-- ENTRADA:
;--   * A: Numero de columna (0-31)
;--   * HL: Direccion de video (cualquiera valida)
;-- DEVUELVE:
;--   * HL: Direccion de memoria
;--
;-- Esta funcion SOLO cambia el campo de la columna, dejando el resto
;-- de los componentes de HL como estaban (tercio,linea, scanline...)
;-- PPPT TSSS LLLC CCCC
;--
;------------------------------------------------------------
set_col:

    ;-- Guardar la columna en b
    ld b,a

    ;-- Poner en A lo que hay en L con los bits C a 0
    ld a, $E0  ;-- Mascara
    and l

    ;-- Añadir el campo de la columna (que esta en b)
    or b

    ;-- Llevar el resultado a l
    ld l, a

    ret

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/16-test-video-subr.png)

Este programa ha pintado 4 elementos, cada uno en una zona

#### Rutina DF-LOC

Ya tengo mis rutina hechas, pero ahora voy a estudiar las creadas por David Webb. La primera es `DF-LOC` que devuelve la dirección de la memoria de video correspondiente a una LINEA y una COLUMNA, donde LINEA va entre 0-23 y COLUMNA 0-31

Si esta dirección se almacena en la variable del sistema 0x5C84, esa será la siguiente posicion usada por la rutina de impresión. Y sería un equivalente a un PRINT AT. Esta variable la llama `DF_CC`

* ***07-DF-LOC.asm***

```asm
;----------------------------------------------------------------------------
;-- Prueba de la subrutina DF-LOC
;----------------------------------------------------------------------------

;--- Puerto para establecer el color del Borde
BORDER: EQU $FE


    org $8000

    ;-- Poner el borde amarillo
    ld a, 6
    out (BORDER), a

    ;-- Print AT 0,0
    ld b, 0  ;-- B = Linea
    ld c, 0  ;-- C = columna
    call DF_LOC

    ;-- Pintar
    ld a,$FF
    ld (hl), a

    ;-- Print AT 1,1
    ld b, 1
    ld c, 1
    call DF_LOC

    ;-- Pintar
    ld a,$FF
    ld (hl), a

    ;-- Print at 21,31
    ld b,21
    ld c,31
    call DF_LOC

    ;-- Pintar
    ld a,$FF
    ld (hl), a


    ret


;---------------------------------------------------------------------------
;- DF_LOC: Devolver la memoria de video asociada a la posicon (LNEA,COL)
;-
;-- ENTRADAS:
;--    * B = Linea (0-23)
;--    * C = Col (0 - 31)
;--
;-- SALIDA:
;--    * HL: Direccion de video
;--
;-- Formato de la direccion de video:
;-- 010T TSSS LLLC CCCC
;--
;-- El tercio se toma como parte de la linea para trabajar en el rango 0-21 
;-- Así la linea es TTLLL (5-bits). Está formada por dos campos
;---------------------------------------------------------------------------
DF_LOC:

    ld a,b    ;-- A = Linea (000T TLLL)
    and $f8   ;-- Poner a 0 los bits L (dejando solo los T)
              ;-- A = 000T T000
    add a,$40 ;-- A = 0100 0000 --> 010T T000
    ;-- H completado: Contiene valor corrector y el Tercio establecido (TT)
    ld h, a   ;-- H = 010T T000

    ;-- Establecer la parte baja en reg L (LLLC CCCC)
    ld a,b    ;-- A = linea (000T TLLL)
    and $7    ;-- A = 000T TLLL
              ;--     0000 0111
              ;-- A = 0000 0LLL  (Nos quedamos con la linea)
    rrca      ;-- A = L000 00LL
    rrca      ;-- A = LL00 000L
    rrca      ;-- A = LLL0 0000 (Tenemos LLL bien posicionado)

    ;-- Añadir el campo de la columna (que esta en C)
    add a,c

    ;-- Actualizar L
    ld l,a

    ;-- HL contiene la direccion
    ret

    end $8000
```
![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/17-test-DF-LOC.png)

#### Rutina CLS-DF

La siguiente es una rutina para borrar la pantalla. Deja los atributos como están, simplemente se ponen todos los pixeles a 0. Lo que se hace es copiar un '0' a un bloque de x bytes a partir de la dirección 0x4000 usando la instrucción `ldir`

Como cada tercio son 2K (0x800), Podemos sólo borrar los tercios indicados

| Tercio | Dir    | Tamaño |
|--------|--------|--------|
|  0     | 0x4000 | 0x800  |
|  1     | 0x4800 | 0x800  |
|  2     | 0x5000 | 0x800  |

Así, para borrar todos los tercios el tamaño a usar es 0x800 + 0x800 + 0x800 = 0x1800 (6Kb)

* ***08-CLS-DF.asm***

```asm
;----------------------------------------------------------------------------
;-- Prueba de la subrutina CLS-DF
;----------------------------------------------------------------------------

;--- Puerto para establecer el color del Borde
BORDER: EQU $FE


    org $8000

    ;-- Poner el borde amarillo
    ld a, 6
    out (BORDER), a

    ;-- Borrar todos los tercios
    call CLS_DF

    ;-- No retornamos para que se vea la pantalla limpia
inf:
    jr inf


;---------------------------------------------------------------------------
;- CLS_DF: Borrar la pantalla
;---------------------------------------------------------------------------
CLS_DF:

    ld hl, $4000   ;-- Puntero al comienzo memoria video

    ;-- Indicar cuantos bytes por encima hay que rellenar
    ;-- Queremos llegar hasta la dir $57FF ($4000 + 17FF)
    ld bc, $17FF
    ;-- Byte a usar de relleno: 0
    ;-- Se podria usar: LD (HL), 0 PERO como L es 0, es más rápido
    ;-- (y ocupa menos) esta instruccion LD (HL),L
    ld (hl), l

    ;-- En DE ponemos la direccion destino para copiar de ($4000)
    ;-- a ($4001)
    ld d,h
    ld e,1

    ;-- La instrucción ldir repite esta operación BC veces
    ;-- (Incrementa DE y HL, y decrementa BC hasta que llega a 0)
    ldir 

    ;-- Terminar
    ret

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/18-test-CLS-LOC.png)  

#### Bala

En este ejemplo se practica lo aprendido: aniación de una bala

* **09-bullet.asm**

```asm
;----------------------------------------------------------------------------
;-- Animación de una bala...
;----------------------------------------------------------------------------

;--- Puerto para establecer el color del Borde
BORDER: EQU $FE


    org $8000

    ;-- Poner el borde amarillo
    ld a, 6
    out (BORDER), a

init:
    ;-- Posicion inicial
    ld b, 10  ;-- B = Linea
    ld c, 0  ;-- C = columna
    call DF_LOC

    ;-- Print AT
    ld a, $FF
    ld (hl), a

    halt

loop:

    ;-- Guardar posicion actual
    ld de, pos_old
    ld a,l
    ld (de), a

    ;-- Obtener la nueva posicion
    inc c

     ;-- Si la bala ha llegado al final se termina
    ld a,c
    cp 32
    jr z, fin

    ;-- Imprimir la bala en la nueva posicion
    call DF_LOC
    ld a, $FF
    ld (hl), a
    push hl

    ;-- Borrar la bala de la posicion anterior
    ld de, pos_old
    ld a, (de)
    ld l,a
    xor a       ;-- Escribir un 0
    ld (hl), a

    ;-- Recuperar posicion actual
    pop hl
   
    ;-- Mini-pausa
    halt
    halt

   jr loop
    

fin:
   
    ;-- Borrar la bala de la posicion anterior
    ld de, pos_old
    ld a, (de)
    ld l,a
    xor a       ;-- Escribir un 0
    ld (hl), a

    ;-- Hacer una pausa mayor
    ld b,$40
loop2:
    halt
    dec b
    jr nz, loop2

    ;-- Repetir
    jr init

;-- Guardar la posicion antigua 
pos_old: defb 0
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/19-test-bullet.gif)

#### Debug

He estado probando las opciones de depuración que vienen en el apéndice 2. Son interesantes, aunque cuesta un poco acostumbrarse a ellas

#### ATTLOC

Rutina para obtener la dirección de la memoria de atributos (2K) asociada a una posicion. La dirección de los atributos empieza en la dirección `0x5800`

* **11-ATTLOC.asm**

```asm
;----------------------------------------------------------------------------
;-- Ejemplo de uso de la rutina ATTLOC
;-- Cambio de atributos de varias localizaciones
;----------------------------------------------------------------------------

;--- Puerto para establecer el color del Borde
BORDER: EQU $FE

    org $8000

    ;-- Poner el borde amarillo
    ld a, 6
    out (BORDER), a

    ;-- Establecer ATTR(0,0)
    ld b,0  ;-- Linea
    ld c,0  ;-- Col
    call ATTLOC

    ;-- Fijar el atributo
    ;-- Fondo azul, tinta blanca
    ld a, $0F
    ld (hl),a

    ;-- Establecer ATTR(1,1)
    ld b,1  ;-- Linea
    ld c,1  ;-- Col
    call ATTLOC

    ;-- Fijar el atributo
    ;-- Fondo azul, tinta blanca
    ld a, $0F
    ld (hl),a

    ;-- Establecer ATTR(21,31)
    ld b,21  ;-- Linea
    ld c,31  ;-- Col
    call ATTLOC

    ;-- Fijar el atributo
    ;-- Fondo azul, tinta blanca
    ld a, $0F
    ld (hl),a


    ret

;---------------------------------------------------------------------------
;- ATTLOC: Devolver la memoria de video de atributos asociada a la
;-         posicion (LINEA, COL)
;-
;-- ENTRADAS:
;--    * B = Linea (0-23)
;--    * C = Col (0 - 31)
;--
;-- SALIDA:
;--    * HL: Direccion de video de atributos
;--
;---------------------------------------------------------------------------
ATTLOC:

    ld a,b   ;-- A = Linea (000TTLLL)

    ;-- Obtener los bits asociados al tercio
    sra a      ;-- A = 0000TTLL
    sra a      ;-- A = 00000TTL
    sra a      ;-- A = 000000TT

    ;-- Añadir comienzo de memoria de atributos (0x5800)
    add a,$58  ;-- 58  01011000
               ;-- A = 010110TT

    ;-- Ya tenemos H listo
    ld h,a 

    ;-- Leer la linea de nuevo
    ld a,b   ;-- A = 000TTLLL

    ;-- Aislar el campo LLL
    and $7   ;   7 = 00000111
             ;   A = 00000LLL

    ;-- Colocar LLL en los bits e mayor peso
    rrca     ;   A = L00000LL
    rrca     ;   A = LL00000L
    rrca     ;   A = LLL00000

    ;-- Añadir la columna
    add a,c  ;   A = LLLCCCCC

    ;-- Ya tenemos L listo
    ld l,a

    ;-- Terminar
    ret

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/19-test-ATTLOCC.png)

#### DF-ATT

* **12-DF-ATT.asm**

Esta rutina convierte de la dirección de memoria de video a la de atributos

```asm
;----------------------------------------------------------------------------
;-- Ejemplo de uso de la rutina DF-ATT
;----------------------------------------------------------------------------

;--- Puerto para establecer el color del Borde
BORDER: EQU $FE

    org $8000

    ;-- Poner el borde amarillo
    ld a, 6
    out (BORDER), a

    ;-- Escribir un caracter en una posicion cualquiera
    ld hl, $4034
    ld a, $aa
    ld (hl), a

    ;-- Cambiar los atributos de ese caracter
    call DF_ATT  ;-- Obtener direccion de los atributos
    ld a, $11
    ld (de), a   ;-- Establecer atributos para el caracter

    ret

;---------------------------------------------------------------------------
;- DF-ATT: Convertir la dirección de video a dirección de attributos
;-         
;-- ENTRADAS:
;--    * HL = Direccion de memoria de video
;--
;-- SALIDA:
;--    * DE: Direccion de memoria de atributos
;---------------------------------------------------------------------------
DF_ATT:
    ;-- Aislar el tercio
    ld a,h    ;--  A = 010TTSSS
    rrca      ;--  A = S010TTSS
    rrca      ;--  A = SS010TTS
    rrca      ;--  A = SSS010TT
    and 3     ;--  3 = 00000011
              ;--  A = 000000TT

    ;-- Añadir el prefijo de la direccion de los atributos
    or $58    ;-- 58 = 01011000
              ;--  A = 010110TT

    ;-- Devolver la direccion en DE
    ld d,a 
    ld e,l
    
    ;-- Terminar
    ret


    end $8000
```
![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/20-test-DF-ATT.png)

#### ATT-DF

* **13-ATT-DFF.asm**

```asm
;----------------------------------------------------------------------------
;-- Ejemplo de uso de la rutina ATT-DF
;----------------------------------------------------------------------------

;--- Puerto para establecer el color del Borde
BORDER: EQU $FE

    org $8000

    ;-- Poner el borde amarillo
    ld a, 6
    out (BORDER), a

    ;-- Establecer los atributos de una posicion aleatoria
    ld hl, $5904
    ld a, $11
    ld (hl),a

    ;-- Escribir un valor en esa posicion de video
    call ATT_DF  ;-- Obtener direccion corresponiente en el video
    ld a, $55    
    ld (de), a   ;-- Escribir un patron de pixeles

    ret

;---------------------------------------------------------------------------
;- ATT-DF: Convertir la dirección de atributos a video
;-         
;-- ENTRADAS:
;--    * HL = Direccion de memoria de atributos
;--
;-- SALIDA:
;--    * DE: Direccion de memoria de video
;---------------------------------------------------------------------------
ATT_DF:
    ld a, h    ;--  A = 010TTSSS
    and 3      ;--  3 = 00000011
               ;--  A = 000000SS
    rlca       ;--  A = 00000SS0
    rlca       ;--  A = 0000SS00
    rlca       ;--  A = 000SS000
    or $40     ;-- 40 = 01000000
               ;--  A = 010SS000
    ;-- Meter la direccion de video en DE
    ld d,a
    ld e,l
    
    ;-- Terminar
    ret


    end $8000

```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/21-test-ATT-DF.png)

#### LOCATE

```asm
;----------------------------------------------------------------------------
;-- Ejemplo de uso de la rutina LOCATE
;----------------------------------------------------------------------------

;--- Puerto para establecer el color del Borde
BORDER: EQU $FE

    org $8000

    ;-- Poner el borde amarillo
    ld a, 6
    out (BORDER), a

    ;-- Establecer posicion
    ;-- LOCATE(10,15)
    ld b, 10   ;-- Linea
    ld c, 15   ;-- Col
    call LOCATE

    ;-- Atributos
    ld a, $32  ;-- Color rojo, fondo amarillo
    ld (de), a

    ;-- Imprimir un patron
    ld a, $55
    ld (hl), a
 
    ret


;-------------------------------------------------------------------
;-- VARIABLES DEL SISTEMA
;-------------------------------------------------------------------
;-- DFCC: Contiene la direccion de donde imprimir el siguiente 
;--       caracter
;-------------------------------------------------------------------
DFCC: EQU  $5C84

;---------------------------------------------------------------------------
;-- LOCATE: Devolver la localizacion de una celda (LINEA, COL)
;--         la almacena en DFCC, devuelve la dir. de sus atributos
;--         y los atributos 
;-         
;-- ENTRADAS:
;--    * B: Linea (0-21)
;--    * C: Col (0-31)
;--
;-- SALIDA:
;--    * HL: Direccion memoria video
;--    * DE: Direccion de los atributos
;--    * A: Attributos ATTR(B,C)
;---------------------------------------------------------------------------
LOCATE:
    ld a,b   ;  A = 000TTLLL (Linea)

    ;-- Aislar el tercio (TT)
    and $18  ; 18 = 00011000
             ;  A = 000TT000

    ;-- Establecer H para apuntar a la memoria video
    ld h, a
    set 6, h ;  H = 010TT000

    ;-- Establecer D para apuntar a memoria atributos
    rrca     ;  A = 0000TT00
    rrca     ;  A = 00000TT0
    rrca     ;  A = 000000TT
    or $58   ; 58 = 01011000
             ;  A = 010110TT
    ld d,a

    ld a, b   ;  A = 000TTLLL (Linea)
    and 7     ;  7 = 00000111
              ;  A = 00000LLL
    rrca      ;  A = L00000LL
    rrca      ;  A = LL00000L
    rrca      ;  A = LLL00000
    add a,c   ;  A = LLLCCCCC

    ;-- HL Listo
    ld l,a

    ;-- DE Listo
    ld e,a 

    ;-- A = Atributos
    ld a, (de)

    ;-- Guardar HL en variable sistema
    ld (DFCC), hl
    
    ;-- Terminar
    ret


    end $8000

```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/22-test-LOCATE.png)

#### CLSATT

* **15-CLSATT.asm**

```asm
;----------------------------------------------------------------------------
;-- Ejemplo de uso de la rutina CLSATT
;----------------------------------------------------------------------------

;--- Puerto para establecer el color del Borde
BORDER: EQU $FE

    org $8000

    ;-- Poner el borde amarillo
    ld a, 6
    out (BORDER), a

    ;-- Cambiar los atributos de toda la pantalla
    ;-- b3 = 1011 0011
    ;--      FBPP PIII  Flash=on, bright=off, paper=amarillo, ink=magenta
    ld a, $33
    call CLSATT
 
    ret


;---------------------------------------------------------------------------
;-- CLSATT: Borrar la memoria de atributos escribiendo un valor
;-         
;-- ENTRADAS:
;--    * A: Atributo de pantalla (FBPPPIII) F=Flash, B=Bright, P=paper, I=Ink
;---------------------------------------------------------------------------
CLSATT:
    ;-- Direccion de memoria de atributos
    ld hl, $5800

    ;-- Tamaño de la memoria de atributos
    ld bc, $2ff

    ld (hl), a   ;-- Establecer atributo en la posicion actual
    ld d, h      ;-- de = $5801
    ld e, 1
    ldir 
    
    ;-- Terminar
    ret


    end $8000

```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/23-test-CLSATT.png)

#### CLS

* ***16-CLS.asm***

```asm
;----------------------------------------------------------------------------
;-- Ejemplo de uso de la rutina CLS
;----------------------------------------------------------------------------

;--- Puerto para establecer el color del Borde
BORDER: EQU $FE

    org $8000

    ;-- Poner el borde amarillo
    ld a, 6
    out (BORDER), a

    ;-- Cambiar los atributos de toda la pantalla
    ;-- b3 = 1011 0011
    ;--      FBPP PIII  Flash=on, bright=off, paper=amarillo, ink=magenta
    ld a, $33
    call CLS
 
 inf:
    jr inf


;---------------------------------------------------------------------------
;-- CLS: Borrar la pantalla y establecer los atributos
;--      Combinacion de CLSATT y CLS-DF
;-         
;-- ENTRADAS:
;--    * A: Atributo de pantalla (FBPPPIII) F=Flash, B=Bright, P=paper, I=Ink
;---------------------------------------------------------------------------
CLS:
    ;-- Borrar memoria de video
    ld hl, $4000  ;-- Direccion base de la memoria de video
    ld bc, $1800  ;-- Tamaño de la memoria de video
    ld (hl), l    ;-- Escribir 0 en memoria video
    ld d, h       ;-- de = $4001
    ld e, 1       
    ldir

    ;-- Establecer los atributos
    ld (hl), a
    ld bc, $2ff   ;-- Tamaño memoria atributos
    ldir 

    ;-- Terminar
    ret
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/24-test-CLS.png)

### Webb: Desarrollo de una rutina de impresión

En este capítulo del libro de David Webb se desarrolla una nueva rutina de impresión de caracteres, que es mucho más rápida que la llamada al sistema `rst 10h`

El proceso está dividido en tres etapas:

* **Etapa 1**: Obtener la dirección de los datos del caracter
* **Etapa 2**: Copiar estos datos a la celda indicada
* **Etapa 3**: Establecer los atributos de la celda

Los atributos de los colores se definen así:  Verde, Rojo, Azul

| Color   | Verde | Rojo | Azul | Valor |
|---------|-------|------|------|-------|
| Negro   |   0   |   0  |  0   |  0    |
| Azul    |   0   |   0  |  1   |  1    |
| Rojo    |   0   |   1  |  0   |  2    |
| Magenta |   0   |   1  |  1   |  3    |
| Verde   |   1   |   0  |  0   |  4    |
| Cyan    |   1   |   0  |  1   |  5    |
| Amarillo|   1   |   1  |  0   |  6    |
| Blanco  |   1   |   1  |  1   |  7    |

#### PRINT1

* **17-PRINT1.asm**

```asm
;----------------------------------------------------------------------------
;-- Ejemplo de uso de la rutina PRINT1
;----------------------------------------------------------------------------

;--- Puerto para establecer el color del Borde
BORDER: EQU $FE

    org $8000

    ;-- Poner el borde amarillo
    ld a, 6
    out (BORDER), a

    ;-- Imprimir todos los caracteres disponibles
    ;-- Desde el $20 hasta el $7F
    ld c, $20
loop:

    ;-- Imprimir caracter actual
    ld a,c
    call PRINT1  ;-- print1 conserva registro c

    ;-- Siguiente caracter a imprimir
    inc c

    ;-- Si es $80, hemos terminado
    ld a,c
    cp $80
    jr nz,loop

    ret

;----------------------------------------------------------------------------
;-- VARIABLES
;----------------------------------------------------------------------------

;-- Direccion base de la memoria de caracteres
BASE: DEFW  $3C00
DFCC: DEFW  $4000  ;-- Direccion actual del cursor
ATT:  DEFB  $39    ;-- Attributos por defecto: papel blanco, tinta negra
MASK: DEFB  $0     ;-- Mascara de atributos

;---------------------------------------------------------------------------
;-- PRINT1: Imprimir un caracter en la posicion actual
;-         
;-- ENTRADAS:
;--    * A: Caracter a imprimir
;---------------------------------------------------------------------------
PRINT1:

    ld l, a   ;-- L = Caracter a imprimir
    ld h, 0   ;-- H = 0

    ;-- Multiplicar por 8 el caracter
    ;-- Cada caracter esta formado por 8 bytes
              ;-- HL = HL = 0000 0000 CCCC CCCC
    add hl,hl ;-- HL = 2*HL. Desplazar un bit a la izquierda
              ;-- HL = 0000 000C CCCC CCC0
    add hl,hl ;-- HL = 0000 00CC CCCC CC00
    add hl,hl ;-- HL = 0000 0CCC CCCC C000

    ;-- Obtener direccion del caracter: Base + car * 8
    ;-- DE = Direccion base de los caracteres
    ld DE, (BASE)
    add hl, de    ;-- HL: Direccion del caracter

    ;-- DE= Direccion de la memoria de video donde colocar el caracter
    ld DE, (DFCC)

    ;-- Imprimir el caracter fila por fila
    ld B, 8    ;-- Numero de bytes (8 bytes por caracter)
next_row:
    ld a, (HL) ;-- Leer byte del caracter
    ld (de), a ;-- Escribir byte en memoria de video
    inc hl
    inc d      ;-- Apuntar a la siguiente scanline en la meoria de video
    djnz next_row

    ;-- DE= Direccion del atributo
    ld a, d    ;--  A = 010TTSSS
    rrca       ;--  A = S010TTSS
    rrca       ;--  A = SS010TTS
    rrca       ;--  A = SSS010TT
    dec a      ;--  ?
    and 3      ;--  3 = 00000011
               ;--  A = 000000TT
    or $58     ;-- 58 = 01011000
               ;--  A = 010110TT
    ld d,a
    ld hl,(ATT) ;-- H=Mascara, L=Atributo

    ;-- Leer anterior atributo
    ld a, (de)

    ;-- Construir el nuevo atributo
    xor l
    and h
    xor l

    ;-- Reemplazar atributo
    ld (de), a

    ;- Poner en DFCC la siguiente posicion de impresion
    ld HL, DFCC
    inc (HL)
    ret nz
    inc HL
    ld a, (hl)
    add a,8
    ld (hl),a
    ret

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/25-test-PRINT1.png)

Esta rutina es muy interesante porque la podemos usar para imprimir caracteres definidos por el usuario

## 2023-07-03

Antes de seguir con el libro de Juan Antonio, voy a hacer más experimentos sencillos de pintado de sprites, al estilo del nivel 1 del curso de Fran Gallego. Lo dejé documentado en este enlace: https://github.com/Obijuan/DEZ80/wiki/DEZ80:-Nivel-1

### Reto 1: Pinta un pixel en pantalla

Los pixeles se pintan de 8 en 8 accediendo a la memoria de vídeo, que comienza en posición 0x4000. Si escribimos en esa dirección, los bits a 1 se visualizan y los bits a 0 no. Por eso, para mostrar el primer pixel, el de la posición 0,0 hay que escribir el valor 0x80 en 0x4000

El color del pixel es NEGRO porque son los atributos por defecto

* **18-reto1-pixel-negro.asm**

```asm
;--------------------------------------------
;-- Reto 1: Pixel negro en posicion (0,0)
;--------------------------------------------

    org $8000

    ;-- Poner borde amarillo para ver bien la posicion del pixel
    ;-- (y comprobar que está en 0,0)
    ld a, 6
    out ($FE), a

    ;-- Escribir valor 0x80 en direccion 0x4000
    ld a,$80
    ld ($4000),a

    ;-- Bucle infinito
inf:
    jr inf

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/26-test-reto-1.png)

Si aumentamos el area vemos que efectivamente está en la posición 0,0

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/27-test-reto-1.png)

### Reto 1-2: Pinta un pixel negro en (1,0)

Si queremos pintar un pixel en la posición siguiente, la dirección de memoria es la misma: En la dirección 0x4000 se guarda un paquete con los 8 primeros píxeles. Para mostrar el pixel del a posicion x=1, hay que guardar el valor 0x40. En binario es: `01000000`. Es decir, sólo es segundo pixel, comenzando por la izquierda, estará encendido. El resto apagados

* **19-reto-1-2-pixel-negro.asm**

```asm
;--------------------------------------------
;-- Reto 1: Pixel negro en posicion (1,0)
;--------------------------------------------

    org $8000

    ;-- Poner borde amarillo para ver bien la posicion del pixel
    ;-- (y comprobar que está en 0,0)
    ld a, 6
    out ($FE), a

    ;-- Escribir valor 0x40 en direccion 0x4000
    ld a,$40
    ld ($4000),a

    ;-- Bucle infinito
inf:
    jr inf

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/28-test-reto-1-2.png)

En la imagen ampliada comprobamos que efectivamente el pixel está encendido en la posición siguiente a la 0 (la del anterior reto)

### Reto 1-3: Pinta un pixel rojo en (7,0)

En este reto hay que resolver dos cosas... por un lado hay que pintar un pixel negro en la posición 7. Dentro de la posición de memoria 0x4000 hay 8 pixeles, uno por bit. El número 0x80 se corresponde con el pixel de la izquierda (posicion 0). El número 0x40 con el pixel de la posición 1... y así sucesivamente hasta llegar al valor 0x01 que se corresponde con el pixel de la posición 7

Por tanto, hay que escribir el valor 0x01 en la direción 0x4000. Esto nos dibuja un pixel negro

El siguiente paso es modificar sus atributos que se encuentra en una dirección diferente: 0x5800. Ahí tendremos que escribir el atributo que tiene el papel blanco y la tinta roja: 00111010: el número 0x3a

* **20-reto-1-3-pixel-rojo.asm**

```asm
;--------------------------------------------
;-- Reto 1-3: Pixel rojo en posicion (7,0)
;--------------------------------------------

    org $8000

    ;-- Poner borde amarillo para ver bien la posicion del pixel
    ;-- (y comprobar que está en 0,0)
    ld a, 6
    out ($FE), a

    ;-- Escribir valor 0x01 en direccion 0x4000
    ld a,$01
    ld ($4000),a

    ;-- Cambiar sus atributos al color rojo
    ;-- Papel: blanco (111)
    ;-- Tinta: roja (002)
    ;-- Valor atributo: 00111010 = $40
    ;-- Direccion memoria atributos: $5800
    ld a, $3a
    ld ($5800), a

    ;-- Bucle infinito
inf:
    jr inf

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/29-test-reto-1-3.png)

### Reto 1-4: Pinta cuatro pixeles rojos en (1,0), (3,0), (5,0) y (7,0)

Como la posición x de todos los píxeles es menor a 8, están todos en el mismo bloque situado en la dirección 0x4000. Por tanto, los 4 píxeles se pintan todos a la vez escribiendo este valor binario: 01010101 (es decir, el valor 0x55)

Además hay que escribir el valor 0x3a para establecer el atributo de color rojo (sobre fondo blanco)

* **21-Reto-1-4-pixels-x1-3-5-7-rojo.asm**

```asm
;---------------------------------------------------------------------
;-- Reto 1-4: Pintar 4 pixeles rojos en (1,0), (3,0), (5,0) y (7,0)
;---------------------------------------------------------------------

    org $8000

    ;-- Poner borde amarillo para ver bien la posicion del pixel
    ;-- (y comprobar que está en 0,0)
    ld a, 6
    out ($FE), a

    ;-- Escribir valor 0x55 en direccion 0x4000
    ld a,$55
    ld ($4000),a

    ;-- Cambiar sus atributos al color rojo
    ;-- Papel: blanco (111)
    ;-- Tinta: roja (002)
    ;-- Valor atributo: 00111010 = $40
    ;-- Direccion memoria atributos: $5800
    ld a, $3a
    ld ($5800), a

    ;-- Bucle infinito
inf:
    jr inf

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/30-test-reto-1-4.png)

### Reto 1-5: Linea horizontal de 16 pixeles

* **Reto**: Dibujar una línea de 16 pixeles de anchura, que vaya desde la posicion (0,0) hasta (15,0). La primera mitad de color rojo y la otra mitad amarilla (dejar el fondo azul)

Una linea de 8 pixeles consecuivos se corresponde con el valor binario: 11111111, es decir, $FF. Este valor hay que escribirlo en la dirección 0x4000 y en 0x5800 sus atributos correspondientes

Para pintar en los pixeles que están a la derecha hay que hacerlo en la posición de memoria siguiente: 0x4001 y sus atributos en 0x5801

* **22-Reto-1-5-linea-16.asm**

```asm
;---------------------------------------------------------------------
;-- Reto 1-5: Pintar linea horizontal de 16 pixeles y dos colores
;--   (rojo y amarillo)
;---------------------------------------------------------------------

    org $8000

    ;-- Poner borde azul
    ld a, 1
    out ($FE), a

    ;-- Dibujar primer mitad de la linea (8 bits)
    ld a,$ff
    ld ($4000),a

    ;-- Dibujar segunda mita de la linea (8 bits)
    ld ($4001),a

    ;-- Primer segmento rojo (sobre fondo azul)
    ld a, $0a
    ld ($5800), a

    ;-- Segundo segmento amarillo (fondo azul)
    ld a, $0E
    ld ($5801), a

    ;-- Bucle infinito
inf:
    jr inf

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/31-test-reto-1-5.png)

Este código se puede hacer más compacto escribiendo los valores de dos en dos. Usamos el regitro hl para escribir de un solo golpe los dos bytes consecutivos

```asm
;---------------------------------------------------------------------
;-- Reto 1-5: Pintar linea horizontal de 16 pixeles y dos colores
;--   (rojo y amarillo)
;---------------------------------------------------------------------

    org $8000

    ;-- Poner borde azul
    ld a, 1
    out ($FE), a

    ;-- Dibujar las dos mitadas. L=bits de 0x4000. H=bits de 0x4001
    ld hl,$ffff
    ld ($4000),hl

    ;-- Almacenar los dos atributos de un golpe
    ;-- L->Atributo de la primera mitad: Rojo sobre fondo azul
    ;-- H->Atributo de la segunda mitad: Amarillo sobre fondo azul
    ld hl, $0e0a
    ld ($5800), hl

    ;-- Bucle infinito
inf:
    jr inf

    end $8000
```

### Reto 1-6: Lineas rojas en izquierda, centro y derecha

* **Reto**: Pintar 3 líneas de 8 bits en las posiciones de caracteres (0,0), (15,0) y (31,0)

El objetivo es comprener cómo se codifican las coordenadas x en las direcciones de la memoria de vídeo
* **24-reto-1-6-tres-lineas.asm**

```asm
;---------------------------------------------------------------------------
;-- Reto 1-6: Pintar tres líneas de 8 bits en las posiciones (de caracteres)
;--     (0,0), (15, 0) y (31,0)
;---------------------------------------------------------------------------

    org $8000

    ;-- Poner borde negro
    ld a, 0
    out ($FE), a

    ;-- Linea de la izquierda (0,0)
    ld a,$FF
    ld ($4000),a

    ;-- Linea central (15,0)
    ;-- La dirección es 0x4000 + F
    ld ($400F),a

    ;-- Linea de la derecha (31,0)
    ;-- La direccion es 0x4000 + 0x1F
    ld ($401F),a

    ;-- Atributos
    ld a,$3a
    ld ($5800), a  ;-- Linea izquierda
    ld ($580F),a   ;-- Linea central
    ld ($581F), a  ;-- Linea derecha

    ;-- Bucle infinito
inf:
    jr inf

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/32-test-reto-1-6.png)

### Reto 1-7: Lineas rojas debajo de B, H y o

* **Reto**: Pintar 3 líneas rojas de 8 bits en la línea 2, debajo de los caracteres B, H y o

Las líneas se encuentran en las posiciones de caracteres siguientes (x,y):  (0,2), (7,2) y (15,2)

La codificacion de la línea está en el byte bajo de la dirección de memoria, en los 3 bits de mayor peso: LLLCCCCC

* **25-reto-1-7-tres-lineas-B-H_o.asm**

```asm
;---------------------------------------------------------------------------
;-- Reto 1-7: Pintar 3 líneas rojas de 8 bits en la línea 2, debajo de los
;--           caracteres B, H y o
;---------------------------------------------------------------------------

    org $8000

    ;-- Poner borde negro
    ld a, 0
    out ($FE), a

    ;-- Linea debajo de B: (0,2)
    ;-- LLLCCCCC = 010 00000 (Y=2, x=0)
    ld a, $FF
    ld ($4040),a

    ;-- Linea debajo de H: (7,2)
    ;-- LLLCCCCC = 010 00111 = 0100 0111 = 47
    ld ($4047),a

    ;-- Linea debajo de o: (15,2)
    ;-- LLLCCCCC = 010 01111 = 0100 1111 = 4F
    ld ($404F),a

    ;-- Atributos
    ld a,$3a
    ld ($5840), a  ;-- Linea B
    ld ($5847), a  ;-- Linea H
    ld ($584F), a  ;-- Linea o

    ;-- Bucle infinito
inf:
    jr inf

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/33-test-reto-1-7.png)

### Reto 1-8: Lineas rojas encima de B, H y o (linea 1)

Es igual que el reto anterior, pero posicionando las líneas en la fila 1 (en vez de la 2)

* **26-reto-1-8-tres-lineas-B-H-o.asm**

```asm
;---------------------------------------------------------------------------
;-- Reto 1-8: Pintar 3 líneas rojas de 8 bits en la línea 2, encima de los
;--           caracteres B, H y o
;---------------------------------------------------------------------------

    org $8000

    ;-- Poner borde negro
    ld a, 0
    out ($FE), a

    ;-- Linea encima de B: (0,1)
    ;-- LLLCCCCC = 001 00000 (Y=1, x=0)
    ld a, $FF
    ld ($4020),a

    ;-- Linea encima de H: (7,1)
    ;-- LLLCCCCC = 001 00111 = 0010 0111 = 27
    ld ($4027),a

    ;-- Linea encima de o: (15,1)
    ;-- LLLCCCCC = 001 01111 = 0010 1111 = 2F
    ld ($402F),a

    ;-- Atributos
    ld a,$3a
    ld ($5820), a  ;-- Linea B
    ld ($5827), a  ;-- Linea H
    ld ($582F), a  ;-- Linea o

    ;-- Bucle infinito
inf:
    jr inf

    end $8000
```
![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/34-test-reto-1-8.png)

Hay que observar cómo las letras B, H y o ahora se ponen de color rojo. Esto es debido a que los atributos son comunes para todos los píxeles de cada celda de 8x8

### Reto 1-9: Linea roja vertical de 4 pixeles en posicion (x=7, y=0)

Cuando estamos dentro de una línea (hay 21 líneas...) la altura se controla con el scanline. El byte alto tiene el formato 010TTSSS. Como estamos en el primer tercio, TT=00. Los cuatro píxeles de altura se encuentran en los scanlines SSS=000, 001, 010 y 011. Eso nos da los valores para el byte alto de 40, 41, 42 y 43. El byte bajo es siempre 00

* **27-reto-1-9-linea-vertical-4.asm**

```asm
;---------------------------------------------------------------------------
;-- Reto 1-9: Pintar una línea vertical de 4 pixeles
;---------------------------------------------------------------------------

    org $8000

    ;-- Poner borde negro
    ld a, 0
    out ($FE), a

    ;-- La linea la ponemos en la posicion (7,0), para que se vea mejor
    ld a,$01
    ld ($4000),a  ;-- Primer pixel

    ;--- Segundo pixel: (7,1)
    ;--- Byte bajo: LLLCCCCC = 00000000 = 00
    ;--- Byte alto: 010TTSSS = 01000001 = 41
    ld ($4100), a 

    ;--- Tercer pixel: (7,2)
    ;-- Mismo byte bajo: 00
    ;-- Byte alto: 01000010 = 42
    ld ($4200), a

    ;-- Cuarto pixel: (7,3)
    ;-- Mismo byte bajo: 00
    ;-- Byte alto: 01000011 = 42
    ld ($4300), a

    ;-- Atributos
    ld a,$3a
    ld ($5800), a  

    ;-- Bucle infinito
inf:
    jr inf

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/35-test-reto-1-9.png)

### Reto 1-10: Bandera cyan-amarilla de 8x4

En este reto se dibuja el primer sprite... muy simple

* **28-reto-1-10-bandera.asm**

```asm
;---------------------------------------------------------------------------
;-- Reto 1-10: Bandera cyan-amarilla, de 8x4
;---------------------------------------------------------------------------

    org $8000

    ;-- El sprite a dibujar ocupa 4bits de la primera celda, con atributos
    ;-- de tinta cyan y fondo blanco y 4 bits de la segunda celda, con
    ;-- atributos de tinta amarilla y fondo blanco
    ;-- Este es el sprite en blanco y negro:
    ;--
    ;-- Celda 0   Celda 1
    ;--
    ;-- 00001111  11110000  = 0F F0
    ;-- 00001111  11110000  = 0F F0
    ;-- 00001111  11110000  = 0F F0
    ;-- 00001111  11110000  = 0F F0

    ;-- El byte bajo de las direcciones (LLLCCCCC) es 00 ya que es la primera
    ;-- linea (0) y columnas 0 y 1
    ;-- El byte alto es: 01000SSS, con scanlines de 000,001,010,011
    ;-- Direcciones:
    ;--   $4000 $4001
    ;--   $4100 $4101
    ;--   $4200 $4200
    ;--   $4300 $4300
    ld hl, $F00F
    ld ($4000), hl
    ld ($4100), hl
    ld ($4200), hl
    ld ($4300), hl
    
    ;-- Atributos. Parte cyan
    ;-- 00 111 101 = 0011 1101 = 3D

    ;-- Atributos. Parte amarilla
    ;-- 00 111 110 = 0011 1110 = 3E
    ld hl,$3e3d
    ld ($5800), hl

    ;-- Bucle infinito
inf:
    jr inf

    end $8000
```
![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/36-test-reto-1-10.png)

### Reto 1-11: sprite 8x8 en posicion (0,0)

Llega el momento de hacer el primer sprite. Comenzamos por uno pequeño de 8x8. Para dibujarlo podemos usar inkscape, activando el snap a las guías:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/images/sprite-cocoball.png)

Los valores que definen este sprite son:

* 01111100 = 7C
* 10000010 = 82
* 10101010 = AA
* 10101010 = AA
* 10000010 = 82
* 10000010 = 82
* 01111100 = 7C
* 00000000 = 00

Esta es la otra versión, similar pero con relleno:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/images/sprite-cocoball2.png)

Valores:

* 0111 1100 = 7C
* 1111 1110 = FE
* 1101 0110 = D6
* 1101 0110 = D6
* 1111 1110 = FE
* 1111 1110 = FE
* 0111 1100 = 7C
* 0000 0000 = 00

* **29-Reto-1-11-sprite-cocoball-2.asm**

```asm
;---------------------------------------------------------------------------
;-- Reto 1-10: Bandera cyan-amarilla, de 8x4
;---------------------------------------------------------------------------

;-- Sprite: Cocoball-1
;--
;-- 01111100 = 7C
;-- 10000010 = 82
;-- 10101010 = AA
;-- 10101010 = AA
;-- 10000010 = 82
;-- 10000010 = 82
;-- 01111100 = 7C
;-- 00000000 = 00

;-- Sprite: Cocoball-2
;--
;-- 0111 1100 = 7C
;-- 1111 1110 = FE
;-- 1101 0110 = D6
;-- 1101 0110 = D6
;-- 1111 1110 = FE
;-- 1111 1110 = FE
;-- 0111 1100 = 7C
;-- 0000 0000 = 00

    org $8000

    
    ;--- Dibujar el Sprite en la posicion (0,0)
    ld a, $7C
    ld ($4000), a
    ld a, $82
    ld ($4100), a
    ld a, $AA
    ld ($4200), a
    ld ($4300), a
    ld a, $82
    ld ($4400), a
    ld ($4500), a
    ld a,$7C
    ld ($4600), a
    ld a,$00
    ld ($4700), a

    ;-- Dibujar otro Sprite (cocoball-2) en la posicion (2,0)
    ld a, $7C
    ld ($4002), a
    ld a, $FE
    ld ($4102), a
    ld a, $D6
    ld ($4202), a
    ld ($4302), a
    ld a, $FE
    ld ($4402), a
    ld ($4502), a
    ld a,$7C
    ld ($4602), a
    ld a,$00
    ld ($4702), a
    
    ;-- Atributos. Fondo blanco, color azul
    ;-- 00 111 001 = 0011 1001 = 39
    ld a, $39
    ld ($5800),a
    ld ($5802),a 

    ;-- Bucle infinito
inf:
    jr inf

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/37-test-reto-1-11.png) 

### Reto 1-12: sprite 8x8: Dado, en posicion (x=10, y=15)

En este reto se trata de hacer el mismo sprite del curso [DEZ80](https://github.com/Obijuan/DEZ80/wiki/DEZ80:-Nivel-1#actividad-4-dibujar-un-dado) del profesor Fran Gallego, pero para el Spectrum. Esta es la imagen:

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/Nivel-01/Video-10-1.P11/act-4-2.png)

Se puede implementar de varias formas, pero voy a usar la tinta para el cuerpo del dado y el fondo para los puntos del número 5. Tinta amarilla y papel rojo

En realidad, est dado es de 8x7. Para poder usar 2 colores hay que rellenar todo el fondo, por lo que añadimos una línea más en la parte inferior

* **30-reto-1-12-dado.asm**

```asm
;---------------------------------------------------------------------------
;-- Reto 1-12: Sprite de un dado, con el numero 5 (de 8x8), en posicion 10,15
;---------------------------------------------------------------------------

;-- Sprite: Dado, 5
;--
;-- 11111111 = FF
;-- 10011001 = 99
;-- 11111111 = FF
;-- 11100111 = E7
;-- 11111111 = FF
;-- 10011001 = 99
;-- 11111111 = FF
;-- 11111111 = FF
;--
;-- Atributos: fondo rojo (010). Tinta amarilla (110)
;-- 00 010 110 = 0001 0110 = 16
;-- 
;-- Dir atributos:  5800 + LLLLLCCCCC
;--    Linea 10: 01010 01111 -> 01 0100 1111 = 14F
;--    Col 15:
;--    Dir: 5800 + 14F = 594F

;-- Posicion 10,15:
;--   Linea: 10 --> 01010 (TTLLL) T=01, LLL=010
;--   Colu 15 --->  CCCCC = 01111
;--   Byte bajo: LLLCCCCC = 01001111 = 0100 1111 = 4F
;--   Byte alto: 010TTSSS = 01001000 = 0100 1000 = 48
;--   Direcciones: 4800, 4900, 4A00, 4B00, 4C00, 4D00, 4E00, 4F00

    org $8000

    
    ;--- Dibujar el Sprite
    ld a, $FF
    ld ($484F), a
    ld a, $99
    ld ($494F), a
    ld a, $FF
    ld ($4A4F), a
    ld a, $E7
    ld ($4B4F), a
    ld a, $FF
    ld ($4C4F), a
    ld a, $99
    ld ($4D4F), a
    ld a,$FF
    ld ($4E4F), a
    ld ($4F4F), a
    
    ;-- Atributos
    ld a, $16
    ld ($594F),a 

    ;-- Bucle infinito
inf:
    jr inf

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/38-test-reto-1-12.png)

### Reto 1-13: sprite 16x16 en posicion (x=10, y=15)

Como último reto vamos a hacer un sprite de 16x16 (4 celdas) situado en la posicion x=10, y=15. El sprite a hacer es el mismo que utilizamos en el curso DEZ80: Un bit '1' corriendo hacia la derecha, pero adaptado a los colores del spectrum

![](https://github.com/Obijuan/DEZ80/raw/main/Wiki/Nivel-01/Video-11-1.P12/desafio-2.png)

Este es el sprite 16x16:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/40-test-reto-1-13.png)

* **31-retro-1-13-sprinte-16x16.asm**

```asm
;---------------------------------------------------------------------------
;-- Reto 1-13: Sprite 16x16 en posicion 10,15
;---------------------------------------------------------------------------

;-- 00000000 = 00  ;-- 00000000 = 00  
;-- 00000000 = 00  ;-- 01110000 = 70
;-- 00000000 = 00  ;-- 11110000 = F0
;-- 00000001 = 01  ;-- 11110000 = F0
;-- 00000011 = 03  ;-- 10110000 = B0
;-- 00000111 = 07  ;-- 00110000 = 30
;-- 00000010 = 02  ;-- 00110000 = 30
;-- 01100000 = 60  ;-- 00110000 = 30


;-- 00011000 = 18  00110000 = 30
;-- 00000000 = 00  00110000 = 30
;-- 01111000 = 78  00110000 = 30
;-- 00000000 = 00  01001000 = 48
;-- 00011000 = 18  01000100 = 44
;-- 01100001 = 61  10000100 = 84
;-- 00000001 = 01  00000110 = 06
;-- 00000000 = 00  00000000 = 00


;-- Atributos: fondo rojo (010). Tinta amarilla (110)
;-- 00 010 110 = 0001 0110 = 16
;-- 
;-- Dir atributos:  5800 + LLLLLCCCCC
;--    Linea 10: 01010 01111 -> 01 0100 1111 = 14F
;--    Col 15:
;--    Dir: 5800 + 14F = 594F

;-- Posicion 10,15:
;--   Linea: 10 --> 01010 (TTLLL) T=01, LLL=010
;--   Colu 15 --->  CCCCC = 01111
;--   Byte bajo: LLLCCCCC = 01001111 = 0100 1111 = 4F
;--   Byte alto: 010TTSSS = 01001000 = 0100 1000 = 48
;--   Direcciones: 484F, 494F, 4A4F, 4B4F, 4C4F, 4D4F, 4E4F, 4F4F

;-- Posicion: 11,15
;--  Linea: 11 --> 01011 (TTLLL) T=01, LLL=011
;--  Col 15 ---> CCCCC = 01111
;--  Byte bajo: LLLCCCCC = 01101111 = 0110 1111 = 6F
;--  Byte alto: 010TTSSS = 01001000 = 0100 1000 = 48

    org $8000

    
    ;--- Dibujar el Sprite
    ;--- 
    ld hl, $0000
    ld ($484F), hl
    ld hl, $7000
    ld ($494F), hl
    ld hl, $F000
    ld ($4A4F), hl
    ld hl, $F001
    ld ($4B4F), hl
    ld hl, $B003
    ld ($4C4F), hl
    ld hl, $3007
    ld ($4D4F), hl
    ld hl,$3002
    ld ($4E4F), hl
    ld hl,$3060
    ld ($4F4F), hl

    ;--- 
    ld hl, $3018
    ld ($486F), hl
    ld hl, $3000
    ld ($496F), hl
    ld hl, $3078
    ld ($4A6F), hl
    ld hl, $4800
    ld ($4B6F), hl
    ld hl, $4418
    ld ($4C6F), hl
    ld hl, $8461
    ld ($4D6F), hl
    ld hl,$0601
    ld ($4E6F), hl
    ld hl,$0000
    ld ($4F6F), hl
    
;-- 00011000 = 18  00110000 = 30
;-- 00000000 = 00  00110000 = 30
;-- 01111000 = 78  00110000 = 30
;-- 00000000 = 00  01001000 = 48
;-- 00011000 = 18  01000100 = 44
;-- 01100001 = 61  10000100 = 84
;-- 00000001 = 01  00000110 = 06
;-- 00000000 = 00  00000000 = 00

    ;-- Atributos
    ld hl, $3939
    ld ($594F),hl 
    ld ($596F),hl

    ;-- Bucle infinito
inf:
    jr inf

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/39-test-reto-1-13.png)

## 2023-07-04

### DEZ80: Animaciones

Antes de proseguir con el siguiente capítulo del libro de Juan Antonio, voy a seguir haciendo experimentos por mi cuenta. Ahora que ya tengo claro cómo calcular las direcciones de memoria (a pelo) asociadas a la posición de una celda, voy a empezar a hacer animaciones pixel a pixel...

* [Enlace al nivel 2 del DEZ80](https://github.com/Obijuan/DEZ80/wiki/DEZ80:-Nivel-2#v%C3%ADdeo-2p01-introducci%C3%B3n-al-nivel-2)

#### Reto 2.1: Animar un pixel

El reto consiste en animar un pixel rojo que se debe mover 4 posiciones en la primera celda. Posiciones (0,0), (1,0), (2,0) y (3,0) y luego volver a comenzar

Para hacer las esperas utilizamos la instrucción `halt` que hace que la cpu se pare hasta que llegue la siguiente instrucción. En el ZX spectrum se produce una interrupción periódica cada 20ms, cada vez que el raster llega al final de la pantalla (y tenemos un tiempo para refrescar la memoria de video antes de que se empiece a dibujar el frame)

La dirección de memoria de video a utilizar es siempre la 0x4000, y lo que tenemos que hacer es escribir los siguientes valores: 0x80, 0x40, 0x20 y 0x10, uno por frame. Esto se repite indefinidamente

* **32-Reto-2-1-pixel-x4.asm**

```asm
;---------------------------------------------------------------------------
;-- Reto 2-1: Animacion de un pixel a lo largo de 4 posiciones
;---------------------------------------------------------------------------

    org $8000


    ;-- Esperar a que el frame actual termine
    halt

    ;-- Fijar los atributos de la primera celda
    ;-- Fondo: blanco, tinta: roja
    ld a, $3a
    ld ($5800),a

bucle:

    ;-- Pixel en posicion (0,0)
    ld a, $80
    ld ($4000), a
    call wait_100ms

    ;-- Pixel en posicion (1,0)
    ld a, $40
    ld ($4000), a
    call wait_100ms

    ;-- Pixel en posicion (2,0)
    ld a, $20
    ld ($4000), a
    call wait_100ms

    ;-- Pixel en posicion (3,0)
    ld a, $10
    ld ($4000), a
    call wait_100ms

    ;-- Repetir
    jr bucle

;---------------------------------------------------------------------------------
;-- Wait 100ms
;--
;--  Se espera a que lleguen 5 frames. Cada frame llega a los 20ms, por lo que
;--  se hace una espera de unos 100ms
;---------------------------------------------------------------------------------
wait_100ms:

    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    ret 

    end $8000
```

Si sólo se utiliza una instrucción `halt`, el movimiento del pixel es muy rápido, y como sólo se mueve por 4 posiciones es mejor ralentizarlo llamando varias veces a halt. He creado una rutina que ejecuta 5 halts, generando una pausa de unos 100ms aproximadamente.

Esta es la animación del pixel

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/32-reto-2-1-pixel-x4.gif)

#### Reto 2.2: Animar un pixel (8 posiciones)

El reto es casi el mismo, pero moviendo el pixel por las 8 posiciones de la primera celda. En vez de escribir 8 valores diferentes, vamos a partir del valor 0x80 y lo rotamos hacia la derecha usando la instrucción `rrca`

El código es ahora mucho más compacto

* **33-Reto-2-2-pixel-x8.asm**

```asm
;---------------------------------------------------------------------------
;-- Reto 2-2: Animacion de un pixel a lo largo de 8 posiciones
;---------------------------------------------------------------------------

    org $8000


    ;-- Esperar a que el frame actual termine
    halt

    ;-- Fijar los atributos de la primera celda
    ;-- Fondo: blanco, tinta: roja
    ld a, $3a
    ld ($5800),a

    ;-- Valor inicial: 0x80
    ld a, $80

bucle:

    ;-- Mostrar pixel en posicion actual
    ld ($4000), a
    call wait_100ms

    ;-- Desplazar A un bit a la derecha
    rrca

    ;-- Repetir
    jr bucle

;---------------------------------------------------------------------------------
;-- Wait 100ms
;--
;--  Se espera a que lleguen 5 frames. Cada frame llega a los 20ms, por lo que
;--  se hace una espera de unos 100ms
;---------------------------------------------------------------------------------
wait_100ms:

    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    ret 

    end $8000

```

En esta animación se muestra el resultado:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/33-reto-2-2-pixel-x8.gif)

#### Reto 2.3: Animar una barra de progreso (8 posiciones)

Partimos de una barra de progreso nula (sin píxeles) y en cada iteración añadimos un pixel. Cuando la barra llega al final (8 píxeles) se queda un poco de tiempo en ese estado (para que se vea mejor) y luego vuelve a comenzar

La clave está en que ahora, en vez de una rotación a la derecha, usamos un **desplazamento aritmético a la derecha**. Es decir, un desplazamiento que conserva el bit de signo.

Así, si el valor del acumulador es 0x80 (10000000 en binario), como es un número negativo, al desplazarlo a la derecha un bit se conserva su signo, siendo el resultado del desplazamiento el valor 0xC0 (11000000)..y así sucesivamente hasta llegar a -1 (11111111). Si se hace un nuevo desplazamiento, el número no cambia -1, pero se activa el flag de C, que usamos para detectar queya se ha completado el progreso

* **34-Reto-2-3-barra-progreso.asm**

```asm
;---------------------------------------------------------------------------
;-- Reto 2-3: Animacion Barra de progres de 8 posiciones
;---------------------------------------------------------------------------

    org $8000


    ;-- Esperar a que el frame actual termine
    halt

    ;-- Fijar los atributos de la primera celda
    ;-- Fondo: blanco, tinta: roja
    ld a, $3a
    ld ($5800),a

start:
    ;-- La animación comienza con una barra de progreso nula
    ld a, 0
    ld ($4000),a
    call wait_100ms

    ;-- Para mover la bara usamos un bucle que comienza con el valor 0x80
    ;-- y aplicando desplazamientos aritmeticos a la derecha aparecen
    ;-- el resto de piexeles: 10000000 -> 11000000 -> 11100000 ->...
    ;--    -> 11111110 -> 11111111
    ;-- Si hacemos un desplazamiento más el Flag de C se pone a 1

    ;-- Valor inicial: 0x80
    ld a, $80

bucle:

    ;-- Mostrar pixel en posicion actual
    ld ($4000), a
    call wait_100ms

    ;-- Desplazar A un bit a la derecha 
    ;-- Desplazamiento aritmetico (el bit de signo se conserva)
    sra a

    ;-- Si el desplazamiento se ha completado,
    ;-- lo inicializamos
    jr nc,bucle

    ;-- Proceso completado.
    ;-- Repetimos desde la barra de progreso nula
    ;-- Esperamos un poco mas de tiempo para mostrar que ha finalizado
    call wait_100ms
    call wait_100ms
    call wait_100ms
    jr start

;---------------------------------------------------------------------------------
;-- Wait 100ms
;--
;--  Se espera a que lleguen 5 frames. Cada frame llega a los 20ms, por lo que
;--  se hace una espera de unos 100ms
;---------------------------------------------------------------------------------
wait_100ms:

    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    ret 

    end $8000
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/34-reto-2-3-barra-progreso.gif)

#### Reto 2.4: Animar un sprite de 8x8

El reto es animar un sprite de 8x8, con al menos 4 fotogramas. Vamos a utilizar el mismo ejemplo que para el curso DEZ80: una máquina que tiene un elemento que sube y baja. En total necesitamos **3 dibujos diferenes**: La máquina en reposo, la máquina con el elemento a medio camino y la máquina con el elmeento totalmente bajado

Los sprites se han dibujado con Inkscape:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/41-test-reto-2-4.png)

Hay **3 dibujos** pero **4 Fotogramas** (porque el dibujo 1 se repite en los fotogramas 1 y 3)

* **35-Reto-2-4-sprite-8x8.asm**

El código NO OPTIMIZADO es este. Los sprites se dibuja "a pelo", y para el fotograma 3 he hecho un "copy&paste" (Son las mismas instrucciones que para el fotograma 1)

```asm
;---------------------------------------------------------------------------
;-- Reto 2-4: Animacion de un sprite 8x8
;---------------------------------------------------------------------------

    org $8000


    ;-- Esperar a que el frame actual termine
    halt

    ;-- Fijar los atributos de la primera celda
    ;-- Fondo: blanco, tinta: azul
    ld a, $39
    ld ($5800),a


bucle:
    ;-- Pintar fotograma 1
    ;-- 01111110 = 7E
    ;-- 00011000 = 18
    ;-- 00011000 = 18 
    ;-- 00011000 = 18
    ;-- 00011000 = 18
    ;-- 01111110 = 7E
    ;-- 00111100 = 3C
    ;-- 00011000 = 18

    ld a, $7E
    ld ($4000), a
    ld a, $18
    ld ($4100), a
    ld ($4200), a
    ld ($4300), a
    ld ($4400), a
    ld a, $7E
    ld ($4500), a
    ld a, $3C
    ld ($4600), a
    ld a, $18
    ld ($4700), a

    call wait_100ms

    ;-- Pintar fotograma 2
    ;-- 0000 0000 = 00
    ;-- 0111 1110 = 7E
    ;-- 0001 1000 = 18
    ;-- 0001 1000 = 18
    ;-- 0001 1000 = 18
    ;-- 0111 1110 = 7E
    ;-- 0011 1100 = 3C
    ;-- 0001 1000 = 18

    ld a, $00
    ld ($4000), a
    ld a, $7E
    ld ($4100), a
    ld a, $18
    ld ($4200), a
    ld ($4300), a
    ld ($4400), a
    ld a, $7E
    ld ($4500), a
    ld a, $3C
    ld ($4600), a
    ld a, $18
    ld ($4700), a

    call wait_100ms

    ;-- Pintar fotograma 3
    ;-- 0000 0000 = 00
    ;-- 0000 0000 = 00
    ;-- 0111 1110 = 7E
    ;-- 0001 1000 = 18
    ;-- 0001 1000 = 18
    ;-- 0111 1110 = 7E
    ;-- 0011 1100 = 3C
    ;-- 0001 1000 = 18

    
    ld a, $00
    ld ($4000), a
    ld a, $00
    ld ($4100), a
    ld a, $7E
    ld ($4200), a
    ld a, $18
    ld ($4300), a
    ld ($4400), a
    ld a, $7E
    ld ($4500), a
    ld a, $3C
    ld ($4600), a
    ld a, $18
    ld ($4700), a

    call wait_100ms

    ;-- Pintar de nuevo fotograma 2
    ld a, $00
    ld ($4000), a
    ld a, $7E
    ld ($4100), a
    ld a, $18
    ld ($4200), a
    ld ($4300), a
    ld ($4400), a
    ld a, $7E
    ld ($4500), a
    ld a, $3C
    ld ($4600), a
    ld a, $18
    ld ($4700), a

    call wait_100ms

    jp bucle


;---------------------------------------------------------------------------------
;-- Wait 100ms
;--
;--  Se espera a que lleguen 5 frames. Cada frame llega a los 20ms, por lo que
;--  se hace una espera de unos 100ms
;---------------------------------------------------------------------------------
wait_100ms:

    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    ret 

    end $8000
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/35-reto-2-4-sprite-8x8.gif)

Ahora vamos a mejorar el código. Los sprites nos los llevamos como datos a memoria, y creamos la rutina `draw_sprite` que dibuja el sprite indicado en la dirección de memoria de video (alineada) indicada

* **36-Reto-2-4-sprite-8x8.asm**

```asm
;---------------------------------------------------------------------------
;-- Reto 2-4: Animacion de un sprite 8x8
;-- Vesión 2: más optmizada.....
;---------------------------------------------------------------------------

    org $8000


    ;-- Esperar a que el frame actual termine
    halt

    ;-- Fijar los atributos de la primera celda
    ;-- Fondo: blanco, tinta: azul
    ld a, $39
    ld ($5800),a

bucle:
    ;-- Fotograma 0
    ld hl, $4000    ;-- Posicion 0,0
    ld de, sprite_0
    call draw_sprite
    call wait_100ms

    ;-- Fotograma 1
    ld hl, $4000
    ld de, sprite_1
    call draw_sprite
    call wait_100ms

    ;-- Fotograma 2
    ld hl, $4000
    ld de, sprite_2
    call draw_sprite
    call wait_100ms

    ;-- Fotograma 3
    ld hl, $4000
    ld de, sprite_1
    call draw_sprite
    call wait_100ms

    jr bucle

   

;----------------------------------------------------------------------
;-- Dibujar sprite
;--
;-- ENTRADAS:
;--   * HL: Direccion de la memoria de video (Alineada a celda)
;--   * DE: Direccion del sprite
;;---------------------------------------------------------------------
draw_sprite:

    ;-- Numero de bytes del sprite
    ld b, 8

    ;-- Est bucle pinta el sprite
    ;-- byte a byte. Se repite 8 veces
loop:
    ;-- Leer byte
    ld a, (de)

    ;-- Guardarlo en memoria de video
    ld (hl), a 

    ;-- Apuntar al siguient byte del sprite
    inc de

    ;-- Apuntar a la siguiente scanline
    inc h

    ;-- Repetir
    djnz loop


    ret

sprite_0:
    defb $7E, $18, $18, $18, $18, $7E, $3C, $18 

sprite_1:
    defb $00, $7E, $18, $18, $18, $7E, $3C, $18

sprite_2:
    defb $00, $00, $7E, $18, $18, $7E, $3C, $18


;---------------------------------------------------------------------------------
;-- Wait 100ms
;--
;--  Se espera a que lleguen 5 frames. Cada frame llega a los 20ms, por lo que
;--  se hace una espera de unos 100ms
;---------------------------------------------------------------------------------
wait_100ms:

    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    halt  ;-- 20ms
    ret 

    end $8000
```

El resultado es el mismo que en la animación anterior

#### Reto 2.5: Disparo laser con avance de 8 píxeles

* **37-Reto-2-5-disparo-x8.asm**

```asm
;---------------------------------------------------------------------------
;-- Reto 2-5: Disparo láser con avance de 8 píxeles
;---------------------------------------------------------------------------

    org $8000

start:
    ;-- Posiciones a avanzar la bala
    ld b,20

    ;-- Puntero a la posicion de la bala
    ld hl, $4000

    ;-- Puntero a los atributos de la bala
    ld de, $5800

    ;-- Dibujar la bala inicial
    ld a, $FF
    ld (hl), a

    ;-- Atributos
    ld a, $3a
    ld (de), a

    call wait

bucle:

    ;-- Borrar la bala
    ld a, 0
    ld (hl), a

    ;-- Incrementar posicion y puntero de los atributos
    inc hl
    inc de

    ;-- Dibujar la bala
    ld a, $FF
    ld (hl), a

    ;-- Atributos
    ld a, $3a
    ld (de), a

    call wait

    ;-- Repetir
    djnz bucle

    ;-- Borrar la bala
    ld a,0
    ld (hl), a

    ;-- Espera mayor
    call wait
    call wait
    call wait
    call wait
    call wait
    call wait

    jp start


;---------------------------------------------------------------------------------
;-- Wait 
;--
;--  Se espera a que lleguen N frames. Cada frame llega a los 20ms, por lo que
;--  se hace una espera de unos 100ms
;---------------------------------------------------------------------------------
wait:

    halt  ;-- 20ms
    halt  ;-- 20ms
    halt
    halt
    ret 

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/37-reto-2-5-disparo-x8.gif)

#### Reto 2.6: Barra de progreso de 40 bits

* **38-Reto-2-6-barra-x40.asm**

```asm
;---------------------------------------------------------------------------
;-- Reto 2-6: Barra de progreso de 32 bits
;---------------------------------------------------------------------------

    org $8000

    ;-- Sincronizarse con las interrupciones
    halt

start:
    ;-- Puntero a la memoria de video
    ld hl, $4000

    ;-- Puntero a la memoria de atributos
    ld de, $5800

    ;-- Numero de celdas totales de la barra
    ld b, 5

next:
    ;-- Meter atributo
    ld a,$39
    ld (de), a

    ;-- Barra de progreso en una celda
    ;-- Meter primer valor
    ld a,$80

loop;
    ld (hl), a
    call wait

    ;-- Desplazar a la derecha
    sra a

    ;-- Repetir hasta completar el progreso en la celda actual
    jr nc,loop

    ;-- Pasar a la siguiente celda
    inc hl

    ;-- Pasar al siguiente atributo
    inc de

    ;-- Repetir hasta completar el tamaño de la celda
    djnz next

    ;-- Esperar un tiempo hasta re-arrancar la barra de progreso
    ld b,20
wait_loop:
    call wait
    djnz wait_loop

    ;-- Borrar la barra de progreso
    ld b,5
    ld hl, $4000

clear_next:
    ld a,0
    ld (hl), a
    inc hl
    djnz clear_next
    
    jp start

;---------------------------------------------------------------------------------
;-- Wait 
;--
;--  Se espera a que lleguen N frames. Cada frame llega a los 20ms, por lo que
;--  se hace una espera de unos 100ms
;---------------------------------------------------------------------------------
wait:

    halt  ;-- 20ms
    ;halt  ;-- 20ms
    ret 

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/38-reto-2-6-barra-x40.gif)


## 2023-07-05

### Experimentos

Antes de continuar con los retos, voy a hacer algunos experimentos por mi cuenta. Quiero aprender a trabajar a nivel de pixeles...

#### Posicionamiento x de pixel en la celda (0,0)

Voy a empezar por resolver el problema de cómo posicionar un pixel en la primera celda, en cualquiera de sus posicones horizontales de la primera scanline. Esta rutina la voy a llamar plotx(p). Como argumento se le pasa la posición del pixel en esa celda: 0-7

| b7    | b6    | b5    | b4    | b3    | b2    | b1    | b0    |
|-------|-------|-------|-------|-------|-------|-------|-------|
| pos 0 | pos 1 | pos 2 | pos 3 | pos 4 | pos 5 | pos 6 | pos 7 |

Así por ejemplo, si hacemos plox(0), se escribe un pixel en la primera posición (0,0):

* plotx(0): 1 0 0 0 0 0 0 0
* plotx(1): 0 1 0 0 0 0 0 0
* plotx(2): 0 0 1 0 0 0 0 0 
* plotx(3): 0 0 0 1 0 0 0 0
* ...
* plotx(7): 0 0 0 0 0 0 0 1

En esta primera versión se borra lo que haya (se pone el pixel y el resto se dejan a cero). En las siguientes versiones se permitirá situar el pixel junto al resto de elementos

* **39-plotx-scan1-celda-0-0.asm**

```asm
;---------------------------------------------------------------------------
;-- Experimento. Dibujo de un pixel en el primer scanline de la celda (0,0)
;-- Para probar la rutina plotx() se hace una animación del pixel, moviéndose
;-- entre las posiciones 0 y 7 de la celda (0,0) (Esquina superior izquierda)
;---------------------------------------------------------------------------

;-- Puerto para cambiar el color del borde
BORDER: EQU $FE

    org $8000

    ;-- Poner borde amarillo para ver mejor la posicion
    ;-- de los píxeles
    ld a, 6
    out (BORDER), a
 
    ;-- Entrada: HL: Memoria de video
    ld hl, $4000  ;-- Celda (0,0)

    ;-- Entrada B = Posicion del pixel (0-7)
    ld b, 0

bucle
    push bc

    ;-- Dibujar el pixel!
    call plotx

    ;-- Esperar un tiempo
    call wait

    ;-- Incrementar la posicion
    pop bc
    inc b

    ;-- La posicion queremos que sea siempre modulo 8 
    ;-- (entre 0 y 7)
    ld a,b
    and 7
    ld b,a

    ;-- Repetir
    jr bucle



;-----------------------------------------------------------
;-- PLOTX(HL,pos)
;--
;-- ENTRADAS:
;--   * HL: Direccion de la memoria de video
;--   * B: Posicion del pixel (0-7) en el scanline 0 de la celda
;-----------------------------------------------------------------
plotx:
    ;-- Si es la posicion 0, se escribe el valor $80 y se termina
    ld a,b
    or a    ;-- Actualizar flag z para comproar si A es 0
    jr z,pos0  ;-- A=0, es la posicion 0

    ;-- NO es la posicion 0
    ;-- Partimos del valor $80 y lo desplazamos B posiciones
    ;-- a la derecha
    ld a, $80

to_pos
    rrca 
    djnz to_pos

    ;-- En A tenemos el valor a escribir en memoria de video
    ;-- Escribir!
    ld (hl), a
    jr fin


pos0:
    ;-- Valor a escribir en memoria video
    ld a, $80
    ld (hl), a


fin:
    ret

;----------------------------------
;-- Esperar N frames...
;-- Cada frame son 20ms aprox...
;----------------------------------
wait:
    halt  ;-- 20 ms
    halt
    halt
    halt
    halt
    ret

    end $8000
```

Para comprobar que la función plotx() funciona correctamente se hace una animación, para mover el pixel desde la posición 0 a la  7 (y volver a empezar). Pero ahora se hace pasando la posición del pixel (0-7). En esta animación se muestra el resultado:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/39-plotx-scan1-celda-0-0.gif)  

#### Posicionamiento x de pixel en cualquier posición 0-255 del primer scanline

Ahora ampliamos la rutina de posicionamiento plotx() para permitir dibujar un pixel en cualquiera de las 256 posiciones del primer scanline...
Como ejemplo vamos a animar un pixel para que se mueva en esta primera línea... 

En total, en cada scanline hay 256 píxeles, desde el pixel 0 al 255. Es una coordenada x de 8 bits, que se descompone en dos campos. Uno de 5 bits: la celda, y otro de 3 bits (el pixel dentro de la celda)

| b7 | b6 | b5 | b4 | b3 | b2 | b1 | b0 |
|----|----|----|----|----|----|----|----|
|  C |  C | C  |  C |  C | P  | P  |  P |

Con el primer campo, CCCCC, se calcula la dirección base de la memoria de vídeo, y con el segundo PPP se pinta el pixel en esa celda

* **40-plotx-scan1.asm**

```asm
;---------------------------------------------------------------------------
;-- Experimento. Dibujo de un pixel en el primer scanline. Posiciones 0-255
;-- Para probar la rutina plotx() se hace una animación del pixel, moviéndose
;-- entre las posiciones 0 y 255
;---------------------------------------------------------------------------

;-- Puerto para cambiar el color del borde
BORDER: EQU $FE

    org $8000

    ;-- Poner borde amarillo para ver mejor la posicion
    ;-- de los píxeles
    ld a, 6
    out (BORDER), a
 
start:

    ;-- Entrada: HL: Memoria de video
    ld hl, $4000

    ;-- Entrada B = Posicion del pixel (0-255)
    ld b, 0

bucle
    push bc

    ;-- Dibujar el pixel!
    call plotx

    ;-- Esperar un tiempo
    call wait

    ;-- Incrementar la posicion
    pop bc
    inc b

    ;-- Repetir
    jr nz, bucle

    ;-- La linea ha llegado al final
    ;-- La borramos, para volver a comenzar
    ;-- Longitud: 32 celdas
    ld b,32
    ld hl, $4000

    ;-- Valor a guardar en la memoria
    ld a,0

    ;-- Bucle de borrado
clear:
    ld (hl),a
    inc l
    djnz clear

    ;-- Comenzar!
    jp start


;--------------------------------------------------------------
;-- PLOTX(HL, POS)  (Pos: 0-255)
;-- Dibujar un pixel en la posicion 0-255 de una scanline
;--
;-- ENTRADA:
;--    * HL: Direccion base de la memoria de video
;--    * B: Posicion x: 0 - 255
;--------------------------------------------------------------
plotx:
    push hl

    ld a,b

    ;-- Desplazamiento a la derecha 3 posiciones
    ;-- Para tener el campo CCCCC
    sra a
    sra a
    sra a
    and $1F  ;-- Quedarse con los 5 bits de menor peso (000CCCCC)

    ;-- Sumar CCCCC a la dirección base
    add a,l
    ld l,a   ;-- HL apunta a la celda CCCCC (0-31)

    ld a,b   ;-- Obtener el campo PPP
    and 7
    ld b,a 

    ;-- Dibujar el pixel
    call plotxp

    pop hl
    ret


;-----------------------------------------------------------
;-- PLOTXP(HL,pos) Meter pixel en una celda (pos: 0-7)
;--
;-- ENTRADAS:
;--   * HL: Direccion de la memoria de video
;--   * B: Posicion del pixel (0-7) en el scanline 0 de la celda
;-----------------------------------------------------------------
plotxp:
    ;-- Si es la posicion 0, se escribe el valor $80 y se termina
    ld a,b
    or a    ;-- Actualizar flag z para comproar si A es 0
    jr z,pos0  ;-- A=0, es la posicion 0

    ;-- NO es la posicion 0
    ;-- Partimos del valor $80 y lo desplazamos B posiciones
    ;-- a la derecha
    ld a, $80

to_pos
    rrca 
    djnz to_pos

    ;-- En A tenemos el valor a escribir en memoria de video
    ;-- Escribir!
    jr plot


pos0:
    ;-- Valor a escribir en memoria video
    ld a, $80

plot:
    ;-- Primer leemos lo que hay
    ld b,(hl)

    ;-- Aplicamos un or para añdir a
    or b

    ;-- Guardamos el nuevo valor
    ld (hl), a


fin:
    ret

;----------------------------------
;-- Esperar N frames...
;-- Cada frame son 20ms aprox...
;----------------------------------
wait:
    halt  ;-- 20 ms
    ret

    end $8000
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/40-plotx-scan1.gif)  

## 2023-07-06

#### Posicionamiento Y de pixel en la primera celda (0,0)

Ahora hacemos la función ploty(x,y) que permite posicionar un pixel dentro de la primera celda, en cualquier posición x,y (con x,y en el rango 0-7). Como ejemplo se rellenan las líneas verticales de esta primera celda

* **41-ploty-celda0.asm**

```asm
;---------------------------------------------------------------------------
;-- Experimento. Dibujo de lineas vertical en la primera celda (0,0)
;---------------------------------------------------------------------------

;-- Puerto para cambiar el color del borde
BORDER: EQU $FE

    org $8000

    ;-- Poner borde amarillo para ver mejor la posicion
    ;-- de los píxeles
    ld a, 6
    out (BORDER), a

start:
    ;-- Memoria de video
    ld hl, $4000

    ld b,0  ;-- x
    ld c,0  ;-- y

loop:
    ;-- Pintar pixel en posicion actual
    push hl
    push bc
    call pixely
    pop bc
    pop hl

    call wait

    ;-- Incrementar posicion
    inc c

    ;-- Restringir la posicion a 0-7 (modulo 8)
    ld a,c
    and 7
    ;-- Si la linea llega al final... pasar a la siguiente linea vertical
    jr z, next_col
    ld c,a

    jr loop

next_col:
    ;-- Pasar a la siguiente columna
    inc b

    ;-- Incremento modulo 8
    ld a,b
    and 7
    jr z,fin  ;-- Si es la linea 7 hemos terminado
    ld b,a

    ;-- Volver a y=0
    ld c,0

    jr loop

fin:
    ;-- Borrar la celda 0,0
    ld b,8
    ld a,0
    ld hl,$4000
clear:
    ld (hl),a
    inc h
    djnz clear

    ;-- Volver a empezar
    call wait
    call wait
    jp start


;----------------------------------------------------------
;-- PIXEL_Y(y)
;--
;-- ENTRADAS:
;--   * HL: Direccion de la memoria de video
;--   * B: Posicion x del pixel (0-7)
;--   * C: Posicion y del pixel (0-7)
;-----------------------------------------------------------
pixely:
    ;-- Valor correspondiente al pixel de la posicion b
    
    call pixel_mask

    ;--- h = h + c
    push aF  ;-- guardar a para no perderlo
    ld a, h
    add a,c
    ld h,a   ;-- h = h + c
    pop af

    ;-- Dibujar pixel (over)
    ld b,a
    ld a,(hl)  ;-- Leer valor actual
    or b       ;-- Añadir nuevo pixel
    ld (hl), a

    ret
 


;-----------------------------------------------------------
;-- PIXEL_MASK(x): Devolver la máscara de pixel a escribir en la
;--   memoria de video de la posición x (0-7)
;--
;-- ENTRADAS:
;--   * HL: Direccion de la memoria de video
;--   * B: Posicion x del pixel (0-7) en el scanline 0 de la celda
;--
;-- DEVUELVE:
;--   * A: Valor a escribir en la memoria de video
;-----------------------------------------------------------------
pixel_mask:
    ;-- Si es la posicion 0, se escribe el valor $80 y se termina
    ld a,b
    or a    ;-- Actualizar flag z para comproar si A es 0
    jr z,pos0  ;-- A=0, es la posicion 0

    ;-- NO es la posicion 0
    ;-- Partimos del valor $80 y lo desplazamos B posiciones
    ;-- a la derecha
    ld a, $80

to_pos
    rrca 
    djnz to_pos

    ;-- En A tenemos el valor a escribir en memoria de video
    ;-- Devolverlo
    ret


pos0:
    ;-- Valor a escribir en memoria video
    ld a, $80
    ret

;----------------------------------
;-- Esperar N frames...
;-- Cada frame son 20ms aprox...
;----------------------------------
wait:
    halt  ;-- 20 ms
    halt  ;-- 20 ms
    halt  ;-- 20 ms
    halt  ;-- 20 ms
    halt  ;-- 20 ms
    ret

    end $8000
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/41-ploty-celda0.gif) 

## 2023-07-07

#### Rutina de Plot(x,y)

Esta es la rutina completa de plot(x,y) para píxeles, con x en el rango (0,255) e y en el rango (0,191). Hay dos versiones: plot_set() y plot_clear(). La primer pone un pixle y la segunda lo elimina

* **42-pixel-xy-1.asm**

En este programa de pruebas se recorren todos los píxeles de la pantalla, uno a uno, y se ponen negros. Luego se repite pero poniéndolos bancos, para comprobar ambas rutinas

```asm
;---------------------------------------------------------------------------
;-- Pruebas de plot(x,y) en diferentes puntos
;---------------------------------------------------------------------------

;-- Puerto para cambiar el color del borde
BORDER: EQU $FE

    org $8000

    ;-- Poner borde amarillo para ver mejor la posicion
    ;-- de los píxeles
    ld a, 6
    out (BORDER), a

    ;-- Posicion inicial: (0,0)
    ld b,0  ;-- x
    ld c,0  ;-- y

    ;-- FASE 1: Poner todos los pixeles de la pantalla de negro, uno a uno
    ;-- Recorrer todos los pixeles de la pantalla
    ;-- B: 0-255
    ;-- C: 0-191
fase1:

    ;-- Pintar pixel
    call plot_set

    ;-- Esperar un frame (20ms)
    ;-- Se deja comentado para ir mas rapido
    ;halt

    ;-- Incrementar la coordenada x (modulo 256)
    inc b

    ;-- Repetir mientras b <=255
    jr nz,fase1

    ;-- Pasar a la siguiente linea
    inc c

    ;-- Si es la linea 192, hemos llegado al final: terminar
    ld a,c
    cp 192
    ;-- c < 192, repetir
    jr nz,fase1

    ;-- Hemos terminado
    ;-- Nos quedamos en bucle infinito
    ;-- La pantalla debe estar en negro

    ;-- Posicion inicial: (0,0)
    ld b,0  ;-- x
    ld c,0  ;-- y


    ;-- FASE 2: Poner todos los pixeles de la pantalla de blanco, uno a uno
    ;-- Recorrer todos los pixeles de la pantalla
    ;-- B: 0-255
    ;-- C: 0-191
fase2:

    ;-- Borrar pixel
    call plot_clear

    ;-- Esperar un frame (20ms)
    ;-- Se deja comentado para ir mas rapido
    ;halt

    ;-- Incrementar la coordenada x (modulo 256)
    inc b

    ;-- Repetir mientras b <=255
    jr nz,fase2

    ;-- Pasar a la siguiente linea
    inc c

    ;-- Si es la linea 192, hemos llegado al final: terminar
    ld a,c
    cp 192
    ;-- c < 192, repetir
    jr nz,fase2

    ;-- Hemos terminado
    ;-- Nos quedamos en bucle infinito
    ;-- La pantalla debe estar en negro

inf: jr inf

;-----------------------------------------------------------
;-- plot_clear (x,y): Borrar un pixel de la pantalla
;--
;-- ENTRADAS:
;--   * B: Coordenada x (0-255)
;--   * C: Coordenada y (0-192)
;------------------------------------------------------------
plot_clear:
    ;-- Guardar posicion del pixel
    push bc

    ;-- Dejar en HL la direccion de la memoria de video 
    ;-- asociada a la posicion B=x, C=y
    call get_videoRam

    ;-- Recuperar posicion del pixel
    pop bc
    push bc ;-- Volver a guardarla, para luego

    ;-- Obtener la máscara del pixel
    call pixel_mask
    xor $FF

    ;-- Escribir el pixel!!
    ;-- Modo OVER
    ld d,a
    ld a, (hl) ;-- Leer el valor actual de la memoria
    and d       ;-- Restar el nuevo pixel
    ld (hl),a  ;-- Escribirlo!

    ;-- Recuperar coordenadas
    pop bc


    ret

;-----------------------------------------------------------
;-- plot_set(x,y): Pintar un pixel en pantalla (modo OVER)
;--
;-- ENTRADAS:
;--   * B: Coordenada x (0-255)
;--   * C: Coordenada y (0-192)
;------------------------------------------------------------
plot_set:
   ;-- Guardar posicion del pixel
    push bc

    ;-- Dejar en HL la direccion de la memoria de video 
    ;-- asociada a la posicion B=x, C=y
    call get_videoRam

    ;-- Recuperar posicion del pixel
    pop bc
    push bc ;-- Volver a guardarla, para luego

    ;-- Obtener la máscara del pixel
    call pixel_mask

    ;-- Escribir el pixel!!
    ;-- Modo OVER
    ld d,a
    ld a, (hl) ;-- Leer el valor actual de la memoria
    or d       ;-- Añdir el nuevo pixel
    ld (hl),a  ;-- Escribirlo!

    ;-- Recuperar coordenadas
    pop bc
    ret

;----------------------------------------------------------------------------
;-- GET_VIDEORAM:  Obtener la memoria de video asociada a una posicion 
;--    de pixel
;--
;-- ENTRADAS:
;--    * B: Coordenada x (0-255)
;--    * C: Coordenada y (0-192)
;-- DEVUELVE:
;--    * HL: Direccio de la memoria de video
;---------------------------------------------------------------------------
get_videoRam:
    ;-- HL = Direccion de video = 010TTSSS LLLCCCCC
    ;-- Convertir B y C a dirección en HL
    ;-- B = Coordenada x = CCCCCPPP
    ;-- C = Coordenada y = TTLLLSSS

    ;--------- Aislar campo CCCCC de B
    ld a,b
    ;-- Desplazar tres bits a la derecha
    sra a  ;-- XCCCCCPP
    sra a  ;-- XXCCCCCP
    sra a  ;-- XXXCCCCC
    and $1F  ;-- 000CCCCC
    ld l,a ;-- L = 000CCCCC

    ;-- Aislar LLL en los bits mas significativos
    ld a,c   ;-- TTLLLSSS
    rlca     ;-- TLLLSSS0
    rlca     ;-- LLLSSS00
    and $E0  ;-- LLL00000

    ;-- Añadir campo CCCCC
    or l     ; A = LLLCCCCC
    ld l,a   ;-- L = LLLCCCCC  (Completado!)

    ;-- Aislar y colocar campo TT
    ld a,c   ; TTLLLSSS
    sra a    ; xTTLLLSS
    sra a    ; xxTTLLLS
    sra a    ; xxxTTLLL
    and $18  ; 000TT000
    ld h,a   ; H = 000TT000

    ;-- Aislar campo SSS
    ld a,c      ; A = TTLLLSSS
    and $07     ;     00000SSS
    or h        ;     000TTSSS
    add a, $40  ;     010TTSSS
    ld h,a      ; H = 010TTSSS (Completado!)

    ;-- HL CONTIENE LA DIRECCION
    ret

;-----------------------------------------------------------
;-- PIXEL_MASK(x): Devolver la máscara de pixel a escribir en la
;--   memoria de video de la posición x (0-7)
;--
;-- ENTRADAS:
;--   * B: Posicion x del pixel (0-7) en el scanline 0 de la celda
;--
;-- DEVUELVE:
;--   * A: Valor a escribir en la memoria de video
;-----------------------------------------------------------------
pixel_mask:
    ;-- Si es la posicion 0, se escribe el valor $80 y se termina
    ld a,b
    or a    ;-- Actualizar flag z para comproar si A es 0
    jr z,pos0  ;-- A=0, es la posicion 0

    ;-- NO es la posicion 0
    ;-- Partimos del valor $80 y lo desplazamos B posiciones
    ;-- a la derecha
    ld a, $80

to_pos
    rrca 
    djnz to_pos

    ;-- En A tenemos el valor a escribir en memoria de video
    ;-- Devolverlo
    ret


pos0:
    ;-- Valor a escribir en memoria video
    ld a, $80
    ret

    end $8000
```

En esta **animación** se muestra el funcionamiento. La demo se ha restringido sólo a las primeras líneas, para que no tarde mucho:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/42-plot.gif) 

#### Partícula de 1 pixel confinada en celda 0,0

* **43-particula-celda.asm**

```asm
;---------------------------------------------------------------------------
;-- Pruebas de plot(x,y) en diferentes puntos
;---------------------------------------------------------------------------

;-- Puerto para cambiar el color del borde
BORDER: EQU $FE

    org $8000

    ;-- Poner borde amarillo para ver mejor la posicion
    ;-- de los píxeles
    ld a, 6
    out (BORDER), a

    ld b,0 ;-- x
    ld c,4 ;-- y

    call plot_set

bucle:
    call wait

    ;-- Borrar pixel
    call plot_clear

    ;----------------------------------------
    ;-- Actualizar posicion horizontal (x)
    ;----------------------------------------
    ;-- Calcular la nueva posicion del pixel segun la velocidad vx
    ld a, (vx)
    add a,b

    ;-- Comprobar colision a la derecha
    cp 8
    jr nz, continue

    ;-- Colision!
    ;-- Cambiar el signo de la velocidad
    ld a, (vx)
    neg
    ld (vx), a  ;-- Guardar nueva velocidad
    add a,b     ;-- Calcular nueva posicion

continue:

    ;-- Actualizar a la nueva posicion
    ld b,a  ;--- B = B + vx

    ;-- Comprobar colision a la izquirda
    or a  ; a=0?
    jr nz, continue2
    
    ;-- Colision!
    ;-- Cambiar signo de la velocidad
    ld a, (vx)
    neg
    ld (vx), a
    add a,b

continue2:

    ;----------------------------------------
    ;-- Actualizar posicion vertical (y)
    ;----------------------------------------
     ;-- Calcular la nueva posicion del pixel segun la velocidad vy
    ld a, (vy)
    add a,c

    ;-- Comprobar colision inferior
    cp 8
    jr nz, continue3

    ;-- Colision!
    ;-- Cambiar el signo de la velocidad
    ld a, (vy)
    neg
    ld (vy), a  ;-- Guardar nueva velocidad
    add a,c     ;-- Calcular nueva posicion

continue3:

     ;-- Actualizar a la nueva posicion
    ld c,a  ;--- B = B + vy

    ;-- Comprobar colision a la izquirda
    or a  ; a=0?
    jr nz, continue4
    
    ;-- Colision!
    ;-- Cambiar signo de la velocidad
    ld a, (vy)
    neg
    ld (vy), a
    add a,c

continue4:

    ;-- Dibujar el pixel
    call plot_set

    jr bucle

;-- Velocidad
vx: defb 1 
vy: defb 1

;-----------------------------------------------------------
;-- plot_clear (x,y): Borrar un pixel de la pantalla
;--
;-- ENTRADAS:
;--   * B: Coordenada x (0-255)
;--   * C: Coordenada y (0-192)
;------------------------------------------------------------
plot_clear:
    ;-- Guardar posicion del pixel
    push bc

    ;-- Dejar en HL la direccion de la memoria de video 
    ;-- asociada a la posicion B=x, C=y
    call get_videoRam

    ;-- Recuperar posicion del pixel
    pop bc
    push bc ;-- Volver a guardarla, para luego

    ;-- Obtener la máscara del pixel
    call pixel_mask
    xor $FF

    ;-- Escribir el pixel!!
    ;-- Modo OVER
    ld d,a
    ld a, (hl) ;-- Leer el valor actual de la memoria
    and d       ;-- Restar el nuevo pixel
    ld (hl),a  ;-- Escribirlo!

    ;-- Recuperar coordenadas
    pop bc


    ret

;-----------------------------------------------------------
;-- plot_set(x,y): Pintar un pixel en pantalla (modo OVER)
;--
;-- ENTRADAS:
;--   * B: Coordenada x (0-255)
;--   * C: Coordenada y (0-192)
;------------------------------------------------------------
plot_set:
   ;-- Guardar posicion del pixel
    push bc

    ;-- Dejar en HL la direccion de la memoria de video 
    ;-- asociada a la posicion B=x, C=y
    call get_videoRam

    ;-- Recuperar posicion del pixel
    pop bc
    push bc ;-- Volver a guardarla, para luego

    ;-- Obtener la máscara del pixel
    call pixel_mask

    ;-- Escribir el pixel!!
    ;-- Modo OVER
    ld d,a
    ld a, (hl) ;-- Leer el valor actual de la memoria
    or d       ;-- Añdir el nuevo pixel
    ld (hl),a  ;-- Escribirlo!

    ;-- Recuperar coordenadas
    pop bc
    ret

;----------------------------------------------------------------------------
;-- GET_VIDEORAM:  Obtener la memoria de video asociada a una posicion 
;--    de pixel
;--
;-- ENTRADAS:
;--    * B: Coordenada x (0-255)
;--    * C: Coordenada y (0-192)
;-- DEVUELVE:
;--    * HL: Direccio de la memoria de video
;---------------------------------------------------------------------------
get_videoRam:
    ;-- HL = Direccion de video = 010TTSSS LLLCCCCC
    ;-- Convertir B y C a dirección en HL
    ;-- B = Coordenada x = CCCCCPPP
    ;-- C = Coordenada y = TTLLLSSS

    ;--------- Aislar campo CCCCC de B
    ld a,b
    ;-- Desplazar tres bits a la derecha
    sra a  ;-- XCCCCCPP
    sra a  ;-- XXCCCCCP
    sra a  ;-- XXXCCCCC
    and $1F  ;-- 000CCCCC
    ld l,a ;-- L = 000CCCCC

    ;-- Aislar LLL en los bits mas significativos
    ld a,c   ;-- TTLLLSSS
    rlca     ;-- TLLLSSS0
    rlca     ;-- LLLSSS00
    and $E0  ;-- LLL00000

    ;-- Añadir campo CCCCC
    or l     ; A = LLLCCCCC
    ld l,a   ;-- L = LLLCCCCC  (Completado!)

    ;-- Aislar y colocar campo TT
    ld a,c   ; TTLLLSSS
    sra a    ; xTTLLLSS
    sra a    ; xxTTLLLS
    sra a    ; xxxTTLLL
    and $18  ; 000TT000
    ld h,a   ; H = 000TT000

    ;-- Aislar campo SSS
    ld a,c      ; A = TTLLLSSS
    and $07     ;     00000SSS
    or h        ;     000TTSSS
    add a, $40  ;     010TTSSS
    ld h,a      ; H = 010TTSSS (Completado!)

    ;-- HL CONTIENE LA DIRECCION
    ret

;-----------------------------------------------------------
;-- PIXEL_MASK(x): Devolver la máscara de pixel a escribir en la
;--   memoria de video de la posición x (0-7)
;--
;-- ENTRADAS:
;--   * B: Posicion x del pixel (0-7) en el scanline 0 de la celda
;--
;-- DEVUELVE:
;--   * A: Valor a escribir en la memoria de video
;-----------------------------------------------------------------
pixel_mask:
    ;-- Si es la posicion 0, se escribe el valor $80 y se termina
    ld a,b
    or a    ;-- Actualizar flag z para comproar si A es 0
    jr z,pos0  ;-- A=0, es la posicion 0

    ;-- NO es la posicion 0
    ;-- Partimos del valor $80 y lo desplazamos B posiciones
    ;-- a la derecha
    ld a, $80

to_pos
    rrca 
    djnz to_pos

    ;-- En A tenemos el valor a escribir en memoria de video
    ;-- Devolverlo
    ret


pos0:
    ;-- Valor a escribir en memoria video
    ld a, $80
    ret


;----------------------------------
;-- Esperar N frames...
;-- Cada frame son 20ms aprox...
;----------------------------------
wait:
    halt  ;-- 20 ms
    halt  
    halt
    halt
    halt
    halt
    ret

    end $8000
```

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/43-particula-celda.gif)

## 2023-07-09

#### Dos particulas confinadas

Ahora es el momento de extender el movimiento de la partícula a dos. La clave está en que ahora se definen los datos de la particula en una estructura y se hacen funciones para trabajar con esas estructuras

* **44-particulas-2.asm**

```asm
;---------------------------------------------------------------------------
;-- Dos partículas confinadas en las celdas (0,0) y (1,0)
;---------------------------------------------------------------------------

;--- Constantes de acceso para las entidades
POSX EQU 0
POSY EQU 1
VX   EQU 2
VY   EQU 3
CXMIN EQU 4
CXMAX EQU 5
CYMIN EQU 6
CYMAX EQU 7 

;-- Puerto para cambiar el color del borde
BORDER: EQU $FE

    org $8000

    ;-- Poner borde amarillo para ver mejor la posicion
    ;-- de los píxeles
    ld a, 6
    out (BORDER), a

bucle:
    ;------ Particula 1
    ld ix, particula1
    call move_particle

    ;------ Particula 2
    ld ix, particula2
    call move_particle

    ;-- Esperar a que termine el frame
    call wait

    ;-- Repetir
    jr bucle


;------------------------------------------
;-- MOVE_PARTICLE: Mover la particula
;--  
;-- ENTRADA:
;--   * IX: Puntero a la particula a mover
;-------------------------------------------
move_particle:

    ;-- Borrar pixel
    ld b, (ix + POSX)
    ld c, (ix + POSY)
    call plot_clear

    ;-- Comprobar colision
    call check_colision

    ;-- Actualizar posicion
    call update_particle

    ;-- Dibujar la particula
    ld b, (ix + POSX)
    ld c, (ix + POSY)
    call plot_set

    ret


;---------------------------------------------------------------------
;-- UPDATE_PARTICLE:  Actualizar la particula indicada por IX
;--   Se actualiza su posicion acorde a la velocidad y se comprueban
;--   las colisiones
;--  
;-- ENTRADAS:
;--   * IX: Puntero a la entidad a comprobar
;---------------------------------------------------------------------
update_particle:
    ld a, (ix + POSX)
    ld b, (ix + VX)
    add a,b   ;-- x = x + vx
    ld (ix + POSX), a

    ld a, (ix + POSY)
    ld b, (ix + VY)
    add a,b   ;-- y = y + vy
    ld (ix + POSY), a
    ret

;-----------------------------------------------------------------
;-- CHECK_COLISION: Comprobar la colision de la particula con los
;--   limites. Si hay colision se cambia el sentido de la velocidad
;--
;-- ENTRADAS:
;--    * IX: Puntero a la entidad a comprobar
;------------------------------------------------------------------
check_colision:

    ;---------- COMPROBAR COLISION EN EJE X -----------------------
    ;-- Comprobar colisión por la derecha
    ld a, (ix + POSX)   ;-- Leer x actual
    ld b, (ix + CXMAX)  ;-- Leer xmax
    cp b  ;-- x==xmax?
    jr z, rebotex

    ;-- Comprobar colision por la izquierda
    ld a, (ix + POSX)
    ld b, (ix + CXMIN)  ;-- Leer xmin
    cp b  ;-- x==xmin?
    jr z, rebotex

    ;---------- COMPROBAR COLISION EN EJE Y -----------------------
    ;--- Comprobar colision por abajo
    ld a, (ix + POSY)   ;-- Leer y actual
    ld b, (ix + CYMAX)  ;-- Leer ymax
    cp b   ;  y==ymax?
    jr z, rebotey

    ;--- Comprobar colision por arriba
    ld a, (ix + POSY)
    ld b, (ix + CYMIN)  ;-- Leer ymin
    cp b   ;  y == ymin?
    jr z, rebotey

    ret

rebotex:
    ;-- Hay colision por la derecha
    ;-- Cambiar el sentido de la velocidad: rebote
    ld a, (ix + VX)
    neg
    ld (ix + VX), a
    ret

rebotey:
    ;-- Hay colision por abajo
    ;-- Cambiar el sentido de la velocidad: rebote
    ld a, (ix + VY)
    neg
    ld (ix + VY), a
    ret


;-- Informacion sobre las particulas
;----------------------------------------------
;-- PARTICULA 1
;----------------------------------------------
particula1:
    defb 1  ; Posicion x
    defb 4  ; Posicion y
    defb 1  ; Velocidad en x 
    defb 1  ; Velocidad en y

;-- Datos de las coliciones
    defb 0  ; xmin
    defb 8  ; xmax
    defb 0  ; ymin
    defb 8  ; ymax

;----------------------------------------------
;-- PARTICULA 2
;----------------------------------------------
particula2:
    defb 10  ; Posicion x
    defb 5  ; Posicion y
    defb -1  ; Velocidad en x 
    defb -1  ; Velocidad en y

;-- Datos de las coliciones
    defb 8  ; xmin
    defb 16  ; xmax
    defb 0  ; ymin
    defb 8  ; ymax

;-----------------------------------------------------------
;-- plot_clear (x,y): Borrar un pixel de la pantalla
;--
;-- ENTRADAS:
;--   * B: Coordenada x (0-255)
;--   * C: Coordenada y (0-192)
;------------------------------------------------------------
plot_clear:
    ;-- Guardar posicion del pixel
    push bc

    ;-- Dejar en HL la direccion de la memoria de video 
    ;-- asociada a la posicion B=x, C=y
    call get_videoRam

    ;-- Recuperar posicion del pixel
    pop bc
    push bc ;-- Volver a guardarla, para luego

    ;-- Obtener la máscara del pixel
    call pixel_mask
    xor $FF

    ;-- Escribir el pixel!!
    ;-- Modo OVER
    ld d,a
    ld a, (hl) ;-- Leer el valor actual de la memoria
    and d       ;-- Restar el nuevo pixel
    ld (hl),a  ;-- Escribirlo!

    ;-- Recuperar coordenadas
    pop bc


    ret

;-----------------------------------------------------------
;-- plot_set(x,y): Pintar un pixel en pantalla (modo OVER)
;--
;-- ENTRADAS:
;--   * B: Coordenada x (0-255)
;--   * C: Coordenada y (0-192)
;------------------------------------------------------------
plot_set:
   ;-- Guardar posicion del pixel
    push bc

    ;-- Dejar en HL la direccion de la memoria de video 
    ;-- asociada a la posicion B=x, C=y
    call get_videoRam

    ;-- Recuperar posicion del pixel
    pop bc
    push bc ;-- Volver a guardarla, para luego

    ;-- Obtener la máscara del pixel
    call pixel_mask

    ;-- Escribir el pixel!!
    ;-- Modo OVER
    ld d,a
    ld a, (hl) ;-- Leer el valor actual de la memoria
    or d       ;-- Añdir el nuevo pixel
    ld (hl),a  ;-- Escribirlo!

    ;-- Recuperar coordenadas
    pop bc
    ret

;----------------------------------------------------------------------------
;-- GET_VIDEORAM:  Obtener la memoria de video asociada a una posicion 
;--    de pixel
;--
;-- ENTRADAS:
;--    * B: Coordenada x (0-255)
;--    * C: Coordenada y (0-192)
;-- DEVUELVE:
;--    * HL: Direccio de la memoria de video
;---------------------------------------------------------------------------
get_videoRam:
    ;-- HL = Direccion de video = 010TTSSS LLLCCCCC
    ;-- Convertir B y C a dirección en HL
    ;-- B = Coordenada x = CCCCCPPP
    ;-- C = Coordenada y = TTLLLSSS

    ;--------- Aislar campo CCCCC de B
    ld a,b
    ;-- Desplazar tres bits a la derecha
    sra a  ;-- XCCCCCPP
    sra a  ;-- XXCCCCCP
    sra a  ;-- XXXCCCCC
    and $1F  ;-- 000CCCCC
    ld l,a ;-- L = 000CCCCC

    ;-- Aislar LLL en los bits mas significativos
    ld a,c   ;-- TTLLLSSS
    rlca     ;-- TLLLSSS0
    rlca     ;-- LLLSSS00
    and $E0  ;-- LLL00000

    ;-- Añadir campo CCCCC
    or l     ; A = LLLCCCCC
    ld l,a   ;-- L = LLLCCCCC  (Completado!)

    ;-- Aislar y colocar campo TT
    ld a,c   ; TTLLLSSS
    sra a    ; xTTLLLSS
    sra a    ; xxTTLLLS
    sra a    ; xxxTTLLL
    and $18  ; 000TT000
    ld h,a   ; H = 000TT000

    ;-- Aislar campo SSS
    ld a,c      ; A = TTLLLSSS
    and $07     ;     00000SSS
    or h        ;     000TTSSS
    add a, $40  ;     010TTSSS
    ld h,a      ; H = 010TTSSS (Completado!)

    ;-- HL CONTIENE LA DIRECCION
    ret

;-----------------------------------------------------------
;-- PIXEL_MASK(x): Devolver la máscara de pixel a escribir en la
;--   memoria de video de la posición x (0-7)
;--
;-- ENTRADAS:
;--   * B: Posicion x del pixel (0-7) en el scanline 0 de la celda
;--
;-- DEVUELVE:
;--   * A: Valor a escribir en la memoria de video
;-----------------------------------------------------------------
pixel_mask:
    ;-- Si es la posicion 0, se escribe el valor $80 y se termina
    ld a,b
    or a    ;-- Actualizar flag z para comproar si A es 0
    jr z,pos0  ;-- A=0, es la posicion 0

    ;-- NO es la posicion 0
    ;-- Partimos del valor $80 y lo desplazamos B posiciones
    ;-- a la derecha
    ld a, $80

to_pos
    rrca 
    djnz to_pos

    ;-- En A tenemos el valor a escribir en memoria de video
    ;-- Devolverlo
    ret


pos0:
    ;-- Valor a escribir en memoria video
    ld a, $80
    ret


;----------------------------------
;-- Esperar N frames...
;-- Cada frame son 20ms aprox...
;----------------------------------
wait:
    halt  ;-- 20 ms
    halt  
    halt
    halt
    halt
    halt
    ret

    end $8000
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/44-particulas-2.gif)

### DEZ80: Animaciones

Voy a continuar con los ejemplos del nivel 2: https://github.com/Obijuan/DEZ80/wiki/DEZ80:-Nivel-2#reto-22-trampa

