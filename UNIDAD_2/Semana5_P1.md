# Semana 5 · Parte 1 — Del sensor analógico al número: muestreo, Nyquist, aliasing y cuantización

> Apuntes de clase · Sistemas Digitales · Unidad 2: Procesamiento digital de señales
> Autor: Jaime Landazuri · Fuente: [S5_Procesamiento_Senales_ESP32.pdf](S5_Procesamiento_Senales_ESP32.pdf) · Universidad Nacional de Loja

## Objetivo de la sesión

Al terminar la clase podrás **explicar cómo el ESP32 convierte una señal analógica (la temperatura) en números, calcular el muestreo y la resolución de esa conversión, y describir cómo se procesan esos números para tomar decisiones**.

| Resultado de aprendizaje | Lo usaremos en | Al final |
|---|---|---|
| R1. Diseña arquitectura de microcontroladores, bajo los principios de solidaridad, transparencia, responsabilidad y honestidad. | La práctica del viernes: sistema de monitoreo de temperatura con LM35 y pantalla LCD. | Control de aprendizaje: 5 preguntas, 10 minutos. |

### Ruta de hoy

1. Analógico frente a digital · 2. La cadena completa · 3. Muestreo · 4. Nyquist · 5. Aliasing · 6. Cuantización · 7. Resolución frente a exactitud · 8. Ejemplos resueltos · 9. Repaso.

### Cómo leer estos apuntes

Todo lo que aparece en las explicaciones y tablas viene de las diapositivas del docente. Lo que está marcado como **«Añadido de estudio»** no está en el material: son cuentas, aclaraciones o comparaciones para practicar. Ningún fragmento de código de estas notas se probó en hardware; cuando aparece uno, es un esquema para leer, no una receta verificada.

### Activación: ¿cuántos números caben en N bits?

| 1 bit | 3 bits | 10 bits | 12 bits |
|---|---|---|---|
| 2 valores | 8 valores | 1024 valores (Arduino UNO) | 4096 valores (ESP32) |

**Regla: con N bits hay 2^N valores posibles.**

Esa regla es la que conecta toda la clase: el ADC del ESP32 entrega un número de 12 bits, y con 12 bits solo hay 4096 respuestas distintas para representar un voltaje que en la realidad puede tomar infinitos valores.

### Glosario de la clase (1/2)

| Término | Qué significa |
|---|---|
| Señal analógica | Magnitud continua: cualquier valor, en cualquier instante (una rampa). |
| Señal digital | Solo ciertos valores, en instantes separados (una escalera). |
| DSP | Procesamiento digital de señales: convertir la señal en una lista de números y hacer cuentas con ellos. |
| ADC | Analog to Digital Converter: periférico que mide un voltaje y lo convierte en un número. |
| Muestra | El valor de la señal en un instante: una foto. Se escribe `x[n]`. |
| Muestreo | Tomar muestras a intervalos fijos: una película de 24 fotos por segundo. |
| Ts | Periodo de muestreo: tiempo entre dos muestras, en segundos. |
| fs | Frecuencia de muestreo: muestras por segundo; `fs = 1 / Ts`. |

### Glosario de la clase (2/2)

| Término | Qué significa |
|---|---|
| fmax | La componente más rápida de la señal: lo que más rápido cambia. |
| Nyquist | Regla que dice qué tan rápido hay que muestrear: `fs > 2 · fmax`. |
| Aliasing | Señal falsa que aparece cuando se muestrea demasiado lento. |
| Cuantización | Redondear cada muestra al escalón más cercano. |
| Error de cuantización | Lo que se pierde al redondear: como máximo, medio escalón (±½). |
| Resolución | Cuántos escalones tiene el ADC: qué tan pequeño es cada paso. |
| LSB | La altura de un escalón: `LSB = fondo de escala ÷ 2^N`. |
| Exactitud | Qué tan cerca está la lectura del valor real (no es lo mismo que resolución). |
| SAR | Tipo de ADC que "adivina" con búsqueda binaria: una pregunta por bit. |

## Desarrollo

### Bloque 1 · Señales analógicas y digitales

#### El mundo es continuo; el microcontrolador solo entiende números

| Analógica = rampa | Digital = escalera |
|---|---|
| Cualquier valor, en cualquier instante | Solo ciertos valores, en instantes separados |

*Analogía*: una rampa de subida se puede recorrer con la mirada en cualquier punto; una escalera solo se puede pisar en los escalones.

#### ¿Qué es el procesamiento digital de señales (DSP)?

Convertir la señal en una lista de números y hacer cuentas con ellos. Las cuentas son siempre las mismas cuatro:

| Convertir | Limpiar | Decidir | Mostrar o enviar |
|---|---|---|---|
| A unidades físicas: de mV a °C | Reducir el ruido: filtrar | Encender una alarma si hace calor | En una LCD o por la red |

#### La cadena completa: del sensor a la decisión

```mermaid
flowchart LR
    S["Sensor<br/>LM35: °C → mV"] --> A["ADC<br/>muestrea y cuantiza"]
    A --> C["Código<br/>escala, filtra, decide"]
    C --> O["Salida<br/>LED, LCD, red"]
```

Cada bloque de la cadena responde a una pregunta distinta:

| Bloque | Pregunta | Dónde se estudia |
|---|---|---|
| Sensor | ¿Cómo se convierte la temperatura en un voltaje? | Parte 2, Bloque 7 |
| ADC | ¿Cada cuánto y con qué detalle se mide ese voltaje? | Parte 1, Bloques 2 a 4 |
| Código | ¿Cómo se escala, se filtra y se decide? | Parte 2, Bloques 8 a 10 |
| Salida | ¿Dónde se muestra o se envía el resultado? | Parte 3: pantalla LCD |

> El ADC es un **periférico** del microcontrolador: un bloque de hardware que mide un voltaje y lo convierte en un número, igual que el GPIO era un periférico que miraba pines (Unidad 1, semana 4).

### Bloque 2 · Muestreo

#### ¿Cada cuánto tiempo medimos?

| Muestra | Notación |
|---|---|
| El valor de la señal en un instante: una foto. | `x[n]` = la muestra número *n*: `x[0]`, `x[1]`, `x[2]`, … |
| Muestreo: tomar muestras a intervalos fijos, como una película de 24 fotos por segundo. | El índice *n* es el número de foto; el valor es lo que se midió. |

#### Periodo y frecuencia de muestreo

| Ts: periodo de muestreo | fs: frecuencia de muestreo |
|---|---|
| Tiempo entre dos muestras (en segundos) | Muestras por segundo (Hz = veces por segundo) |
| Es lo que se elige en el código: "cada 100 ms". | Es lo que se usa en las cuentas: `fs = 1 / Ts`. |

**Ejemplo de la clase**: `Ts = 100 ms = 0,1 s` → `fs = 1 / 0,1 = 10 Hz`.

Equivalencias útiles para no confundir milisegundos con hercios (**añadido de estudio**):

| Ts | fs |
|---|---|
| 1 s | 1 Hz |
| 100 ms = 0,1 s | 10 Hz |
| 10 ms = 0,01 s | 100 Hz |
| 1 ms = 0,001 s | 1000 Hz |

El error típico es leer "cada 100 ms" y escribir "100 Hz": son 10 Hz, porque en un segundo caben diez intervalos de 100 ms.

#### Entre dos muestras, el ADC no ve nada

```text
señal real:   ─╮     ╭─╮     ╭───╮     ╭──
               ╰─────╯ ╰─────╯   ╰─────╯
muestras:      x0    x1    x2       x3
                ←Ts→  ←Ts→  ←Ts→
```

El ADC no "graba" la señal: toma fotos. Lo que ocurre entre `x[n]` y `x[n+1]` es invisible para el programa, y por eso importa elegir bien `Ts`: si se elige mal, se pierden los cambios rápidos.

### Bloque 3 · Teorema de Nyquist y aliasing

#### Teorema de Nyquist: ¿qué tan rápido muestrear?

**`fs > 2 · fmax`**

| fmax | Ejemplo |
|---|---|
| La componente más rápida de la señal: lo que más rápido cambia. | Señal de 3 Hz → hace falta `fs` mayor que 6 Hz. |

La desigualdad es **estricta** (`>`, no `≥`). Con exactamente `fs = 2 · fmax` se toman dos muestras por ciclo, pero pueden caer siempre en los mismos dos puntos (por ejemplo, siempre en los cruces por cero) y la forma de la señal se pierde igual. Por eso se muestrea con margen y no al límite (**añadido de estudio**).

#### Aliasing: muestrear demasiado lento engaña

*Analogía de la clase*: como las ruedas que giran al revés en un video. La cámara toma pocas fotos por segundo y la rueda parece ir lenta o hacia atrás. El ojo (y el ADC) no ve la rueda: ve las fotos.

#### ¿A qué frecuencia aparece la señal falsa?

**`f falsa = | f − k · fs |`**, con `k` el número entero que dé el resultado más pequeño.

Ejemplo de la clase, paso a paso:

| Paso | Cuenta |
|---|---|
| Periodo elegido | `Ts = 250 ms` |
| Frecuencia de muestreo | `fs = 1 / 0,25 s = 4 Hz` |
| Señal medida | `f = 3 Hz` |
| ¿Cumple Nyquist? | Nyquist pide `> 6 Hz`; `4 < 6` → **hay aliasing** |
| Frecuencia falsa | `\|3 − 4\| = 1 Hz`: se ve una señal de 1 Hz que no existe |

```mermaid
flowchart TD
    P{"¿fs > 2 · fmax?"} -->|Sí| OK["Cumple Nyquist:<br/>la señal se puede reconstruir"]
    P -->|No| AL["Aliasing:<br/>aparece una señal falsa"]
    AL --> FF["f falsa = f − k · fs,<br/>en valor absoluto y con k entero"]
```

#### El aliasing se evita antes de muestrear, no después

Una vez que la señal rápida se convirtió en números, esa información **ya no está** en la lista: ningún filtro de software puede separar la señal falsa de la verdadera, porque son el mismo número. La decisión se toma antes de muestrear, eligiendo `fs` (o poniendo un filtro analógico a la entrada). Es la razón por la que Nyquist no es un detalle teórico (**añadido de estudio**: consecuencia directa de la fórmula de la señal falsa).

#### ¿Y la temperatura? Cambia muy despacio

| < 1 Hz | 1 Hz | 10 Hz |
|---|---|---|
| Rapidez de cambio de la temperatura | Ya cumple Nyquist | Lo que usaremos, para promediar |

**Sostenibilidad**: muestrear más rápido de lo necesario no da más información y gasta CPU y energía. En la temperatura, 10 Hz no se elige porque Nyquist lo exija (1 Hz ya alcanza), sino porque tener 10 muestras por segundo permite promediar y quitar ruido.

### Bloque 4 · Cuantización

#### Cuantizar es redondear al escalón más cercano

*Analogía de la clase*: una regla con marcas cada centímetro. Si algo mide 5,3 cm, se anota 5. El 0,3 se pierde.

| Cuantización | Error de cuantización |
|---|---|
| Redondear cada muestra al escalón más cercano. | Lo que se pierde al redondear: como máximo, medio escalón (±½). |

#### Resolución: cuántos escalones tiene el ADC

| Bits (N) | Escalones (2^N) | Números posibles | Ejemplo |
|---|---|---|---|
| 3 | 8 | 0 a 7 | La figura de la clase |
| 10 | 1024 | 0 a 1023 | Arduino UNO (AVR) |
| 12 | 4096 | 0 a 4095 | ESP32 |

Más bits → escalones más pequeños → más detalle.

#### LSB: la altura de un escalón

**`LSB = fondo de escala ÷ 2^N`**

*Analogía de la clase*: una escalera de 1 m con 8 peldaños → `1 m ÷ 8 = 12,5 cm` por peldaño. El fondo de escala es la altura total; el LSB es la altura de un peldaño.

#### LSB en placas reales

| Arduino UNO | ESP32 (atenuación 0 dB) |
|---|---|
| `5000 mV ÷ 1024` | `1100 mV ÷ 4096` |
| ≈ 4,9 mV por escalón (10 bits) | ≈ 0,27 mV por escalón (12 bits) |

> El material usa `2^N` en el denominador (1024, 4096), no `2^N − 1`. Con 1023 el resultado cambia menos del 0,1 %, así que la conclusión es la misma: el ESP32 tiene escalones unas 18 veces más finos que el UNO.

#### Resolución no es exactitud

| Resolución | Exactitud |
|---|---|
| Qué tan pequeño es cada escalón. | Qué tan cerca está la lectura del valor real. |

*Analogía de la clase*: una balanza con 3 decimales, descalibrada en 50 g. Muestra mucho detalle, pero se equivoca. Al ADC del ESP32 le pasa algo parecido por el ruido: el número tiembla aunque la temperatura no cambie.

Esta distinción es la que decide cuánto esfuerzo vale la pena: si el sensor tiene ±0,5 °C de error, tener escalones de 0,03 °C no aporta exactitud, solo detalle.

#### ¿Cómo encuentra el ADC el número? Adivinando (SAR)

ADC tipo SAR: búsqueda binaria. Entrada = 5,3 escalones, con 3 bits:

| Pregunta | Respuesta | Bit |
|---|---|---|
| ¿≥ 4? | Sí | 1 |
| ¿≥ 6? | No | 0 |
| ¿≥ 5? | Sí | 1 |
| Resultado | `101` = 5 | El 0,3 se pierde |

**Una pregunta por bit.** Con 12 bits, el ESP32 hace 12 preguntas y obtiene un número de 0 a 4095.

## Ejemplos resueltos (añadidos de estudio)

> Estos cinco ejemplos **no están en las diapositivas**. Son cuentas para practicar los mismos cálculos de la clase, con los datos del material (LM35 de 10 mV/°C, ESP32 de 12 bits, fondos de escala de 1100 mV y 5000 mV). En el texto se usa coma decimal; en el código, punto.

### Ejemplo 1 · De periodo a frecuencia, con margen de Nyquist

Una temperatura de aula cambia como mucho a `fmax ≈ 0,5 Hz`. Se decide muestrear cada 100 ms.

1. `fs = 1 / Ts = 1 / 0,1 s = 10 Hz`.
2. Nyquist pide `fs > 2 · 0,5 = 1 Hz`. Se cumple con 10 veces de margen.
3. En un minuto se toman `10 × 60 = 600` muestras.
4. Si el filtro promedia `N = 10` muestras, el promedio cubre `10 × 0,1 s = 1 s` de historia (Parte 2, Bloque 8).

**Conclusión**: el margen no se usa para "ver más rápido" la temperatura, sino para poder promediar.

### Ejemplo 2 · Elegir fs para una señal más rápida

Una señal tiene componentes de hasta 40 Hz (un sensor de vibración, por ejemplo).

1. Nyquist: `fs > 2 · 40 = 80 Hz`.
2. `fs = 80 Hz` **no** alcanza (la desigualdad es estricta): hay que elegir algo mayor.
3. Se elige `fs = 100 Hz` → `Ts = 1 / 100 = 10 ms`.
4. En un minuto: `100 × 60 = 6000` muestras, diez veces más que en el ejemplo 1.

**Conclusión**: subir `fs` de 10 Hz a 100 Hz multiplica por 10 el trabajo; por eso no se muestrea rápido "por las dudas".

### Ejemplo 3 · Calcular la frecuencia falsa

**Caso A**: `f = 7 Hz` muestreada a `fs = 10 Hz`.

1. Nyquist pide `> 14 Hz`; `10 < 14` → hay aliasing.
2. `f falsa = |7 − k · 10|`: con `k = 0` da 7; con `k = 1` da 3; con `k = 2` da 13.
3. El menor resultado es **3 Hz**: se ve una señal de 3 Hz.

**Caso B**: `f = 23 Hz` a `fs = 10 Hz`.

1. Nyquist pide `> 46 Hz`; `10 < 46` → hay aliasing.
2. `|23 − 2 · 10| = 3 Hz` (con `k = 2`); con `k = 1` daría 13 y con `k = 3`, 7.
3. Resultado: **3 Hz**.

**Conclusión**: dos señales distintas (7 Hz y 23 Hz) se ven igual (3 Hz) si se muestrean a 10 Hz. Eso es exactamente lo que el software no puede deshacer: los números son los mismos.

### Ejemplo 4 · Resolución del ADC en milivoltios y en grados

ESP32 de 12 bits con atenuación 0 dB: fondo de escala `1100 mV`, `2^12 = 4096` escalones.

1. `LSB = 1100 / 4096 ≈ 0,2686 mV ≈ 0,27 mV`.
2. Error máximo de cuantización: medio escalón → `±0,134 mV`.
3. Una lectura de 213 mV se convierte en el código `213 / 0,2686 ≈ 793`.
4. Al revés: `793 × 0,2686 ≈ 212,96 mV`; el error es de 0,04 mV, dentro del medio escalón.
5. Con el LM35 (10 mV/°C): `0,2686 mV ÷ 10 mV/°C ≈ 0,027 °C` por escalón.

**Conclusión**: el ADC resuelve centésimas de grado, pero el LM35 tiene ±0,5 °C de exactitud. El límite lo pone el sensor, no el ADC.

### Ejemplo 5 · ¿Cuántos bits hacen falta? Y ¿para qué?

Se quiere distinguir cambios de 0,1 °C con el LM35 sobre el fondo de escala de 1100 mV.

1. `0,1 °C = 1 mV`. Hacen falta escalones de 1 mV o menos.
2. `1100 mV ÷ 1 mV = 1100` escalones.
3. `2^10 = 1024 < 1100 ≤ 2048 = 2^11` → en teoría se necesitan **11 bits**.
4. Con 11 bits: `1100 / 2048 ≈ 0,537 mV ≈ 0,054 °C` por escalón.
5. Pero el LM35 tiene ±0,5 °C de exactitud: diez veces más error que el escalón. Y el Arduino UNO (10 bits, 5000 mV) tiene `4,9 mV ≈ 0,49 °C` por escalón, ya del orden del error del sensor.

**Conclusión**: pedir bits "porque suena mejor" no mejora la medida. Primero se mira el error del sensor y el ruido; después, la resolución.

## Repaso rápido (5 preguntas)

1. **¿Cuántos valores distintos entrega un ADC de 12 bits y en qué rango?**
   *Pauta*: `2^12 = 4096` valores, de 0 a 4095.
2. **`Ts = 250 ms`. ¿Cuál es `fs`? ¿Cumple Nyquist una señal de 3 Hz?**
   *Pauta*: `fs = 4 Hz`; Nyquist pide `> 6 Hz`, así que no cumple: hay aliasing.
3. **Una señal de 7 Hz se muestrea a 10 Hz. ¿Qué frecuencia se ve?**
   *Pauta*: `|7 − 10| = 3 Hz`.
4. **ADC de 12 bits con fondo de escala 1100 mV. ¿Cuánto mide un LSB y cuál es el error máximo?**
   *Pauta*: `≈ 0,27 mV`; error máximo `±½ LSB ≈ ±0,13 mV`.
5. **¿Por qué el ESP32 no es "más exacto" que el Arduino UNO solo por tener 12 bits?**
   *Pauta*: porque resolución no es exactitud: el ruido y el error del sensor pesan más que el tamaño del escalón.

## Resumen

- El mundo es analógico (rampa) y el microcontrolador es digital (escalera): hay que **muestrear** en el tiempo y **cuantizar** en amplitud.
- `fs = 1 / Ts`; para reconstruir una señal hace falta `fs > 2 · fmax` (Nyquist).
- Muestrear lento produce **aliasing**: `f falsa = |f − k · fs|`; no se arregla después con software.
- Cuantizar es redondear al escalón más cercano; el error máximo es **±½ LSB**.
- `LSB = fondo de escala ÷ 2^N`: UNO ≈ 4,9 mV; ESP32 a 0 dB ≈ 0,27 mV.
- **Resolución ≠ exactitud**: el ESP32 tiene escalones finos y ruido; el LM35 tiene ±0,5 °C. El peor de los dos manda.
- El ADC SAR hace una pregunta por bit: 12 preguntas para un número de 0 a 4095.
- La temperatura cambia a menos de 1 Hz; se muestrea a 10 Hz para poder **promediar**, no por Nyquist.

## Continuar

- La Parte 2 aplica todo esto al hardware: canales del ADC, atenuación, calibración, LM35, media móvil e histéresis → [Semana5_P2.md](Semana5_P2.md).
- La Parte 3 cierra la práctica del viernes con la pantalla LCD 16×2 → [Semana5_P3.md](Semana5_P3.md).
- Repaso de la Unidad 1 que se usa aquí: temporizadores ([Semana3_P1.md](../UNIDAD_1/Semana3_P1.md)) y tiempo sin bloquear con `millis()` ([Semana2_P2.md](../UNIDAD_1/Semana2_P2.md)).
