## 1. Descripción general

El subsistema de lectura del teclado se encarga de capturar el valor de cada tecla presionada en un teclado mecánico hexadecimal de formato 4×4, entregando al resto del sistema una señal de dato válido (`key_valid`) y el código de la tecla (`key_code`) completamente sincronizados al reloj interno de 27 MHz.

El teclado está organizado en una matriz de 4 filas por 4 columnas. Para determinar qué tecla fue accionada, el subsistema aplica la técnica de barrido de columnas con fase doble: se habilita una columna a la vez de forma cíclica llevándola a nivel bajo y, tras un tick de estabilización, se muestrea el estado de las cuatro filas. Si alguna fila presenta nivel bajo durante el barrido de una columna determinada, el par fila-columna resultante identifica unívocamente la tecla presionada.

> **Nota sobre la arquitectura final:** durante el desarrollo se evaluó una arquitectura modular con submódulos separados (`escaner_teclado`, `sincronizador`,
> `antirrebote`, `decodificador_teclado`). Tras las pruebas físicas en la FPGA, la lógica fue consolidada en un único módulo `teclado_hex` para garantizar el
> correcto temporizado de barrido y la detección anti-repetición. El módulo `generador_tick` se mantiene independiente por ser reutilizado por otros
> subsistemas.

### Módulos del subsistema

| Módulo | Estado final | Función |
|---|---|---|
| `generador_tick` | Módulo independiente | Divide el reloj de 27 MHz para generar el pulso `scan_tick` (1 ms por defecto) |
| `teclado_hex` | Módulo integrado | Contiene internamente el barrido, sincronización, detección de fila, decodificación y control anti-repetición |
| `escaner_teclado` | Referencia / no instanciado en top | Módulo auxiliar de barrido; su lógica fue absorbida dentro de `teclado_hex` |

---

## 2. Diagrama de bloques

```mermaid
flowchart LR

    CLK[Clock 27 MHz]
    RST[Reset]

    TICK[generador_tick]
    TOP[teclado_hex]
    TECLADO[Teclado Hexadecimal 4x4]

    OUT1[key_valid]
    OUT2[key_code 4 bits]

    CLK --> TICK
    RST --> TICK
    TICK -->|scan_tick| TOP

    CLK --> TOP
    RST --> TOP

    TOP -->|cols 4 bits| TECLADO
    TECLADO -->|rows_async 4 bits| TOP

    TOP --> OUT1
    TOP --> OUT2

    classDef entrada fill:#D6EAF8,stroke:#1B4F72,stroke-width:2px,color:#000;
    classDef proceso fill:#D5F5E3,stroke:#145A32,stroke-width:2px,color:#000;
    classDef hardware fill:#FCF3CF,stroke:#7D6608,stroke-width:2px,color:#000;
    classDef salida fill:#FADBD8,stroke:#922B21,stroke-width:2px,color:#000;

    class CLK,RST entrada;
    class TICK,TOP proceso;
    class TECLADO hardware;
    class OUT1,OUT2 salida;
```

### Bloques internos de `teclado_hex`

```mermaid
flowchart TD
    ST[scan_tick]
    PH[Control de fase\ndrive → sample]
    COL[Barrido de columnas\ncol_idx + cols]
    SYNC[Sincronizador doble FF\nrows_async → rows_s2]
    DET[Detección de fila\nrow_found + row_idx]
    DEC[Decodificador\nrow_idx + col_idx → cur_key]
    LOCK[Control anti-repetición\nlocked + any_key_this_scan]
    OUT[key_valid / key_code]

    ST --> PH
    PH --> COL
    PH --> LOCK
    COL --> DEC
    SYNC --> DET
    DET --> DEC
    DET --> LOCK
    DEC --> LOCK
    LOCK --> OUT
```

---

## 3. Descripción de módulos

### 3.1. `generador_tick.sv`

Produce un pulso de un ciclo de reloj cada `DIV` ciclos del reloj principal,
generando una base de tiempo lenta a partir de los 27 MHz del sistema.

| Parámetro | Valor por defecto | Descripción |
|---|---|---|
| `DIV` | 27000 | Divisor de frecuencia. Con CLK = 27 MHz → tick cada 1 ms |

$$f_{tick} = \frac{27{,}000{,}000}{27{,}000} = 1{,}000\ \text{Hz}
\quad \Rightarrow \quad T_{tick} = 1\ \text{ms}$$

Con cuatro columnas y fase doble (drive + sample), cada columna se barre
una vez cada 8 ms (4 columnas × 2 fases × 1 ms).

---

### 3.2. `teclado_hex.sv` — Módulo principal integrado

Concentra toda la lógica del subsistema. Sus puertos son:

```systemverilog
module teclado_hex(
    input  logic       clk,
    input  logic       rst,
    input  logic       scan_tick,
    input  logic [3:0] rows_async,
    output logic [3:0] cols,
    output logic       key_valid,
    output logic [3:0] key_code
);
```

#### 3.2.1. Control de fase y barrido de columnas

El barrido opera en dos fases por columna, controladas por la señal interna `phase`:

| `phase` | Acción |
|---|---|
| `0` (drive) | Se activa la columna (`cols`). Se espera un tick para que la señal se estabilice |
| `1` (sample) | Se leen las filas sincronizadas. Si `col_idx == 3`, se avanza al siguiente ciclo |

```systemverilog
if (scan_tick) begin
    if (phase == 0) phase <= 1;
    else begin
        phase   <= 0;
        col_idx <= col_idx + 1;
    end
end
```

Codificación de columnas activa en bajo:

| `col_idx` | `cols[3:0]` | Columna activa |
|---|---|---|
| 0 | `4'b1110` | Columna 0 |
| 1 | `4'b1101` | Columna 1 |
| 2 | `4'b1011` | Columna 2 |
| 3 | `4'b0111` | Columna 3 |

#### 3.2.2. Sincronizador de filas (doble flip-flop)

Las señales `rows_async` son asincrónicas respecto al reloj interno y se sincronizan
mediante dos registros en cascada para eliminar el riesgo de metaestabilidad:

```systemverilog
always_ff @(posedge clk) begin
    rows_s1 <= rows_async;
    rows_s2 <= rows_s1;
end
```

El tiempo de resolución disponible entre etapas con CLK = 27 MHz es:

$$T_{resolución} = \frac{1}{27\ \text{MHz}} \approx 37\ \text{ns}$$

Este intervalo es suficiente para que la probabilidad de fallo por metaestabilidad
sea despreciable en una aplicación de baja frecuencia como la lectura de teclado.

> **Nota:** en la arquitectura modular original existía un módulo `antirrebote` independiente con un contador de estabilidad de 5 ms (`COUNT_MAX = 135000`).
> En la implementación consolidada final, el filtrado de rebotes se logra implícitamente mediante el esquema de fase doble y el mecanismo de bloqueo
> anti-repetición, que en conjunto garantizan el registro de una única pulsación por tecla.

#### 3.2.3. Detección de fila activa

Lógica combinacional con prioridad sobre `rows_s2` (activo en bajo):

```systemverilog
if      (rows_s2[0] == 0) begin row_found = 1; row_idx = 0; end
else if (rows_s2[1] == 0) begin row_found = 1; row_idx = 1; end
else if (rows_s2[2] == 0) begin row_found = 1; row_idx = 2; end
else if (rows_s2[3] == 0) begin row_found = 1; row_idx = 3; end
```

#### 3.2.4. Decodificador de tecla

Convierte el par `{row_idx, col_idx}` en un código hexadecimal de 4 bits:

```
         COL0   COL1   COL2   COL3
ROW0      1      2      3      A
ROW1      4      5      6      B
ROW2      7      8      9      C
ROW3      * →E   0      # →F   D
```

#### 3.2.5. Control anti-repetición

Previene que una misma pulsación genere múltiples eventos `key_valid` mediante
dos señales internas:

| Señal | Descripción |
|---|---|
| `locked` | Activo mientras haya alguna tecla presionada. Bloquea nuevas detecciones |
| `any_key_this_scan` | Se activa si se detectó alguna tecla en el ciclo de barrido actual |

El bloqueo se libera únicamente al completar un barrido completo sin detectar ninguna fila activa, confirmando que la tecla fue liberada:

```systemverilog
if (col_idx == 3) begin
    if (!any_key_this_scan && !row_found)
        locked <= 0;
    any_key_this_scan <= 0;
end
```

---

## 4. Interfaces del subsistema

### Entradas

| Puerto | Ancho | Descripción |
|---|---|---|
| `clk` | 1 bit | Reloj principal 27 MHz |
| `rst` | 1 bit | Reset síncrono activo en alto |
| `scan_tick` | 1 bit | Pulso de habilitación proveniente de `generador_tick` |
| `rows_async` | 4 bits | Señales de fila del teclado (asincrónicas, activo en bajo) |

### Salidas

| Puerto | Ancho | Descripción |
|---|---|---|
| `cols` | 4 bits | Señales de columna hacia el teclado (activo en bajo) |
| `key_valid` | 1 bit | Pulso de un ciclo de reloj indicando tecla válida detectada |
| `key_code` | 4 bits | Código hexadecimal de la tecla presionada |

---

## 5. Verificación funcional

La verificación se realizó mediante `tb_teclado_hex.sv`, que simula el barrido de columnas y la presión de cada una de las 16 teclas, comparando `key_code` con el valor esperado para cada combinación fila-columna.

### Resultado de simulación

```
OK tecla 1 detectada correctamente: 1
OK tecla 2 detectada correctamente: 2
OK tecla 3 detectada correctamente: 3
OK tecla A detectada correctamente: a
OK tecla 4 detectada correctamente: 4
OK tecla 5 detectada correctamente: 5
OK tecla 6 detectada correctamente: 6
OK tecla B detectada correctamente: b
OK tecla 7 detectada correctamente: 7
OK tecla 8 detectada correctamente: 8
OK tecla 9 detectada correctamente: 9
OK tecla C detectada correctamente: c
OK tecla * detectada correctamente: e
OK tecla 0 detectada correctamente: 0
OK tecla # detectada correctamente: f
OK tecla D detectada correctamente: d

TODAS LAS PRUEBAS PASARON: 16/16
```
![Resultado del testbench](https://raw.githubusercontent.com/Andy2335/Py02DispSec/main/doc/Imagenes/Captura%20de%20pantalla%202026-04-28%20204751.png)

---

## 6. Captura general de ondas

![Captura de ondas generales](https://raw.githubusercontent.com/Andy2335/Py02DispSec/main/doc/Imagenes/Captura%20de%20pantalla%202026-04-28%20205900.png)

---

## 7. Créditos

El diseño, implementación y verificación de este subsistema fue realizado por
**Mariana Solano** ([Mariana0500](https://github.com/Mariana0500))).