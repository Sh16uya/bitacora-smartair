# Bitácora Semana 14 - Equipo SMARTAIR

**Desafío 06 – Sostenibilidad | Monitoreo y gestión de calidad del aire en Lab881**

*Proyecto Capstone Intermedio 2026 · Universidad Mayor*

*Contraparte: Municipalidad de Providencia / Hub Providencia · Lab881*

#### MINUTA DE LA 14.ª REUNIÓN

| Campo | Detalle | 
| ----- | ----- | 
| **Fecha** | 03 / 12 / 2026 | 
| **Hora** | 14:00 – 16:30 | 
| **Lugar / modalidad** | Presencial (Feria Capstone – Campus Manuel Montt, Universidad Mayor) | 
| **Integrantes presentes** | Matías Campos, Vanessa Contreras, Maximiliano Castro, Renato Bastías | 
| **Integrantes ausentes** | Ninguno | 
| **Moderador / Secretario** | Matías Campos / Vanessa Contreras | 

## 1. Objetivo de la semana

Culminar la depuración técnica del sistema **AIR881** dejando todos sus sensores y actuadores operando de forma estable y sin errores, y presentar el prototipo en vivo junto al póster A0 en la Feria Capstone de la Universidad Mayor, dividiendo al equipo entre la competencia de pitch y la atención en el stand.

## 2. Revisión de compromisos de la semana anterior

| Tarea | Responsable | Estado | Observaciones | 
| ----- | ----- | ----- | ----- | 
| Corrección de errores de código, estabilización de sensores y validación final del PMV | Renato Bastías / Maximiliano Castro | Cumplida | Se resolvieron los fallos de lectura y el sistema operó sin interrupciones durante toda la jornada. | 
| Impresión del Póster A0 y montaje visual del stand | Vanessa Contreras | Cumplida | Póster vertical (841 × 1189 mm) instalado con señalética clara del proyecto AIR881. | 
| Representación del equipo en la competencia de Pitch | Vanessa Contreras / Renato Bastías | Cumplida | Exposición del pitch oficial cronometrado frente a la comisión evaluadora de la feria. | 
| Atención del stand y demostración interactiva del prototipo | Maximiliano Castro / Matías Campos | Cumplida | Explicación técnica, demostración en vivo con potenciómetro/botón y atención a visitantes, docentes y contraparte. | 

## 3. Desarrollo del trabajo

### 3.1 Depuración Final y Estabilización del Prototipo AIR881

Previo a la feria, realizamos la revisión y ajuste definitivo tanto en el cableado como en el firmware (`AIR881_v2.ino`) de la placa ESP32 DevKit V1.

* **Errores resueltos:**

  * Se eliminaron los bloqueos de ejecución mediante temporizadores no bloqueantes (`millis()`), logrando que el botón de silencio (GPIO 32) responda de forma instantánea.

  * Se estabilizó la lectura del sensor de gases **MQ-135** (GPIO 35) mediante un filtro de promedio móvil exponencial (EMA) y resistencias de protección de $330\,\Omega$ en serie para adaptar la señal de $5\,\text{V}$ a $3.3\,\text{V}$.

  * Se implementó la medición por interrupción (`ISR`) para el sensor de partículas **DSM501A** (GPIO 33), calculando el porcentaje real de ocupación en bajo cada 10 segundos.

  * Se alternaron dos vistas cada 3 segundos en la pantalla **LCD 1602 I2C** para visualizar temperatura, humedad (`DHT11`), gases (`MQ-135`), partículas (`DSM501A`), hora exacta (`RTC DS3231`), estado de alarma (`A`/`S`) y nivel de simulación (`SIM`).

* **Resultado:** El prototipo quedó funcionando al 100 % a nivel electrónico y de programación, de manera autónoma, estable y sin fallas de comunicación I2C ni falsas alarmas.

### 3.2 Participación en la Feria Capstone (Competencia de Pitch y Stand)

El jueves 3 de diciembre participamos en la Feria Capstone en el Campus Manuel Montt (Carpa Central / El Castaño), organizando al equipo **SMARTAIR** en dos frentes simultáneos:

* **Competencia de Pitch (Vanessa Contreras y Renato Bastías):** Fueron los encargados de representar al equipo en el escenario de la competencia de pitch, presentando de manera clara y cronometrada la problemática del "enemigo invisible" en el **Lab881** del Hub Providencia, el funcionamiento del sistema **AIR881**, los resultados de validación obtenidos y las proyecciones hacia la calibración en sesiones reales de corte láser.

* **Atención del Stand y Demostración en Vivo (Maximiliano Castro y Matías Campos):** Permanecieron a cargo del stand junto al póster A0 y el prototipo **AIR881** operando de forma continua. Recibieron a evaluadores, docentes, compañeros y visitantes, explicando el rol de cada sensor y permitiendo que los asistentes interactuaran directamente girando el potenciómetro de simulación (rango $0$ a $999$) para comprobar la transición del semáforo LED (verde $\rightarrow$ amarillo $\rightarrow$ rojo), la activación de los buzzers en nivel crítico y el silenciamiento manual mediante el pulsador.

## 4. Validación: Certezas e Incógnitas

**Lo que sabemos (Certezas):**

* El sistema **AIR881** está completamente funcional a nivel técnico y opera de manera continua, estable y sin errores durante jornadas prolongadas de exhibición en vivo.

* La interacción física mediante el potenciómetro de simulación y el botón de silencio resultó intuitiva y efectiva para demostrar la lógica de alertas sin necesidad de generar humo en el recinto universitario.

* La división de roles entre el pitch (Vanessa y Renato) y el stand (Maximiliano y Matías) permitió cubrir ambos frentes de evaluación sin interrumpir la atención al público.

**Aspecto pendiente de mejora (Acabado exterior):**

* A nivel técnico y funcional el dispositivo ya está terminado; únicamente resta incorporar el **acabado estético y la carcasa o encapsulado exterior** (gabinete protector para resguardar la electrónica, los cables y los sensores del polvo en el taller, además de mejorar su presentación visual).

## 5. Avance del prototipo

| Componente | Estado | Detalle | 
| ----- | ----- | ----- | 
| **Sensores (DHT11, DSM501A, MQ-135)** | Listo | Operando de forma estable con lectura filtrada y protecciones de voltaje en protoboard/shield. | 
| **Reloj RTC DS3231** | Listo | Sincronizado y mostrando la hora exacta en tiempo real en la segunda vista del LCD. | 
| **Pantalla LCD 1602 I2C** | Listo | Visualización alternada cada 3 segundos sin parpadeos ni errores de caracteres. | 
| **Sistema de alertas e interacción** | Listo | Semáforo LED, buzzers activos, botón de silencio instantáneo y potenciómetro de simulación funcionando perfectamente. | 
| **Acabado estético / Carcasa exterior** | Pendiente | Electrónica al 100 %; solo falta el diseño e impresión del encapsulado exterior para proteger los componentes y dar terminación estética. | 
| **Stand y Competencia de Pitch** | Listo | Participación completada exitosamente en la Feria Capstone de la Universidad Mayor. | 

## 6. Riesgos y apoyo requerido

* **Riesgos:** Al no contar aún con una carcasa o encapsulado exterior definitivo, los cables jumper en la protoboard quedan expuestos al polvo y a posibles desconexiones accidentales durante el traslado.

* **Mitigación:** Realizar una revisión de continuidad antes de la presentación final, mantener el respaldo audiovisual (videos y capturas del sistema operando en el stand) y proyectar el diseño de un gabinete o carcasa protectora (por ejemplo, cortada en láser o impresa en 3D).

## 7. Evidencias y anexos

* Fotografías del equipo **SMARTAIR** en el stand de la Feria Capstone (Campus Manuel Montt) y de la participación en la competencia de pitch.

* Prototipo **AIR881** operando en vivo durante la jornada de exhibición.

* Póster oficial `Poster_AIR881_FeriaCapstone.pdf` (formato A0 vertical).

* Código fuente definitivo (`AIR881_v2.ino`) alojado en el repositorio de GitHub.

## 8. Reflexión del equipo

Lograr que el prototipo **AIR881** funcionara sin errores y exhibirlo frente a la comunidad universitaria y evaluadores en la Feria Capstone fue el hito más importante del semestre para el equipo **SMARTAIR**. Comprobamos que toda la parte técnica, electrónica y de programación ya está resuelta y operando de forma confiable, quedando únicamente pendiente el desarrollo de su **carcasa o acabado estético exterior** para darle una presentación final robusta. Asimismo, la efectiva división de roles —con Vanessa Contreras y Renato Bastías defendiendo la propuesta en la competencia de pitch, y Maximiliano Castro junto a Matías Campos liderando la demostración técnica en el stand— nos permitió comunicar con claridad el impacto de nuestra solución para el Lab881, cumpliendo plenamente con nuestro compromiso SMART.


