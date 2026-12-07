# Semana 7 · Parte 3 — SPI: intercambiar bits rápido y elegir la interfaz adecuada

> Apuntes de clase · Sistemas Digitales · Unidad 2
>
> Autor: Jaime Landazuri · Universidad Nacional de Loja
>
> Fuente: Luis Sinche Cueva, *Interfaces de comunicación serial: UART, I2C y SPI*, diapositivas 38–49 (`S7_Interfaces_Serial_UART_I2C_SPI.pdf`).

## Objetivos de la sesión

Al finalizar podemos:

1. Reconocer las señales SPI y calcular cuántos pines requiere un bus con varios periféricos.
2. Explicar por qué para leer por SPI también hay que generar pulsos y qué significan CPOL y CPHA.
3. Elegir UART, I2C o SPI según los pines disponibles, la topología y la velocidad necesaria.

*Activación: si el ESP32 solo quiere leer un byte de un periférico SPI, ¿puede esperar a que llegue solo?* → No: el controlador tiene que generar los pulsos de SCK para que el otro lado entregue sus bits.

## Desarrollo

### Parte 1 · Tocar el hombro e intercambiar al ritmo del reloj

En **SPI** el controlador selecciona al periférico activando su línea **CS**. No hay dirección en el cable ni un ACK obligatorio. El reloj marca el intercambio: un bit sale por MOSI y otro regresa por MISO en cada ciclo. Es como dos registros de desplazamiento conectados en anillo: después de ocho ciclos intercambiaron los ocho bits.

| Señal | Sentido | Para qué sirve |
|---|---|---|
| SCK | Controlador → periféricos | Reloj generado por el controlador. |
| MOSI / COPI | Controlador → periféricos | Datos que salen del controlador. |
| MISO / CIPO | Periférico seleccionado → controlador | Datos que vuelven al controlador. |
| CS / SS | Controlador → un periférico | Selección, normalmente activa en bajo. |

SCK, MOSI y MISO se comparten; cada periférico necesita su **propio CS** y deja de conducir MISO cuando no está seleccionado. No se cruzan MOSI y MISO: uní señales con el mismo nombre o verificá el sentido si el módulo las llama `DIN` y `DOUT`. Todos comparten GND.

```mermaid
flowchart LR
    ESP["ESP32 · controlador"] --- BUS["SCK · MOSI · MISO"]
    BUS --- SD["Tarjeta SD"]
    BUS --- TFT["Pantalla TFT"]
    BUS --- MEM["Memoria"]
    ESP -->|CS1| SD
    ESP -->|CS2| TFT
    ESP -->|CS3| MEM
```

#### Para leer, igual se transmite

Tras enviar el comando que pida el periférico, el controlador puede transmitir un byte de relleno (por ejemplo, `0x00` o `0xFF`, según el dispositivo) para generar ocho pulsos y recibir un byte. Si solo le interesa enviar, puede ignorar lo que vuelve. El orden habitual es **MSB primero**, pero manda la hoja de datos.

No hay bits de inicio y parada por byte como en UART. **CS delimita la transacción**, que puede incluir varios bytes: por ejemplo, comando, dirección y datos con el mismo CS activo.

### Parte 2 · Los cuatro modos SPI

**CPOL** indica el nivel de SCK en reposo. **CPHA** indica si se muestrea en el primer flanco (`0`) o en el segundo (`1`) de cada ciclo. «Primer flanco» no siempre significa subida: depende del nivel de reposo.

| Modo | CPOL | CPHA | SCK en reposo | Flanco de muestreo |
|---|---:|---:|---|---|
| 0 | 0 | 0 | Bajo | Subida (primero) |
| 1 | 0 | 1 | Bajo | Bajada (segundo) |
| 2 | 1 | 0 | Alto | Bajada (primero) |
| 3 | 1 | 1 | Alto | Subida (segundo) |

Si hay datos corridos o incoherentes, verificá modo, orden de bits y frecuencia máxima admitida por el periférico antes de culpar al código que interpreta los bytes.

### Parte 3 · SPI en el ESP32 DevKit V1

En el ESP32 clásico, **SPI0 y SPI1** se usan para la memoria flash: no reutilices GPIO6–11 del módulo. **SPI2 (HSPI)** y **SPI3 (VSPI)** quedan disponibles; el objeto `SPI` de Arduino usa normalmente VSPI en este DevKit. Pines típicos: **GPIO18 SCK**, **GPIO23 MOSI**, **GPIO19 MISO** y **GPIO5 CS**. GPIO5 es pin de configuración de arranque: verificá que el circuito conectado no fuerce un nivel indebido al encender.

## Comparación final

| Criterio | UART | I2C | SPI |
|---|---|---|---|
| Señales sin contar GND | 2: TX y RX | 2: SDA y SCL | 3 compartidas + 1 CS por periférico |
| Reloj compartido | No | Sí | Sí |
| Sentido habitual | Full-duplex | Half-duplex | Full-duplex |
| Selección | Punto a punto | Dirección, normalmente de siete bits | Línea CS |
| Confirmación incorporada | No | ACK/NACK | No |
| Orden habitual | LSB primero | MSB primero | MSB primero, configurable |
| Velocidad típica de la clase | 9600–115 200 baudios | 100–400 kHz de SCL | Varios MHz de SCK |
| Ejemplo | Monitor Serie, GPS | Sensores, LCD con adaptador, RTC | Tarjeta SD, TFT, memoria flash |

## Repaso rápido

1. **¿Cuántas señales ocupan una SD, una TFT y una memoria en un mismo SPI?** `3 + 3 = 6`, sin contar GND: tres compartidas y un CS por periférico.
2. **¿Qué interfaz conviene para refrescar seguido una pantalla a color?** SPI, si la pantalla lo admite: puede mover muchos datos a varios MHz. Verificá el límite de reloj y la tasa de refresco que necesitás.
3. **¿Qué elegís para recibir datos de un GPS con salida TX?** UART, con su velocidad y formato, niveles compatibles y GND común. Para varios sensores de baja velocidad con dos GPIO disponibles, I2C si son compatibles y sus direcciones no chocan.

## Resumen

**UART** para dos equipos sin reloj compartido; **I2C** para varios periféricos con pocos pines; **SPI** para mover más datos a cambio de más líneas de selección. Antes de cablear, confirmá niveles, pines y parámetros en la hoja de datos.

Volver → [Parte 1 · UART](Semana7_P1.md) · [Parte 2 · I2C](Semana7_P2.md).
