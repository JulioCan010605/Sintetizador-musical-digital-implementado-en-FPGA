# Sintetizador musical digital – DE10-Lite
## Datos del proyecto

- **Institución:** Universidad Nacional Autónoma de México – Facultad de Ingeniería.
- **Asignatura:** Diseño Digital VLSI.
- **Grupo:** 3.
- **Profesor:** Karol Joshua Martínez Rosete.
- **Integrantes:**
  - Cantero Castañeda Julio Cesar.
  - Hernández Mejia Maia Sofia.
  - Ramírez García Antonio Urian.
- **Semestre:** 2027-1.

## Descripción general

El proyecto implementa un sintetizador musical digital mediante módulos de hardware descritos en VHDL. El sistema permite interpretar notas de dos octavas cromáticas (C4–B5), 
seleccionar formas de onda cuadrada y triangular, modificar la envolvente ADSR y el volumen, aplicar efectos digitales, grabar y reproducir secuencias musicales, utilizar un metrónomo 
y visualizar información mediante una interfaz VGA.

La arquitectura se integra en la entidad superior `sintetizador_top.vhd`. El reloj principal de la tarjeta es de 50 MHz. La generación de audio utiliza síntesis digital directa (DDS), 
procesamiento de muestras y una salida PWM que se conecta a una etapa externa de acondicionamiento y amplificación.

## Funciones principales

- Interpretación de notas musicales en un intervalo de dos octavas.
- Generación de ondas cuadradas y triangulares mediante DDS.
- Control de amplitud mediante una envolvente ADSR.
- Selección de volumen digital y función de silencio.
- Modos de interpretación, grabación, reproducción y configuración.
- Memoria para almacenar hasta 64 eventos musicales, incluyendo notas y silencios.
- Metrónomo con tempos de 60, 90, 120 y 150 BPM.
- Efectos digitales de tremolo y vibrato.
- Mezcla de la señal musical con el clic del metrónomo.
- Conversión de las muestras de audio a una señal PWM.
- Interfaz VGA de 640 × 480 píxeles para mostrar el estado del sintetizador y la señal de audio.

## Arquitectura y módulos

| Carpeta o archivo | Función |
|---|---|
| `sintetizador_top.vhd` | Entidad superior; integra los subsistemas y conecta las entradas y salidas físicas. |
| `teclado_control/` | Lectura del teclado, comunicación I²C, antirrebote, decodificación de notas y control de operación. |
| `generacion_sonido/` | DDS, temporización de muestras, generación de ondas, envolvente ADSR y control de volumen. |
| `memoria_eventos/` | Almacenamiento de eventos musicales. |
| `secuenciador/` | Control de grabación y reproducción de secuencias. |
| `metronomo/` | Generación de pulsos rítmicos y señal de referencia temporal. |
| `efectos_audio/` | Efectos digitales de audio; incluye el módulo de tremolo. El vibrato se integra en el DDS. |
| `mezclador_audio/` | Combinación de la señal musical con el clic del metrónomo. |
| `pwm_audio/` | Generación de la salida PWM de audio. |
| `vga/` | Temporización, captura de muestras y renderizado de la interfaz VGA. |
| `diagramas_bdf/` | Diagramas de interfaz, jerárquicos y de integración general. |
| Archivos `.bsf` en la raíz | Símbolos de Quartus asociados a las entidades VHDL. |

### Interfaz de teclado

En esta versión del proyecto, la lectura de los teclados matriciales se realiza mediante el expansor de puertos **PCF8575**, utilizando el protocolo I²C. 
Los módulos `i2c_master.vhd` y `pcf8575_driver.vhd` administran la comunicación; `teclado_scan.vhd` realiza el barrido; y 
los módulos de antirrebote y decodificación procesan las teclas detectadas.

La dirección I²C configurada por defecto en el módulo de barrido es `0x20`, y 
la frecuencia de comunicación configurada es de 100 kHz.

## Modos de operación y controles

La selección del modo se realiza con los interruptores `SW[1:0]`:

| `SW[1:0]` | Modo |
|---|---|
| `00` | Interpretación |
| `01` | Grabación |
| `10` | Reproducción |
| `11` | Configuración |

Controles principales de la tarjeta:

| Entrada | Función |
|---|---|
| `KEY[0]` | Reinicio general; activo en nivel bajo. |
| `KEY[1]` | Botón de acción: inicia/detiene grabación o reproducción y aplica la configuración seleccionada. |
| `SW[1:0]` | Selección del modo de operación. |
| `SW[4:2]` | Selección del parámetro que se desea configurar. |
| `SW[7:5]` | Valor del parámetro seleccionado. |
| `SW[8]` | Habilitación del metrónomo audible en los modos permitidos. |
| `SW[9]` | Silencio digital (Mute). |

Las salidas `LEDR[9:0]` y `HEX0`–`HEX5` muestran información de estado. `AUDIO_PWM` proporciona la señal digital de audio y las señales `VGA_R`, `VGA_G`, `VGA_B`, `VGA_HS` y `VGA_VS` generan la salida de video.

## Hardware y asignación de pines

El diseño está dirigido a la tarjeta **DE10-Lite** con el dispositivo MAX 10 `10M50DAF484C7G` y utiliza el reloj de 50 MHz.

Las asignaciones completas de pines y estándares eléctricos se encuentran en `Sintetizador_DE10_Lite.qsf`. Algunas conexiones externas principales son:

| Señal | Pin FPGA | Conexión en la tarjeta |
|---|---|---|
| `CLOCK_50` | `PIN_P11` | Reloj de 50 MHz. |
| `KEY[0]` | `PIN_B8` | Botón de reinicio. |
| `KEY[1]` | `PIN_A7` | Botón de acción. |
| `GPIO_SDA` | `PIN_V10` | JP1, pin 1; datos I²C del PCF8575. |
| `GPIO_SCL` | `PIN_W10` | JP1, pin 2; reloj I²C del PCF8575. |
| `AUDIO_PWM` | `PIN_V9` | JP1, pin 3; salida PWM hacia la etapa de audio. |

Las señales VGA, interruptores, LEDs y displays también están asignados en el archivo `.qsf`; se recomienda consultarlo para obtener el mapeo completo.

La salida PWM requiere una etapa externa de acondicionamiento y amplificación antes de conectarse a la bocina. La conexión de audio, la alimentación y la tierra común deben 
realizarse de acuerdo con el diagrama eléctrico y las indicaciones de la documentación del proyecto.

## Abrir y compilar el proyecto

1. Descarga o clona el repositorio completo, conservando la estructura de carpetas.
2. Abre Intel Quartus Prime.
3. Selecciona **File → Open Project**.
4. Abre el archivo `Sintetizador_DE10_Lite.qpf`.
5. Verifica en **Assignments → Device** que esté seleccionado `10M50DAF484C7G`.
6. Comprueba que la entidad de nivel superior sea `sintetizador_top`.
7. Ejecuta **Processing → Start Compilation**.
8. Una vez finalizada la compilación, utiliza **Tools → Programmer** para cargar el archivo de programación generado en la tarjeta DE10-Lite.

## Consulta de los diagramas BDF

Los diagramas se encuentran en `diagramas_bdf/` y se pueden abrir individualmente desde Quartus mediante **File → Open**.

- `IF_*.bdf`: hojas de interfaz de las entidades VHDL.
- `HIER_*.bdf`: diagramas jerárquicos de los subsistemas.
- `DIAGRAMA_INTEGRACION_GENERAL.bdf`: representación general de la integración del sintetizador.
- Los archivos `.bsf` correspondientes se encuentran en la raíz del proyecto.

Los diagramas BDF se incluyen como documentación esquemática. La entidad que se compila como nivel superior es `sintetizador_top.vhd`; los diagramas no sustituyen la 
implementación VHDL. Para más detalles sobre su contenido y apertura, consulta `diagramas_bdf/LEEME_DIAGRAMAS_QUARTUS.txt` y `diagramas_bdf/INDICE_DIAGRAMAS.txt`.

## Documentación

El reporte del proyecto se encuentra en:

`Sintetizador_Final_Entrega\Documentacion y Readme`

Este documento describe los fundamentos, requerimientos, arquitectura, máquinas de estados, módulos, implementación física, conexiones, pruebas, resultados y conclusiones del sintetizador.

## Archivos generados por Quartus

Las carpetas `db/`, `incremental_db/` y `output_files/`, así como los archivos temporales del entorno, se generan durante la compilación. 
No se incluyen en el repositorio porque Quartus puede reconstruirlos a partir de los archivos fuente y de configuración.
