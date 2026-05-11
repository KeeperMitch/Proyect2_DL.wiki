## 1. Descripción general

El subsistema de control administra la captura de los dos números ingresados desde el teclado hexadecimal. Su responsabilidad principal es determinar cuándo se está ingresando el primer número, cuándo el segundo, y cuándo debe presentarse el resultado de la suma en el display.

El subsistema está compuesto por cuatro módulos:

| Módulo | Función |
|---|---|
| `constructor_numero` | Construye un número decimal de hasta tres dígitos a partir de los dígitos ingresados por teclado |
| `control_entrada_fsm` | Máquina de estados que gobierna el flujo de ingreso del número A, del número B y la visualización del resultado |
| `reset_inicio` | Genera un reset activo en alto durante un período inicial al encender la FPGA, asegurando un arranque limpio |
| `selector_numero_display` | Selecciona cuál de los tres valores (A, B o resultado) se envía al subsistema de display |

---

## 2. Descripción de módulos

### 2.1. `constructor_numero.sv`

Recibe dígitos individuales de 4 bits y construye un número decimal de hasta
`MAX_DIGITOS` dígitos.

| Parámetro | Valor por defecto | Descripción |
|---|---|---|
| `WIDTH` | 11 | Ancho en bits de la salida (soporta hasta 2047; cubre el rango de 999) |
| `MAX_DIGITOS` | 3 | Cantidad máxima de dígitos aceptados |

Cada vez que `cargar_digito` está activo y el dígito es válido, el número se
actualiza con la operación:

```
numero <= (numero × 10) + digito
```

La multiplicación por 10 se realiza mediante desplazamientos de bits para evitar
multiplicadores hardware:

```systemverilog
numero_x10 = (numero << 3) + (numero << 1);  // x8 + x2 = x10
```

Si se ingresan los dígitos `1`, `2` y `3`, el módulo construye progresivamente:

```
0 → 1 → 12 → 123
```

> **Nota sobre sincronización:** las entradas `cargar_digito` y `digito` se
> registran un ciclo de reloj antes de usarse (`cargar_digito_r`, `digito_r`).
> Esto alinea la señal de carga con la lógica combinacional de la FSM y evita
> condiciones de carrera entre ambos módulos.

#### Señales principales

| Señal | Dirección | Descripción |
|---|---|---|
| `clk` | Entrada | Reloj principal del sistema |
| `rst` | Entrada | Reset síncrono: reinicia número y contador de dígitos |
| `limpiar` | Entrada | Borra el número almacenado sin necesidad de reset |
| `cargar_digito` | Entrada | Habilita la carga de un nuevo dígito |
| `digito` | Entrada (4 bits) | Dígito hexadecimal recibido desde el teclado |
| `numero` | Salida (11 bits) | Número decimal construido |
| `cantidad_digitos` | Salida (2 bits) | Cantidad de dígitos ingresados hasta el momento |
| `lleno` | Salida | Indica que se alcanzó el máximo de dígitos permitidos |

#### Condiciones de carga

El módulo solo acepta un nuevo dígito si se cumplen todas estas condiciones
simultáneamente:

| Condición | Descripción |
|---|---|
| `cargar_digito_r = 1` | El control habilitó la carga (señal registrada) |
| `lleno = 0` | Aún no se alcanzó el máximo de dígitos |
| `digito_r <= 9` | La tecla corresponde a un dígito decimal válido |

> Las teclas no numéricas (`A`–`F`, `*`, `#`) son ignoradas automáticamente por
> el módulo, ya que estas se emplean como teclas de control en la FSM.

---

### 2.2. `control_entrada_fsm.sv`

Implementa la máquina de estados principal del subsistema. Recibe las teclas
detectadas por el subsistema de teclado y genera las señales de control para
cargar dígitos, limpiar el sistema o calcular el resultado.

#### Estados

| Estado | Valor | Función |
|---|---|---|
| `INGRESO_A` | `2'd0` | Acepta dígitos decimales para construir el número A |
| `INGRESO_B` | `2'd1` | Acepta dígitos decimales para construir el número B |
| `MOSTRAR_RESULTADO` | `2'd2` | Muestra el resultado de la suma; no acepta nuevos dígitos |

#### Teclas especiales y su función

> Los códigos de tecla corresponden a la codificación del módulo `teclado_hex`.
> Las teclas `*` y `#` del teclado físico se mapean a `4'hE` y `4'hF`
> respectivamente.

| Tecla física | Código (`key_code`) | Función en la FSM |
|---|---|---|
| `*` | `4'hE` | Confirma el número A y transiciona a `INGRESO_B` |
| `#` | `4'hF` | Calcula la suma y transiciona a `MOSTRAR_RESULTADO` (solo desde `INGRESO_B`) |
| `C` | `4'hC` | Limpia todo el sistema y regresa a `INGRESO_A` desde cualquier estado |
| `D` | `4'hD` | Limpia todo el sistema y regresa a `INGRESO_A` desde cualquier estado |
| `0`–`9` | `4'h0`–`4'h9` | Se cargan como dígitos del número activo |

#### Señales de salida generadas

| Señal | Descripción |
|---|---|
| `cargar_a` | Habilita la carga de un dígito en el constructor del número A |
| `cargar_b` | Habilita la carga de un dígito en el constructor del número B |
| `limpiar` | Borra ambos números y reinicia el flujo de captura |
| `calcular` | Activa la suma aritmética (solo se emite desde `INGRESO_B` con `#`) |
| `seleccion_display` | Indica al selector qué valor mostrar en los displays |

Codificación de `seleccion_display`:

| Valor | Dato mostrado |
|---|---|
| `2'd0` | Número A (activo durante `INGRESO_A`) |
| `2'd1` | Número B (activo durante `INGRESO_B`) |
| `2'd2` | Resultado (activo durante `MOSTRAR_RESULTADO`) |

#### Implementación: estado registrado + salidas combinacionales

La FSM sigue el esquema estándar visto en clase: el registro de estado es
secuencial y las salidas son combinacionales puras dependientes del estado
actual y de las entradas.

```systemverilog
// Registro de estado (secuencial)
always_ff @(posedge clk) begin
    if (rst) estado <= INGRESO_A;
    else if (key_valid) begin
        if (key_code == 4'hC || key_code == 4'hD)
            estado <= INGRESO_A;
        else case (estado)
            INGRESO_A: if (key_code == 4'hE) estado <= INGRESO_B;
            INGRESO_B: if (key_code == 4'hF) estado <= MOSTRAR_RESULTADO;
            default: ;
        endcase
    end
end

// Salidas combinacionales
always_comb begin
    // ...
    if (key_valid) begin
        if (key_code == 4'hC || key_code == 4'hD)
            limpiar = 1'b1;
        else case (estado)
            INGRESO_A: if (es_digito && !a_lleno) cargar_a = 1'b1;
            INGRESO_B: begin
                if (es_digito && !b_lleno) cargar_b = 1'b1;
                else if (key_code == 4'hF)  calcular = 1'b1;
            end
        endcase
    end
end
```

---

### 2.3. `reset_inicio.sv`

Genera una señal de reset activo en alto durante un período definido al encender
la FPGA, garantizando que todos los módulos del sistema partan de un estado
conocido antes de comenzar a operar.

| Parámetro | Valor por defecto | Descripción |
|---|---|---|
| `CICLOS` | 5 000 000 | Duración del reset. Con CLK = 27 MHz → ~185 ms de reset inicial |

$$T_{reset} = \frac{5{,}000{,}000}{27{,}000{,}000} \approx 185\ \text{ms}$$

| Señal | Dirección | Descripción |
|---|---|---|
| `clk` | Entrada | Reloj principal |
| `rst_n` | Entrada | Reset externo del botón de la Tang Nano (activo en bajo) |
| `rst` | Salida | Reset interno activo en alto distribuido a todos los módulos |

> El módulo convierte la señal `rst_n` del botón físico (activo en bajo) al
> formato `rst` activo en alto utilizado de forma uniforme en todo el diseño.

---

### 2.4. `selector_numero_display.sv`

Multiplexor combinacional que selecciona cuál de los tres valores disponibles
se envía al subsistema de display según la señal `seleccion_display` de la FSM.

```systemverilog
case (seleccion_display)
    2'd0: numero_display = numero_a;
    2'd1: numero_display = numero_b;
    2'd2: numero_display = resultado;
endcase
```

| Señal | Dirección | Ancho | Descripción |
|---|---|---|---|
| `seleccion_display` | Entrada | 2 bits | Control de selección desde la FSM |
| `numero_a` | Entrada | 11 bits | Número A construido |
| `numero_b` | Entrada | 11 bits | Número B construido |
| `resultado` | Entrada | 11 bits | Resultado de la suma aritmética |
| `numero_display` | Salida | 11 bits | Valor seleccionado hacia el display |

---

## 3. Diagrama de estados de la FSM

```mermaid
stateDiagram-v2
    direction LR

    [*] --> INGRESO_A

    INGRESO_A --> INGRESO_A : 0-9 (si !a_lleno) / cargar_a
    INGRESO_A --> INGRESO_B : tecla * (4'hE)
    INGRESO_A --> INGRESO_A : tecla C o D / limpiar

    INGRESO_B --> INGRESO_B : 0-9 (si !b_lleno) / cargar_b
    INGRESO_B --> MOSTRAR_RESULTADO : tecla # (4'hF) / calcular
    INGRESO_B --> INGRESO_A : tecla C o D / limpiar

    MOSTRAR_RESULTADO --> MOSTRAR_RESULTADO : (espera)
    MOSTRAR_RESULTADO --> INGRESO_A : tecla C o D / limpiar
```

---

## 4. Diagrama de bloques del subsistema

```mermaid
flowchart LR

    RST_N[rst_n botón]
    CLK[clk 27 MHz]
    KEY[key_valid + key_code]

    RESET[reset_inicio]
    FSM[control_entrada_fsm]
    CONSA[constructor_numero A]
    CONSB[constructor_numero B]
    SEL[selector_numero_display]

    NUMA[numero_a 11 bits]
    NUMB[numero_b 11 bits]
    RES[resultado 11 bits]
    DISP[numero_display 11 bits]

    RST_N --> RESET
    CLK   --> RESET
    RESET -->|rst| FSM
    RESET -->|rst| CONSA
    RESET -->|rst| CONSB

    KEY --> FSM
    CONSA -->|a_lleno| FSM
    CONSB -->|b_lleno| FSM

    FSM -->|cargar_a| CONSA
    FSM -->|cargar_b| CONSB
    FSM -->|limpiar| CONSA
    FSM -->|limpiar| CONSB
    FSM -->|calcular| RES
    FSM -->|seleccion_display| SEL

    CONSA --> NUMA
    CONSB --> NUMB
    NUMA --> SEL
    NUMB --> SEL
    RES  --> SEL
    SEL  --> DISP

    classDef entrada fill:#D6EAF8,stroke:#1B4F72,stroke-width:2px,color:#000;
    classDef proceso fill:#D5F5E3,stroke:#145A32,stroke-width:2px,color:#000;
    classDef salida fill:#FADBD8,stroke:#922B21,stroke-width:2px,color:#000;

    class RST_N,CLK,KEY entrada;
    class RESET,FSM,CONSA,CONSB,SEL proceso;
    class NUMA,NUMB,RES,DISP salida;
```

---

## 5. Funcionamiento general

El sistema arranca con `reset_inicio` manteniendo `rst` en alto durante ~185 ms,
asegurando la inicialización de todos los módulos.

Al liberar el reset, la FSM entra en `INGRESO_A`. Los dígitos numéricos (`0`–`9`)
se cargan en el `constructor_numero` del número A mediante `cargar_a`, y el display
refleja el valor actual en tiempo real.

Al presionar `*` (`4'hE`), la FSM transiciona a `INGRESO_B`. A partir de ese
momento los dígitos se dirigen al constructor del número B y el display muestra B.

Al presionar `#` (`4'hF`) desde `INGRESO_B`, la FSM activa `calcular` por un ciclo
y pasa a `MOSTRAR_RESULTADO`, donde el `selector_numero_display` enruta el resultado
hacia el display.

Desde cualquier estado, las teclas `C` (`4'hC`) o `D` (`4'hD`) activan `limpiar`,
borran ambos constructores y regresan la FSM a `INGRESO_A`.

---

## 6. Ejemplo de operación

Operación deseada: `123 + 45`

Secuencia de teclas: `1 → 2 → 3 → * → 4 → 5 → #`

| Tecla | Código | Estado | Acción |
|---|---|---|---|
| `1` | `4'h1` | `INGRESO_A` | `cargar_a` → A = 1 |
| `2` | `4'h2` | `INGRESO_A` | `cargar_a` → A = 12 |
| `3` | `4'h3` | `INGRESO_A` | `cargar_a` → A = 123 |
| `*` | `4'hE` | `INGRESO_A` | Transición a `INGRESO_B` |
| `4` | `4'h4` | `INGRESO_B` | `cargar_b` → B = 4 |
| `5` | `4'h5` | `INGRESO_B` | `cargar_b` → B = 45 |
| `#` | `4'hF` | `INGRESO_B` | `calcular` → transición a `MOSTRAR_RESULTADO` |

Resultado esperado en display:

```
A = 123,  B = 45,  Resultado = 168
```

---

## 7. Verificación mediante testbench

La verificación se realizó con el archivo `tb_control_entrada.sv`, que comprueba
que la FSM responde correctamente a las teclas de entrada y genera las señales de
control esperadas para cada estado.

![Resultado testbench control](https://raw.githubusercontent.com/Andy2335/Py02DispSec/main/doc/Imagenes/Cptura%20control%20tb.png)

---

## 8. Captura general de ondas

![Ondas generales control](https://raw.githubusercontent.com/Andy2335/Py02DispSec/main/doc/Imagenes/Camptura%20wv%20tb.png)

---

## 9. Créditos

El diseño, implementación y verificación de este subsistema fue realizado por
**Mariana Solano** ([Mariana0500](https://github.com/Mariana0500))).