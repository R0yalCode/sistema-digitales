# Sistemas Digitales

Repositorio académico de la asignatura **Sistemas Digitales**. Reúne los resúmenes, apuntes y materiales de estudio elaborados durante el ciclo, con el propósito de organizarlos, conservarlos y facilitar su consulta y repaso.

## Unidades

La asignatura se organiza en tres unidades.

| Unidad | Documentación | Estado |
|---|---|---|
| [Unidad 1](unidad-1/) | Resumen en PDF y fotografías de los apuntes manuscritos | Registrada |
| [Unidad 2](unidad-2/) | Resúmenes de clase en Markdown, por semana y fecha | En desarrollo |
| Unidad 3 | Resúmenes de clase en Markdown, por semana y fecha | Pendiente |

## Estructura del repositorio

```text
.
├── README.md
├── unidad-1/
│   ├── resumen-unidad-1.pdf
│   └── imagenes/
│       ├── pagina-01.jpeg
│       ├── ...
│       └── pagina-12.jpeg
└── unidad-2/
    ├── semana-5/
    │   └── clase-25-noviembre-2026/
    │       ├── manejo-pantallas-lcd-esp32.md
    │       └── declaracion-ia.md
    └── semana-6/
        ├── clase-01-diciembre-2026/
        │   ├── procesamiento-digital-senales-esp32.md
        │   └── declaracion-ia.md
        └── clase-02-diciembre-2026/
            ├── monitor-temperatura-rtos-comunicacion-serial.md
            └── declaracion-ia.md
```

La carpeta de la Unidad 3 se incorporará cuando exista contenido.

## Documentación

### Unidad 1

- [`resumen-unidad-1.pdf`](unidad-1/resumen-unidad-1.pdf): resumen digitalizado de la unidad.
- [`imagenes/`](unidad-1/imagenes/): fotografías de los apuntes originales, numeradas por página.

### Desde la Unidad 2

Cada clase se documenta en archivos Markdown (`.md`) con la ruta:

```text
unidad-N/semana-N/clase-DD-mes-AAAA/
├── tema-de-la-clase.md
└── declaracion-ia.md
```

- **Resumen de clase:** contenido técnico organizado con títulos, listas y tablas.
- **Declaración de IA:** herramientas utilizadas, objetivo y prompt resumido.

## Cómo consultar el contenido

| Clase | Resumen | Declaración |
|---|---|---|
| 25 de noviembre de 2026 | [Manejo de pantallas LCD con ESP32](unidad-2/semana-5/clase-25-noviembre-2026/manejo-pantallas-lcd-esp32.md) | [Uso de IA](unidad-2/semana-5/clase-25-noviembre-2026/declaracion-ia.md) |
| 1 de diciembre de 2026 | [Procesamiento digital de señales y LCD 16x2 con ESP32](unidad-2/semana-6/clase-01-diciembre-2026/procesamiento-digital-senales-esp32.md) | [Uso de IA](unidad-2/semana-6/clase-01-diciembre-2026/declaracion-ia.md) |
| 2 de diciembre de 2026 | [Monitor de temperatura, FreeRTOS y comunicación serial con ESP32](unidad-2/semana-6/clase-02-diciembre-2026/monitor-temperatura-rtos-comunicacion-serial.md) | [Uso de IA](unidad-2/semana-6/clase-02-diciembre-2026/declaracion-ia.md) |

Los archivos pueden leerse directamente en GitHub o en cualquier editor compatible con Markdown. La rama `main` contiene las versiones estables; `develop`, el avance integrado más reciente.

## Flujo de ramas

| Rama | Propósito |
|---|---|
| `main` | Versiones estables y consolidadas. |
| `develop` | Integración de las clases. |
| `feature/clase-DD-mes-AAAA` | Rama temporal para una clase, creada desde `develop`. |

1. Crear la rama de clase desde `develop`.
2. Desarrollar y revisar el contenido en esa rama.
3. Integrarla en `develop`.
4. Actualizar `main` únicamente cuando una unidad esté finalizada y revisada por completo.

## Convención de commits

Los mensajes siguen el formato `tipo(ámbito): descripción`, con un cuerpo que resume los cambios.

| Cambio | Ejemplo |
|---|---|
| Contenido de una clase | `docs(clase-25-noviembre-2026): manejo de pantallas LCD con ESP32` |
| Documentación general | `docs(readme): actualizar la organización del repositorio` |
| Corrección de contenido | `fix(unidad-2): corregir una tabla del resumen` |

## Versionado y etiquetas

Las versiones estables se identifican con etiquetas de [versionado semántico](https://semver.org/lang/es/) `vMAYOR.MENOR.PARCHE`, aplicadas solo sobre `main`.

| Componente | Cuándo aumenta |
|---|---|
| MAYOR | Reorganización incompatible de la estructura del repositorio. |
| MENOR | Consolidación de una unidad o de contenido nuevo en `main`. |
| PARCHE | Correcciones sobre contenido ya publicado. |

Las clases integradas en `develop` no generan etiquetas.

## Autoría

Material académico elaborado por [Royel Jima](https://github.com/R0yalCode) a partir de los apuntes y resúmenes realizados durante las clases de la asignatura **Sistemas Digitales**.
