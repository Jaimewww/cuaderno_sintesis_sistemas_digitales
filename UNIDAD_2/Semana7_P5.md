# Semana 7 · Parte 5 — Diseñar un proyecto embebido: FreeRTOS, UART, I2C y SPI

> Apuntes de clase · Sistemas Digitales · Unidad 2 · Exposición grupal
>
> Autor de los apuntes: Jaime Landazuri · Universidad Nacional de Loja
>
> Fuente: exposición *RTOS y Desarrollo de Proyectos Embebidos*, diapositivas 10–23 (`RTOS_ESP32_nueva_version_unificada (1).pptx`). El diseño integrado es un ejemplo de estudio añadido.

## Objetivos de la sesión

Al finalizar podemos:

1. Elegir una interfaz por cantidad de pines, velocidad y forma de seleccionar el destino.
2. Distribuir la lectura, el registro y la visualización en tareas sin confundir comunicación entre tareas con comunicación hacia un periférico.
3. Justificar qué hacer cuando una tarea produce datos más rápido de lo que otra puede consumirlos.

*Activación: un sensor usa I2C, la microSD usa SPI y la PC recibe mensajes por UART. Si la microSD tarda en escribir, ¿el sensor tiene que dejar de medir?* → No necesariamente. Podés separar el registro en otra tarea y amortiguar demoras con una cola. Si las demoras se sostienen, la cola se llena y hay que decidir qué hacer.

## Desarrollo

### Parte 1 · Elegir el enlace por lo que necesita cada periférico

| Interfaz | Cómo identifica el destino | Ejemplo de la exposición | Qué revisar en el ESP32 |
|---|---|---|---|
| [UART](Semana7_P1.md) | Enlace punto a punto; no trae dirección ni reloj compartido. | Depuración, GPS, GSM u otro microcontrolador. | Cruzar TX/RX, unir GND y acordar velocidad y formato. La GPIO matrix permite reasignar pines; evitá los de flash. |
| [I2C](Semana7_P2.md) | Una dirección en SDA/SCL; lo habitual en el curso son 7 bits. | Sensores, RTC y pantallas LCD/OLED de poco tráfico. | Las líneas son de drenaje abierto, necesitan pull-ups compatibles con 3,3 V y sufren con cables largos. Un periférico puede alargar SCL si ambos extremos admiten *clock stretching*. |
| [SPI](Semana7_P3.md) | Un CS por periférico; SCK, MOSI y MISO compartidos. | Bloques en microSD, actualización de TFT, RFID y lectura rápida de una IMU. | Activar solo el CS correspondiente; respetar modo, frecuencia y orden de bits. No hay ACK nativo. |

La exposición compara UART a **9600/115 200 bit/s**, I2C a **100/400 kHz de SCL** y SPI con ejemplos de **1/20 MHz de SCK**. Son valores de ejemplo, no velocidades útiles garantizadas: UART añade control por trama, I2C usa dirección y confirmaciones, y una microSD puede tardar en completar una escritura aunque SCK sea rápido.

#### Un bus SPI, tres destinos

Si la microSD está seleccionada (`CS_SD = 0`), mantené los CS de la TFT y del sensor en `1`. Para tres periféricos son `3 + 3 = 6` señales, sin contar GND ni alimentación.

| Señal | VSPI (ejemplo de la exposición) | HSPI (ejemplo de la exposición) |
|---|---:|---:|
| SCK | GPIO18 | GPIO14 |
| MISO | GPIO19 | GPIO12 |
| MOSI | GPIO23 | GPIO13 |
| CS | GPIO5 | GPIO15 |

Son asignaciones de referencia del **ESP32 clásico**, no una receta para todos los módulos. GPIO5, GPIO12 y GPIO15 son pines de configuración de arranque: revisá los niveles que impone el periférico al encender, o reubicá las señales. No uses GPIO reservados para flash ni pines de solo entrada como salidas. En Arduino se pueden indicar los pines con `SPI.begin(SCK, MISO, MOSI, CS)`; cada dispositivo del bus conserva su selección independiente.

### Parte 2 · Ejemplo de estudio: medir, mostrar y guardar

Supongamos un sensor y una LCD en I2C, una microSD en SPI y un Monitor Serie para diagnóstico. La interfaz decide **por dónde viajan los bits**. FreeRTOS permite decidir **qué tarea hace el trabajo y qué pasa si tiene que esperar**.

```mermaid
flowchart LR
    SEN["Muestreo · sensor I2C"] -->|"lectura y tiempo"| REG["Cola de registro"]
    REG --> SD["Registro · microSD por SPI"]
    SEN -->|"última lectura"| VIS["Visualización · LCD por I2C"]
    SEN -.-> M["Mutex de I2C"]
    VIS -.-> M
    SD -.->|"estado y errores"| UART["Diagnóstico · UART"]
```

1. **Muestreo:** espera el siguiente periodo, toma el mutex de I2C, lee el sensor y lo libera antes de intentar enviar la lectura a la cola.
2. **Visualización:** le basta la lectura más reciente. Actualiza la LCD a su propio ritmo y usa el mismo mutex de I2C mientras dure la transacción.
3. **Registro:** consume lecturas en orden y escribe en la microSD. Si también hubiera una TFT en ese SPI, sus tareas tendrían que coordinar el uso del bus y el CS de cada dispositivo. Si solo registro usa SPI, no hace falta un mutex entre esas tareas para ese bus.
4. **Diagnóstico:** informa errores o pérdidas por UART. Evitá imprimir en cada iteración de una tarea sensible al tiempo: una salida serial saturada también puede demorarla.

#### La cola compra tiempo, no capacidad infinita

Si se genera una muestra cada 50 ms (20 por segundo) y no se consume ninguna durante 250 ms, se acumulan unas cinco lecturas; es un cálculo de orden de magnitud para dimensionar la cola, no una garantía del tamaño necesario. Considerá cuántas ya estaban en espera, los márgenes del planificador y cuánto tarda el consumidor en ponerse al día. Si la producción supera en promedio al consumo, **ninguna cola finita alcanza**.

La política depende del dato. Para la LCD se puede mostrar solo el más reciente; para el historial, si no se puede mantener la tasa, hay que bajar la frecuencia, mejorar el registro o avisar explícitamente que hubo pérdidas. No esperes espacio en la cola mientras conservás el mutex de I2C.

## Repaso rápido

1. **¿Por qué no usar un solo CS para microSD y TFT en el mismo bus?** Se activarían juntas y podrían intentar manejar MISO a la vez. Usá un CS por dispositivo.
2. **¿Por qué un mutex no reemplaza una cola?** El mutex protege el acceso; no guarda ni entrega lecturas. La cola entrega lecturas, pero no protege por sí sola otro recurso.
3. **¿Una prioridad alta arregla una cola que se llena siempre?** No. Primero medí las tasas de producción y consumo y definí una política para cuando no haya espacio.

## Resumen

**UART depura, I2C ahorra GPIO y SPI mueve bloques rápido.** La elección del bus no resuelve la planificación: separá muestreo, pantalla y registro, definí qué se comparte y cómo se comporta cada tarea ante una demora.

Anterior → [Parte 4 · FreeRTOS en el ESP32](Semana7_P4.md).
