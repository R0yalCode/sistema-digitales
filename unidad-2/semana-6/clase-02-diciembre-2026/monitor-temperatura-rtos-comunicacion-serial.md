# Monitor de temperatura, FreeRTOS y comunicación serial con ESP32

**Asignatura:** Sistemas Digitales  
**Fecha de la clase:** 2 de diciembre de 2026

## Introducción

La clase tuvo tres partes. La primera llevó a la práctica los conceptos de la clase anterior: un sistema completo de monitoreo de temperatura ambiente en tiempo real con el sensor LM35, una pantalla LCD 16x2 I2C y el ESP32, con conversión analógica-digital, filtrado por media móvil y alarma con histéresis, en protoboard y en el simulador Wokwi.

La segunda y la tercera parte abordaron la organización de proyectos más avanzados. Los esquemas basados en un único bucle continuo resultan insuficientes para gestionar varias tareas simultáneas de forma determinista; por ello se estudiaron los **sistemas operativos en tiempo real (RTOS)**, mediante FreeRTOS integrado en el ESP32, y los tres principales protocolos de comunicación serial en sistemas embebidos: **UART, I2C y SPI**.

## Objetivos de aprendizaje

- Construir un termómetro digital autónomo con LM35, ESP32 y LCD 16x2 I2C.
- Configurar el ADC del ESP32 y convertir las lecturas a grados Celsius.
- Implementar una media móvil eficiente con búfer circular y variable acumuladora.
- Actualizar la LCD sin parpadeos y controlar una alarma con histéresis.
- Diferenciar la arquitectura Superloop de FreeRTOS y describir tareas, estados, prioridades, colas y mutex.
- Comparar UART, I2C y SPI y seleccionar el protocolo adecuado para cada aplicación.

---

## Parte A. Monitor de temperatura con LM35 y LCD 16x2

### A.1. Objetivo y arquitectura

El objetivo fue construir un termómetro digital autónomo capaz de:

- Muestrear la temperatura ambiente con un LM35 conectado al **GPIO34**.
- Convertir las lecturas del ADC a milivoltios calibrados y luego a grados Celsius.
- Procesar las lecturas con un filtro de media móvil de 10 muestras.
- Presentar la temperatura filtrada en una LCD 16x2 vía I2C, sin parpadeos.
- Activar un indicador de alarma con histéresis al superar los límites configurados.

```text
LM35 → ADC ESP32 (GPIO34) → Media móvil (N = 10) → Alarma por histéresis → LCD 16x2 (módulo PCF8574T)
```

### A.2. Conexión del LM35

| Pin del LM35 | ESP32 |
|---|---|
| Vs | VIN (5 V) |
| Vout | GPIO34 |
| GND | GND |

El material indica alimentar el LM35 desde 5 V para asegurar una operación precisa.

### A.3. Configuración del ADC y conversión

```cpp
analogSetPinAttenuation(34, ADC_0db);   // rango confiable: 100 a 950 mV
```

$$\text{mV} = \texttt{analogReadMilliVolts(34)}$$

$$T\ [^\circ\text{C}] = \frac{\text{mV}}{10.0}$$

### A.4. Filtro de media móvil

Para resolver la inestabilidad de las lecturas causada por el ruido del ADC del ESP32, se usa una media móvil con un **búfer circular de $N = 10$ elementos**.

| Parámetro | Valor |
|---|---|
| Frecuencia de muestreo | 10 Hz |
| Periodo de muestreo | 100 ms |
| Ventana de promedio | 10 muestras |
| Ventana temporal | ≈ 1 s |

En lugar de sumar las $N$ muestras en cada ciclo, una **variable acumuladora** mantiene la suma actualizada:

1. Restar de la suma la muestra más antigua.
2. Añadir la muestra nueva.
3. Guardar la muestra nueva en el búfer.
4. Avanzar el índice circular.
5. Dividir la suma entre $N$.

```cpp
suma = suma - bufer[indice] + muestra_nueva;
bufer[indice] = muestra_nueva;
indice = (indice + 1) % N;
Temp_filtrada = suma / N;
```

### A.5. LCD 16x2 por I2C sin parpadeo

| Señal | ESP32 |
|---|---|
| SDA | GPIO21 |
| SCL | GPIO22 |

Dirección del módulo PCF8574T: `0x27` o `0x3F`.

Buenas prácticas de refresco:

- En `setup()`, escribir una sola vez las etiquetas estáticas, como `Temp:` y `Alarma:`.
- En `loop()`, no ejecutar `lcd.clear()` continuamente, porque provoca parpadeo.
- Posicionar el cursor con `lcd.setCursor(col, fila)`.
- Escribir los valores y rellenar con espacios cuando disminuya la cantidad de dígitos, para evitar caracteres residuales.

### A.6. Alarma con histéresis

| Umbral | Temperatura | Efecto | Indicación en la LCD |
|---|---|---|---|
| Superior | 28.0 °C | Activa la alarma | `SÍ` |
| Inferior | 26.0 °C | Desactiva la alarma | `NO` |

Los dos umbrales evitan conmutaciones constantes cuando la temperatura oscila alrededor del punto de activación.

### A.7. Validación de la práctica

La práctica se probó en hardware sobre protoboard y en el simulador Wokwi, lo que permitió contrastar la teoría con la implementación física. Se identificaron omisiones que degradan la calidad y estabilidad del sistema:

- Descuidar la alimentación del sensor.
- Usar divisiones enteras en lugar de coma flotante.
- Limpiar la pantalla continuamente con `lcd.clear()`, lo que provoca parpadeo.

### A.8. Parámetros de la práctica

| Parámetro | Valor |
|---|---|
| Entrada analógica | GPIO34 (ADC1) |
| Atenuación | `ADC_0db` |
| Sensibilidad del LM35 | 10 mV/°C |
| Tamaño del filtro | 10 muestras |
| Periodo de muestreo | 100 ms |
| Ventana de promedio | 1 s |
| Dirección I2C | `0x27` o `0x3F` |
| Histéresis | Encendido a 28 °C, apagado a 26 °C |

---

## Parte B. Sistemas operativos en tiempo real (FreeRTOS)

### B.1. Concepto de RTOS

Un sistema operativo en tiempo real es un núcleo de software diseñado para ejecutar aplicaciones con temporización **precisa y determinista**. El cumplimiento de los plazos de cada tarea es crítico para la correcta operación del sistema.

### B.2. Superloop frente a FreeRTOS

| Superloop | FreeRTOS |
|---|---|
| Arquitectura secuencial basada en `setup()` y `loop()`. | Divide la aplicación en bloques independientes llamados **tareas**. |
| Las rutinas se ejecutan en orden lineal. | Un **planificador** conmuta entre tareas según sus prioridades y estados. |
| Si una función se bloquea o demora, todo el sistema se retrasa. | Permite gestionar tareas concurrentes y atender eventos. |

### B.3. Arquitectura de doble núcleo del ESP32

El ESP32 tiene dos núcleos **Xtensa LX6**:

| Núcleo | Uso |
|---|---|
| Core 0 (`PRO_CPU`) | Principalmente tareas del sistema y servicios inalámbricos. |
| Core 1 (`APP_CPU`) | Habitualmente, tareas de aplicación en configuraciones Arduino. |

### B.4. Tareas: creación, estados y prioridades

Las tareas se crean con funciones de la API de FreeRTOS como `xTaskCreatePinnedToCore()`, que permite asignarlas a un núcleo.

| Estado | Significado |
|---|---|
| **Running** | Tarea en ejecución. |
| **Ready** | Preparada para ejecutarse. |
| **Blocked** | Espera un evento o que transcurra un tiempo. |
| **Suspended** | Suspendida explícitamente. |

Las prioridades son valores numéricos: **a mayor valor, mayor prioridad** de atención por parte del planificador.

### B.5. Sincronización e intercomunicación

| Mecanismo | Función |
|---|---|
| **Colas (*queues*)** | Búferes FIFO seguros para transferir datos entre tareas. |
| **Mutex** | Exclusión mutua para proteger recursos compartidos, como un bus I2C o un puerto serie, y evitar condiciones de carrera. |

---

## Parte C. Interfaces de comunicación serial

La comunicación serial transmite datos enviando los bits de forma secuencial sobre una o más líneas de señal.

### C.1. UART

- **Tipo:** asíncrona, sin línea de reloj compartida.
- **Líneas:** TX y RX, cruzadas entre dispositivos (TX de uno a RX del otro).
- **Trama:** bit de inicio, 8 bits de datos, paridad opcional y uno o dos bits de parada.
- **Velocidad:** ambos dispositivos deben usar la misma velocidad en baudios, por ejemplo 115200 bps.

```text
| Inicio | D0 … D7 (8 bits de datos) | Paridad (opcional) | Parada (1 o 2) |
```

### C.2. I2C

- **Tipo:** síncrona y orientada a bus.
- **Líneas:** SDA (datos) y SCL (reloj); requieren resistencias *pull-up*.
- **Direccionamiento:** de 7 bits.
- **Control de la transferencia:** condiciones **START** y **STOP**, y bits **ACK/NACK**.

### C.3. SPI

- **Tipo:** síncrona y *full-duplex*.
- **Cuatro modos** configurables según **CPOL** y **CPHA**.

| Línea | Significado |
|---|---|
| MOSI | *Master Out Slave In* |
| MISO | *Master In Slave Out* |
| SCK | *Serial Clock* |
| CS/SS | *Chip Select* |

### C.4. Comparación

| Criterio | UART | I2C | SPI |
|---|---|---|---|
| Sincronía | Asíncrono | Síncrono | Síncrono |
| Dúplex | Full-duplex | Half-duplex | Full-duplex |
| Líneas | TX, RX y GND | SDA, SCL y GND | 3 compartidas + 1 CS por esclavo |
| Velocidad típica | 9600 a 115200 bps | 100 a 400 kHz | Decenas de MHz |
| Dispositivos | Punto a punto | Múltiples, por dirección | Múltiples, por CS |

### C.5. Criterios de selección

| Protocolo | Aplicaciones adecuadas |
|---|---|
| **UART** | Módulos externos como GPS, Bluetooth o GSM, y depuración con la computadora. |
| **I2C** | Varios sensores o pantallas pequeñas usando pocos pines GPIO. |
| **SPI** | Aplicaciones de alta velocidad: pantallas TFT, tarjetas SD y memorias Flash. |

---

## Conceptos clave

| Concepto | Idea principal |
|---|---|
| Búfer circular | Arreglo cuyo índice vuelve a 0 al llegar a $N$: `(indice + 1) % N`. |
| Variable acumuladora | Mantiene la suma de la ventana sin recorrer todo el búfer. |
| Refresco sin parpadeo | Etiquetas fijas en `setup()`; solo se reescriben los valores. |
| RTOS | Núcleo que garantiza temporización precisa y determinista. |
| Planificador | Decide qué tarea se ejecuta según prioridad y estado. |
| Cola | Canal FIFO seguro entre tareas. |
| Mutex | Acceso exclusivo a un recurso compartido. |
| Comunicación síncrona | Comparte una línea de reloj (I2C, SPI). |
| Comunicación asíncrona | Sin reloj compartido; misma velocidad en baudios (UART). |

## Fórmulas, parámetros y configuraciones

| Elemento | Expresión o valor |
|---|---|
| Atenuación del ADC | `analogSetPinAttenuation(34, ADC_0db)` |
| Lectura calibrada | `analogReadMilliVolts(34)` |
| Conversión LM35 | $T\ [^\circ\text{C}] = \text{mV}/10.0$ |
| Periodo de muestreo | $T_s = 1/f_s = 1/10\ \text{Hz} = 100\ \text{ms}$ |
| Ventana temporal del filtro | $N \cdot T_s = 10 \cdot 100\ \text{ms} = 1\ \text{s}$ |
| Media móvil acumulada | `suma = suma - bufer[indice] + muestra_nueva` |
| Índice circular | `indice = (indice + 1) % N` |
| Bus I2C de la LCD | SDA GPIO21, SCL GPIO22, `0x27` o `0x3F` |
| Creación de tareas | `xTaskCreatePinnedToCore()` |
| UART | 8 bits de datos, 115200 bps (ejemplo) |
| I2C | Direcciones de 7 bits, 100 a 400 kHz |
| SPI | 4 modos según CPOL y CPHA |

## Aplicación

La práctica permitió contrastar la teoría con la implementación física y comprobar que el filtrado digital por software y el control por histéresis transforman lecturas analógicas ruidosas en un sistema de monitoreo más estable y legible.

La comprensión de FreeRTOS y de las interfaces seriales permite estructurar aplicaciones en las que el muestreo analógico, el control de la visualización y los protocolos de comunicación se ejecuten de forma concurrente y organizada según prioridades.

## Conclusión

El monitor de temperatura demuestra cómo el ESP32 convierte una señal analógica ruidosa en información estable y útil. El ESP32 destaca por su capacidad de procesamiento y sus periféricos de comunicación serial; el uso adecuado de un RTOS y la selección del protocolo de comunicación constituyen una base para diseñar soluciones robustas en IoT y mecatrónica industrial.

## Documentos relacionados

- [Procesamiento digital de señales y pantallas LCD 16x2 con ESP32](../clase-01-diciembre-2026/procesamiento-digital-senales-esp32.md) — clase del 1 de diciembre de 2026 (teoría del ADC, LM35, media móvil e histéresis).
- [Manejo de pantallas LCD con ESP32](../../semana-5/clase-25-noviembre-2026/manejo-pantallas-lcd-esp32.md) — clase del 25 de noviembre de 2026 (librería `LiquidCrystal_I2C` y buenas prácticas de visualización).
