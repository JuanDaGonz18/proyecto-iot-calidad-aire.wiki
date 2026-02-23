# Materiales

En esta sección se describen los componentes utilizados para la implementación del sistema de monitoreo de calidad del aire, indicando su función dentro de la arquitectura del proyecto.

## Componentes principales

| Componente | Función dentro del sistema | Interfaz |
|-----------|-----------------------------|----------|
| ESP32 | Microcontrolador principal encargado de la adquisición de datos, procesamiento y control del sistema | GPIO, UART, I2C, ADC |
| PMS5003 | Sensor de material particulado (PM1.0, PM2.5 y PM10) para evaluación de la calidad del aire | UART |
| MQ-135 | Sensor de gases contaminantes para apoyar la evaluación de la calidad del aire | Analógica (ADC) |
| BME280 | Sensor de temperatura, humedad y presión para contexto ambiental | I2C |
| Display OLED ” | Interfaz visual para mostrar datos y estado del sistema | I2C |
| LED rojo | Indicador visual de estado de alerta | Digital |
| LED amarillo | Indicador visual de estado de pre-alerta | Digital |
| LED verde | Indicador visual de estado normal | Digital |
| Buzzer activo | Alarma sonora en condiciones críticas | Digital |

## Componentes de soporte y montaje

| Componente | Función |
|-----------|--------|
| Resistencias (220–330 Ω) | Protección de corriente para los LEDs |
| Protoboard | Montaje del prototipo |
| Cables jumper | Interconexión entre componentes |
| Fuente de alimentación USB (5V) | Alimentación del sistema |
| Caja o soporte | Protección física del prototipo (opcional) |

## Justificación de selección de componentes

- **PMS5003**: se selecciona por su capacidad de medir concentraciones reales de material particulado (PM1.0, PM2.5 y PM10) mediante tecnología láser, lo que permite obtener datos más confiables para la evaluación de la calidad del aire.
- **MQ-135**: se utiliza como sensor complementario para detectar la presencia de gases contaminantes, reforzando la toma de decisiones del sistema.
- **BME280**: permite registrar variables ambientales que influyen en la interpretación de las mediciones de calidad del aire.
- **ESP32**: ofrece capacidad de procesamiento suficiente, múltiples interfaces de comunicación y compatibilidad con el desarrollo de aplicaciones IoT.
- **Display OLED y sistema de alertas (LEDs y buzzer)**: facilitan la interacción con el usuario y la interpretación rápida del estado del ambiente.
