# Semana 5 · Parte 3 — Pantallas LCD 16×2: el HD44780, el módulo I²C y los datos del sensor en pantalla

> Apuntes de clase · Sistemas Digitales · Unidad 2 · Semana 5: cómo el ESP32 muestra información sin computadora
> Autor: Jaime Landazuri · Fuente: [S5_Pantallas_LCD_ESP32.pdf](S5_Pantallas_LCD_ESP32.pdf) · Universidad Nacional de Loja
> Continúa la cadena de la [Parte 2: procesamiento de señales](Semana5_P2.md) (sensor → ADC → número).

## Objetivos de la sesión

Al terminar podemos:

1. Explicar cómo funciona una pantalla LCD 16×2 (casillas, píxeles, controlador y memorias).
2. Comparar la conexión directa de 16 pines con la conexión por I²C de 4 cables.
3. Planificar qué va en cada casilla de la pantalla antes de programar.

**Resultado de aprendizaje R1**: diseña arquitectura de microcontroladores, bajo los principios de solidaridad, transparencia, responsabilidad y honestidad.
**Uso en la práctica**: monitor de temperatura con LM35 que muestra los datos en la LCD.

## Desarrollo

### La cadena de ayer y la salida que faltaba

| Sensor | ADC | Código | Salida |
|---|---|---|---|
| LM35: °C → mV | mV → número | escala, filtra, decide | ¿LCD? |

Hasta ahora la salida era un LED o el **Monitor Serie**. El Monitor Serie necesita una computadora: sin PC no hay nada que mirar. Hoy el ESP32 tendrá **su propia pantalla**.

### 1. La pantalla LCD 16×2

#### 16 columnas y 2 filas

**HOLA ESP32** ocupa 10 casillas y sobran 6.

| 16 | 2 | 32 |
|---|---|---|
| columnas | filas | casillas en total |

Se cuenta desde 0, como los arreglos en C: columnas de **0 a 15**, filas **0** (arriba) y **1** (abajo). La última casilla es **(15, 1)**.

#### Cada casilla es una matriz de 5 × 8 puntos

5 columnas × 8 filas = **40 puntos** por carácter. Encendiendo unos puntos y apagando otros se forma cada carácter: así se dibuja la **A**.

La **última fila** (la 8.ª) queda libre para el cursor, la rayita que indica dónde se escribe.

#### El controlador HD44780

| ESP32 | HD44780 | Pantalla |
|---|---|---|
| dicta: "escribe la A" | sabe dibujar la A | se encienden los puntos |

El ESP32 **no dibuja punto por punto**: le dicta al controlador qué letra va en cada casilla. El HD44780 hace el dibujo, como una secretaria a la que le dictas y ya sabe escribir.

#### El ESP32 envía números: el código ASCII

| Carácter | Código ASCII | En binario |
|---|---|---|
| A | 65 | 0100 0001 |
| B | 66 | 0100 0010 |
| a | 97 | 0110 0001 |
| 0 | 48 | 0011 0000 |
| espacio | 32 | 0010 0000 |

> **Ojo**: el carácter `'5'` tiene el código 53. **No es lo mismo que el número 5.** `lcd.print('5')` manda 53 (el dibujo de un cinco); `lcd.print(5)` manda el número y la librería lo convierte a texto dígito por dígito "5" — el caso simple coincide, pero con `lcd.print(21)` se envían dos caracteres y con `lcd.print('2')` uno solo.

#### Tres memorias dentro del HD44780

| CGROM | DDRAM | CGRAM |
|---|---|---|
| Formas de las letras, grabadas de fábrica | El código de cada casilla: lo que se ve | 8 caracteres propios (0 a 7) |
| El libro de caligrafía | El tablero con las letras puestas | Hojas en blanco para dibujos propios |

- **CGROM · Character Generator ROM**: no se puede cambiar; ahí están las letras que ya conocemos.
- **DDRAM · Display Data RAM**: 80 posiciones internas, pero la pantalla solo muestra 32. Escribir en una casilla = escribir su código aquí.
- **CGRAM · Character Generator RAM**: espacio para **8 dibujos propios** de 5 × 8 (aquí irá el símbolo de grados).

#### Direcciones: de la coordenada a la memoria

La librería traduce `setCursor(col, fila)` a una dirección de DDRAM, que el HD44780 recibe como comando:

| Fila | Columnas mostradas | Dirección DDRAM |
|---|---|---|
| 0 (arriba) | 0 a 15 | 0x00 a 0x0F |
| 1 (abajo) | 0 a 15 | 0x40 a 0x4F |

Por eso la fila de abajo **no** sigue en 0x10: el controlador reserva el tramo 0x10–0x27 para pantallas más anchas. Esa es la razón de que `setCursor()` exista: nadie quiere escribir 0x40 + columna a mano.

### 2. Conexión directa: cómo se le habla al HD44780

#### Los 16 pines de la LCD

| Grupo | Pines | Para qué sirve |
|---|---|---|
| Alimentación | 1 VSS · 2 VDD | GND y 5 V |
| Contraste | 3 V0 | Qué tan oscuros se ven los puntos (potenciómetro) |
| Control | 4 RS · 5 R/W · 6 E | Comando o dato · leer o escribir · "lee ahora" |
| Datos | 7 a 14: D0 a D7 | El byte (código de la letra o del comando) |
| Luz de fondo | 15 A · 16 K | El LED de fondo (+ y −) |

#### RS: ¿es una orden o una letra?

| RS = 0 → comando | RS = 1 → dato |
|---|---|
| Una orden: borrar la pantalla, mover el cursor | Un carácter que se debe mostrar |
| "Borra la pizarra" | "Escribe la A" |

**R/W va a GND: siempre escribimos.** Así nos ahorramos un pin del ESP32 (nunca leemos la pantalla).

#### E (Enable): el botón "enviar"

El orden importa: el HD44780 **no mira los datos mientras se mueven**, solo en el instante del pulso.

1. Poner RS (comando o dato).
2. Poner el código en los pines de datos.
3. Pulso en E: "lee ahora".

Es como el botón "enviar" de un mensaje: escribes el texto, pero no llega hasta que lo presionas. El HD44780 lee en el **flanco de bajada** de E (semana 4: los flancos como instante, no como nivel).

#### Escribir una letra en 3 pasos

| 1. RS = 1 | 2. Código 65 en los datos | 3. Pulso en E | Resultado |
|---|---|---|---|
| es un dato | 0100 0001 | "lee ahora" | aparece la A |

Después, el cursor **avanza solo**: el HD44780 guarda el código en la DDRAM y pasa a la casilla siguiente.

#### Comandos que la librería envía por ti

| Comando (RS = 0) | Código | Qué hace |
|---|---|---|
| Clear display | 0x01 | Borra todo y deja el cursor en (0,0) |
| Return home | 0x02 | Cursor a (0,0) sin borrar |
| Entry mode set | 0x06 | Avanzar a la derecha al escribir |
| Display on/off | 0x0C | Pantalla encendida, cursor oculto |
| Function set | 0x28 | **4 bits**, 2 líneas, fuente 5 × 8 |
| Set DDRAM address | 0x80 + dir | Mueve el cursor a una casilla |

Ese `0x28` es el que decide que la pantalla trabaje en modo 4 bits.

#### Modo 4 bits: el byte en dos mitades

`'A'` = 65 = `0100 0001`

| Primera mitad: 0100 | Segunda mitad: 0001 |
|---|---|
| por D4–D7 + pulso en E | por D4–D7 + pulso en E |

**D0–D3 quedan libres**: se ahorran 4 pines del ESP32. Se manda el nibble alto y después el bajo, en dos pulsos de E.

#### Costo de la conexión directa

| 6 | 1 | ≈ 12 |
|---|---|---|
| pines GPIO (RS, E, D4–D7) | potenciómetro para el contraste | cables en la protoboard |

¿Se puede con menos cables? Sí: con un módulo que hace este trabajo por nosotros.

### 3. El módulo I²C: la misma pantalla con solo 4 cables

#### El módulo PCF8574: un intérprete

| ESP32 | Módulo PCF8574 | LCD (HD44780) |
|---|---|---|
| habla por 2 cables | el intérprete | RS, E, D4–D7, luz |

El **PCF8574** es un **expansor de E/S**: recibe órdenes por I²C y maneja **8 salidas** hacia la LCD (RS, E, luz de fondo y los 4 bits de datos). El módulo además **trae su contraste**: el tornillito azul; si no se ve nada, se gira.

#### I²C en una diapositiva

| SDA: datos | SCL: reloj |
|---|---|
| Por donde viajan los bits | Marca el ritmo de cada bit |

Un pasillo con apartamentos: varios dispositivos comparten los 2 cables, cada uno tiene su **dirección** y el ESP32 toca la puerta del que le interesa. En el ESP32, por defecto: **SDA = GPIO21**, **SCL = GPIO22**. El detalle completo llega en la semana 7.

#### La dirección del módulo: 0x27 o 0x3F

| 0x27 | 0x3F |
|---|---|
| chip PCF8574**T** | chip PCF8574**AT** |

Si no sabes cuál es, un **escáner I²C** prueba todas las direcciones y muestra la que responde. Sirve para cualquier dispositivo I²C, no solo para la LCD:

```c
// Escáner I2C · no probado en hardware
#include <Wire.h>

void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22);                   // SDA, SCL
  Serial.println("Buscando dispositivos I2C...");
  for (uint8_t dir = 1; dir < 127; dir++) {
    Wire.beginTransmission(dir);
    if (Wire.endTransmission() == 0) {  // 0 = alguien contestó
      Serial.print("Encontrado en 0x");
      Serial.println(dir, HEX);
    }
  }
}

void loop() {}
```

La dirección que imprima el escáner es la que va en el constructor de la librería. Si dice `0x3F`, se declara `0x3F`.

#### Conexión del módulo al ESP32

| Módulo I2C | ESP32 |
|---|---|
| GND | GND |
| VCC | VIN (5 V) |
| SDA | GPIO21 |
| SCL | GPIO22 |

Cuatro cables en total. El módulo tiene pines macho: **jumpers hembra-macho** (hembra al módulo, macho a la protoboard).

#### ⚠ ¿5 V con un ESP32 de 3,3 V?

Este es el punto donde hay que separar "funciona en el laboratorio" de "está bien diseñado".

| Caso | Qué dice el material de clase | Lectura de ingeniería |
|---|---|---|
| Entradas de la LCD a 3,3 V | La LCD reconoce un "1" desde 2,2 V con VDD = 5 V; el ESP32 da 3,3 V → funciona | Correcto: el umbral del HD44780 lo permite |
| Pull-ups del módulo a 5 V | La corriente que entra al ESP32 es muy pequeña (≈ 0,2 mA) | **Los GPIO del ESP32 no son tolerantes a 5 V** (máximo ≈ 3,6 V): 5 V en SDA/SCL está fuera de especificación |

**Por qué el módulo pone 5 V en los cables**: las resistencias de pull-up de la placa tiran SDA y SCL hacia el VCC del módulo. Si el módulo se alimenta con 5 V, las dos líneas quedan en 5 V en reposo, y los pines del ESP32 ven ese voltaje.

| Opciones | Efecto |
|---|---|
| **Conversor de nivel lógico bidireccional** en SDA y SCL (recomendado) | Las líneas quedan en 3,3 V del lado del ESP32 y en 5 V del lado del módulo |
| Alimentar el módulo a 3,3 V | Desaparece el problema de los pull-ups, pero la LCD queda con muy poco contraste (el HD44780 pide ≈ 5 V) |
| Conectar los pull-ups de 5 V directo al GPIO | Es lo que se hace en la práctica del curso, y **no es la recomendación de estos apuntes**: la corriente es pequeña, pero el voltaje viola la hoja de datos |

> **Regla de estos apuntes**: 5 V a la LCD, **nunca** 5 V a un GPIO del ESP32. Si no hay conversor a mano, se documenta como conexión de laboratorio y no como diseño.

#### Directa o con módulo I²C

| | Conexión directa | Módulo I²C |
|---|---|---|
| Pines del ESP32 | 6 | 2 |
| Cables totales | ≈ 12 + potenciómetro | 4 |
| Contraste | Potenciómetro externo | Tornillo del módulo |
| Velocidad | Más rápida | Suficiente para texto |
| Simulación en Wokwi | Sí | Sí |

Para texto a 2 Hz de actualización, la velocidad del I²C **no es un límite**: lo que se ahorra en cables y pines vale más.

### 4. Programar la pantalla

#### La librería LiquidCrystal I2C

| Se instala una vez | Aviso de compatibilidad |
|---|---|
| Arduino IDE → Administrador de librerías → "LiquidCrystal I2C" (Frank de Brabander) | Puede decir "puede ser incompatible con ESP32": se ignora, funciona |

La librería mueve RS, E y los nibbles por nosotros: solo decimos **qué** escribir y **en qué casilla**.

#### Funciones principales

| Función | Qué hace |
|---|---|
| `LiquidCrystal_I2C lcd(0x27, 16, 2);` | Crea la pantalla: dirección, columnas, filas |
| `lcd.init();` | Prepara el HD44780 (modo 4 bits) |
| `lcd.backlight();` / `lcd.noBacklight();` | Enciende o apaga la luz de fondo |
| `lcd.setCursor(col, fila);` | Mueve el cursor (cuenta desde 0) |
| `lcd.print("T: 21.3");` | Escribe texto o números |
| `lcd.clear();` | Borra todo (lento, ≈ 2 ms) |
| `lcd.createChar(0, grados);` | Guarda un dibujo propio en la CGRAM (índice 0 a 7) |
| `lcd.write(0);` | Muestra el carácter propio de ese índice |
| `lcd.home();` | Cursor a (0,0) sin borrar |

#### Planificar la pantalla antes de programar

Se dibuja la pantalla en papel, casilla por casilla, y se marca qué es **fijo** y qué es **variable**:

| Col | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Fila 0 | T | e | m | p | : | ␣ | ␣ | ␣ | ␣ | 2 | 1 | . | 3 | ° | ␣ | ␣ |
| Fila 1 | A | l | a | r | m | a | : | ␣ | N | O | ␣ | ␣ | ␣ | ␣ | ␣ | ␣ |

*(␣ = espacio. La fila 0 muestra el valor ya rellenado, `"   21.3"`.)*

| Fijo: se escribe una vez | Variable: se actualiza |
|---|---|
| `"Temp: "` (columnas 0–5) y `"Alarma: "` (0–7) en `setup()` | El valor, **siempre 7 caracteres** (columnas 6–12), y el SÍ/NO, **siempre 3** (columnas 8–10), en `loop()` |

Decidir el ancho del campo **antes** de escribir código es lo que evita los dos problemas siguientes.

#### Actualizar sin parpadeo ni restos

| Parpadeo | Restos |
|---|---|
| `clear()` en cada vuelta deja la pantalla en blanco un instante | Antes "25.10", ahora "9.5" → se lee "9.510" |

**Solución única para los dos**: sobrescribir **solo el valor**, con **ancho fijo**, rellenando con espacios. Nunca `clear()` dentro del `loop()`.

| Momento | Con `clear()` en cada vuelta | Sobrescribiendo con ancho fijo |
|---|---|---|
| Valor viejo | 25.10 | 25.10 |
| Se borra toda | (pantalla en blanco ≈ 2 ms) | — |
| Valor nuevo | 9.5 | `"    9.5"` → 7 caracteres |
| Lo que se lee | parpadeo + `"9.5"` | `"    9.5"` limpio |

#### Caracteres propios: el símbolo de grados

Se dibuja el carácter como **8 filas de 5 bits** (un 1 enciende el punto):

| Fila | Bits | Dibujo |
|---|---|---|
| 0 | `00110` | ▪▪▫▫▫ |
| 1 | `01001` | ▪▫▫▪▫ |
| 2 | `01001` | ▪▫▫▪▫ |
| 3 | `00110` | ▪▪▫▫▫ |
| 4 a 7 | `00000` | (vacías) |

```c
byte grados[8] = {          // índice 0 de la CGRAM
  0b00110, 0b01001, 0b01001, 0b00110,
  0b00000, 0b00000, 0b00000, 0b00000
};
```

Hasta **8 caracteres** (índices 0 a 7) en la CGRAM. Se guardan con `createChar` y se muestran con `write`. Ese `write(0)` manda el código 0, que el HD44780 busca **primero en la CGRAM** y no en el CGROM: por eso el índice no debe chocar con un carácter ASCII que ya usemos.

#### Sostenibilidad: la luz de fondo

| La luz de fondo es lo que más gasta | Apagarla cuando nadie mira |
|---|---|
| Es un LED encendido todo el tiempo (decenas de mA) | `lcd.noBacklight()`. Encenderla solo si hay alarma o al tocar un botón |

**El intercambio**: sin luz de fondo la pantalla se lee mal, pero con luz encendida siempre se consume batería y se acorta la vida del LED. La decisión es de diseño, no de código: **¿cuánto tiempo al día alguien mira esta pantalla?**

### 5. Ejemplo completo: la temperatura de la Parte 2 en la LCD

La Parte 2 deja el número ya calculado (mV → °C). Aquí solo se **muestra**: se toma la lectura, se convierte a texto de ancho fijo y se escribe en la casilla planificada.

```mermaid
flowchart LR
    LM["LM35"] --> ADC["ADC del ESP32"]
    ADC --> CAL["calculo en C: mV a grados"]
    CAL --> TXT["texto de ancho fijo"]
    TXT --> I2C["bus I2C: SDA y SCL"]
    I2C --> PCF["PCF8574 del modulo"]
    PCF --> LCD["HD44780: dibuja la casilla"]
```

*El recorrido completo: el sensor entrega voltaje, el ADC lo vuelve número, el código lo vuelve texto y el HD44780 lo vuelve puntos encendidos.*

```c
// Monitor de temperatura en LCD 16x2 por I2C
// NO probado en hardware: ejemplo de estudio
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <math.h>                     // roundf()

LiquidCrystal_I2C lcd(0x27, 16, 2);   // 0x3F si el escaner dijo 0x3F

const uint8_t  PIN_LM35   = 34;       // salida del LM35 al ADC1
const float    UMBRAL_ON_C  = 28.0;   // alarma alta (criterio de la Parte 2)
const float    UMBRAL_OFF_C = 26.0;   // y no se apaga hasta bajar de aqui
const uint32_t CADA_MS    = 500;      // 2 actualizaciones por segundo

const int COL_VALOR  = 6;             // fila 0: "Temp: " ocupa 0..5
const int ANCHO_VALOR = 7;            // "   21.3" siempre 7 caracteres
const int COL_GRADO  = 13;            // despues del valor
const int COL_ALARMA = 8;             // fila 1: "Alarma: " ocupa 0..7
const uint8_t ID_GRADO = 0;           // indice en la CGRAM

uint32_t tAnterior = 0;
bool alarma = false;                  // estado que la pantalla solo muestra

byte grados[8] = {                    // simbolo de grados, 5x8
  0b00110, 0b01001, 0b01001, 0b00110,
  0b00000, 0b00000, 0b00000, 0b00000
};

// --- Lo que aporta la Parte 2: del milivoltio al grado centigrado ---
// (version minima; la Parte 2 la mejora con media movil e histeresis)
float leerTemperaturaC() {
  float mv = analogReadMilliVolts(PIN_LM35);  // ya en mV, como en la Parte 2
  return mv / 10.0f;                          // LM35: 10 mV por grado
}

// Escribe el valor con ancho fijo: nunca deja restos del anterior
void mostrarTemperatura(float t) {
  int decimas = (int)roundf(t * 10.0f);        // 21.3 -> 213, redondeando
  bool neg = decimas < 0;
  if (neg) decimas = -decimas;
  int entero = decimas / 10;
  int dec    = decimas % 10;

  char texto[ANCHO_VALOR + 1];                 // 7 + el fin de cadena
  snprintf(texto, sizeof(texto), "%s%4d.%d",
           neg ? "-" : " ", entero, dec);      // "   21.3" / "-  21.3"
  lcd.setCursor(COL_VALOR, 0);
  lcd.print(texto);                            // sobrescribe, no borra
}

void mostrarAlarma(bool activa) {
  lcd.setCursor(COL_ALARMA, 1);
  lcd.print(activa ? "SI " : "NO ");           // 3 caracteres siempre
}

void setup() {
  Serial.begin(115200);
  analogSetAttenuation(ADC_0db);   // LM35: hasta ~950 mV (Parte 2)
  Wire.begin(21, 22);        // SDA, SCL
  lcd.init();                // prepara el HD44780 en modo 4 bits
  lcd.backlight();
  lcd.createChar(ID_GRADO, grados);

  // Lo fijo se escribe UNA sola vez: aqui no vuelve a tocarse
  lcd.setCursor(0, 0);  lcd.print("Temp: ");
  lcd.setCursor(COL_GRADO, 0); lcd.write(ID_GRADO);
  lcd.setCursor(0, 1);  lcd.print("Alarma: ");
}

void loop() {
  // millis() como en la semana 2: sin delay(), la pantalla nunca se congela
  if (millis() - tAnterior >= CADA_MS) {
    tAnterior = millis();
    float t = leerTemperaturaC();
    mostrarTemperatura(t);
    // La decision con histeresis viene de la Parte 2: la LCD solo la muestra
    if (t >= UMBRAL_ON_C)       alarma = true;
    else if (t <= UMBRAL_OFF_C) alarma = false;
    mostrarAlarma(alarma);
  }
}
```

> **Detalle del formateo**: el campo mide siempre 7 caracteres y admite hasta 4 dígitos enteros (`9999.9`); si el número fuera mayor, `snprintf` lo recorta sin desbordar el búfer. El signo `-` está porque el formateo es genérico: el LM35 alimentado solo con positivo no entrega lecturas bajo 0 °C.

Qué hace bien este ejemplo, punto por punto:

| Decisión | Por qué |
|---|---|
| `"Temp: "` y `"Alarma: "` en `setup()` | Texto fijo: escribirlo cada vuelta solo gasta I²C y tiempo |
| Ancho fijo de 7 con `%4d.%d` | El valor nuevo tapa completo al viejo: no quedan restos tipo "9.510" |
| Nada de `lcd.clear()` en `loop()` | Sin parpadeo: la pantalla nunca se ve en blanco |
| `millis()` en vez de `delay()` | El `loop()` sigue libre para otras tareas |
| `write(ID_GRADO)` en `setup()` | El símbolo ° se dibuja una vez y se queda en su casilla |
| `analogReadMilliVolts` con 0 dB | El mismo criterio de la Parte 2: milivoltios legibles en vez de un número crudo |
| Histéresis 28 / 26 fuera de la pantalla | La LCD solo **muestra** la decisión: el parpadeo por ruido se evita en el código, no en la pantalla |

> **Aviso**: los fragmentos de código de estos apuntes son de estudio y **no fueron probados en hardware ni en simulador**. Antes de usarlos en la práctica: correr el escáner I²C, revisar la dirección (0x27 / 0x3F), verificar el contraste con el tornillo y confirmar que la alimentación de 5 V no llega a un GPIO (ver la sección de 3,3 V).

## Resumen

| Idea | En una línea |
|---|---|
| Pantalla | 16 × 2 = 32 casillas, cada una de 5 × 8 puntos |
| Reparto de trabajo | El ESP32 dicta el código; el HD44780 dibuja |
| Memorias | CGROM (letras de fábrica), DDRAM (lo que se ve), CGRAM (8 dibujos propios) |
| Coordenadas | (columna 0–15, fila 0–1); la fila 1 empieza en la dirección 0x40 |
| Comando o dato | RS = 0 comando, RS = 1 dato; E es el "lee ahora" (flanco de bajada) |
| Conexión directa | 6 GPIO + potenciómetro + ≈ 12 cables; modo 4 bits |
| Módulo I²C | PCF8574: 2 pines (SDA, SCL), 4 cables, contraste propio, 0x27 o 0x3F |
| Voltajes | 5 V para la LCD; los GPIO del ESP32 **no** toleran 5 V: conversor de nivel |
| Sin parpadeo | Sin `clear()` en el `loop()`; sobrescribir con ancho fijo |
| Símbolo ° | `createChar` en la CGRAM y `write` para mostrarlo |
| Luz de fondo | Es el mayor consumo: encenderla solo cuando alguien mira |

## Preguntas de repaso

1. **¿Cuántas casillas tiene una LCD 16×2 y de qué tamaño es cada una?**
   *32 casillas (16 columnas × 2 filas), cada una de 5 × 8 puntos.*
2. **¿Qué diferencia hay entre `lcd.print('5')` y `lcd.print(5)`?** ¿Y con `lcd.print(21)`?
   *El primero manda el código ASCII 53 (un carácter). El segundo manda el número, que la librería convierte a texto; `21` ocupa dos casillas y `'5'` una.*
3. **¿Para qué sirve cada memoria del HD44780?**
   *CGROM: las letras de fábrica. DDRAM: el código de cada casilla, lo que se ve. CGRAM: 8 dibujos propios de 5 × 8.*
4. **¿Por qué en modo 4 bits se dejan libres D0–D3?**
   *El byte se manda en dos mitades por D4–D7, con dos pulsos de E: se ahorran 4 GPIO del ESP32 a cambio de la mitad de la velocidad, que para texto es irrelevante.*
5. **La pantalla no muestra nada. ¿Cuáles son los tres primeros sospechosos?**
   *Contraste (tornillo), dirección I²C equivocada (0x27 frente a 0x3F; el escáner lo dice) y alimentación o cableado de SDA/SCL.*
6. **En la pantalla aparece "9.510" donde debía decir "9.5". ¿Qué pasó y cómo se corrige?**
   *Se sobrescribió un valor más corto encima de uno más largo ("25.10" → "9.5" deja "10" pegado). Se corrige escribiendo siempre el mismo ancho, rellenando con espacios, y sin `clear()` en el `loop()`.*
7. **¿Por qué la luz de fondo es una decisión de sostenibilidad y no solo de estética?**
   *Es un LED encendido permanentemente y lo que más consume del conjunto: apagarla cuando nadie mira ahorra energía y alarga la vida del dispositivo.*

## Glosario

- **LCD 16×2**: pantalla de 16 columnas y 2 filas, 32 casillas en total.
- **Casilla**: cada posición de la pantalla; se dibuja como matriz de 5 × 8 puntos.
- **HD44780**: controlador de la pantalla; recibe códigos y dibuja los caracteres.
- **ASCII**: tabla que asigna un número a cada carácter (`'A'` = 65).
- **CGROM**: memoria de solo lectura con las formas de las letras de fábrica.
- **DDRAM**: memoria de datos de pantalla; guarda el código de cada casilla visible.
- **CGRAM**: memoria para hasta 8 caracteres propios de 5 × 8.
- **RS**: pin que distingue comando (0) de dato (1).
- **R/W**: pin de lectura/escritura; a GND porque solo escribimos.
- **E (Enable)**: pulso que ordena "lee ahora"; el HD44780 captura en el flanco de bajada.
- **Modo 4 bits**: enviar el byte en dos mitades por D4–D7 para ahorrar pines.
- **Nibble**: mitad de un byte, 4 bits.
- **I²C**: bus de 2 cables (SDA y SCL) con una dirección por dispositivo.
- **PCF8574**: expansor de E/S de 8 salidas que maneja la LCD por I²C.
- **0x27 / 0x3F**: direcciones I²C típicas del módulo (chip T / chip AT).
- **Escáner I²C**: programa que prueba todas las direcciones y muestra cuáles responden.
- **Parpadeo (flicker)**: instante en blanco que produce `clear()` en cada vuelta.
- **Resto (residuo)**: caracteres del valor anterior que quedan al escribir uno más corto.
- **Ancho fijo**: escribir siempre el mismo número de caracteres para no dejar restos.
- **createChar / write**: guardar un dibujo propio en la CGRAM y mostrarlo.
- **Luz de fondo (backlight)**: LED de la pantalla; lo que más consume del conjunto.
- **Conversor de nivel lógico**: adapta 3,3 V ↔ 5 V para que un GPIO del ESP32 no vea 5 V.
