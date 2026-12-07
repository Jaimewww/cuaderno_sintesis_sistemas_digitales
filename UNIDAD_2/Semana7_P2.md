# Semana 7 · Parte 2 — I2C: dos líneas para hablar con varios periféricos

> Apuntes de clase · Sistemas Digitales · Unidad 2
>
> Autor: Jaime Landazuri · Universidad Nacional de Loja
>
> Fuente: Luis Sinche Cueva, *Interfaces de comunicación serial: UART, I2C y SPI*, diapositivas 27–37 y 49 (`S7_Interfaces_Serial_UART_I2C_SPI.pdf`).

## Objetivos de la sesión

Al finalizar podemos:

1. Explicar cómo varios periféricos comparten SDA y SCL sin que sus salidas se enfrenten eléctricamente.
2. Leer una transacción I2C: START, dirección, lectura/escritura, datos, ACK/NACK y STOP.
3. Identificar los pines del DevKit V1 y distinguir un problema de dirección de uno de cableado.

*Activación: la [LCD de la semana 5](Semana5_P3.md) usa dos señales. ¿Cómo puede el ESP32 usar esos mismos cables para hablar también con un sensor?* → En cada transacción anuncia la **dirección** de quien tiene que responder.

## Desarrollo

### Parte 1 · Un aula con número de lista

El **controlador** (antes «maestro») inicia la conversación y genera el reloj en el caso típico. Los **periféricos** comparten dos líneas: **SDA** para datos y **SCL** para reloj. Comparten también GND. Los datos van en ambos sentidos, pero **por turnos** sobre SDA: es half-duplex.

```mermaid
flowchart LR
    ESP["ESP32 · controlador"] --- BUS["SDA + SCL compartidas"]
    BUS --- LCD["LCD · 0x27"]
    BUS --- SEN["Sensor · 0x76"]
    BUS --- RTC["Reloj RTC · 0x68"]
```

#### Drenaje abierto: nadie empuja hacia arriba

Cada dispositivo puede **tirar la línea a 0 o soltarla**. Una resistencia **pull-up** por línea recupera el `1` cuando todos la sueltan. Como una puerta con resorte: cualquiera la puede cerrar, pero el resorte es el que la vuelve a abrir. Si dos dispositivos tiran la misma línea a 0, no hay una salida forzando `1` contra otra forzando `0`.

Los valores de 4,7 a 10 kΩ de la clase son un punto de partida, no una regla fija: con más capacitancia la subida es más lenta. Revisá las resistencias que ya trae cada módulo y a qué voltaje están conectadas. Si un adaptador de LCD tiene pull-ups a 5 V, no lo conectes directamente a las líneas del ESP32: usá un conversor bidireccional de nivel adecuado para I2C.

### Parte 2 · Anatomía de una conversación

| Paso | Qué pasa en el bus |
|---|---|
| START | El controlador hace bajar SDA mientras SCL está alto. |
| Dirección + R/W | Envía siete bits de dirección, MSB primero, y un bit de sentido: `0` para escritura, `1` para lectura. |
| ACK de dirección | En el noveno pulso, el periférico que responde baja SDA a `0`. Si nadie la baja, se lee `1` (NACK). |
| Datos | Se transmiten ocho bits por byte, MSB primero. El receptor controla el noveno pulso: ACK si confirma, NACK si deja SDA alta. En una lectura normal, el controlador da NACK al último byte para cerrar la lectura. |
| STOP | El controlador hace subir SDA mientras SCL está alto. |

**Regla de oro:** durante los bits de dirección, datos y confirmación, SDA se mantiene estable con SCL alto y cambia con SCL bajo. START y STOP son las excepciones que enmarcan la transacción.

#### Ejemplo: escribir `0x55` a la LCD `0x27`

```text
START → [0100111 | 0] → ACK → [01010101] → ACK → STOP
         dirección  R/W       byte de datos
```

`0x27` sigue siendo la dirección de siete bits que recibe `Wire.beginTransmission(0x27)`. Si mirás la secuencia en el cable, los ocho bits de dirección más escritura forman `0x4E`: no uses ese valor como dirección en `Wire`. Cada grupo requiere nueve pulsos, así que esta escritura usa **18 pulsos de SCL**, además de las condiciones START y STOP.

### Parte 3 · I2C en el ESP32 DevKit V1

- Pines típicos: **SDA = GPIO21**, **SCL = GPIO22**. El ESP32 clásico tiene dos controladores I2C; el core Arduino ofrece `Wire` y permite indicar los pines, por ejemplo `Wire.begin(21, 22)`.
- Velocidades de la clase: **100 kHz** (modo estándar) y **400 kHz** (modo rápido). Son frecuencias de SCL, no tasas de bytes útiles. Preferí cables cortos: el cableado y los módulos añaden capacitancia.
- Hay aproximadamente **112 direcciones de siete bits utilizables**. Dos módulos con la misma dirección no se pueden seleccionar por separado en ese mismo bus. Revisá si se puede cambiar con puentes A0/A1/A2 o separar los módulos en buses distintos.
- En la LCD 16×2, quien habla I2C es el **PCF8574** del adaptador, no el **HD44780** de la pantalla. El expansor convierte el byte recibido en estados de sus pines paralelos. `0x27` y `0x3F` son direcciones habituales según el chip y los puentes. El potenciómetro ajusta contraste, no dirección ni velocidad.

## Repaso rápido

1. **¿Cinco sensores y solo dos GPIO libres?** I2C, si los sensores lo soportan, tienen direcciones distintas y el bus cumple los requisitos eléctricos. El GND común no ocupa un GPIO.
2. **¿SDA queda alta en el noveno pulso al enviar la dirección?** Es un NACK. Revisá alimentación, GND, SDA/SCL, pull-ups y dirección de siete bits.
3. **¿Todo NACK es un error?** No: en una lectura, el controlador normalmente hace NACK al último byte para indicar que no pide más datos.

## Resumen

**I2C comparte SDA y SCL**: el reloj sincroniza, la dirección selecciona y el noveno pulso confirma. A cambio de usar pocos pines hay que cuidar las pull-ups, las direcciones y la longitud del bus.

Anterior → [Parte 1 · UART](Semana7_P1.md). Siguiente → [Parte 3 · SPI y comparación](Semana7_P3.md).
