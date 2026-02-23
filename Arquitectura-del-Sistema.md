# Arquitectura del Sistema

## Descripción general

El sistema de monitoreo de calidad del aire está compuesto por una arquitectura modular basada en un microcontrolador ESP32 que integra la información de múltiples sensores ambientales y de contaminación. La arquitectura sigue un modelo de adquisición de datos, procesamiento mediante fusión de sensores y presentación de resultados al usuario mediante una interfaz local con alertas.

## Diagrama de bloques (descripción)

[Sensores] → [ESP32 – Procesamiento y fusión de datos] → [Interfaz de usuario y alertas]

Donde:

- **Bloque de Sensores**
  - PMS5003: medición de material particulado (PM1.0, PM2.5 y PM10).
  - MQ-135: detección de gases contaminantes.
  - BME280: medición de temperatura, humedad y presión atmosférica.

- **Bloque de Procesamiento (ESP32)**
  - Adquisición de datos desde los sensores.
  - Normalización básica de las lecturas.
  - Implementación de la lógica de fusión de datos.
  - Clasificación del estado de la calidad del aire (normal, pre-alerta, alerta).

- **Bloque de Salida / Interfaz de Usuario**
  - Visualización de datos en display OLED.
  - Indicadores visuales mediante LEDs.
  - Alerta sonora mediante buzzer en caso de condiciones críticas.

## Flujo de datos

1. Los sensores PMS5003, MQ-135 y BME280 capturan las variables del entorno.
2. Las lecturas son enviadas al ESP32 mediante interfaces digitales (UART e I2C) y analógicas (ADC).
3. El ESP32 procesa las señales y aplica una lógica de fusión de datos para determinar el estado del ambiente.
4. El estado del sistema y los valores medidos se muestran en el display OLED.
5. En caso de niveles elevados de contaminación, el sistema activa indicadores visuales y sonoros.

## Justificación de la arquitectura

La arquitectura modular permite:
- Integrar sensores heterogéneos (partículas, gases y variables ambientales).
- Separar claramente las funciones de adquisición, procesamiento y visualización.
- Facilitar la escalabilidad del sistema (por ejemplo, agregar conectividad a la nube en versiones futuras).
- Cumplir con los principios básicos de sistemas IoT: sensado, procesamiento local y visualización/alertas en tiempo real.

## Consideraciones de implementación

- El PMS5003 se comunica con el ESP32 mediante UART.
- El MQ-135 se conecta a una entrada analógica del ESP32.
- El BME280 y el display OLED utilizan el bus I2C.
- El sistema se alimenta mediante una fuente USB de 5V, con regulación interna a 3.3V para los periféricos que lo requieran.
