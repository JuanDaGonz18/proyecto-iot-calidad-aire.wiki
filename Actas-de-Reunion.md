## Acta #01 – Planeación inicial

**Fecha:** 23/02/2026  
**Hora:** 1:00 p.m. – 4:00 p.m.  
**Lugar / Modalidad:** Presencial Salón de Clases
**Asistentes:**  
- Jamie Andrés Olarte Ávila 
- Jorge Luis Alarcón Istúriz  
- Juan David González Rubio 

### Objetivo de la reunión
Definir el alcance del proyecto, los sensores a utilizar y la organización del equipo.

### Temas tratados
- Definición del problema a resolver.  
- Revisar los materiales y confirmar los sensores (PMS5003, MQ-135, BME280).  
- Estructura de la Wiki del proyecto.  

### Decisiones tomadas
- Se utilizará el sensor PMS5003 como sensor principal de partículas.  
- Se definieron tres estados del sistema: normal, pre-alerta y alerta.  
- Se organizará la documentación del proyecto en la Wiki.

### Tareas asignadas
| Tarea | Responsable | Fecha límite |
|------|-------------|---------------|
| Terminar repositorio y Wiki | Juan David González Rubio | 29/02/2026 |
| Diagrama de conexiones y hacer cableado| Jorge Luis Alarcón Istúriz | 29/02/2026 |
| Apoyo con conexión y pulir wiki | Jamie Andrés Olarte Ávila | 29/02/2026 |

### Observaciones
No se presentaron inconvenientes durante la reunión.


---


# Acta de Reunión #2 – Proyecto IoT Calidad del Aire

**Fecha:** 26/02/2026  
**Hora:** 8:20 p.m. – 8:40 p.m.  
**Modalidad:** Llamada / reunión virtual  
**Asistentes:**  
- Jorge Luis Alarcón Istúriz 
- Juan David González  


## 1. Estado actual del proyecto

**Sensores funcionando:**
- BME280 (temperatura, humedad y presión): funcionando correctamente  
- MQ-135 (gas): pendiente de conexión y pruebas  
- PMS5003 (material particulado PM2.5): disponible, pendiente de conexión (lo tiene Juan David González)

**Otros avances:**
- Lógica del sistema casi completa  
- Simulación con potenciómetros funcionando  
- Se planea construir una carcasa física para el dispositivo  

## 2. Problemas identificados

- No está claro cómo probar la presión atmosférica del BME280 en condiciones reales  
- Falta definir un método de prueba realista para el MQ-135  
- Aún no se ha conectado ni probado el PMS5003  
- Falta confirmar materiales para la carcasa  

## 3. Acuerdos

- Realizar una reunión presencial en la universidad para:
  - Conectar el MQ-135  
  - Conectar el PMS5003  
  - Hacer pruebas reales con humo para validar lecturas  
  - Construir la carcasa del prototipo  
- Documentar con fotos el proceso para la wiki  
- Trabajar en la tarde después de parciales para poder avanzar con calma  

## 4. Plan de pruebas

**MQ-135 (gas):**
- Pruebas con humo (incienso o papel quemado)  
- Comparar cambios de lectura antes y después  

**PMS5003 (PM2.5):**
- Pruebas cerca de una fuente de humo o ambiente con polvo  
- Comparar lectura en aire limpio vs. con humo  

**BME280 (presiones):**
- Verificar variación relativa (no valores absolutos)  
- Comparar lecturas en diferentes espacios cerrados/abiertos  

## 5. Tareas asignadas

**Jorge Alarcón**
- Terminar de conectar y probar el MQ-135  
- Avanzar en la construcción de la carcasa  
- Llevar materiales físicos (cartón, bisturí, silicona o pegante)

**Juan David González**
- Llevar el PMS5003 a la universidad  
- Conectarlo al ESP32  
- Apoyar las pruebas de material particulado  
- Documentar con fotos para la wiki  

**Jaime**
- Confirmar disponibilidad de horario  
- Apoyar construcción de la carcasa  
- Apoyar documentación en la wiki  


## 6. Materiales para la carcasa

- Cartón o acrílico  
- Bisturí o cúter  
- Regla  
- Pistola de silicona  
- Barras de silicona  
- Cinta  
- Marcador  

## 7. Evidencias para la wiki

- Fotos del armado de la carcasa  
- Fotos de conexión de sensores  
- Fotos de pruebas con humo  
- Capturas del monitor serial mostrando cambios de valores  


## 8. Próximos pasos

- Reunión presencial para integración final de sensores  
- Validar lecturas del MQ-135 y PMS5003  
- Ajustar umbrales de la lógica de fusión  
- Subir acta, fotos y avances a la wiki  


## 9. Responsable del acta

**Juan David González**