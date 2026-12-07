# Semana 7 · Parte 4 — FreeRTOS en el ESP32: tareas, prioridades y recursos compartidos

> Apuntes de clase · Sistemas Digitales · Unidad 2 · Exposición grupal
>
> Autor de los apuntes: Jaime Landazuri · Universidad Nacional de Loja
>
> Fuente: exposición *RTOS y Desarrollo de Proyectos Embebidos*, diapositivas 3–9 (`RTOS_ESP32_nueva_version_unificada (1).pptx`).

## Objetivos de la sesión

Al finalizar podemos:

1. Comparar un superlazo bloqueante con un programa dividido en tareas.
2. Explicar cómo FreeRTOS decide qué tarea ejecuta el ESP32 y qué significan los cuatro estados de una tarea.
3. Elegir entre una cola para pasar datos y un mutex para proteger un recurso.

*Activación: si `loop()` enciende un LED, espera un segundo, lo apaga, espera otro segundo y recién mira el pulsador, ¿qué ocurre con una pulsación corta?* → Puede pasar entera entre dos lecturas. No falla el pulsador: el programa lo mira aproximadamente cada dos segundos.

## Desarrollo

### Parte 1 · Tiempo real no significa «más rápido»

En un sistema de tiempo real importa **cuánto puede tardar una respuesta en el peor caso**, no solo qué tan rápido responde en promedio. Un sistema de propósito general suele favorecer la capacidad de respuesta global; un RTOS ofrece mecanismos para priorizar tareas con plazos. **Usar FreeRTOS no garantiza cumplirlos:** también importan el tiempo de ejecución, las esperas por recursos y la carga del sistema.

| Diseño | ¿Quién decide qué corre? | ¿Qué pasa si el LED espera? |
|---|---|---|
| Superlazo con `delay()` | El orden de las instrucciones dentro de `loop()` | Esa ejecución de `loop()` no llega al pulsador hasta pasar las esperas. |
| Superlazo sin bloqueo | El orden del bucle; cada actividad comprueba su tiempo con `millis()` | El bucle sigue pasando por el pulsador mientras el LED espera su próximo cambio. |
| Tareas FreeRTOS | El planificador elige tareas listas según prioridad y afinidad de núcleo | Si la tarea del LED se bloquea, la del pulsador puede ejecutarse por separado. |

La alternativa con `millis()` ya se trabajó en la [semana 2](../UNIDAD_1/Semana2_P2.md). Para pocas actividades suele ser suficiente; separar en tareas ayuda cuando hay varios ritmos, esperas y recursos, pero exige diseñar cómo se comunican.

### Parte 2 · Una tarea espera; el núcleo puede trabajar en otra

Cada tarea tiene su función, prioridad y **pila propia**, donde se guardan llamadas y variables locales. El planificador elige entre las tareas **listas** que pueden correr en cada núcleo: en FreeRTOS, un número de prioridad mayor significa mayor prioridad. Si una tarea de alta prioridad nunca se bloquea, puede dejar sin turno a otras de menor prioridad que necesitan ese mismo núcleo.

| Estado | Qué significa | Ejemplo |
|---|---|---|
| **Running** · en ejecución | Está usando un núcleo. | La tarea del pulsador está leyendo el GPIO. |
| **Ready** · lista | Puede correr, pero todavía no tiene un núcleo disponible para ella. | Terminó su espera y otra tarea elegible está ejecutándose. |
| **Blocked** · bloqueada | Espera tiempo o un evento. | `vTaskDelay()` o una recepción de cola que espera un dato. |
| **Suspended** · suspendida | Se retiró explícitamente del planificador. | No vuelve por tiempo: requiere que se la reanude. |

En Arduino para ESP32, `setup()` y `loop()` se ejecutan dentro de una tarea de FreeRTOS. Por eso `delay()` dentro de `loop()` detiene esa tarea, **no todo el ESP32**. En FreeRTOS, `vTaskDelay()` expresa la espera en ticks; `pdMS_TO_TICKS(20)` convierte 20 ms a la unidad del planificador. Si querés un periodo estable de muestreo, usá `xTaskDelayUntil()` en vez de añadir un retraso relativo después de cada lectura. El periodo sigue sujeto a la resolución del tick y a la planificación.

#### ¿Y los dos núcleos?

El ESP32 clásico del curso tiene dos núcleos: Core 0 (`PRO_CPU`) suele ocuparse de tareas del sistema y protocolos; Core 1 (`APP_CPU`) suele ejecutar `loop()` en la configuración típica de Arduino. No es una separación obligatoria. `xTaskCreate()` permite que el planificador elija el núcleo; `xTaskCreatePinnedToCore()` fija la afinidad cuando hace falta. No extrapoles los dos núcleos al ESP32-S2 o C3, que tienen uno solo.

### Parte 3 · La cola pasa el dato; el mutex protege el recurso

```mermaid
flowchart LR
    SEN["Tarea de sensor"] -->|"envía una copia"| Q["Cola de lecturas"]
    Q -->|"recibe el dato"| LCD["Tarea de pantalla"]
    SEN -.-> M["Mutex del bus I2C"]
    LCD -.-> M
    M --> BUS["SDA y SCL compartidas"]
```

| Herramienta | Qué resuelve | Uso típico |
|---|---|---|
| **Cola** (`QueueHandle_t`) | Pasa mensajes entre tareas; el envío copia cada elemento del tamaño configurado. | `xQueueCreate()` reserva la cola; `xQueueSend()` añade al final; `xQueueReceive()` saca el elemento más antiguo. Si la cola está llena o vacía, el tiempo de espera y el valor devuelto importan. |
| **Mutex** | Garantiza que una sola tarea use el recurso protegido a la vez. | Crear con `xSemaphoreCreateMutex()`, tomar con `xSemaphoreTake()`, usar el recurso solo si se obtuvo el mutex, y liberar con `xSemaphoreGive()`. |

Por ejemplo, el sensor puede enviar `25.4` como `float` a la pantalla sin compartir una variable global. Pero **la cola no protege las operaciones sobre I2C**: si sensor y pantalla hacen llamadas al mismo bus desde tareas distintas, ambas tienen que respetar el mismo mutex. Protegé la transacción lógica completa, no solo una llamada intermedia; soltalo antes de esperar o procesar datos que no usan el bus.

## Repaso rápido

1. **Una tarea espera el próximo dato de una cola. ¿Está lista?** No: si está esperando en `xQueueReceive()`, está bloqueada hasta que haya un dato o se agote la espera.
2. **¿Separar el pulsador en una tarea garantiza que no se pierda un pulso?** No. Si se sondea cada 20 ms, un pulso más corto igual puede caer entre lecturas. También hay que considerar el rebote y el retardo de planificación.
3. **¿Sensor y pantalla quieren usar `Wire` al mismo tiempo?** Usá el mismo mutex para sus transacciones o encargale el bus a una sola tarea y mandale solicitudes por cola.

## Resumen

**El planificador ejecuta tareas listas; una espera bloquea a la tarea, no necesariamente al núcleo.** Usá una cola para mover mensajes y un mutex cuando varias tareas comparten un recurso.

Anterior → [Parte 3 · SPI y comparación](Semana7_P3.md). Siguiente → [Parte 5 · Integración de buses con FreeRTOS](Semana7_P5.md).
