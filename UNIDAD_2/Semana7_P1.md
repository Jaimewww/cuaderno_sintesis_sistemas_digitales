# Semana 7 · Parte 1 — Fundamentos y UART: cómo viaja un byte sin reloj compartido

> Apuntes de clase · Sistemas Digitales · Unidad 2
>
> Autor: Jaime Landazuri · Universidad Nacional de Loja
>
> Fuente: Luis Sinche Cueva, *Interfaces de comunicación serial: UART, I2C y SPI*, diapositivas 1–26 y 49 (`S7_Interfaces_Serial_UART_I2C_SPI.pdf`).

## Objetivos de la sesión

Al finalizar podemos:

1. Distinguir una interfaz serial de una paralela y una síncrona de una asíncrona.
2. Dibujar una trama UART 8N1 y calcular su tiempo de transmisión.
3. Conectar dos equipos por UART sin confundir los pines ni los niveles de tensión.

**Resultado de aprendizaje** R2: desarrolla proyectos embebidos, bajo los principios de solidaridad, transparencia, responsabilidad y honestidad.

*Activación: si el ESP32 hace `Serial.begin(115200)` y el Monitor Serie está a 9600, ¿por qué aparecen caracteres raros?* → El receptor espera un tiempo de bit distinto y toma las muestras en posiciones equivocadas. No es un problema del texto impreso.

## Desarrollo

### Parte 1 · Antes del protocolo: bits, cables y turnos

- Un **bit** es un 0 o un 1; un **byte** tiene ocho bits. La `A` de ASCII es `0x41` (`01000001`): `b7` es el más significativo (MSB) y `b0` el menos significativo (LSB).
- Un enlace **paralelo** puede enviar ocho bits a la vez por ocho líneas de datos. Uno **serial** los envía uno tras otro; ahorra pines, pero puede necesitar líneas adicionales para reloj, selección o retorno.
- **GND común** es la referencia de tensión. Sin ese piso compartido, el receptor no puede interpretar de forma fiable los niveles de la otra placa. En el ESP32, la lógica trabaja a 3,3 V nominales.
- El **protocolo** define las reglas; la **trama** reúne los datos y el control que viajan por el enlace. **TX** transmite, **RX** recibe y el **buffer** guarda temporalmente los bytes hasta que el programa los lea.

| Pregunta | Opciones |
|---|---|
| ¿Cómo sabe el receptor cuándo leer? | Síncrono: usa la señal de reloj (I2C, SPI). Asíncrono: acuerda velocidad y formato (UART). |
| ¿Quién puede hablar? | Simplex: solo un sentido. Half-duplex: ambos, por turnos (I2C). Full-duplex: ambos simultáneamente (UART de dos líneas, SPI de cuatro señales). |
| ¿Con quién habla? | Punto a punto: un enlace entre dos equipos. Bus: varias unidades comparten líneas y se selecciona cuál responde. |

### Parte 2 · UART: dos equipos que acuerdan el ritmo

*Como dos personas con linternas que acordaron cuánto dura cada destello:* la línea queda en `1` en reposo. El flanco de bajada a `0` marca el inicio; a partir de ahí el receptor toma muestras cerca del centro de cada intervalo. No hay cable de reloj. Ambos extremos deben usar la misma velocidad y el mismo formato.

#### Cómo viaja la letra «A»

**8N1** significa 8 bits de datos, ninguna paridad (`N`) y 1 bit de parada. Se agrega 1 bit de inicio. El byte se escribe como `01000001` (MSB a la izquierda), pero en UART sale **primero el LSB**:

```text
             ┌────────── datos, en orden de envío ──────────┐
Reposo Inicio  D0   D1   D2   D3   D4   D5   D6   D7  Parada Reposo
  1      0      1    0    0    0    0    0    1    0     1     1
```

El reposo no cuenta como bit de la trama. En UART binaria, un símbolo lleva un bit, así que 9600 baudios equivalen a 9600 bits de línea por segundo, **no** a 9600 bytes útiles por segundo.

| Velocidad | Tiempo de un bit (`1 / baudios`) | Tiempo de un byte 8N1 (`10 / baudios`) | Máximo continuo |
|---|---:|---:|---:|
| 9600 baudios | 104,17 µs | 1,042 ms | 960 bytes/s |
| 115 200 baudios | 8,68 µs | 86,81 µs | 11 520 bytes/s |

#### En el DevKit V1: boca con oído

```mermaid
flowchart LR
    ATX["ESP32 A · TX"] --> BRX["ESP32 B · RX"]
    BTX["ESP32 B · TX"] --> ARX["ESP32 A · RX"]
    AG["ESP32 A · GND"] --- BG["ESP32 B · GND"]
```

| Periférico del ESP32 clásico | En Arduino | Uso en el DevKit V1 |
|---|---|---|
| UART0 | `Serial` | GPIO1 (TX) y GPIO3 (RX); carga del programa y Monitor Serie. |
| UART1 | `Serial1` | Indicá RX/TX al iniciarlo; no uses los GPIO9/10, reservados para la flash en este módulo. |
| UART2 | `Serial2` | Para prácticas, GPIO16 (RX) y GPIO17 (TX); se pueden especificar al iniciar. |

El Monitor Serie de la PC viaja por **USB hasta el puente CP2102 o CH340**, y por **UART0 desde el puente hasta el ESP32**. No son el mismo protocolo.

> Cuidado: no conectes el TX de 5 V de un Arduino Uno directo al RX del ESP32; usá un divisor apropiado o un conversor de nivel. Tampoco conectes RS-232 directamente: sus niveles y polaridad requieren un transceptor.

## Repaso rápido

1. **¿Cuánto tarda «Hola» a 9600 en 8N1?** Cuatro bytes sin salto de línea: `4 × 10 / 9600 ≈ 4,17 ms`. Si se envía con `println()`, también viajan `\r\n`: seis bytes, `6,25 ms` en total, sin contar pausas.
2. **¿Cómo viaja la `B` (`0x42`)?** `0 | 0 1 0 0 0 0 1 0 | 1`: inicio, ocho datos LSB primero y parada.
3. **¿Por qué no basta con unir TX y RX?** También hace falta GND común, niveles compatibles, y acordar velocidad y formato.

## Resumen

**UART no comparte reloj**: el inicio alinea al receptor. En 8N1, **ocho bits útiles ocupan diez tiempos de bit**. Para dos equipos a 3,3 V: TX → RX, RX ← TX y GND común.

Siguiente → [Parte 2 · I2C: un bus con direcciones](Semana7_P2.md).
