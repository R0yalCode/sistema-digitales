# Manejo de pantallas LCD con ESP32

**Asignatura:** Sistemas Digitales  
**Fecha de la clase:** 25 de noviembre de 2026

Una pantalla LCD permite que el ESP32 muestre información sin depender de una computadora, a diferencia del Monitor Serie.

## 1. Pantalla LCD 16x2

### 1.1. Dimensiones y matriz de caracteres

- Dispone de **16 columnas y 2 filas**, es decir, 32 casillas.
- Cada casilla es una matriz de **5 × 8 puntos** (40 puntos); cada carácter se forma encendiendo unos y apagando otros.
- La última fila de la matriz queda libre para el cursor, que indica la posición de escritura.

### 1.2. Controlador HD44780

El ESP32 no dibuja los caracteres punto por punto: indica al controlador **HD44780** qué carácter corresponde a cada casilla, y este genera el dibujo.

Los caracteres se envían como códigos numéricos **ASCII**:

| Carácter | Código decimal | Binario |
|---|---|---|
| `A` | 65 | `0100 0001` |
| `B` | 66 | `0100 0010` |
| `a` | 97 | `0110 0001` |
| `0` | 48 | `0011 0000` |
| espacio | 32 | `0010 0000` |

> El carácter `'5'` tiene el código 53; no equivale al número 5.

### 1.3. Memorias del controlador

| Memoria | Función |
|---|---|
| **CGROM** | Contiene las formas de los caracteres grabadas de fábrica. |
| **DDRAM** | Almacena el código de cada casilla, es decir, lo que se muestra. |
| **CGRAM** | Almacena hasta 8 caracteres personalizados (0 a 7). |

### 1.4. Posicionamiento de caracteres

Las posiciones se expresan como **(columna, fila)** y se cuentan desde 0, igual que los arreglos en C.

- Columnas: de 0 a 15.
- Filas: 0 (superior) y 1 (inferior).

| Esquina | Izquierda | Derecha |
|---|---|---|
| Superior | (0, 0) | (15, 0) |
| Inferior | (0, 1) | (15, 1) |

## 2. Conexión directa

### 2.1. Los 16 pines

| Pin | Nombre | Grupo | Función |
|---|---|---|---|
| 1 | VSS | Alimentación | GND |
| 2 | VDD | Alimentación | 5 V |
| 3 | V0 | Contraste | Intensidad de los puntos, ajustada con un potenciómetro |
| 4 | RS | Control | Selecciona comando o dato |
| 5 | R/W | Control | Selecciona lectura o escritura |
| 6 | E | Control | Habilita la lectura de la información |
| 7–14 | D0–D7 | Datos | Byte del carácter o del comando |
| 15 | A | Luz de fondo | Positivo del LED |
| 16 | K | Luz de fondo | Negativo del LED |

### 2.2. Señales de control

| Señal | Estado | Significado |
|---|---|---|
| RS | 0 | Comando, por ejemplo borrar la pantalla o mover el cursor |
| RS | 1 | Dato: carácter que se debe mostrar |
| R/W | A GND | Solo escritura; ahorra un pin del ESP32 |
| E | Pulso | El HD44780 lee en el **flanco de bajada** |

### 2.3. Secuencia de escritura de un carácter

1. Colocar `RS = 1` para indicar que se envía un dato.
2. Colocar el código en los pines de datos (65 para `A`).
3. Generar un pulso en `E`.

El HD44780 guarda el código en la DDRAM y el cursor avanza automáticamente a la casilla siguiente.

### 2.4. Modo de 4 bits

El byte se transmite en dos mitades por las líneas **D4–D7**, cada una con su pulso en `E`. Para `'A'` (`0100 0001`):

| Envío | Bits en D4–D7 |
|---|---|
| Primera mitad | `0100` |
| Segunda mitad | `0001` |

Las líneas D0–D3 quedan libres, lo que ahorra 4 pines del ESP32.

La conexión directa en este modo requiere **6 pines GPIO** (RS, E y D4–D7), un potenciómetro para el contraste y aproximadamente 12 cables en la protoboard.

## 3. Conexión mediante módulo I2C

### 3.1. Expansor PCF8574

El módulo I2C reduce el cableado. Su expansor de entradas y salidas **PCF8574** recibe órdenes por I2C y maneja 8 salidas hacia la LCD (RS, E, D4–D7 y luz de fondo). Incluye un tornillo de ajuste de contraste: si no se observa el texto, debe girarse.

### 3.2. Bus I2C

| Línea | Función |
|---|---|
| **SDA** | Datos: transporta los bits. |
| **SCL** | Reloj: marca el ritmo de cada bit. |

Varios dispositivos pueden compartir ambas líneas, ya que cada uno tiene una dirección propia.

| Dirección habitual | Chip |
|---|---|
| `0x27` | PCF8574T |
| `0x3F` | PCF8574AT |

Si se desconoce la dirección, un **escáner I2C** prueba las direcciones posibles y muestra la que responde.

### 3.3. Conexiones con el ESP32

| Módulo I2C | ESP32 |
|---|---|
| GND | GND |
| VCC | VIN (5 V) |
| SDA | GPIO21 |
| SCL | GPIO22 |

El módulo tiene pines macho, por lo que se emplean cables hembra-macho: el extremo hembra va al módulo y el macho a la protoboard.

### 3.4. Compatibilidad de voltajes y precauciones

El ESP32 trabaja a 3,3 V y la LCD se alimenta con 5 V.

| Caso | Consideración |
|---|---|
| Conexión directa | La LCD reconoce un nivel lógico alto desde 2,2 V, por lo que las señales de 3,3 V del ESP32 son suficientes. |
| Módulo I2C | Sus resistencias *pull-up* van a 5 V; la corriente que entra al ESP32 es muy pequeña (≈ 0,2 mA). |

**Precaución:** lo ideal es usar un conversor de nivel lógico (3,3 V ↔ 5 V). En el contexto del curso se considera aceptable la conexión a 5 V sin conversor.

## 4. Comparación entre ambas conexiones

| Criterio | Conexión directa | Módulo I2C |
|---|---|---|
| Pines del ESP32 | 6 | 2 |
| Cables totales | ≈ 12, más potenciómetro | 4 |
| Contraste | Potenciómetro externo | Tornillo del módulo |
| Velocidad | Mayor | Suficiente para texto |
| Simulación en Wokwi | Sí | Sí |

## 5. Programación con LiquidCrystal_I2C

La librería gestiona las señales RS y E y el envío por mitades de byte (*nibbles*); el programa solo indica qué escribir y dónde.

- **Instalación:** Arduino IDE → Administrador de librerías → *LiquidCrystal I2C* (Frank de Brabander).
- **Compatibilidad:** puede aparecer un aviso de posible incompatibilidad con ESP32; según el material de estudio, puede ignorarse porque la librería funciona.

### 5.1. Funciones principales

| Instrucción | Función |
|---|---|
| `LiquidCrystal_I2C lcd(0x27, 16, 2);` | Crea el objeto con dirección, columnas y filas. |
| `lcd.init();` | Inicializa el HD44780 en modo de 4 bits. |
| `lcd.backlight();` | Enciende la luz de fondo. |
| `lcd.noBacklight();` | Apaga la luz de fondo. |
| `lcd.setCursor(col, fila);` | Posiciona el cursor, contando desde 0. |
| `lcd.print("T: 21.3");` | Escribe texto o números. |
| `lcd.clear();` | Borra toda la pantalla; es una operación lenta (≈ 2 ms). |

## 6. Buenas prácticas de visualización

### 6.1. Planificación de la pantalla

Antes de programar, conviene distribuir el contenido en las casillas:

```text
Temp: 21.3 C
Alarma: NO
```

| Tipo de contenido | Ejemplo | Dónde se escribe |
|---|---|---|
| Fijo | `Temp:` y `Alarma:` | Una sola vez, en `setup()` |
| Variable | Valor numérico (desde la columna 6) y SÍ/NO (desde la columna 8) | En `loop()` |

### 6.2. Prevención de parpadeos y residuos

| Problema | Causa o ejemplo |
|---|---|
| Parpadeo | Ejecutar `clear()` en cada ciclo deja la pantalla en blanco un instante. |
| Residuos | Si se escribe `9.5` sobre `25.10`, se lee `9.510`. |

**Solución:** volver a la posición del valor y sobrescribir solo ese campo con un ancho fijo, rellenando con espacios.

## 7. Caracteres personalizados

La CGRAM admite hasta **8 caracteres propios** (posiciones 0 a 7). Cada fila del carácter se define con un número de 5 bits. Se guardan con `createChar` y se muestran con `write`.

Ejemplo: símbolo de grados (`°`).

| Fila | Patrón de 5 bits |
|---|---|
| 0 | `00110` |
| 1 | `01001` |
| 2 | `01001` |
| 3 | `00110` |
| 4–7 | `00000` |

## 8. Eficiencia energética y sostenibilidad

- La luz de fondo, un LED encendido de forma permanente, es el elemento de mayor consumo de la pantalla.
- Conviene apagarla con `lcd.noBacklight()` cuando no se esté consultando y encenderla solo ante una alarma o al presionar un botón.
- Un menor consumo ahorra energía y prolonga la vida útil del dispositivo.
