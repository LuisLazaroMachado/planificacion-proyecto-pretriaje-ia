
# Cronograma del Proyecto

## 1. Información general

| Indicador | Valor |
|---|---|
| Fecha de inicio | 19/10/2026 |
| Fecha de finalización | 05/02/2027 |
| Duración total | 80 días |
| Actividades principales | 21 |
| Herramienta | Microsoft Project |

## 2. Actividades y dependencias

| Código | Actividad | Duración | Predecesoras |
|---|---|---:|---|
| A1 | Elaborar el Acta de Constitución del Proyecto | 3 días | — |
| A2 | Elaborar el Plan para la Gestión del Proyecto | 5 días | A1 |
| A3 | Priorizar y afinar el Product Backlog | 4 días | A1 |
| A4 | Diseñar Arquitectura de Microservicios | 4 días | A2, A3 |
| A5 | Diseñar Modelos de Datos y APIs | 5 días | A4 |
| A6 | Diseñar Flujo de Pre-Triaje IA | 5 días | A4 |
| A7 | Configurar Ambiente de Desarrollo Cloud | 2 días | A5, A6 |
| A8 | Desarrollo de Módulos Web/Móvil | 22 días | A7 |
| A9 | Desarrollo e Integración del Motor IA | 18 días | A7 |
| A10 | Entrenamiento del Modelo de IA | 8 días | A9 |
| A11 | Integración del Motor IA con Modelos Web | 4 días | A8, A10 |
| A12 | Pruebas Integrales de Sistema | 5 días | A11 |
| A13 | Configuración de Ambiente de QA | 2 días | A12 |
| A14 | Elaboración del Plan de Despliegue | 2 días | A12 |
| A15 | Elaboración de Manuales y Guías Operativas | 4 días | A14 |
| A16 | Despliegue de Ambiente de QA | 3 días | A13, A14 |
| A17 | Ejecución de Prueba de Calidad (QA) | 8 días | A16 |
| A18 | Pruebas de Aceptación del Usuario (UAT) | 5 días | A15, A17 |
| A19 | Despliegue en Producción | 2 días | A18 |
| A20 | Soporte e Hipercuidado Post-Producción | 5 días | A19 |
| A21 | Cierre Formal del Proyecto | 1 día | A20 |

## 3. Secuencia de ejecución

El proyecto sigue una secuencia de actividades dependientes.

```mermaid
flowchart TD
    A1[A1: Constitución] --> A2[A2: Plan de gestión]
    A1 --> A3[A3: Product Backlog]
    A2 --> A4[A4: Arquitectura]
    A3 --> A4
    A4 --> A5[A5: Modelos de datos y APIs]
    A4 --> A6[A6: Flujo de pre-triaje IA]
    A5 --> A7[A7: Ambiente Cloud]
    A6 --> A7
    A7 --> A8[A8: Módulos Web/Móvil]
    A7 --> A9[A9: Motor IA]
    A9 --> A10[A10: Entrenamiento IA]
    A8 --> A11[A11: Integración]
    A10 --> A11
    A11 --> A12[A12: Pruebas integrales]
    A12 --> A13[A13: Ambiente QA]
    A12 --> A14[A14: Plan de despliegue]
    A14 --> A15[A15: Manuales]
    A13 --> A16[A16: Despliegue QA]
    A14 --> A16
    A16 --> A17[A17: Pruebas QA]
    A15 --> A18[A18: UAT]
    A17 --> A18
    A18 --> A19[A19: Producción]
    A19 --> A20[A20: Hipercuidado]
    A20 --> A21[A21: Cierre]
```

## 4. Hitos del proyecto

Además de las 21 actividades principales, el cronograma contempla hitos de control:

| Hito | Fecha |
|---|---|
| Aprobación del Plan de Gestión del Proyecto | 28/10/2026 |
| Aprobación de la Arquitectura del Sistema | 12/11/2026 |
| Confirmación de las Pruebas del Sistema | 31/12/2026 |
| Aprobación del Proyecto por parte de QA | 19/01/2027 |
| Verificación del Despliegue en Producción | 28/01/2027 |
| Cierre del Proyecto | 05/02/2027 |

## 5. Visualización

El cronograma completo y sus dependencias se encuentran representados mediante el diagrama de Gantt elaborado en Microsoft Project.

Consultar las capturas disponibles en:

`assets/screenshots/`

## 6. Consideraciones

Las duraciones y dependencias corresponden a la planificación documentada en Microsoft Project.

Las fechas y duraciones se presentan según el calendario configurado en el archivo del proyecto.
