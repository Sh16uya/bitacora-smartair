# SMARTAIR: Sistema de Monitoreo Inteligente de Calidad del Aire en Lab881

**Proyecto Capstone Intermedio 2026** · Universidad Mayor  
**Desafío 06 – Sostenibilidad:** Monitoreo y gestión de calidad del aire en Lab881  
**Contraparte:** Municipalidad de Providencia / Hub Providencia · Lab881  

---

## 👥 Equipo SMARTAIR

Somos un equipo multidisciplinario enfocado en resolver problemáticas reales de sostenibilidad y salud ocupacional mediante soluciones tecnológicas aplicadas:

* **Matías Campos**
* **Vanessa Contreras**
* **Maximiliano Castro**
* **Renato Bastías**

### Nuestros Valores y Compromiso
Trabajamos bajo principios de **Responsabilidad, Respeto, Colaboración, Compromiso y Comunicación**, manteniendo un registro transparente de cada avance técnico, decisión de diseño y validación en terreno.

---

## 📌 ¿Qué hacemos en este proyecto?

El proyecto **AIR881** aborda una problemática crítica en el espacio de fabricación **Lab881 (Hub Providencia)**: durante la operación de la máquina de corte y grabado láser (principalmente con MDF y acrílico), se generan emisiones constantes de **material particulado (PM2.5)** y **compuestos orgánicos volátiles (COV)**. 

Dado que el sistema de extracción actual es insuficiente y los operadores no cuentan con herramientas de medición objetiva, las medidas de ventilación se aplican "a ciegas" (basadas en intuición, olor o humo visible), exponiendo la salud respiratoria del personal.

### Nuestra Solución: Sistema AIR881
Desarrollamos un **Producto Mínimo Viable (PMV)** de monitoreo ambiental continuo y telemetría local que transforma la gestión del taller de un modelo reactivo a uno basado en datos en tiempo real:

`Corte láser` $\rightarrow$ `Sensores (Partículas, Gases, Temp/Hum)` $\rightarrow$ `Procesamiento (ESP32)` $\rightarrow$ `Visualización LCD + Alertas` $\rightarrow$ `Ventilación oportuna`

* **Monitoreo continuo:** Captura de variables ambientales y de contaminación en tiempo real.
* **Visualización local:** Pantalla LCD que entrega lectura clara y permanente a los operadores del taller.
* **Sistema de alertas tempranas:** Semáforo físico de LEDs (Verde, Amarillo, Rojo) y alarma sonora (*buzzer* con botón de silencio) configurados bajo umbrales de seguridad inspirados en la normativa chilena (**D.S. 594**).

---

## 🛠️ Arquitectura y Componentes del Prototipo

* **Microcontrolador:** ESP32 DevKit V1 con *shield* de expansión.
* **Sensores Ambientales y de Contaminación:**
  * **DSM501A:** Detección de material particulado (PM2.5).
  * **MQ-135:** Indicador de compuestos orgánicos volátiles (COV) y gases.
  * **DHT11:** Medición de temperatura y humedad relativa.
* **Trazabilidad:** Módulo reloj en tiempo real **RTC DS3231** para el registro horario de lecturas y eventos.
* **Interfaz y Actuadores:** Pantalla **LCD 1602 I2C**, semáforo LED (verde, amarillo, rojo), *buzzer* activo y pulsador físico para silenciar alertas.

---

## 📂 Estructura del Repositorio

* **`/codigo`**: *Sketches* de Arduino (C++) desarrollados para la lectura de sensores, filtrado de señales y lógica de alertas en la ESP32.
* **`/bitacoras`**: Minutas semanales, registros de avance, diagnósticos y acuerdos del equipo SMAIRT a lo largo del semestre.
* **`/evidencias`**: Fotografías del montaje físico, pruebas de banco, visitas a terreno en Lab881 y material gráfico (mapas conceptuales, mapa de empatía y póster de feria).

---

## 🎯 Estado Actual y Proyección

El prototipo cuenta con su circuito ensamblado y validado en pruebas de banco, logrando lecturas estables sin bloqueo de ejecución y activación oportuna de alertas. Como proyección futura, el sistema está diseñado para escalar hacia el envío de datos vía WiFi a plataformas en la nube (como ThingSpeak), la incorporación de una carcasa protectora contra polvo de MDF y la calibración formal en terreno junto al equipo del Hub Providencia[cite: 1, 2, 8].
