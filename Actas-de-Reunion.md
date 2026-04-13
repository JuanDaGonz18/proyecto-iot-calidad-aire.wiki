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


---

# Acta de Reunión #3 – Integración presencial del sistema

**Fecha:** 27/02/2026  
**Hora:** 2:00 p.m. – 4:00 p.m.  
**Modalidad:** Reunión presencial  
**Lugar:** Universidad / Salón de trabajo  
**Asistentes:**  
- Jorge Luis Alarcón Istúriz  
- Juan David González Rubio  


## 1. Objetivo de la reunión

Realizar la integración final de los sensores del sistema IoT de calidad del aire, validar lecturas reales y avanzar en el diseño físico del prototipo.


## 2. Actividades realizadas

- Conexión física del sensor PMS5003 al ESP32.  
- Configuración final del display OLED.  
- Ajustes en la lectura del BME280 para obtener valores coherentes de temperatura, humedad y presión.  
- Verificación de funcionamiento del sensor MQ-135.  
- Pruebas básicas de lectura con los tres sensores funcionando en conjunto.  
- Diseño de un modelo base para la carcasa del dispositivo.  
- Discusión y ajuste del diseño físico del prototipo para una mejor distribución de componentes.  


## 3. Resultados obtenidos

- El sensor PMS5003 quedó correctamente conectado y operativo.  
- El display muestra los datos de forma clara y estable.  
- Las lecturas de los sensores fueron coherentes entre sí.  
- Se definió una primera versión del diseño de la carcasa del dispositivo.  


## 4. Aportes del equipo

**Juan David González Rubio**  
- Conectó el sensor PMS5003.  
- Configuró el display OLED.  
- Ajustó la lectura de los sensores para mejorar la coherencia de los datos.  

**Jorge Luis Alarcón Istúriz**  
- Apoyó el proceso de conexión y validación de sensores.  
- Propuso ideas para la distribución física de los componentes en la carcasa.  
- Participó en el diseño del modelo base de la carcasa.  


## 5. Acuerdos

- Continuar ajustando umbrales del sistema según las pruebas reales.  
- Avanzar en la construcción física de la carcasa del prototipo.  
- Documentar el proceso con fotografías para la wiki del proyecto.  


## 6. Evidencias a documentar

- Fotos de la conexión final de los sensores.  
- Fotos del prototipo armado.  
- Capturas del monitor serial con lecturas reales.  
- Bocetos o modelos del diseño de la carcasa.  


## 7. Próximos pasos

- Construcción de la carcasa definitiva.  
- Pruebas en ambientes reales (interior y exterior).  
- Ajuste fino de la lógica de clasificación de calidad del aire.  
- Actualizar la wiki con los avances finales.  


## 8. Responsable del acta

**Juan David González Rubio**

# Acta de Reunión #4 – Organización y distribución de tareas

**Fecha:** 09/04/2026  
**Hora:** 6:45 p.m. – 7:15 p.m.  
**Modalidad:** Reunión virtual  

## Asistentes
- Jaime Andrés Olarte Ávila  
- Jorge Luis Alarcón Istúriz  
- Juan David González Rubio  



## 1. Objetivo de la reunión
Distribuir las tareas pendientes del proyecto y organizar el trabajo del equipo para la fase final.



## 2. Actividades realizadas
- Discusión sobre los tiempos disponibles de cada integrante.  
- Revisión del avance actual del proyecto.  
- Identificación de actividades pendientes.  
- División de tareas según responsabilidades y habilidades del equipo.  



## 3. Resultados obtenidos
- Se estableció un cronograma con las actividades restantes del proyecto.  
- Se asignaron responsabilidades específicas a cada integrante para optimizar el avance.  



## 4. Aportes del equipo

## Juan David González Rubio
- Se encargará del cableado de los componentes.  

## Jorge Luis Alarcón Istúriz
- Apoyará el cableado del sistema.  
- Se encargará de la lógica de programación.  

## Jaime Andrés Olarte Ávila
- Se encargará de pulir y actualizar la Wiki del proyecto.  
- Comprará los materiales faltantes para la construcción del prototipo.  



## 5. Próximos pasos
- Conectar todos los componentes del sistema.  
- Verificar el correcto funcionamiento de los sensores y del sistema en general.  



## 6. Responsable del acta
Jaime Andrés Olarte Ávila