# Revisión del Informe Técnico — Práctica 4

**Asignatura:** Internet de las Cosas [SIS-234] — 2-2026
**Actividad:** Integración de un objeto inteligente con AWS (IoT Core, IoT Rules, Lambda y DynamoDB) y Alexa, con procesamiento, almacenamiento y lógica de control en el Edge y/o en la Nube
**Repositorio:** https://github.com/JoseCorralesAgreda/Practica-4-IOT
**Informe:** `docs/practica4/informe.md`
**Integrantes (según el informe):** Jose Franz Corrales Agreda · Rasshid López Mejía · Alejandro Bustamante Del Castillo
**Caso de uso:** ambientador inteligente. Mantiene el PIR HC-SR501 y el servo SG90 de la P3, y agrega un sensor de nivel XKC-Y23A-NPN y un LED RGB que avisa cuando el nivel es bajo.
**Fecha límite:** martes 24-Nov-2026, 17:45
**Componente evaluado:** Informe Técnico (1/3 de la nota). La Demo y la Defensa Individual se califican por separado.

---

## 1. Resumen de la calificación

| Criterio | Puntaje |
|---|:---:|
| Requerimientos, análisis y diseño | **3** / 4 |
| Desarrollo e implementación (código y documentación) | **3** / 4 |
| Pruebas y validaciones | **2** / 4 |
| Resultados, conclusiones y recomendaciones | **2** / 4 |
| **Total** | **10 / 16** |
| **Nota del componente** = (10 / 16) × 100 | **62.5** |

---

## 2. Estado del repositorio en la fecha límite

| Dato | Valor |
|---|---|
| Último commit en `main` | 24-Nov 17:22 (UTC-4), commit `a48fdb9` |
| Commits posteriores a la fecha límite | Ninguno |
| Commits por autor | Jose Corrales: 3 · RashLop (Rasshid López): 1 · Alejandro Bustamante: 0 |

- Se evaluó el commit **`a48fdb9`**.
- **Es un repositorio nuevo, con 4 commits:**
  - 21-Nov, "Primer commit": 47 archivos, que incluyen el código y el informe de la P3.
  - 23-Nov, "Conexión a AWS completada": 39 archivos y 2700 líneas. Trae casi toda la P4: firmware, Lambda de almacenamiento, infraestructura, documentos de diseño y pruebas.
  - 23-Nov, "LED corregido".
  - 24-Nov 17:22, "Informe actualizado autores": agrega el informe completo de la P4 (1181 líneas), las fotos, los videos y los CSV.
- **No hay historial del desarrollo**, así que no se puede verificar el aporte individual que pide §5.4. **Alejandro Bustamante no tiene ningún commit.** El propio informe (§8.7) dice que "el historial consultado contiene a Jose Franz Corrales Agreda como autor Git" de los commits. Esa frase quedó desactualizada con el último commit, que es de RashLop.
- **El repositorio incluye `AGENTS.md`**, con instrucciones para un agente de IA ("No generar el informe final de la Práctica 4 hasta culminar el proyecto", "No inventar… resultados físicos ni evidencias de AWS"). Varias frases del informe hablan desde el punto de vista del agente y no se revisaron antes de entregar (ver §3.2).
- **El informe de la P3 (`docs/informe.md`) se borró del repositorio.** El README dice que se puede recuperar con `git show`. El propio informe de la P4 (§1.2) advierte: "La revisión del espacio de trabajo detectó eliminaciones preexistentes de documentos de P3; su recuperación desde Git debe resolverse antes de entregar, porque la consigna exige conservarlos". No se resolvió.
- No se encontraron certificados, claves privadas, credenciales WiFi ni *access keys* en los archivos ni en el historial. Solo se publica la plantilla `firmware/include/secrets.example.h`.

---

## 3. Observaciones por criterio

### 3.1 Requerimientos, análisis y diseño — **3 / 4 (Satisfactorio)**

**Fortalezas**
- **La ampliación respecto de la P3 está justificada** (§1.1–1.2). El XKC-Y23A detecta si hay líquido a la altura del sensor, y el RGB muestra el aviso sin depender de AWS. También se aclaran los límites: el sensor da un valor binario y no un porcentaje, y el sistema no mide el volumen atomizado.
- **La convivencia entre la voz y la lógica automática está definida** (§1.4). La voz puede saltarse el intervalo automático si el motor está libre, pero no interrumpe un ciclo en curso. El nivel bajo solo avisa y nunca bloquea una dosis.
- **Se presentan todos los diagramas de §4.2:**
  - bloques y arquitectura;
  - circuito en SVG, más un diagrama de las redes de alimentación;
  - clases del firmware y de las Lambdas;
  - cinco diagramas de secuencia: consulta, comando, almacenamiento, regla PIR y regla de nivel;
  - un diagrama de estados ortogonales (modo, motor e indicador).
- **El Shadow está bien especificado** (§2.11): tipo, dominio y sentido de cada campo. Incluye `schemaVersion`, `messageId` y `observedAtMs`, que permiten deduplicar los registros y medir la integridad.
- **El modelo de DynamoDB parte de los patrones de acceso** (§2.13). La tabla usa `thingName` + `recordKey` (marca de tiempo + `messageId`), con TTL de 7 días. Hay una tabla de patrones con la consulta de cada uno, y se tratan aparte los registros sin reloj.
- **La regla de AWS IoT exige `clientToken = state.reported.messageId`.** Así un `desired` escrito por Alexa no se registra como telemetría.
- **Hay dos mockups** (`reportes.html` y su versión en texto dentro del informe). Una tabla indica el dato, la consulta y la decisión que apoya cada elemento.

**Observaciones (bajan el nivel)**
- **La columna "Estado" de los requerimientos no es trazable.** Todos los RNF figuran como "APROBADO", pero en varios el resultado es solo "documentado" ("Interacción Alexa y ejecución documentadas", "Latencias registradas y análisis reproducible"). En §3.3 se muestra que la propia sección de resultados contradice varios de esos estados.
- **Toda la lógica está en el Edge.** La consigna lo admite (§3.1) y el grupo lo justifica. Pero el caso de uso tenía decisiones que necesitan el histórico, como avisar si el nivel lleva varios días bajo o si el objeto dejó de reportar. No se analizaron.
- **La vinculación no es realmente multiusuario.** El usuario dice el nombre del *Thing* (que se llama literalmente `thing`) y ese nombre debe estar en una lista de valores del slot y en la política IAM. Para agregar un objeto hay que modificar el modelo y los permisos. El informe lo reconoce como límite del prototipo.

### 3.2 Desarrollo e implementación — **3 / 4 (Satisfactorio)**

**Fortalezas**
- **El firmware tiene clases separadas:** `Ambientador`, `LevelIndicator` (filtro de 500 ms y color) y `TelemetryQueue` (cola de 32 registros con confirmación por `clientToken`). El modo y el intervalo se guardan en la NVS, y la máquina del servo no usa esperas bloqueantes.
- **La Lambda de almacenamiento valida bien los datos** (`storage_function.py`). Comprueba el tipo exacto, para que `presence=1` no pase como booleano. Verifica que la fase sea coherente con el ángulo y el nivel con el color. Escribe con `attribute_not_exists` para que un reintento no duplique la fila, y deja que los errores transitorios de DynamoDB se reintenten.
- **La infraestructura se exporta como plantilla de CloudFormation** (`infra/practica4-stack.template.json`), con la regla, la Lambda y la tabla. **Las políticas se escribieron con permisos mínimos**: la Lambda de almacenamiento solo puede hacer `PutItem` en la tabla del histórico. Es de los pocos grupos que lo hace así.
- El informe explica fragmentos clave con enlaces a las líneas del código (§3.3) e incluye una tabla de diagnóstico de fallas (§3.6).

**Observaciones**
- **Quedó texto del agente de IA sin revisar:**
  - "La configuración de esta tabla… no representa una nueva consulta a AWS durante la redacción" (§3.4).
  - "No se ejecutó despliegue nuevo para redactar este informe" (§3.6).
  - "EV08 demuestra solicitudes del modelo ampliado; por ello ya no corresponde describir todo el simulador P4 como no ejecutado" (§3.6).
  - En la portada, "Docente / facultad: Datos institucionales consignados en la portada".
  - La advertencia de §1.2 sobre el informe de la P3, que nadie atendió.
- **La configuración real de AWS no se respalda con capturas** (Thing, regla, tabla, roles). Se apoya en una bitácora (EV02) que el propio informe aclara que no se volvió a verificar.
- La Lambda de la skill es la misma de la P3, ampliada. El informe no explica cómo se adaptó para el nivel, el color y el intervalo, más allá de la tabla de intents.

### 3.3 Pruebas y validaciones — **2 / 4 (Satisfactorio con recomendaciones)**

**Fortalezas**
- **43 pruebas automáticas** (26 de la skill, 9 de almacenamiento y 8 de las herramientas). Cubren datos válidos, inválidos, duplicados y errores transitorios.
- **El método de análisis está bien definido** (§4.5). La integridad se calcula como la intersección de los IDs publicados y los almacenados. Para la latencia se usan las 34 filas, sin elegir las más rápidas.
- Hay nueve capturas del simulador (consultas de nivel, color, modo e intervalo, y el cambio de 5 a 10 s), fotos del montaje en verde y en rojo, y dos videos.

**Observaciones (bajan el nivel)**
- **Los casos M01–M06 figuran como "APROBADO", pero los resultados del propio informe dicen otra cosa:**
  - **Integridad (RNF05, ≥ 99 %):** §5.2 dice "Coincidencias con IDs del serial: 0". Los IDs del serial (136–270) y los del CSV (68–99) no se solapan, así que **la integridad no se midió**. Aun así, M04 y RNF05 figuran como aprobados.
  - **Latencia (RNF06, ≤ 5 s):** §5.2 dice que los valores medidos son anteriores al `PutItem` y que "no [son] aprobación de RNF06". Aun así, la tabla de §5.5 dice "Sí".
  - **Estabilidad (RNF11, 15 min):** el log llamado "LOG DE 15 MIN" cubre 12 min 9 s, según el propio §5.1.
  - **Voz → actuador (RNF04, ≤ 5 s) y reconexión (RNF09, ≤ 30 s):** no se cronometraron. §5.4 dice que los 29.6 s del registro "**no** [son] duración de desconexión ni tiempo de recuperación de desired".
  - **Dos usuarios (M02):** ninguna evidencia muestra a un segundo usuario de Alexa.
- **No se probó una orden de voz con el objeto desconectado.** EV08-I solo muestra el texto de la respuesta, y el informe lo reconoce.
- **El mismo video aparece como dos evidencias.** El archivo `… (1).mp4` figura como "copia de respaldo" del video EV11 y también como el video EV12 de la reconexión.

### 3.4 Resultados, conclusiones y recomendaciones — **2 / 4 (Satisfactorio con recomendaciones)**

**Fortalezas**
- **Algunos resultados son cuantitativos:** 135 publicaciones con 135 confirmaciones del Shadow; fases del servo de 703 y 702 ms en tres ciclos; distribución de la latencia previa a la escritura (mediana 501.5 ms, p95 3943 ms) con un histograma.
- **El análisis de §5.1–5.4 es honesto:** separa la confirmación del Shadow del almacenamiento en DynamoDB y dice qué no se puede concluir de cada dato.

**Observaciones (bajan el nivel)**
- **La tabla de cumplimiento (§5.5) y las conclusiones contradicen ese análisis.** La tabla marca los 12 RNF como "Sí". La conclusión 5 dice que la latencia está "dentro del umbral de 5 s declarado", pero §5.2 dice que esa medición no sirve para RNF06. La conclusión 7 habla de "trazabilidad completa de las pruebas realizadas".
- **Las recomendaciones son pocas y superficiales.** Son cinco filas, y el texto aclara que "no representan tareas faltantes de esta entrega". Sin embargo, la primera y la segunda ("exportación paginada" y "cinco sondeos de visibilidad") son justamente las mediciones que faltaron. No se proponen extensiones hacia un uso real del ambientador.
- **No hay un análisis crítico de la decisión Edge / Nube.** Solo hay un párrafo que dice que el Edge funcionó durante un error TLS.

---

## 4. Recomendaciones para próximas entregas

1. **Revisar el informe antes de entregarlo.** Las frases del agente ("durante la redacción", "ya no corresponde describir…", la advertencia sobre el informe de la P3) muestran que nadie del grupo lo leyó completo. Cada integrante debe poder defender lo que firma.
2. **No marcar como "APROBADO" lo que no se midió.** El análisis de §5 es correcto. Si la integridad no se pudo calcular, el estado debe ser "No verificado", no "Sí".
3. **Medir la integridad en la misma ventana.** Hay que exportar de DynamoDB los mismos IDs que se publicaron en el log del serial. Las herramientas (`observe_storage.py`) ya están escritas.
4. **Trabajar con Git durante todo el proyecto.** Cuatro commits, uno de ellos con toda la práctica, no permiten verificar el aporte individual. Un integrante no tiene ningún commit.
5. **Cronometrar los RNF de tiempo** (voz → servo y reconexión con orden pendiente) con al menos 5–10 repeticiones.
6. Conservar el informe de la P3 en el repositorio, como pide §6.

---

## 5. Aspectos a tomar en cuenta para la defensa individual

El historial no muestra quién hizo cada parte y el informe se generó con un agente. **En la defensa, cada integrante debe demostrar dominio de todo el sistema:**

- **Alejandro Bustamante no tiene commits en la P4.** Debe poder explicar su aporte y cualquier parte del código.
- **Firmware:** cómo funciona `TelemetryQueue` (cola de 32 registros, confirmación por `clientToken`, qué pasa si se llena); por qué se filtra el nivel durante 500 ms; cómo se evita que un HIGH sostenido del PIR dispare varias dosis; qué se guarda en la NVS.
- **Shadow y regla:** por qué la regla exige `clientToken = state.reported.messageId`; qué pasaría sin esa condición; para qué sirve `schemaVersion`.
- **Lambda de almacenamiento:** por qué se compara `type(value) is int`; qué hace `attribute_not_exists`; por qué un error transitorio se propaga y no se ignora.
- **DynamoDB:** por qué `recordKey` combina la marca de tiempo y el `messageId`; cómo se consultan los registros sin reloj; por qué se eligió capacidad provisionada de 1 RCU / 5 WCU.
- **Pruebas:** por qué la integridad no se pudo calcular con los archivos entregados y cómo se debió medir; qué mide `storageLatencyMs` y por qué no es la latencia de RNF06.
- **Vinculación:** por qué el usuario dice el nombre del *Thing*; qué habría que cambiar para que un usuario nuevo agregue su objeto sin modificar el modelo ni la política IAM.
- **Circuito:** la salida NPN de colector abierto del XKC con el pull-up interno de GPIO26, y por qué no debe llegar 5 V a ese pin.
