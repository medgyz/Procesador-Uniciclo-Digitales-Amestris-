# Procesador RISC-V uniciclo — Proyecto Final, Capítulo 3

**Curso:** EL-3310 Diseño de Sistemas Digitales — Instituto Tecnológico de Costa Rica

**Profesor:** Ing. Michael González Vega

**Grupo:** Amestris (Grupo 1)

**Entrega:** 2 de diciembre de 2026 · **Defensa:** 4 de diciembre de 2026

Procesador RISC-V (RV32I parcial) uniciclo escrito en SystemVerilog. Ejecuta una instrucción por ciclo. Respecto al Capítulo 2, el procesador ahora puede **modificar el flujo de ejecución** mediante bifurcaciones condicionales y saltos, conservando las siete instrucciones anteriores.

## Integrantes y roles

| Integrante | Rol |
|---|---|
| Kevin Méndez Carvajal | Diseño e implementación del hardware  |
| John Hibbert Bonilla | Verificación  |
| Ximena Araya Brenes | Documentación  |
| Jason Ulloa Picado | Líder |

Se realizó un cambio entre el líder y la documentación

## Instrucciones soportadas

Las instrucciones asignadas al Grupo 1 son `beq`, `jal` (comunes) y `bne`, `blt` (adicionales).

| Instrucción | Formato | Operación | Cap. |
|---|---|---|:---:|
| `add rd, rs1, rs2` | R | `rd = rs1 + rs2` | 2 |
| `sub rd, rs1, rs2` | R | `rd = rs1 - rs2` | 2 |
| `and rd, rs1, rs2` | R | `rd = rs1 & rs2` | 2 |
| `or rd, rs1, rs2` | R | `rd = rs1 \| rs2` | 2 |
| `addi rd, rs1, imm` | I | `rd = rs1 + imm` | 2 |
| `lw rd, imm(rs1)` | I | `rd = Mem[rs1 + imm]` | 2 |
| `sw rs2, imm(rs1)` | S | `Mem[rs1 + imm] = rs2` | 2 |
| `beq rs1, rs2, off` | B | si `rs1 == rs2`: `PC = PC + off`; si no, `PC = PC + 4` | **3** |
| `bne rs1, rs2, off` | B | si `rs1 != rs2`: `PC = PC + off`; si no, `PC = PC + 4` | **3** |
| `blt rs1, rs2, off` | B | si `rs1 < rs2` (con signo): `PC = PC + off`; si no, `PC = PC + 4` | **3** |
| `jal rd, off` | J | `rd = PC + 4`; `PC = PC + off` | **3** |

Los desplazamientos son relativos al PC de la instrucción actual, en bytes, con el bit 0 implícito en cero. Las instrucciones no soportadas no modifican registros, memoria ni el flujo (todas las señales de control quedan en su valor por defecto).

## Estructura del repositorio

```
src/
  alu.sv                  # Cap. 1 + LessThan (Cap. 3)
  register_file.sv        # Cap. 1 (lectura combinacional, escritura en flanco positivo, x0 = 0)
  imm_gen.sv              # Cap. 1 + formatos B y J (Cap. 3)
  mux.sv                  # Cap. 1 (módulo mux2to1, parametrizable con WIDTH)
  program_counter.sv      # Cap. 2
  instruction_memory.sv   # Cap. 2
  data_memory.sv          # Cap. 2
  control_unit.sv         # Cap. 2 + PCSrc, Zero/LessThan, ResultSrc de 2 bits (Cap. 3)
  riscv_uniciclo.sv       # Top / datapath (+ PC_branch, MUX_PC, resultado de 3 vías)
testbench/
  tb_riscv_top.sv         # Integración: regresión (Cap. 2) + pruebas de Cap. 3
  tb_control_unit.sv      # Unitaria: unidad de control (15 casos)
  alu_tb.sv               # Unitaria: ALU, incluye LessThan (13 casos)
  imm_gen_tb.sv           # Unitaria: inmediatos I, S, B, J (9 casos)
  register_file_tb.sv  mux_tb.sv  tb_program_counter.sv
  tb_instruction_memory.sv  tb_data_memory.sv
  program_custom.mem      # Programa propio en hexadecimal (referencia; no se carga automáticamente)
docs/
  datapath.png            # Diagrama propio del datapath (Cap. 3)
  informe.tex / informe.pdf
README.md
```

## Cómo simular

### EDA Playground

Enlace a la simulación de integración (`tb_riscv_top`): [PEGAR ENLACE DE EDA PLAYGROUND DEL CAPÍTULO 3]

Enlaces complementarios (pruebas unitarias por módulo):

| Módulo | Enlace |
|---|---|
| Instruction Memory | <https://edaplayground.com/x/pCAq> |
| Program Counter | <https://edaplayground.com/x/vfWT> |
| Control Unit | <https://edaplayground.com/x/NMM5> |
| Data Memory | <https://edaplayground.com/x/eYhe> |

### Local (Icarus Verilog)

```bash
# Integración (regresión + Capítulo 3)
iverilog -g2012 -o sim/riscv_top_sim src/*.sv testbench/tb_riscv_top.sv
vvp sim/riscv_top_sim

# Unitarias
iverilog -g2012 -o sim/alu_sim          src/alu.sv          testbench/alu_tb.sv          && vvp sim/alu_sim
iverilog -g2012 -o sim/imm_gen_sim      src/imm_gen.sv      testbench/imm_gen_tb.sv      && vvp sim/imm_gen_sim
iverilog -g2012 -o sim/control_unit_sim src/control_unit.sv testbench/tb_control_unit.sv && vvp sim/control_unit_sim
```

Cada comprobación imprime `[PASS]` o `[FAIL]` con el valor obtenido y el esperado. `tb_riscv_top` cierra con `SYSTEM PASS` / `SYSTEM FAIL` y el conteo de fallos.

> **Nota:** `ALU-07` en `alu_tb.sv` es una **prueba de fallo intencional** (espera 9 para 5 + 3) y siempre reporta FAIL por diseño.

### Cómo se cargan los programas

`instruction_memory` no lee archivos. El testbench escribe las instrucciones de forma jerárquica (`dut.IMEM.memi[i] = 32'h...`), aplica reset y ejecuta un número fijo de ciclos con `repeat (N) @(posedge clk)`; ese número es el límite de ciclos de cada programa. Luego compara registros y memoria con los valores esperados.

## Datapath y señales de control

El diagrama actualizado está en `docs/datapath.png` (no dibuja las compuertas `~reset` sobre `RegWrite` y `MemWrite`). Las rutas nuevas son:

- **PC + 4:** sumador con la constante 4 → entrada 0 de `MUX_PC` y entrada `10` del multiplexor de resultado.
- **PC + inmediato:** `PC_branch = PC + ImmExt` → entrada 1 de `MUX_PC`.
- **Siguiente PC:** `MUX_PC` selecciona con `PCSrc`.
- **Comparación:** la ALU resta (`ALUControl = SUB`) y entrega `Zero` y `LessThan`; la unidad de control genera `PCSrc`.
- **Retorno de PC + 4:** `ResultSrc = 10` lleva `PC + 4` a `WD3` (para `jal`).

### Codificaciones

| Señal | Valor | Significado |
|---|---|---|
| `ImmSrc` | `00` / `01` / `10` / `11` | I / S / B / J |
| `ResultSrc` | `00` / `01` / `10` | ALU / memoria de datos / PC + 4 (el valor `11` no se usa) |
| `PCSrc` | `0` / `1` | PC + 4 / PC + ImmExt |
| `ALUControl` | `0000` / `0001` / `0010` / `0011` | ADD / SUB / AND / OR |

### Tabla de control

| Instr. | RegWrite | ALUSrc | MemWrite | ResultSrc | ImmSrc | ALUControl | PCSrc |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `add`  | 1 | 0 | 0 | 00 | 00 | 0000 | 0 |
| `sub`  | 1 | 0 | 0 | 00 | 00 | 0001 | 0 |
| `and`  | 1 | 0 | 0 | 00 | 00 | 0010 | 0 |
| `or`   | 1 | 0 | 0 | 00 | 00 | 0011 | 0 |
| `addi` | 1 | 1 | 0 | 00 | 00 | 0000 | 0 |
| `lw`   | 1 | 1 | 0 | 01 | 00 | 0000 | 0 |
| `sw`   | 0 | 1 | 1 | 00 | 01 | 0000 | 0 |
| `beq`  | 0 | 0 | 0 | 00 | 10 | 0001 | `Zero` |
| `bne`  | 0 | 0 | 0 | 00 | 10 | 0001 | `~Zero` |
| `blt`  | 0 | 0 | 0 | 00 | 10 | 0001 | `LessThan` |
| `jal`  | 1 | 0 | 0 | 10 | 11 | 0000 (no relevante) | 1 |

Un `opcode` B con `funct3` no soportado deja `PCSrc = 0` y `RegWrite = MemWrite = 0`.

### Decisiones de diseño

- **`PCSrc` se genera en la unidad de control**, que recibe `Zero` y `LessThan` de la ALU. El datapath conserva un solo multiplexor para el PC.
- **`blt` reutiliza la resta de la ALU.** El signo de `A − B` es incorrecto si la resta desborda, por lo que se corrige:
  ```systemverilog
  assign Overflow = (A[31] ^ B[31]) & (A[31] ^ Result[31]);
  assign LessThan = (ALUControl == 4'b0001) ? (Result[31] ^ Overflow) : 1'b0;
  ```
  `LessThan` solo es válida con `ALUControl = SUB` y vale 0 en otro caso. Ejemplo límite: `0x80000000 < 1` → resta = `0x7FFFFFFF`, `Overflow = 1`, `LessThan = 1`.
- **`ResultSrc` pasa de 1 a 2 bits.** El multiplexor de resultado de tres vías se implementa con `always_comb`/`case`.
- **Sin escrituras no deseadas en bifurcaciones:** `RegWrite = 0` y `MemWrite = 0` en `beq`, `bne` y `blt`.
- **Reset:** síncrono, activo en alto. En el flanco positivo con `reset = 1`, `PC <= 0x00000000`.
- **Escrituras inhibidas durante el reset:** `RegWrite_g = RegWrite & ~reset` y `MemWrite_g = MemWrite & ~reset` alimentan al banco de registros y a la memoria de datos, de modo que la instrucción de la dirección 0 no escribe mientras `reset` está activo. La unidad de control no cambia.
- **Memorias:** 256 palabras de 32 bits, indexadas con `Address[9:2]`; no se detectan accesos desalineados. Las direcciones por encima de `0x3FC` se repiten.
- **Fuera de alcance:** `jalr`, `bge`, `bltu`, `bgeu`, pipeline, caché, excepciones.

## Programas utilizados

| Prueba | Programa | Instrucciones clave |
|---|---|---|
| 1 | Ilustrativo del Cap. 2 (regresión) | `addi`, `add`, `sub`, `sw`, `lw` |
| 2 | Propio del Cap. 2 (regresión) | las 7 instrucciones del Cap. 2 |
| 3 | `beq` tomado | `beq x1,x2,+8` (`00208463`), x1 = x2 = 5 |
| 4 | `beq` no tomado | x1 = 5, x2 = 7 |
| 5 | `bne` tomado | `bne x1,x2,+8` (`00209463`), x1 = 5, x2 = 7 |
| 6 | `bne` no tomado | x1 = x2 = 5 |
| 7 | `bne` con desplazamiento negativo (bucle de 3 iteraciones) | `bne x1,x2,-4` (`FE209EE3`) |
| 8 | `blt` tomado con signos distintos | `blt x1,x2,+8` (`0020C463`), x1 = −3, x2 = 5 |
| 9 | `blt` no tomado con signos distintos | x1 = 5, x2 = −3 |
| 10 | `jal` | `jal x5,+8` (`008002EF`); x5 = 8, se omite una instrucción |
| 11 | Registro x0 | `addi x0,x0,5` |

Las codificaciones se validaron decodificando sus campos contra los formatos RV32I.

## Matriz de pruebas 

La matriz completa, con pruebas unitarias, está en el Anexo A de `docs/informe.pdf`. «PC esp.» es el destino del salto.

| ID | Tipo | Secuencia | Condición | PC esp. | Resultado esperado | Obtenido | Estado |
|:---:|:---:|:---|:---|:---:|:---|:---:|:---:|
| IT-01 | R | Programa ilustrativo | sin saltos | — | x1=10, x2=20, x3=30, x4=20, x5=20, Mem[0]=20 | [SIM] | [SIM] |
| IT-02 | R | Programa propio (7 instr.) | sin saltos | — | x1=15, x2=7, x3=22, x4=8, x5=7, x6=15, x7=22, Mem[4]=22 | [SIM] | [SIM] |
| IT-03 | N | `beq x1,x2,+8` | x1 = x2 = 5, tomado | 0x10 | x3 = 7 | [SIM] | [SIM] |
| IT-04 | N | `beq x1,x2,+8` | x1=5, x2=7, no tomado | 0x0C | x3 = 9 | [SIM] | [SIM] |
| IT-05 | N | `bne x1,x2,+8` | x1=5, x2=7, tomado | 0x10 | x3 = 7 | [SIM] | [SIM] |
| IT-06 | N | `bne x1,x2,+8` | x1 = x2 = 5, no tomado | 0x0C | x3 = 9 | [SIM] | [SIM] |
| IT-07 | N | bucle `bne x1,x2,-4` | x1=0, x2=3, offset −4 | 0x08 / 0x10 | x1 = 3 | [SIM] | [SIM] |
| IT-08 | N | `blt x1,x2,+8` | x1=−3, x2=5, tomado | 0x10 | x3 = 7 | [SIM] | [SIM] |
| IT-09 | N | `blt x1,x2,+8` | x1=5, x2=−3, no tomado | 0x0C | x3 = 9 | [SIM] | [SIM] |
| IT-10 | N | `jal x5,+8` en 0x04 | incondicional | 0x0C | x5 = 8, x2 = 7 (se omite `addi x2,x0,99`) | [SIM] | [SIM] |
| IT-11 | R | `addi x0,x0,5` | escritura sobre x0 | — | lectura de x0 = 0 | [SIM] | [SIM] |

Tipo: **N** = nueva (Cap. 3), **R** = regresión. `[SIM]` se reemplaza por el resultado real de la simulación (`Igual al esperado` / `PASS`).

## Resultados

| Verificación | Resultado |
|---|---|
| Integración (11 pruebas, 24 comprobaciones) | [COMPLETAR: p. ej. `SYSTEM PASS`] |
| Unidad de control (15 casos) | [COMPLETAR] |
| ALU (13 casos) | [COMPLETAR] — `ALU-07` es FAIL intencional |
| Generador de inmediatos (9 casos) | [COMPLETAR] |



## Historial de cambios respecto al Capítulo 2

| Módulo | Cambio |
|---|---|
| `alu.sv` | Nueva salida `LessThan` con corrección por desbordamiento. |
| `imm_gen.sv` | Formatos B (`10`) y J (`11`). |
| `control_unit.sv` | Entradas `Zero` y `LessThan`; salida `PCSrc`; `ResultSrc` de 2 bits; decodificación de `beq`, `bne`, `blt`, `jal`. |
| `riscv_uniciclo.sv` | Sumador `PC_branch`, `MUX_PC`, multiplexor de resultado de 3 vías; `RegWrite_g` y `MemWrite_g` (inhibidas con `~reset`). |
| `tb_riscv_top.sv` | Pruebas 3 a 11 (Cap. 3) y regresión del Cap. 2. |
| `tb_control_unit.sv`, `alu_tb.sv`, `imm_gen_tb.sv` | Casos nuevos para B/J, bifurcaciones y `LessThan`. |
