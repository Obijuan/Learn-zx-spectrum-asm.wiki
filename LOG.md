# LOG
Experimentos y log de aprendizaje del ensamblador del Z80 para el ZX-Spectrum

## 2023-07-12

En el ejemplo `01-test1.asm` estoy desarrollando mi propia rutina para mover una bala hacia la derecha píxel a pixel. Ya tengo una que funciona bien, aunque he detectado un bug. La bala se mueve con un pequeño salto (me falta algún fotograma). Me he dado cuenta que necesito crear rutinas para depurar los programas, así como Macros y definiciones para hacer más fáciles los programas en asm

Voy a empezar creando una interfaz gráfica para visualizar información. Empiezo creando un LED, para visualizar los bits...

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/Log/01-leds.png)

En este ejemplo se dibujan dos LEDs, uno encendido y otro apagado: `02-debug1-dark.asm`

```asm
include "zxspectrum.h"  

  org $8000
  
  ;-- Entrar en el Dark Mode
  BORDER BLACK
  CLS BLACK, GREEN

  ;-- Led apagado
  ld a, $00
  ld ($4000),a
  ld a, $3C
  ld ($4100),a
  ld a, $42
  ld ($4200),a
  ld a, $42
  ld ($4300),a
  ld a, $42
  ld ($4400),a
  ld a, $42
  ld ($4500),a
  ld a, $3C
  ld ($4600),a
  ld a, $00
  ld ($4700),a
  
  ;-- Led encendido
  ld a, $00
  ld ($4001),a
  ld a, $3C
  ld ($4101),a
  ld a, $7E
  ld ($4201),a
  ld a, $7E
  ld ($4301),a
  ld a, $7A
  ld ($4401),a
  ld a, $76
  ld ($4501),a
  ld a, $3C
  ld ($4601),a
  ld a, $00
  ld ($4701),a
    

inf: jr inf

    include "Video.asm"

    end $8000
```

En el fichero `zxspectrum.h` estoy metiendo las macros y definiciones:

```asm
;-- Colores del ZX Spectrum
;-- Para tinta, papel y borde
BLACK:    EQU 0
BLUE:     EQU 1
RED:      EQU 2
MAGENTA:  EQU 3
GREEN:    EQU 4
CYAN:     EQU 5
YELLOW:   EQU 6
WHITE:    EQU 7

;-- Puerto de salida para establecer el color del borde
BORDER_PORT: EQU $FE

;-------------------------------------------
;-- BORDER: Establecer el color del borde 
;-------------------------------------------
MACRO BORDER ,color
  ld a, color
  out (BORDER_PORT), a
ENDM

;------------------------------------------------------------------------
;-- CLS(paper, ink): Borrar la pantalla con los attributos indicados 
;------------------------------------------------------------------------
MACRO CLS ,paper,ink
  ld a, paper << 3 | ink
  call cls
ENDM
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-zx-spectrum-asm/blob/main/wiki/Log/02-leds.png)  

## 2023-07-13

Para depurar con facilidad voy a usar el teclado. Estoy leyendo la información del teclado de la wiki de speccy, que está muy bien:

https://wiki.speccy.org/cursos/ensamblador/teclado

Ahí hay una rutina para leer cualquier tecla. Hay que poner a 0 el byte alto de las direcciones **para activar todas las semifilas**




