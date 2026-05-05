# Laboratorio POST-2 – Unidad 8: Operaciones con Cadenas y Aritmética

**Asignatura:** Arquitectura de Computadores  
**Nombre:** Juan Rincón

---

## Descripción General

Este laboratorio implementa en NASM bajo DOSBox operaciones aritméticas de precisión múltiple de 32 bits usando **ADC** y **SBB**, realiza sumas y restas BCD empaquetadas con **DAA** y **DAS**, y construye una mini calculadora de enteros que usa **MUL** y **DIV** con conversión ASCII/binaria, verificando los resultados mediante los checkpoints propuestos en DOSBox.

> **Prerrequisito:** Haber completado Post-Contenido 1 (instrucciones de cadena).

---

## Entorno de Desarrollo

| Herramienta | Versión |
|---|---|
| DOSBox | 0.74 o superior |
| NASM (Netwide Assembler) | Disponible en el entorno DOSBox |
| Editor de texto | Notepad++, VS Code o similar |

---

## Estructura del Repositorio

```
apellido-post2-u8/
├── post2.asm       # Pasos 1 y 2: Aritmética de 32 bits con ADC y SBB
├── post2b.asm      # Pasos 3 y 4: Aritmética BCD empaquetada con DAA y DAS
├── post2c.asm      # Paso 5: Mini calculadora con MUL y DIV
├── capturas/
└── README.md
```

---

## Descripción de las Instrucciones Aritméticas Utilizadas

### ADC y SBB – Aritmética de Precisión Múltiple de 32 bits

En modo real de 16 bits, los registros son de 16 bits, por lo que los números de 32 bits se representan en **pares de registros**: la parte alta en `DX` y la parte baja en `AX` (notación `DX:AX`).

**ADC (Add with Carry):** suma dos operandos más el flag de acarreo `CF`. Esto permite encadenar sumas de 16 bits para construir sumas de 32, 48, 64 bits o más.

**SBB (Subtract with Borrow):** resta el operando y el flag `CF` (usado como bit de préstamo). Permite encadenar restas de la misma forma.

| Operación | Instrucción parte baja | Instrucción parte alta | Propaga |
|---|---|---|---|
| Suma 32 bits | `ADD ax, bx` | `ADC dx, cx` | CF de ADD |
| Resta 32 bits | `SUB ax, bx` | `SBB dx, cx` | CF de SUB (borrow) |

**Ejemplo de suma:**
```
A = 0x0001FFFF (DX=0001h, AX=FFFFh)
B = 0x00010001 (CX=0001h, BX=0001h)

ADD ax, bx  →  FFFFh + 0001h = 0000h, CF=1  (acarreo generado)
ADC dx, cx  →  0001h + 0001h + CF(1) = 0003h

Resultado: DX:AX = 0003:0000h = 0x00030000
```

**Ejemplo de resta con borrow:**
```
A = 0x00030000 (DX=0003h, AX=0000h)
B = 0x00010001 (CX=0001h, BX=0001h)

SUB ax, bx  →  0000h - 0001h = FFFFh, CF=1  (préstamo generado)
SBB dx, cx  →  0003h - 0001h - CF(1) = 0001h

Resultado: DX:AX = 0001:FFFFh = 0x0001FFFF
```

---

### DAA y DAS – Aritmética BCD Empaquetada

El **BCD empaquetado** (Binary Coded Decimal) almacena dos dígitos decimales por byte: el nibble alto contiene las decenas y el nibble bajo las unidades. Por ejemplo, el número decimal 47 se representa como `47h`.

El problema es que una suma binaria normal puede producir resultados no válidos en BCD (nibbles con valores del `Ah` al `Fh`). Las instrucciones de ajuste corrigen esto:

**DAA (Decimal Adjust after Addition):** se ejecuta inmediatamente después de `ADD AL, ...`. Verifica el nibble bajo y el flag `AF`; si el nibble bajo es mayor a 9 o `AF=1`, suma 6 a ese nibble. Luego verifica el nibble alto con el mismo criterio usando `CF`.

**DAS (Decimal Adjust after Subtraction):** se ejecuta inmediatamente después de `SUB AL, ...`. Aplica la corrección inversa: resta 6 al nibble bajo si es inválido.

**Ejemplo DAA:**
```
47h + 38h = 7Fh  (binario, nibble bajo F > 9 → inválido en BCD)
DAA           →  7Fh + 06h = 85h  (correcto: 47 + 38 = 85)
```

**Ejemplo DAS:**
```
73h - 28h = 4Bh  (binario, nibble bajo B > 9 → inválido)
DAS           →  4Bh - 06h = 45h  (correcto: 73 - 28 = 45)
```

**Extracción de dígitos para imprimir:** como el resultado BCD está en `AL`, se extraen los dos dígitos separando los nibbles:
```asm
shr al, 4     ; nibble alto → decenas
add al, 30h   ; convertir a ASCII
; ... imprimir
and al, 0Fh   ; nibble bajo → unidades
add al, 30h   ; convertir a ASCII
```

---

### MUL y DIV – Multiplicación y División sin Signo

**MUL operando (8 bits):** multiplica `AL` por el operando de 8 bits. El resultado de 16 bits queda en `AX`. Para dígitos 0–9, el máximo resultado es 9×9=81, que cabe perfectamente en `AX`.

**DIV operando (8 bits):** divide `AX` entre el operando de 8 bits. El cociente queda en `AL` y el resto en `AH`. Si el divisor es 0, se genera una excepción de división por cero, por lo que siempre se verifica antes de ejecutar `DIV`.

**Conversión ASCII ↔ binario:**
- ASCII a binario: `sub al, 30h` (el código ASCII de `'0'` es `30h`)
- Binario a ASCII (un dígito): `add al, 30h`
- Binario a ASCII (múltiples dígitos): se usa `DIV` repetido por 10, apilando los dígitos en la pila y luego extrayéndolos en orden inverso para imprimirlos de mayor a menor peso.

---

## Programas del Laboratorio

### Pasos 1 y 2: `post2.asm` – Aritmética de 32 bits (ADC y SBB)

Implementa suma y resta de números de 32 bits representados como pares `DX:AX` y `CX:BX`. Verifica el resultado con `CMP` e imprime el mensaje de éxito o error correspondiente.

**Casos verificados:**

| Operación | A | B | Resultado esperado |
|---|---|---|---|
| Suma | `0x0001FFFF` | `0x00010001` | `0x00030000` (DX=0003h, AX=0000h) |
| Resta | `0x00030000` | `0x00010001` | `0x0001FFFF` (DX=0001h, AX=FFFFh) |

**Salida esperada:**
```
Suma OK: 0003:0000
Resta OK
```

✅ **Checkpoint 1 (ADC):** `DX=0003h` y `AX=0000h` confirman que el acarreo de la suma de las partes bajas (`FFFFh + 0001h = CF=1`) fue propagado correctamente por `ADC`.

✅ **Checkpoint 2 (SBB):** `DX=0001h` y `AX=FFFFh` confirman que `SBB` propagó el bit de préstamo desde la resta de las partes bajas (`0000h - 0001h`, CF=1).

---

### Pasos 3 y 4: `post2b.asm` – Aritmética BCD (DAA y DAS)

Realiza sumas y restas de números BCD empaquetados y aplica el ajuste decimal correspondiente. Imprime los dígitos del resultado extrayendo los nibbles alto y bajo de `AL`.

**Casos verificados:**

| Operación | Operando 1 | Operando 2 | Sin ajuste | Con ajuste (correcto) |
|---|---|---|---|---|
| DAA (suma) | `47h` | `38h` | `7Fh` ❌ | `85h` ✅ |
| DAA borde | `99h` | `01h` | `9Ah` ❌ | `00h` + CF=1 ✅ |
| DAS (resta) | `73h` | `28h` | `4Bh` ❌ | `45h` ✅ |
| DAS préstamo | `20h` | `01h` | `1Fh` ❌ | `19h` ✅ |

**Salida esperada:**
```
BCD suma: 85
DAS OK: 45
```

✅ **Checkpoint 3 (DAA):** el resultado `85` demuestra que `DAA` corrigió el nibble bajo inválido `Fh` sumando 6. Sin `DAA` el resultado impreso sería `7F`.

✅ **Checkpoint 4 (DAS):** el resultado `45` confirma que `DAS` corrigió el nibble bajo `Bh` restando 6. El segundo caso (`20-01=19`) verifica la corrección cuando el nibble bajo supera 9 por préstamo.

---

### Paso 5: `post2c.asm` – Mini Calculadora (MUL y DIV)

Lee dos dígitos (0–9) del teclado con `INT 21h / AH=01h`, los convierte de ASCII a binario, lee el operador (`*` o `/`), ejecuta la operación correspondiente y muestra el resultado decimal usando la subrutina `imprimirAX` (conversión binario→decimal por divisiones sucesivas entre 10).

**Casos de prueba:**

| Entrada | Operación | Resultado esperado |
|---|---|---|
| `7 * 8` | `MUL`: AX = 7 × 8 | `Resultado: 56` |
| `9 / 3` | `DIV`: AL = 9 ÷ 3 | `Resultado: 3` |
| `5 / 0` | División por cero detectada | `Division por cero.` |

**Salida esperada (ejemplo):**
```
Primer operando (0-9): 7
Segundo operando (0-9): 8
Operacion (* o /): *
Resultado: 56
```

**Lógica de `imprimirAX`:** divide `AX` repetidamente entre 10, apila cada resto (dígito en orden inverso) e incrementa un contador `CX`. Al terminar el bucle, extrae los dígitos de la pila convirtiéndolos a ASCII (`+ 30h`) e imprimiéndolos en el orden correcto.

✅ **Checkpoint 5:** la calculadora produce `56` para `7×8`, `3` para `9/3` y muestra el mensaje de error ante división por cero. La conversión binario→ASCII funciona correctamente para resultados de uno y dos dígitos.

---

## Instrucciones de Compilación (Resumen)

Dentro de DOSBox, navegar a la carpeta con los archivos `.asm` y ejecutar:

```
nasm -f bin prog_a.asm -o prog_a.com
nasm -f bin prog_b.asm -o prog_b.com
nasm -f bin prog_c.asm -o prog_c.com
```

---