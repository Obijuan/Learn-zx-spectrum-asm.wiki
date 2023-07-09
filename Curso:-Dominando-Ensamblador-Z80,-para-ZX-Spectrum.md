El [curso DEZ80](https://github.com/Obijuan/DEZ80/wiki/), de Fran Gallego está realizado sobre un Amstrad CPC. Voy a re-hacer los retos planteados pero aplicados al ZX-Spectrum

# Contenido

* [Nivel-1](#nivel-1)  
  * [Reto 1: Pinta un pixel en pantalla](#reto-1-pinta-un-pixel-en-pantalla)  
  * [Reto 1-2: Pinta un pixel negro en (1-0)](#reto-1-2-pinta-un-pixel-negro-en-10)  

# Nivel 1

En esta wiki están los [Retos originales del Nivel 1](https://github.com/Obijuan/DEZ80/wiki/DEZ80:-Nivel-1)  

## Reto 1: Pinta un pixel en pantalla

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

## Reto 1-2: Pinta un pixel negro en (1,0)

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