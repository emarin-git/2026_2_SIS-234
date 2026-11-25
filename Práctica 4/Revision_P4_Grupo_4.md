# Revisión del Informe Técnico — Práctica 4

**Asignatura:** Internet de las Cosas [SIS-234] — 2-2026
**Actividad:** Integración de un objeto inteligente con AWS (IoT Core, IoT Rules, Lambda y DynamoDB) y Alexa, con procesamiento, almacenamiento y lógica de control en el Edge y/o en la Nube
**Repositorio:** https://github.com/Alous12/Practica_3_IOT
**Informe:** `docs/INFORME_P4.md` (el de la P3 se conserva en `docs/INFORME_P3.md`)
**Integrantes (según el informe):** Alejandro Machaca · Rubén Cordero · Luciana Leaño
**Caso de uso:** "Vigilante inteligente". Mantiene el PIR HC-SR501 y el servo SG90 (pestillo) de la P3 y agrega un **buzzer activo** como alarma. Hay modos `manual`, `automatico` y `bloqueo`.
**Fecha límite:** martes 24-Nov-2026, 17:45
**Componente evaluado:** Informe Técnico (1/3 de la nota). La Demo y la Defensa Individual se califican por separado.

---

## 1. Resumen de la calificación

| Criterio | Puntaje |
|---|:---:|
| Requerimientos, análisis y diseño | **4** / 4 |
| Desarrollo e implementación (código y documentación) | **4** / 4 |
| Pruebas y validaciones | **3** / 4 |
| Resultados, conclusiones y recomendaciones | **4** / 4 |
| **Total** | **15 / 16** |
| **Nota del componente** = (15 / 16) × 100 | **93.75** |

---

## 2. Estado del repositorio en la fecha límite

| Dato | Valor |
|---|---|
| Último commit en `main` | 24-Nov 17:31 (UTC-4), commit `00a5f2b` |
| Commits posteriores a la fecha límite | Ninguno |
| Commits de la P4 por autor | alous12 (Alejandro Machaca): 22 · lucianaaaaaaa (Luciana Leaño): 15 · Rubén Cordero: 5 |

- Se evaluó el commit **`00a5f2b`**.
- **Se continuó en el repositorio de la P3**, como permite §6. El informe de la P3 se renombró a `docs/INFORME_P3.md` sin cambios, y el de la P4 está en su propio archivo.
- **El trabajo está repartido por capas** y el informe lo declara en una tabla:
  - Alejandro: objeto inteligente, circuito, Shadow, modelo de datos y reglas.
  - Rubén: skill, Lambda de lógica y reportes.
  - Luciana: requerimientos, Edge, almacenamiento y resultados.

  El historial lo confirma: Rubén hizo la Lambda de la skill y la de lógica; Luciana, la regla del Edge, la alarma y el almacenamiento; Alejandro, el modo en el firmware y el buzzer. Rubén tiene solo 5 commits.
- **El código se hizo entre el 21 y el 23-Nov, pero el informe y las mediciones se hicieron el día de la entrega.** El 24-Nov hubo 26 commits, 9 de ellos en los últimos 30 minutos. Un commit de las 17:17 se titula "finalize P4 report with test estimates". El informe aclara que en la versión final se marcan con **M** los datos medidos y con **E** los "escenarios estimados solicitados para completar el borrador". En la versión entregada solo queda un valor **E** (el apagado de la alarma encendida por voz), y no se cuenta como cumplimiento.
- No se encontraron certificados, claves privadas, credenciales WiFi ni *access keys* en los archivos ni en el historial. Solo se publica `include/secrets.example.h`. Las pruebas automáticas fallan si se versiona un secreto o un ID de cuenta.

---

## 3. Observaciones por criterio

### 3.1 Requerimientos, análisis y diseño — **4 / 4 (Excelente)**

**Fortalezas**
- **La ampliación está bien justificada** (§1.1). Una tabla dice qué se agregó, para qué y dónde corre. Se explica por qué el buzzer, descartado en la P3, ahora sí tiene un estado sincronizable: `encendida` / `apagada`, con apagado automático a los 30 s. También se analizan alternativas para la alarma (buzzer pasivo, sirena de 12 V, módulo KY-012, LED) y se verifica cada restricción de la consigna.
- **Requerimientos completos y trazables.** Cada RF1–RF15 tiene un enlace a la función que lo implementa y a su prueba. Los 11 RNF tienen un valor declarado, un método de medición y un responsable. Los tiempos del Edge y de la Nube se declaran por separado.
- **Todos los diagramas de §4.2:**
  - bloques, arquitectura y circuito (SVG en 2D y 3D);
  - clases del firmware y de las tres Lambdas;
  - **siete diagramas de secuencia**: vinculación, consulta, comando con reconexión, cambio de modo, regla de la Nube, almacenamiento, y cierre y alarma sin conexión;
  - estados de los modos y de la alarma.
- **La ubicación de cada regla está justificada** (§2.6 y §5.4). El cierre y la alarma van en el Edge; el bloqueo por exceso de detecciones va en la Nube, porque necesita el histórico. La convivencia con la voz está definida: abrir por voz solo en `manual`, y la skill respeta incluso un modo pedido que el objeto todavía no aplicó.
- **Modelo de DynamoDB a partir de los patrones de acceso** (§2.8). La clave `thingName` + `tipo_ts` (`<tipo>#<fecha>`) resuelve los 6 patrones y los 3 reportes con `Query`, sin `Scan` ni índices. El TTL es de 30 días.
- **Tres reglas de AWS IoT con SQL selectivo** (lecturas, eventos y detección), con la justificación de por qué son tres y no una. La Lambda de lógica solo se invoca con detecciones en modo `automatico`.
- **Tres mockups trabajados** (actividad del día, historial de puerta y alarma, y bloqueos y configuración), generados con datos ilustrativos de semilla fija. Cada uno tiene su tabla de consultas.

**Observaciones menores (no bajan el nivel)**
- **El buzzer se alimenta directo del GPIO 26.** El informe reconoce que la corriente está "cerca del límite del pin" y recomienda un transistor. Para el prototipo debió usarse al menos la resistencia de 220 Ω que el mismo informe menciona.

### 3.2 Desarrollo e implementación — **4 / 4 (Excelente)**

**Fortalezas**
- **La arquitectura del firmware de la P3 se extendió sin modificarla.** El buzzer entró como un `Actuator` más y la alarma como una `ControlRule` más (`AlarmRule`, junto a `AutoLockRule`), sin tocar `SmartObject` ni la capa de red. Los ajustes se modelan con `OperatingMode` e `IntSetting`.
- **Tres Lambdas con una responsabilidad cada una:**
  - `vigilante-skill`, con repositorio, gateway y manejadores con dependencias inyectadas;
  - `vigilante-logica`, que cuenta las detecciones de la ventana con paginación;
  - `vigilante-almacenamiento`, que valida, compara con el estado anterior y genera los eventos con `anterior` y `origen`.
- **La integración continua de GitHub** ejecuta en cada *push* las pruebas de las tres Lambdas y compila el firmware.
- **Permisos mínimos documentados y en parte aplicados.** El certificado usa la política mínima (solo su Shadow) y la skill tiene 6 acciones sobre `vigilante-*`. Donde se usó `PowerUserRole` se explica por qué: la cuenta del curso no permite crear roles.
- **Se exportó toda la configuración:** reglas SQL, definición de la tabla con TTL, políticas de cada rol y modelo de interacción. El informe tiene fragmentos explicados y enlaces a las líneas del código.

**Observaciones menores**
- **El informe duda de su propia configuración** en un punto: para `vigilante-almacenamiento` dice "si en la cuenta del curso se le asignó `PowerUserRole`, aplica la misma justificación". El grupo debería saber qué rol tiene cada función.
- **Quedó una nota pendiente** al inicio de §4: "Falta comprobar qué segunda lengua incluye el build y comparar cada modelo con su archivo".

### 3.3 Pruebas y validaciones — **3 / 4 (Satisfactorio)**

**Fortalezas**
- **171 pruebas Python y 4 programas de prueba C++**, incluidas 49 pruebas de **contratos entre capas** (modelo de Alexa ↔ manejadores, `config.h` ↔ `config.py`, políticas mínimas). Las pruebas encontraron y corrigieron errores de integración en la skill.
- **Integridad del almacenamiento bien medida** (LU-04). Se cruzaron 132 publicaciones del monitor serie con las filas de DynamoDB por 12 atributos, respetando la multiplicidad: 132/132. Se descartan las 54 filas fuera de la ventana y se explica por qué.
- **Latencia medida con honestidad** (LU-05). El tramo AWS (regla → log posterior a `PutItem`) tiene 17 muestras, con media de 161 ms y máximo de 378 ms. El informe explica por qué no resta los relojes del PC y de AWS, y presenta el tiempo de extremo a extremo como una cota, no como una medición.
- **La regla de la Nube se probó en el montaje real** (N-01). En tres ensayos, el tiempo de la 3.ª detección al buzzer fue de 0.525–0.603 s, con CloudWatch (`bloqueo_activado` / `sin_accion`) y el Shadow como respaldo. También hay una prueba negativa: con 2 detecciones no hay bloqueo.
- **Guiones completos del simulador:** 16 frases de regresión de la P3, incluido un segundo usuario, y 13 frases de la P4, cada una con su captura. Las diferencias de redacción se explican.
- **La operación sin conexión se verificó en el log.** El objeto cerró la puerta y contó 13 detecciones durante 85 s sin red, y al reconectar se sincronizó en ≤ 8.2 s.

**Observaciones (bajan el nivel)**
- **Hubo menos repeticiones que las planificadas, "por falta de tiempo":**
  - respuesta del Edge: 1 muestra de cierre y 3 de pitido (se planificaron 10 por efecto);
  - regla de la Nube: 3 ensayos (se planificaron 5);
  - reconexión: 1 corte (se planificaron 3).
- **Hay escenarios declarados que no se ensayaron:**
  - la **orden de voz pendiente durante un corte** (RNF5);
  - la **alarma sin red** (RNF10);
  - el apagado a los 30 s de una alarma **encendida por voz** (queda como "E").
- **La prueba con el *Thing* de prueba (P-A3) no se ejecutó.** Sus cinco pasos dicen "resultado esperado, ensayo P-A3 sin captura", y se dan por cubiertos con la operación del *Thing* real. A LU-03 le "falta adjuntar la captura".
- **RNF2 (detección del PIR) y el tiempo completo de voz → servo se toman de la P3**, con el argumento de que el sensor y el camino de voz no cambiaron. Es razonable, pero no es una medición de la P4.

### 3.4 Resultados, conclusiones y recomendaciones — **4 / 4 (Excelente)**

**Fortalezas**
- **Tabla de RNF con el valor declarado y el obtenido** (§5.1), y con el alcance real de cada resultado: "reconexión ✅; orden pendiente por voz no ensayada".
- **Datos de DynamoDB presentados con cuidado** (§5.3). El informe no presenta como cero los conteos de eventos que no exportó, y aclara que el contador acumulado de detecciones no equivale al número de eventos `deteccion#`.
- **Análisis crítico de la decisión Edge / Nube** (§5.4), con datos: el Edge reacciona en 0.002–0.003 s y la Nube en 0.525–0.603 s (unas 200 veces más), y la Nube no funciona sin red. También se comparan los datos que necesita cada regla, su costo y su mantenimiento.
- **Las conclusiones de cada integrante se apoyan en las mediciones.**
- **Recomendaciones técnicas por capa y hacia un uso real:** transistor para el buzzer y sirena de 12 V, notificaciones con SNS, Lambda programada para detectar desconexiones, cola persistente sin red, sensor magnético para conocer la posición real de la puerta y *Account Linking*.
- Anexos completos. Los 313 enlaces internos del informe funcionan.

---

## 4. Recomendaciones para próximas entregas

1. **Medir antes del día de la entrega.** Las mediciones se hicieron el mismo 24-Nov y por eso quedaron con pocas repeticiones (1, 3 y 3 en lugar de 10 y 5).
2. **Ensayar todos los escenarios declarados:** una orden de voz durante un corte de red, la alarma sin red y el apagado de una alarma encendida por voz.
3. **No dejar notas pendientes ni dudas sobre la propia configuración** en la versión final ("Falta comprobar…", "si en la cuenta del curso se le asignó…").
4. **Poner un transistor o al menos una resistencia en serie con el buzzer.** El propio informe advierte que la corriente está cerca del límite del pin.
5. **Equilibrar los commits.** El historial de Rubén tiene solo 5 commits frente a 15 y 22 de los otros integrantes.

---

## 5. Aspectos a tomar en cuenta para la defensa individual

Cada integrante declaró su capa. **En la defensa cada uno debe poder explicar también las capas de los otros:**

- **Alejandro** debe poder explicar la Lambda de lógica (cómo cuenta las detecciones de la ventana, la paginación y por qué solo se invoca en `automatico`) y el cruce de LU-04 (por qué se emparejan 12 atributos).
- **Rubén** debe poder explicar `AlarmRule` y `AutoLockRule`, cómo se limpia `desired` después de una acción del Edge para que una orden vieja no la deshaga, y el cálculo del costo.
- **Luciana** debe poder explicar el circuito (alimentación del servo y del PIR a 6 V, corriente del buzzer desde el GPIO y por qué conviene un transistor), la política de IoT mínima y el diseño de la clave `tipo_ts`.
- **Shadow:** qué pasa si el usuario pide `automatico` y el objeto está desconectado; cómo rechaza la skill "abre la puerta" con un modo pedido pero no aplicado; qué significa el origen como "atributo único del último cambio" y qué limitación tiene.
- **Reglas de AWS IoT:** el SQL de las tres reglas, por qué son tres y qué hace cada una con los mensajes que solo traen `desired`.
- **Mediciones:** por qué el tiempo de extremo a extremo del almacenamiento es una cota y no una medición, y qué faltaría para medirlo directamente; por qué la latencia de la Nube se mide con el buzzer y no con el servo.
- **Edge / Nube:** por qué el bloqueo por exceso de detecciones no podría hacerse en el ESP32 y qué se pierde sin red.
