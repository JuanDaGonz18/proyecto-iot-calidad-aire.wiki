# Objetivos

## Objetivo general
Diseñar e implementar un sistema IoT para el monitoreo de la calidad del aire en tiempo real, integrando sensores de material particulado, gases contaminantes y variables ambientales sobre una plataforma ESP32, con el fin de clasificar el estado del ambiente y generar alertas visuales y sonoras.

## Objetivos específicos
1. Implementar la lectura en tiempo real del sensor de partículas PMS5003 para la medicición de PM1.0, PM2.5 y PM10.
2. Integrar el sensor MQ-135 para la detección de gases contaminantes como apoyo en la evaluación de la calidad del aire.
3. Incorporar el sensor BME280 para la medición de temperatura, humedad y presión, con el fin de contextualizar y apoyar la interpretación de las mediciones de calidad del aire.
4. Desarrollar una lógica de fusión de datos que combine la información de los sensores para clasificar el estado del aire en los niveles: normal, pre-alerta y alerta.
5. Diseñar una interfaz de usuario local mediante un display OLED que muestre los valores medidos y el estado del sistema.
6. Implementar un sistema de alertas mediante indicadores visuales (LEDs) y sonoros (buzzer) para notificar condiciones de mala calidad del aire.
7. Validar el funcionamiento del sistema mediante pruebas controladas (exposición a humo o ambientes con mayor concentración de partículas) y documentar los resultados obtenidos en la Wiki del proyecto.