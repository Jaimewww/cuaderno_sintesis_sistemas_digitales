# Semana 5 · Parte 2 — El ADC del ESP32 y el procesamiento: canales, atenuación, LM35, media móvil e histéresis

> Apuntes de clase · Sistemas Digitales · Unidad 2: Procesamiento digital de señales
> Autor: Jaime Landazuri · Fuente: [S5_Procesamiento_Senales_ESP32.pdf](S5_Procesamiento_Senales_ESP32.pdf) · Universidad Nacional de Loja

## Dónde estamos

La [Parte 1](Semana5_P1.md) explicó **qué es medir**: muestrear en el tiempo (`fs > 2 · fmax`), cuantizar en amplitud (`LSB = fondo de escala ÷ 2^N`) y por qué resolución no es exactitud. Esta parte conecta esa teoría con el hardware del aula: qué pines tienen ADC, cómo se ajusta el rango con atenuación, cómo se cablea y se escala el LM35, y cómo se filtran y se usan los números.

| Bloque | Tema | Pregunta que responde |
|---|---|---|
| 5 | ADC1 y ADC2 | ¿Qué pin se puede usar? |
| 6 | Atenuación y calibración | ¿Cómo mido hasta 3 V con una regla de 1,1 V? |
| 7 | LM35 | ¿Cómo se convierte °C en mV y de vuelta? |
| 8 | Media móvil y búfer circular | ¿Cómo se quita el ruido? |
| 9 | El precio del filtro | ¿Cuánto tarda en reaccionar? |
| 10 | Histéresis y tiempo del lazo | ¿Cómo se decide sin que el LED parpadee? |

> **Cómo leer estos apuntes.** Las tablas y explicaciones vienen de las diapositivas. Lo marcado como **«Añadido de estudio»** no está en el material. Ningún fragmento de código de estas notas se compiló ni se probó en hardware: son esquemas para leer.

## Glosario de esta parte

| Término | Qué significa |
|---|---|
| ADC1 / ADC2 | Los dos conversores del ESP32; cada uno atiende un grupo de pines. |
| Vref | El largo de la "regla" del ADC: el voltaje que corresponde al fondo de escala. |
| Atenuación | Divisor interno que achica la entrada antes del ADC (el "zoom"). |
| Fondo de escala | Voltaje máximo que el ADC puede representar con su configuración actual. |
| Calibración | Corrección del error propio de cada chip, guardada de fábrica en la eFuse. |
| Media móvil | Promedio de las últimas *N* muestras; un filtro simple. |
| Búfer circular | Arreglo donde la muestra nueva ocupa el lugar de la más vieja. |
| Tiempo de respuesta | Retardo del filtro: `N × Ts`. |
| Histéresis | Usar dos umbrales (uno para encender y otro para apagar) en vez de uno. |
| Strapping | Pines que el chip lee al arrancar; un sensor ahí puede alterar el arranque. |

## Desarrollo

### Bloque 5 · El ESP32 tiene dos ADC: usaremos el ADC1

| ADC1 · GPIO 32 a 39 | ADC2 · GPIO 0, 2, 4, 12–15, 25–27 |
|---|---|
| 8 canales | 10 canales |
| Funciona con Wi-Fi | **No** funciona con Wi-Fi encendido |
| El que usaremos | Varios pines de strapping |

**Para el sensor: GPIO34 (ADC1, solo entrada).**

La elección no es capricho: la práctica del viernes probablemente use Wi-Fi para enviar la temperatura, y en el ESP32 clásico el ADC2 queda inutilizable mientras el radio está encendido. Elegir ADC1 desde el principio evita un fallo que aparece recién al final del proyecto.

#### La regla del ADC: 5 V en el UNO, 1,1 V en el ESP32

| Arduino UNO | ESP32 |
|---|---|
| Se alimenta con 5 V. | Se alimenta con 3,3 V. |
| Su ADC usa esos 5 V como regla. | Su ADC usa una regla interna de ≈ 1,1 V. |
| Mide de 0 a 5 V. | Por sí solo mide de 0 a 1,1 V. |

**Vref** es el largo de la regla del ADC. La pregunta obvia: ¿cómo mide entonces el ESP32 voltajes de hasta 3 V? → **con atenuación**.

> ⚠️ **Límite que no se negocia**: ningún pin del ESP32 tolera más de 3,3 V, aunque la atenuación permita *medir* hasta ≈ 3,1 V. La atenuación agranda el rango de medición, no la resistencia del pin.

### Bloque 6 · Atenuación y calibración

#### Atenuación: el zoom del ADC

```text
 Entrada              Atenuador                  ADC
 voltaje del sensor → divisor interno: achica → regla de ≈ 1,1 V
```

| 0 dB = zoom cerca | 11 dB = zoom lejos |
|---|---|
| No achica. Poco rango (hasta ≈ 1 V), escalones finos. | Achica ≈ 3,5 veces. Mucho rango (hasta ≈ 3,1 V), escalones más grandes. |

#### Los 4 rangos de atenuación del ESP32

| Atenuación (en el código) | Rango confiable | Zoom |
|---|---|---|
| `ADC_0db` | 100 a 950 mV | Más cerca |
| `ADC_2_5db` | 100 a 1250 mV | |
| `ADC_6db` | 150 a 1750 mV | |
| `ADC_11db` (por defecto) | 150 a 3100 mV | Más lejos |

Los rangos no se configuran: **los midió Espressif**. Cerca de 0 V y del máximo, el ADC es impreciso; por eso la tabla dice "rango confiable" y no "rango absoluto".

> ⚠️ **Sin promesas de más**: son valores nominales del ESP32 clásico, el del aula. En otros chips de la familia (S2, S3, C3…) los canales y los rangos cambian. Estas notas no reemplazan el datasheet.

#### ¿Qué atenuación elegir?

**La atenuación más baja que cubra el voltaje máximo del sensor.**

| Señal | Voltaje máximo | Atenuación |
|---|---|---|
| LM35 en un aula (< 95 °C) | < 950 mV | 0 dB |
| Señal que llega a 1,5 V | 1500 mV | 6 dB |
| Potenciómetro entre 3V3 y GND | 3300 mV | 11 dB |

La lógica: si se elige más atenuación de la necesaria, se pierde resolución sin ganar nada. Si se elige menos, la lectura se satura en el fondo de escala y el número deja de subir.

#### Calibración: cada chip es un poco distinto

| `analogRead(pin)` | `analogReadMilliVolts(pin)` |
|---|---|
| Número crudo de 0 a 4095. | Milivoltios. |
| Sin calibrar. | Calibrados con los datos de fábrica (eFuse). |

*Analogía de la clase*: como una balanza con su error anotado de fábrica. El chip guarda su propio error y el core lo corrige.

En la práctica: para **decidir** alcanza el número crudo; para **mostrar o comparar con la hoja de datos**, conviene `analogReadMilliVolts()`, porque el crudo de dos placas distintas no es comparable.

#### Ruido: un condensador ayuda

| Remedio 1: hardware | Remedio 2: software |
|---|---|
| Condensador cerámico de 100 nF (marcado "104") entre el pin del sensor y GND, cerca del pin. | Tomar varias muestras y promediarlas: un filtro (Bloque 8). |

**Ruido**: la lectura tiembla aunque la temperatura no cambie. Es la razón por la que "resolución" y "exactitud" se separan en la Parte 1: el ADC del ESP32 tiene escalones de 0,27 mV y un ruido bastante mayor que un escalón.

### Bloque 7 · El sensor LM35: temperatura que sale en milivoltios

#### LM35: 10 mV por cada grado

**`V = 10 mV × T`** · para pasar a °C: **`T = mV ÷ 10`**

| Temperatura | Salida |
|---|---|
| 1 °C | 10 mV |
| 2 °C | 20 mV |
| 25 °C | 250 mV |
| 100 °C | 1000 mV |
| 150 °C (máx.) | 1500 mV |

Viene ajustado de fábrica. Exactitud ≈ 0,5 °C a 25 °C. Mide desde 2 °C con la conexión básica.

#### Conexión del LM35 al ESP32

```mermaid
flowchart LR
    subgraph LM35["LM35 (cara plana)"]
        VS["+Vs"]
        VO["Vout"]
        G["GND"]
    end

    subgraph ESP["ESP32"]
        VIN["VIN, 5 V"]
        P34["GPIO34, ADC1"]
        PG["GND"]
    end

    VS --- VIN
    VO --- P34
    G --- PG
```

| Pin del LM35 | Va a | Por qué |
|---|---|---|
| +Vs | VIN (5 V) | El LM35 necesita mínimo 4 V: con 3V3 da lecturas erráticas. |
| Vout | GPIO34 | Entrada analógica del ADC1 (solo entrada). |
| GND | GND | Referencia común. |

- **Salida máxima: 1,5 V a 150 °C.** A 20 °C entrega 0,2 V: el pin del ESP32 está seguro.
- **Al revés se calienta**: si se invierte la alimentación, desconectar de inmediato.
- La etiqueta "VIN" entrega 5 V cuando la placa se alimenta por USB; conviene verificarlo con un multímetro en la placa concreta antes de conectar el sensor (**aclaración de estudio**).

#### LM35 + ESP32: por qué 0 dB

| 0 dB (recomendado) | 11 dB (por defecto) |
|---|---|
| `100 a 950 mV ÷ 10` = **10 a 95 °C** | `150 a 3100 mV ÷ 10` = 15 a 150 °C |
| Cubre de sobra un aula | Bajo 15 °C lee mal |

Una mañana fría en Loja puede estar bajo 15 °C → **usar 0 dB**. Con el valor por defecto (`ADC_11db`) las temperaturas bajas del rango de la mañana caen fuera del rango confiable y la lectura se vuelve errática justo cuando más importa.

#### Paso 1: escalar a unidades físicas

| ADC | Escalar | Temperatura |
|---|---|---|
| 213 mV | ÷ 10 | 21,3 °C |

**Cuidado con la división entera** (Unidad 1, semana 2):

```c
int   crudo = 213;
float t1 = crudo / 10;     // 21.0  → se pierde el decimal
float t2 = crudo / 10.0;   // 21.3  → división en punto flotante
```

El primer caso no es un error de redondeo: `int / int` **trunca**. Con temperaturas de aula, perder el decimal convierte 21,9 °C en 21 °C. En código de estudio se escribe `10.0` (o se declara `float mv`) para forzar la división real.

### Bloque 8 · Procesar los números: la media móvil

#### Paso 2: filtrar con la media móvil

**`y[n] = ( x[n] + x[n−1] + … + x[n−N+1] ) ÷ N`**

| Analogía de la clase | En nuestro caso |
|---|---|
| Como tus últimas 10 notas: una mala nota no te hunde, una lectura con ruido no mueve mucho el promedio. | `N = 10` muestras · `fs = 10 Hz` → promedio del último segundo. |

#### El búfer circular: la fila de sillas

```text
índice:   0     1     2     3     4     5     6     7     8     9
        ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐
valor:  │ x0  │ x1  │ x2  │ x3  │ x4  │ x5  │ x6  │ x7  │ x8  │ x9  │
        └─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘
                                     ▲
                          la nueva ocupa la silla de la más vieja
```

**`suma = suma − la más vieja + la nueva`**

Al llegar a la última silla, se vuelve a la primera: por eso es **circular**. La ventaja frente a recalcular el promedio desde cero es que cada muestra cuesta dos operaciones (restar y sumar), sin importar cuánto valga `N`.

```mermaid
flowchart LR
    A["muestra nueva"] --> B["suma = suma − vieja<br/>suma = suma + nueva"]
    B --> C["guarda la nueva en la silla del índice"]
    C --> D["índice = índice + 1<br/>si llega a N, vuelve a 0"]
    D --> A
```

#### La trampa del arranque (añadido de estudio)

Al encender, el búfer está lleno de ceros. Si la primera lectura es 21,3 °C, el promedio de las primeras 10 muestras arranca muy por debajo del valor real y "sube" durante un segundo, como si la temperatura estuviera cambiando. Dos formas de evitarlo:

1. Llenar el búfer con la primera lectura válida antes de empezar a promediar.
2. Ignorar la salida del filtro hasta haber tomado `N` muestras.

Sin esto, cualquier gráfico de la práctica del viernes empieza con una rampa falsa.

### Bloque 9 · El precio del filtro: un retardo

**`Tiempo de respuesta = N × Ts`**

| N (muestras) | Ts | Tiempo de respuesta |
|---|---|---|
| 10 | 0,1 s | **1 s** para ver el cambio completo |

| N grande | N pequeño |
|---|---|
| Muy liso, pero lento. | Rápido, pero con ruido. |

Es un compromiso, no un problema a resolver: no existe un `N` que sea a la vez muy suave y muy rápido. Se elige según lo que se necesite.

**Tabla de compromiso (añadido de estudio)**, con `Ts = 100 ms`:

| N | Tiempo de respuesta | Qué se gana | Qué se pierde |
|---|---|---|---|
| 1 | 0,1 s | Reacción inmediata | Todo el ruido pasa |
| 5 | 0,5 s | Ruido reducido a la mitad (√N) | Medio segundo de retardo |
| 10 | 1 s | Curva estable, la de la clase | Un segundo de retardo |
| 20 | 2 s | Curva muy lisa | Dos segundos: un cambio brusco se ve tarde |

> El factor √N es una propiedad estadística del promedio de ruido aleatorio (**añadido de estudio**): promediar 4 muestras reduce el ruido a la mitad; promediar 100, a la décima parte. No elimina un error constante, solo el que tiembla.

### Bloque 10 · Decidir con histéresis y temporizar el lazo

#### Paso 3: decidir con histéresis

| Un solo umbral (27 °C) | Dos umbrales |
|---|---|
| 26,9 → 27,1 → 26,95… El LED parpadea sin parar. | Enciende a 28 °C. Apaga a 26 °C. El ruido no cruza 2 °C. |

*Analogía de la clase*: como la boya de la cisterna. La bomba arranca al 20 % y se detiene al 90 %, no en el mismo nivel.

```mermaid
stateDiagram-v2
    direction LR
    Apagado: LED apagado
    Encendido: LED encendido
    Apagado --> Encendido: T sube a 28 °C
    Encendido --> Apagado: T baja a 26 °C
```

La histéresis no elimina el ruido: lo **vuelve irrelevante** para la decisión, porque el ruido tendría que cruzar 2 °C de una sola vez para hacer parpadear el LED.

#### La histéresis también cuesta (añadido de estudio)

Con dos umbrales, el LED ya no enciende a 27 °C sino a 28 °C, y no apaga a 27 °C sino a 26 °C. La banda de 2 °C es un **error deliberado** que se paga a cambio de estabilidad. Si el sistema necesitara avisar exactamente a 27 °C, la histéresis no sería la solución: habría que reducir el ruido (condensador, media móvil más larga).

#### Temporizar el lazo: muestrear cada Ts sin bloquear

El lazo de la práctica del viernes hace cuatro cosas, en orden, y solo cuando hay una muestra nueva:

```mermaid
flowchart TD
    A["loop()"] --> B{"¿pasaron 100 ms?"}
    B -->|No| A
    B -->|Sí| C["leer ADC1 y actualizar la media"]
    C --> D["convertir a °C y decidir con histéresis"]
    D --> A
```

`delay(100)` también da 100 ms entre lecturas, pero **bloquea**: durante ese tiempo el lazo no puede atender nada más (Unidad 1, semana 2). Con `millis()` el lazo sigue libre y el muestreo queda a `fs = 10 Hz`.

#### El esquema completo (no probado en hardware)

> El siguiente código es un **esquema de estudio**: muestra cómo encajan las piezas de los bloques 5 a 10. No se compiló ni se probó en una placa para estos apuntes; úsalo como guía de lectura y verifica pines y API en tu placa.

```c
const int PIN_LM35 = 34;        // ADC1, solo entrada
const int N        = 10;        // muestras del promedio
const uint32_t TS  = 100;       // ms  → fs = 10 Hz

float buf[N];                   // búfer circular
uint8_t idx = 0;
float suma = 0;

void setup() {
  Serial.begin(115200);
  analogSetAttenuation(ADC_0db);   // LM35: hasta ≈ 950 mV
  // primera lectura para no arrancar promediando ceros
  float mv0 = analogReadMilliVolts(PIN_LM35);
  for (int i = 0; i < N; i++) buf[i] = mv0;
  suma = mv0 * N;
}

void loop() {
  static uint32_t tUltimo = 0;
  if (millis() - tUltimo < TS) return;   // sin delay(): el lazo sigue libre
  tUltimo = millis();

  float mv = analogReadMilliVolts(PIN_LM35);

  suma -= buf[idx];              // sale la más vieja
  buf[idx] = mv;                 // entra la nueva en su silla
  suma += buf[idx];
  idx = (idx + 1) % N;           // vuelta a la primera silla

  float tC = (suma / N) / 10.0;  // 10 mV/°C, división en punto flotante

  if (tC >= 28.0)      digitalWrite(LED_BUILTIN, HIGH);
  else if (tC <= 26.0) digitalWrite(LED_BUILTIN, LOW);

  Serial.println(tC, 1);
}
```

| Pieza del código | Bloque | Qué evita |
|---|---|---|
| `analogSetAttenuation(ADC_0db)` | 6 | Perder las mañanas frías por usar el rango de 11 dB |
| `analogReadMilliVolts()` | 6 | Comparar números crudos de placas distintas |
| `millis()` en vez de `delay()` | 10 | Congelar el lazo durante el muestreo |
| `suma −= buf[idx]` | 8 | Recalcular todo el promedio en cada vuelta |
| `10.0` en la división | 7 | Truncar 21,3 a 21 |
| Dos umbrales (28 / 26) | 10 | El parpadeo del LED por ruido |

## Repaso rápido (5 preguntas)

1. **¿Por qué se elige el ADC1 y no el ADC2 para el LM35?**
   *Pauta*: el ADC2 no funciona con Wi-Fi encendido y varios de sus pines son de strapping; el ADC1 (GPIO32–39) sigue disponible.
2. **El LM35 marca 60 °C. ¿Qué voltaje entrega y qué atenuación conviene?**
   *Pauta*: `60 × 10 mV = 600 mV`; con 0 dB (rango 100–950 mV) entra con escalones finos. La regla es la atenuación más baja que cubra el máximo del sensor.
3. **Una lectura da 213 mV. ¿Qué diferencia hay entre `213 / 10` y `213 / 10.0`?**
   *Pauta*: `213 / 10` es división entera → 21; `213 / 10.0` → 21,3. El decimal se pierde por truncamiento, no por redondeo.
4. **Con `N = 10` y `Ts = 100 ms`, ¿cuánto tarda el filtro en reflejar un cambio?**
   *Pauta*: `10 × 0,1 s = 1 s`. Con `N = 20`, 2 s.
5. **¿Por qué un solo umbral de 27 °C hace parpadear el LED y dos umbrales no?**
   *Pauta*: con un umbral, el ruido cruza 27 °C en los dos sentidos; con 28/26, el ruido tendría que cruzar 2 °C de golpe.

## Resumen

- **ADC1 (GPIO32–39)** funciona con Wi-Fi; **ADC2** no. El sensor va en GPIO34.
- La regla del ADC es ≈ 1,1 V; la **atenuación** la convierte en rangos de 0 dB (100–950 mV) a 11 dB (150–3100 mV).
- Se elige **la atenuación más baja que cubra el voltaje máximo** del sensor; con el LM35 en un aula, 0 dB.
- `analogRead()` da el crudo sin calibrar; `analogReadMilliVolts()` da mV calibrados con la eFuse.
- **LM35**: 10 mV/°C, `T = mV ÷ 10`, alimentado desde VIN (5 V), salida a GPIO34. Invertirlo lo calienta.
- **Media móvil**: `y[n] = (x[n] + … + x[n−N+1]) ÷ N`, implementada con búfer circular y `suma − vieja + nueva`.
- **Costo del filtro**: `tiempo de respuesta = N × Ts`. Liso y rápido no se puede a la vez.
- **Histéresis**: dos umbrales (28 / 26 °C) evitan el parpadeo; a cambio, la decisión se corre de 27 °C.
- **Tiempo del lazo**: muestrear cada `Ts` con `millis()`, nunca con `delay()`.

## Continuar

- La teoría de esta parte (Nyquist, LSB, resolución frente a exactitud) está en [Semana5_P1.md](Semana5_P1.md).
- La práctica del viernes muestra el resultado en la pantalla LCD 16×2 → [Semana5_P3.md](Semana5_P3.md).
- Repaso de la Unidad 1 que se usa aquí: tipos de datos y división entera ([Semana2_P2.md](../UNIDAD_1/Semana2_P2.md)) y temporizadores ([Semana3_P1.md](../UNIDAD_1/Semana3_P1.md)).
