# Revisión del Informe Técnico — Práctica 4

**Asignatura:** Internet de las Cosas [SIS-234] — 2-2026
**Actividad:** Integración de un objeto inteligente con AWS (IoT Core, IoT Rules, Lambda y DynamoDB) y Alexa, con procesamiento, almacenamiento y lógica de control en el Edge y/o en la Nube
**Repositorio:** https://github.com/Lucas-RodriguezAncieta/Practica4_IoT_BasureroInteligente
**Informe:** `docs/informe.md`
**Integrantes (según el informe):** Lucas Rodríguez · Josué Camacho · Pablo Raya
**Caso de uso:** basurero inteligente con dos sensores IR (proximidad y obstáculo), un HC-SR04 para estimar el llenado y un servo SG90 que mueve la tapa. **Reemplaza** a la puerta para mascotas de la P3.
**Fecha límite:** martes 24-Nov-2026, 17:45
**Componente evaluado:** Informe Técnico (1/3 de la nota). La Demo y la Defensa Individual se califican por separado.

---

## 1. Resumen de la calificación

| Criterio | Puntaje |
|---|:---:|
| Requerimientos, análisis y diseño | **2** / 4 |
| Desarrollo e implementación (código y documentación) | **2** / 4 |
| Pruebas y validaciones | **2** / 4 |
| Resultados, conclusiones y recomendaciones | **2** / 4 |
| **Total** | **8 / 16** |
| **Nota del componente** = (8 / 16) × 100 | **50** |

---

## 2. Estado del repositorio en la fecha límite

| Dato | Valor |
|---|---|
| Último commit en `main` | 24-Nov 17:43 (UTC-4), *merge* `74b354d` |
| Commits posteriores a la fecha límite | Ninguno |
| Commits por autor | Lucas Rodríguez: 24 (firmware, pruebas físicas, informe) · Pablo Raya: 7 (plan de pruebas, borradores del informe) · Josué Camacho: 6 (documentación de AWS, Lambdas, mediciones) |

- Se evaluó el commit **`74b354d`**.
- **Es un repositorio nuevo, para un proyecto nuevo.** Todo se hizo entre el 21 y el 24-Nov. Las pruebas físicas (T01–T12) se subieron el 24-Nov entre las 15:19 y las 17:42, en el último merge, dos minutos antes del cierre.
- **El informe y las evidencias se redactaron con una herramienta de IA, en tercera persona y sin revisar.** Lo muestran frases como estas:
  - "Según lo informado por el equipo, el docente aprobó el cambio" (§1.1).
  - "El equipo informó que las fotografías y videos… se encuentran en la carpeta compartida de Google Drive. **Los archivos no fueron abiertos durante este registro**" (evidencia T07–T12).
  - "Las cantidades de muestras, mediciones y casos no incluidos no se inventan ni se deducen".
- **Los videos de las pruebas no están en el repositorio**: están en una carpeta de Google Drive. La consigna (§6) pide que los anexos estén en el repositorio.
- **Un enlace del informe está roto.** `CONFIGURACION_AWS_ALEXA_BASURERO_INTELIGENTE_P4.md`, citado como "Registro §12–13" en la tabla de §5, no existe en el repositorio ni en su historial.
- El informe de la P3 no se conserva en este repositorio. Como el proyecto es otro y la P3 está en su propio repositorio, no se considera una falta.
- No se encontraron certificados, claves privadas, credenciales WiFi ni *access keys*. Solo se publica la plantilla `include/CloudSecrets.example.h`. Las Lambdas exportadas incluyen el endpoint de AWS IoT; no es una credencial, pero conviene leerlo de una variable de entorno.

---

## 3. Observaciones por criterio

### 3.1 Requerimientos, análisis y diseño — **2 / 4 (Satisfactorio con recomendaciones)**

**Fortalezas**
- **El cambio de proyecto se justifica** (§1.1). El RFID común tenía un alcance de unos 3 cm y el RFID UHF superaba el presupuesto. También se justifica el **uso del HC-SR04**, que la consigna solo permite si el caso lo requiere: aquí sirve para estimar el llenado del recipiente.
- **Los RF1–RF15 tienen una matriz de trazabilidad** con el diseño, el código y la prueba de cada uno (§1.2).
- **La lógica está repartida entre el Edge y la Nube con criterio** (§3.4):
  - **En el Edge:** la apertura por IR1, el cierre temporizado y la protección de IR2 durante el cierre.
  - **En la Nube:** el bloqueo por llenado con histéresis (90 % / 80 %), en una Lambda separada que solo escribe `desired.capacityLock`.
- **Hay tres reglas de AWS IoT** (telemetría, eventos y capacidad) con su SQL y su justificación: las dos reglas de almacenamiento comparten una Lambda, y la de capacidad tiene una propia para aislar la decisión y los permisos.
- **Hay diagramas de bloques, arquitectura, clases del firmware, cuatro secuencias y estados,** y el Shadow está especificado con tipos y valores (§3.5).

**Observaciones (bajan el nivel)**
- **El informe no conoce el modelo de datos que implementó** (§3.6 y §3.14):
  - "Consulta por Thing y, **si el formato de SK lo permite**, por rango temporal."
  - "**No se han confirmado GSI ni TTL**."
  - "El formato efectivamente persistido **debe contrastarse con la Lambda desplegada**."
  - Los propios mockups dicen: "La consulta por rango **depende de comprobar el formato real de la SK**".

  El modelo no se diseñó a partir de los patrones de acceso, y no queda claro que permita obtener los reportes.
- **Los mockups son mínimos:** dos recuadros de texto con valores `[ -- % ]`, sin una visualización que apoye una decisión concreta.
- **Falta el diagrama de clases de las Lambdas.** El informe dice que "no se representan como clases", pero la consigna pide el diagrama estructural del objeto y de las Lambdas.
- **Los RNF son "objetivos, no resultados medidos"** y varios quedan "pendiente de medición" o "pendiente de verificación" (estabilidad, frecuencia de reporte, reconexión).
- No se declara un RNF de tiempo de respuesta de la lógica de la Nube (el bloqueo por capacidad), como pide §3.3.
- El esquema eléctrico es un *flowchart* de Mermaid y una imagen JPG. La única fotografía corresponde al montaje anterior y "no permite comprobar el divisor" del ECHO.

### 3.2 Desarrollo e implementación — **2 / 4 (Satisfactorio con recomendaciones)**

**Fortalezas**
- **El firmware es modular:** `SmartBin`, `ProximitySensor`, `ObstacleSensor`, `UltrasonicSensor`, `LidServo`, `WiFiManager`, `AWSIoTManager` y `ShadowManager`. **La red corre en una tarea de FreeRTOS aparte** y se comunica con el control por colas, así la lógica local no se bloquea cuando falla la conexión. De los grupos, es de los pocos que lo resolvieron así.
- **El comando se ejecuta como máximo una vez:** el ID creciente se guarda en la NVS antes de ejecutar la orden y luego se borra `desired.command` con la versión del Shadow.
- **El HC-SR04 usa la mediana de cinco muestras** y descarta las lecturas inválidas en lugar de convertirlas a cero.
- **Se exportaron las tres Lambdas, el modelo de Alexa, las reglas SQL y las políticas IAM** (`docs/aws/`). La documentación de AWS tiene ocho capítulos y capturas de las consolas.

**Observaciones (bajan el nivel)**
- **La sección de desarrollo (§4) es un solo párrafo** con enlaces a los archivos. No explica fragmentos clave ni cómo se implementó la histéresis, la cola entre tareas o la validación de la Lambda de almacenamiento.
- **El informe duda de la implementación:** "queda pendiente cotejar y justificar los permisos efectivamente asignados" (§1.4), "Los mensajes… deben cotejarse con los payloads reales del firmware y de la Lambda antes de considerarse definitivos" (§3.11), "Las políticas IAM incluidas como ejemplos deben distinguirse de los permisos efectivamente asignados" (§9).
- **Hay incoherencias entre los módulos que el informe detecta pero no corrige.** El firmware acepta umbrales de 1–100 y la Lambda de Alexa de 11–100. Además, los eventos se publican en un tópico aparte y "no actualizan inmediatamente el Shadow".
- **Los parámetros de la Nube quedan en RAM:** después de un reinicio sin red, el objeto vuelve a los valores iniciales.

### 3.3 Pruebas y validaciones — **2 / 4 (Satisfactorio con recomendaciones)**

**Fortalezas**
- **Hay un plan de 20 pruebas** (T01–T20) con procedimiento y criterio de aceptación.
- **Integridad y latencia del almacenamiento (T16):** 100/100 mensajes guardados; latencia mediana de 0.236 s y máxima de 1.135 s. Se midió hasta la lectura consistente en DynamoDB, con los resultados en JSON.
- **La regla de capacidad se probó con 95 %, 85 % y 80 %** y respetó la histéresis (bloquea, mantiene y libera).
- **El estado de cada prueba se declara con honestidad** ("Parcial", "faltan referencias…").

**Observaciones (bajan el nivel)**
- **Casi todas las pruebas con el objeto físico son "según el equipo"**:
  - T07: "20 ciclos sin problemas observados según el equipo".
  - T08: "la calibración funciona correctamente", sin distancias de referencia, lecturas ni error.
  - T09, T11 y T12: confirmadas "por el equipo".

  Los videos están en Drive y el propio registro dice que no se abrieron.
- **Las mediciones de la Nube se hicieron con un *Thing* simulado** desde CloudShell (T13–T16, T20), no con el ESP32. La ruta objeto → regla → Lambda → DynamoDB quedó "pendiente" con el dispositivo real.
- **No se midieron:**
  - el tiempo de respuesta del Edge (IR1 → tapa) ni el de la Nube (llenado → bloqueo);
  - la exactitud del llenado;
  - la estabilidad;
  - el tiempo de reconexión con una orden pendiente.

  §5.1 se titula "Protocolo para **métricas pendientes**".
- **La prueba con dos usuarios usa una identidad simulada** y un *Thing* sin hardware (T17, "Parcial"). No se probó el caso de un usuario sin vincular.
- §5.3 ("Completar una fila por ejecución…") quedó como plantilla, con solo tres filas.

### 3.4 Resultados, conclusiones y recomendaciones — **2 / 4 (Satisfactorio con recomendaciones)**

**Fortalezas**
- **Algunos resultados son cuantitativos:**
  - integridad de 100 %;
  - latencia promedio de 0.326 s;
  - 118 eventos clasificados por origen (92 `edge`, 21 `voz`, 5 `nube`);
  - intervalo de telemetría de 30.01 s, medido sobre 110 registros reales.
- **El costo se estimó por servicio** (≈ 0.55 USD/mes sin capa gratuita), con los supuestos declarados.

**Observaciones (bajan el nivel)**
- **Los resultados se refieren casi solo a la Nube con datos simulados.** No hay resultados del objeto físico: tiempos, exactitud del llenado, comportamiento sin conexión.
- **El análisis Edge / Nube es una sola frase** ("La separación Edge/nube mantiene la protección inmediata…").
- **Hay cuatro conclusiones.** Dos describen limitaciones ("no cuantifican confiabilidad, latencia ni desempeño físico") y la última termina en "permanecen pendientes otras validaciones físicas y de operación sin conexión".
- **Las recomendaciones son cinco viñetas generales,** sin relación con una prueba concreta. No hay extensiones hacia un uso real, como rutas de recolección o avisos al servicio de limpieza.
- El informe termina diciendo: "**Siguen pendientes** las pruebas y métricas indicadas en §5, una fotografía del montaje actual y las fuentes y comparación de la estimación de costos".

---

## 4. Recomendaciones para próximas entregas

1. **Revisar el texto generado antes de entregarlo.** Un informe que dice "según lo informado por el equipo" o "los archivos no fueron abiertos durante este registro" no lo escribió el grupo. Cada integrante debe poder defender lo que firma.
2. **Conocer y documentar el modelo de datos implementado.** La SK, el TTL y los índices están en la consola de DynamoDB y en el código de la Lambda de almacenamiento. Un informe no puede decir "si el formato de SK lo permite".
3. **Medir con el objeto físico, no solo con un *Thing* simulado:** integridad y latencia desde el ESP32, tiempo IR1 → tapa, llenado → bloqueo, calibración del llenado (10 lecturas por nivel) y reconexión con una orden pendiente.
4. **Subir las evidencias al repositorio** (videos, fotos y logs), no a un Drive externo, y comprobar los enlaces antes de entregar.
5. **No dejar las pruebas físicas para la última hora.** Se subieron entre las 15:19 y las 17:42 del día de la entrega.
6. Agregar el diagrama de clases (o de módulos) de las Lambdas y unificar los rangos de los parámetros entre el firmware y la skill.

---

## 5. Aspectos a tomar en cuenta para la defensa individual

- **Firmware (Lucas):** por qué la red corre en una tarea de FreeRTOS aparte y qué se intercambia por las colas; cómo se filtra IR1 (50 ms) y por qué IR2 se activa de inmediato; cómo se reabre la tapa si IR2 detecta un obstáculo durante el cierre; qué pasa con `capacityLock` después de un reinicio sin red.
- **AWS (Josué):** el SQL de las tres reglas y por qué la de capacidad va a una Lambda separada; cómo aplica la histéresis `basurero_control_capacidad` y cómo evita escrituras repetidas; **cuál es el formato real de la SK** de `basurero_historial` y si tiene TTL; qué permisos tiene cada rol.
- **Pruebas e informe (Pablo):** cómo se midió la integridad de T16 y por qué no vale para el ESP32 físico; cómo se calcularía el error del llenado; cuál es el estado real de T08, T09 y T17–T20.
- **HC-SR04:** por qué se usa la mediana de cinco muestras; el cálculo del divisor 1 kΩ / 2 kΩ en ECHO (3.33 V) y por qué es obligatorio; por qué se mide con la tapa cerrada.
- **Shadow:** qué significa "como máximo una vez" en el manejo de `desired.command` y qué orden puede perderse; por qué el estado de la tapa es estimado.
- **Alexa:** cómo funciona la vinculación por código y qué pasa con un usuario sin vincular; qué se corrigió en `ConsultarBloqueoIntent`.
- **Todos:** cada integrante debe poder explicar la parte que no hizo, porque el informe no describe la implementación.
