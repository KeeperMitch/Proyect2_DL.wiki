## 1. Descripción general

El subsistema recibe dos valores binarios de 11 bits que representan los operandos ingresados por el usuario, previamente capturados y almacenados en la FPGA por los subsistemas de teclado y control de entrada. A partir de estos, se ejecuta una suma sincrónica y el resultado se transfiere al subsistema de display de 7 segmentos para su presentación al usuario.


## 2. Arquitectura

El módulo emplea registros secuenciales para calcular y almacenar la suma de ambos
operandos. Opera con el reloj de sistema de 27 MHz y actualiza su resultado en cada
flanco positivo de reloj.

<img width="1000"  src="https://github.com/user-attachments/assets/43dcc9a3-ee75-4a74-bad9-e6691b0bbc75" />


## 3. Diagrama de bloques

```mermaid
flowchart TB
    subgraph Entradas
        A["dato_a [10:0]"]
        B["dato_b [10:0]"]
        CLK["clk"]
        RST["rst"]
    end
    subgraph Logica_Combinacional
        SUM["Sumador binario de 11 bits"]
        EXT["suma_extendida [11:0]"]
    end
    subgraph Logica_Secuencial
        REG["Registro de salida<br/>always_ff<br/>posedge clk / posedge rst"]
    end
    subgraph Salidas
        RES["resultado [10:0]"]
        OV["overflow"]
    end
    A --> SUM
    B --> SUM
    SUM --> EXT
    EXT -->|"bits [10:0]"| REG
    EXT -->|"bit [11]"| REG
    CLK --> REG
    RST --> REG
    REG --> RES
    REG --> OV
```

---

## 4. Implementación en SystemVerilog

El código fuente del módulo se encuentra en el repositorio:

[suma_aritmetica_11bits.sv](https://github.com/KeeperMitch/Proyect2_DL/blob/main/src/Modulos/Calculo_Suma/suma_aritmetica_11bits.sv)


## 5. Verificación mediante testbench

El archivo de pruebas se encuentra en el repositorio:

[suma_aritmetica_8bits_tb.sv](https://github.com/KeeperMitch/Proyect2_DL/blob/main/src/Principal/sim/suma_aritmetica_8bits_tb.sv)


## 6. Créditos

El diseño, implementación y verificación de este subsistema fue realizado por
**Andy** ([@Andy2335](https://github.com/Andy2335)).