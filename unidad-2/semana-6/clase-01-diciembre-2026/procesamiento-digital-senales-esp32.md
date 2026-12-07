# Procesamiento digital de señales y pantallas LCD 16x2 con ESP32

**Asignatura:** Sistemas Digitales  
**Fecha de la clase:** 1 de diciembre de 2026

## Introducción

El procesador interno de un microcontrolador opera exclusivamente en el dominio digital discreto, mientras que las variables físicas del entorno (temperatura, presión, luz) tienen un comportamiento analógico y continuo. Para que el ESP32 interactúe con el entorno físico es indispensable comprender la cadena de **procesamiento digital de señales (DSP)**: la captura y conversión analógica-digital, el acondicionamiento numérico de los datos y su representación en periféricos visuales autónomos, como la pantalla LCD 16x2.

## Objetivos de aprendizaje

- Diferenciar las señales analógicas de las digitales y describir la cadena de procesamiento digital.
- Relacionar el periodo y la frecuencia de muestreo, y aplicar el teorema de Nyquist para evitar el *aliasing*.
- Calcular la resolución y el LSB de un ADC, e identificar el error de cuantización.
- Configurar el ADC del ESP32: elección de ADC1 o ADC2, pines, atenuación y calibración.
- Convertir la salida del sensor LM35 a grados Celsius y suavizarla con un filtro de media móvil.
- Aplicar histéresis en decisiones de control.
- Comparar la conexión directa y la conexión I2C de una LCD 16x2.

## 1. Fundamentos del procesamiento digital de señales

El procesamiento digital de señales consiste en transformar una señal física analógica en una secuencia discreta de números, sobre la cual el microcontrolador realiza operaciones matemáticas para tomar decisiones o ejecutar acciones.

```text
Sensor analógico → ADC (muestreo y cuantización) → Código (escalamiento y filtro) → Salida (LCD / alarma)
```

| Señal | Característica |
|---|---|
| **Analógica** | Varía de forma continua en el tiempo y adopta infinitos valores dentro de un rango. |
| **Digital** | Posee valores discretos en instantes de tiempo específicos. |

## 2. Muestreo

### 2.1. Periodo y frecuencia de muestreo

- **Muestreo:** tomar muestras de una señal analógica a intervalos fijos, llamados **periodo de muestreo** ($T_s$).
- **Frecuencia de muestreo** ($f_s$): cantidad de muestras tomadas por segundo, expresada en Hz.

$$f_s = \frac{1}{T_s}$$

### 2.2. Teorema de Nyquist y aliasing

Para reconstruir una señal analógica a partir de sus muestras sin perder información, la frecuencia de muestreo debe ser estrictamente mayor que el doble de la frecuencia máxima de la señal:

$$f_s > 2 \cdot f_{\text{máx}}$$

- **Aliasing:** ocurre al muestrear más lento que el límite de Nyquist y produce una señal falsa de menor frecuencia.
- **Ejemplo:** la temperatura ambiente varía a menos de 1 Hz; muestrear a $f_s = 10$ Hz ($T_s = 100$ ms) satisface el criterio y permite, además, promediar lecturas.

## 3. Cuantización y ADC

### 3.1. Conceptos

| Concepto | Definición |
|---|---|
| **Cuantización** | Redondear el valor continuo de cada muestra al nivel discreto más cercano. |
| **Error de cuantización** | Diferencia entre el valor real y el redondeado; máximo aproximado de ±0.5 LSB. |
| **Resolución** | Cantidad de niveles discretos que puede representar el ADC: $2^N$. Con $N = 12$ bits, $2^{12} = 4096$ niveles. |
| **LSB** | Tensión o altura del escalón mínimo detectable. |

$$\text{LSB} = \frac{V_{\text{FS}}}{2^N}$$

donde $V_{\text{FS}}$ es el fondo de escala del ADC y $N$ el número de bits.

Para el ESP32, con $N = 12$ bits, atenuación de 0 dB y fondo de escala de 1.1 V:

$$\text{LSB} \approx \frac{1100\ \text{mV}}{4096} \approx 0.27\ \text{mV}$$

Con este valor, el error máximo de cuantización es de aproximadamente $\pm 0.5 \cdot 0.27 \approx \pm 0.13$ mV.

> El fondo de escala de 1.1 V es el valor nominal usado para estimar el LSB; el rango de medición confiable con `ADC_0db` es más estrecho (100 a 950 mV, sección 4.2).

### 3.2. ADC SAR

El ADC de aproximaciones sucesivas (SAR) realiza una **búsqueda binaria**: ejecuta $N$ comparaciones lógicas para obtener el código digital final.

## 4. Configuración del ADC del ESP32

### 4.1. ADC1 y ADC2

| Convertidor | Pines GPIO | Observación |
|---|---|---|
| **ADC1** | GPIO32 a GPIO39 | Recomendado (por ejemplo, GPIO34). |
| **ADC2** | GPIO0, GPIO2, GPIO4, GPIO12–GPIO15 y GPIO25–GPIO27 | Comparte recursos con Wi-Fi. |

### 4.2. Atenuación

Rangos indicativos de cada atenuación:

| Atenuación | Rango de medición |
|---|---|
| `ADC_0db` | 100 a 950 mV |
| `ADC_2_5db` | 100 a 1250 mV |
| `ADC_6db` | 150 a 1750 mV |
| `ADC_11db` | 150 a 3100 mV |

### 4.3. Calibración y reducción de ruido

- `analogReadMilliVolts(pin)` aplica la calibración guardada de fábrica en los **eFuse** del chip.
- Para mitigar el ruido eléctrico se propone un **condensador cerámico de 100 nF** entre el pin de entrada analógica y GND.

## 5. Acondicionamiento de la señal

### 5.1. Sensor LM35 y escalamiento

El LM35 es un sensor de temperatura analógico con salida lineal de **10 mV/°C**:

$$V_{\text{out}}\ [\text{mV}] = 10\ \tfrac{\text{mV}}{^\circ\text{C}} \cdot T\ [^\circ\text{C}]$$

El escalamiento convierte los milivoltios a grados Celsius:

$$T\ [^\circ\text{C}] = \frac{V_{\text{out}}\ [\text{mV}]}{10.0}$$

El divisor se escribe como `10.0` para que la operación se realice en coma flotante. Por ejemplo, 253 mV corresponden a 25.3 °C.

Con `ADC_0db` (100 a 950 mV), el rango que puede medirse de forma confiable equivale a 10 °C – 95 °C.

### 5.2. Filtro de media móvil

Suaviza las variaciones bruscas causadas por el ruido: calcula el promedio de las últimas $N$ muestras, almacenadas en un **búfer circular**.

$$y[n] = \frac{1}{N} \sum_{i=0}^{N-1} x[n-i]$$

El filtro introduce un retardo de respuesta equivalente a $N \cdot T_s$.

### 5.3. Control mediante histéresis

Usa **dos umbrales** de decisión para evitar conmutaciones indeseadas por ruido cerca del límite. Ejemplo: activar la alarma a 28 °C y desactivarla a 26 °C.

| Temperatura | Acción sobre la alarma |
|---|---|
| $T \geq 28$ °C | Se activa. |
| $26 < T < 28$ °C | Conserva el estado anterior. |
| $T \leq 26$ °C | Se desactiva. |

## 6. Pantalla LCD 16x2

> El detalle de la LCD 16x2 (pines, memorias del HD44780, modo de 4 bits, librería `LiquidCrystal_I2C` y buenas prácticas) está en el resumen de la clase del 25 de noviembre: [Manejo de pantallas LCD con ESP32](../../semana-5/clase-25-noviembre-2026/manejo-pantallas-lcd-esp32.md). Aquí solo se resume lo necesario.

### 6.1. Arquitectura

- 2 filas y 16 columnas: 32 casillas.
- Cada casilla es una matriz de 5 × 8 puntos.
- El controlador **HD44780** recibe códigos de caracteres y los proyecta sobre la pantalla.

### 6.2. Conexión directa y módulo I2C

- La conexión directa requiere las líneas de control y datos RS, E y D4–D7, además de un potenciómetro.
- El módulo I2C basado en **PCF8574T/AT** actúa como expansor de puertos y reduce la interfaz a cuatro cables: GND, VCC, SDA y SCL.
- Pines del ESP32: SDA en **GPIO21** y SCL en **GPIO22**.
- Direcciones posibles: `0x27` o `0x3F`.

| Criterio | Conexión directa | Módulo I2C |
|---|---|---|
| Pines GPIO | 6 (RS, E, D4, D5, D6, D7) | 2 (SDA GPIO21, SCL GPIO22) |
| Cables | ≈ 12, más potenciómetro | 4 (GND, VCC, SDA, SCL) |
| Contraste | Potenciómetro externo | *Trimmer* integrado |
| Velocidad | Mayor (comunicación paralela) | Suficiente para refresco de texto |

## 7. Conceptos clave

| Concepto | Idea principal |
|---|---|
| DSP | Transformar una señal analógica en números sobre los que se calcula. |
| Muestreo | Tomar valores de la señal cada $T_s$ segundos. |
| Nyquist | $f_s$ debe superar el doble de la frecuencia máxima de la señal. |
| Aliasing | Señal falsa de menor frecuencia por muestrear demasiado lento. |
| Cuantización | Redondeo de cada muestra al nivel discreto más cercano. |
| LSB | Escalón mínimo de tensión que distingue el ADC. |
| ADC SAR | Conversión por búsqueda binaria en $N$ comparaciones. |
| Atenuación | Define el rango de tensión que mide el ADC del ESP32. |
| Calibración | `analogReadMilliVolts()` usa los datos de fábrica de los eFuse. |
| Media móvil | Promedio de las últimas $N$ muestras en un búfer circular. |
| Histéresis | Dos umbrales distintos para activar y desactivar. |
| HD44780 | Controlador que convierte códigos de carácter en puntos de la LCD. |

## 8. Fórmulas y parámetros clave

| Magnitud | Fórmula o valor |
|---|---|
| Frecuencia de muestreo | $f_s = 1/T_s$ |
| Criterio de Nyquist | $f_s > 2 \cdot f_{\text{máx}}$ |
| Resolución | $2^N$ niveles (4096 con 12 bits) |
| LSB | $\text{LSB} = V_{\text{FS}}/2^N \approx 0.27$ mV (12 bits, 0 dB) |
| Conversión LM35 | $T\ [^\circ\text{C}] = V_{\text{out}}\ [\text{mV}]/10.0$ |
| Media móvil | $y[n] = \frac{1}{N} \sum_{i=0}^{N-1} x[n-i]$ |
| Histéresis (ejemplo) | Activar a 28 °C, desactivar a 26 °C |
| LCD I2C | SDA GPIO21, SCL GPIO22, dirección `0x27` o `0x3F` |

## 9. Aplicación

La clase integró la captura de variables analógicas con su acondicionamiento numérico dentro del ESP32. Se comprendió la necesidad de calibrar el ADC, aplicar filtros digitales en software para mitigar el ruido y mostrar información útil en tiempo real sobre una pantalla LCD, sin depender de un puerto serie conectado a una computadora.

## Conclusión

El procesamiento digital de señales es el puente entre el mundo físico analógico y los microcontroladores. La elección adecuada de los parámetros de muestreo, la calibración del ADC1 y la implementación de técnicas de filtrado y visualización son esenciales para desarrollar sistemas embebidos precisos, estables y eficientes.

## Documentos relacionados

- [Manejo de pantallas LCD con ESP32](../../semana-5/clase-25-noviembre-2026/manejo-pantallas-lcd-esp32.md) — clase del 25 de noviembre de 2026.
