# Revisión del Informe Técnico — Práctica 4

**Asignatura:** Internet de las Cosas [SIS-234] — 2-2026
**Actividad:** Integración de un objeto inteligente con AWS (IoT Core, IoT Rules, Lambda y DynamoDB) y Alexa, con procesamiento, almacenamiento y lógica de control en el Edge y/o en la Nube
**Repositorio:** https://github.com/ciriarte-dev/smartpark-iot-practice-4-aws-alexa
**Informe:** `docs/informe-practica-4.md`
**Integrantes (según el informe):** Carlos Eduardo Iriarte Rodríguez · Isabella Catherine Montes Iñiguez · Henry Alejandro Rivera Mendez
**Caso de uso:** SmartPark V2, un parqueo de 4 plazas. Mantiene el HC-SR04 y el servo SG90 (barrera) de la P3, y agrega 4 sensores IR (uno por plaza), 8 LEDs y una LCD 16×2.
**Fecha límite:** martes 24-Nov-2026, 17:45
**Componente evaluado:** Informe Técnico (1/3 de la nota). La Demo y la Defensa Individual se califican por separado.

---

## 1. Resumen de la calificación

| Criterio | Puntaje |
|---|:---:|
| Requerimientos, análisis y diseño | **4** / 4 |
| Desarrollo e implementación (código y documentación) | **3** / 4 |
| Pruebas y validaciones | **3** / 4 |
| Resultados, conclusiones y recomendaciones | **4** / 4 |
| **Total** | **14 / 16** |
| **Nota del componente** = (14 / 16) × 100 | **87.5** |

---

## 2. Estado del repositorio en la fecha límite

| Dato | Valor |
|---|---|
| Último commit en `main` | 24-Nov 00:28 (UTC-4), *merge* `49b544f` (PR #20) |
| Commits posteriores a la fecha límite | Ninguno |
| Commits de la P4 por autor | Carlos Iriarte (ciriarte-dev y su nombre completo): 106 · Isabella Montes: 13 · Henry Rivera: 10 |

- Se evaluó el commit **`49b544f`**, entregado unas 17 horas antes del cierre.
- **Es un repositorio nuevo.** El de la P3 sigue en `HenryRiveraM/smartpark-practica-3` y el informe lo enlaza.
- **El trabajo está repartido de forma desigual:**
  - Henry hizo el firmware V2, la integración con Alexa y el histórico (17–23-Nov).
  - Isabella subió los videos de las pruebas funcionales (PF-01, PF-02, PF-06, PF-07).
  - Carlos hizo todo el informe, los diagramas, las herramientas de análisis y la revisión de las evidencias.

  Muchos commits de Carlos se hicieron en el mismo minuto (por ejemplo, 10 a las 18:26 del 23-Nov y 7 a las 00:27 del 24-Nov).
- **La sesión de pruebas en vivo fue una sola, el 22-Nov,** y no dejó log serie ni exportación de CloudWatch. El informe lo declara y por eso varias mediciones son parciales.
- No se encontraron certificados, claves privadas, credenciales WiFi ni *access keys*. **El endpoint real de AWS IoT estuvo en la plantilla `config.example.h`** entre el 18 y el 23-Nov (`e002655` lo reemplazó). El informe lo reconoce y aclara que no es una credencial.

---

## 3. Observaciones por criterio

### 3.1 Requerimientos, análisis y diseño — **4 / 4 (Excelente)**

**Fortalezas**
- **El caso de uso es real y está bien acotado** (§1.1): saber cuántas plazas quedan libres, no dejar entrar si el parqueo está lleno y registrar el uso para decidir horarios, tarifas o ampliaciones. Hay actores, un escenario concreto y límites declarados.
- **Cada componente tiene su justificación y las alternativas descartadas** (§1.2). Un IR por plaza permite saber cuál está libre; un contador en la entrada perdería ese dato. El HC-SR04 se conserva porque responde otra pregunta: si hay un vehículo esperando en la barrera.
- **Requerimientos verificables y trazables.** Cada RF1–RF15 tiene un enlace a la línea del código que lo implementa. Los 12 RNF tienen un valor justificado y su método de medición. La matriz de §1.5 une requisito → componente → diagrama → prueba.
- **Diseño del firmware en dos contextos.** `loop()` decide y acciona (Edge) y la tarea FreeRTOS `smartpark-aws` es la única dueña de MQTT y de la NVS. Se comunican por colas, así una red lenta no detiene la lógica local.
- **Las reglas del Edge están bien definidas:** E1 (LED y LCD por plaza), E2 (bloquear la apertura sin plazas libres en modo `automatico`), E3 (el cierre siempre se acepta) y E4 (una orden remota de más de 30 s no mueve la barrera).
- **La ubicación de la lógica está justificada y se explica por qué no hay reglas en la Nube** (§2.6 y §5.4). Una regla E2 en la Nube sumaría 1–4 s, abriría una ventana de carrera con el parqueo lleno y dejaría la barrera sin protección durante un corte. La consigna admite poner toda la lógica en el Edge. Las reglas de la Nube para una versión real se proponen en §7.2.
- **Diseño completo:**
  - todos los diagramas de §4.2;
  - Shadow especificado;
  - modelo de DynamoDB con patrones de acceso y `PutItem` condicional por `eventKey`;
  - política de reporte con límites diarios;
  - **cuatro mockups** (ocupación por plaza y hora, aperturas por origen, y otros dos) en Excalidraw, SVG y PNG, cada elemento con su consulta.

**Observaciones (no bajan el nivel por sí solas)**
- **El circuito alimenta el servo SG90 desde el pin 3V3 del regulador de la placa** (§2.3), aunque su rango nominal es de 4.8–6 V. El propio informe lo identifica después como causa probable de los reinicios (F1).

### 3.2 Desarrollo e implementación — **3 / 4 (Satisfactorio)**

**Fortalezas**
- **El firmware es modular:** `Parking`, `ParkingDisplay`, `UltrasonicSensor`, `BarrierServo`, `AwsIoTManager` y `HistoryPublisher`, con colas y prioridades para el histórico. Las órdenes se deduplican con un registro en la NVS para que no se repitan después de un reinicio.
- **Las Lambdas están organizadas por responsabilidad:** `handlers/` y `services/` en la skill; `validate_event()` y `PutItem` condicional en el procesador del histórico, que no llama al Shadow. Hay una Lambda aparte para generar el PIN de vinculación (`SmartParkPairingAdmin`).
- **El informe enlaza cada afirmación a la línea del código,** con unos 450 enlaces internos. Las configuraciones se exportaron (regla, tabla, políticas de cada rol, modelo de Alexa).

**Observaciones (bajan el nivel)**
- **RF12 no distingue el origen `voz`.** La skill envía las órdenes en el formato V1 (`desired.barrera`) y el firmware las registra con `origin = legado`. El formato V2 con `origen = voz` existe en el firmware, pero `set_barrier` no lo usa (desviación 1 de §5.5). Por eso el mockup M2 ("aperturas por origen") no puede separar la voz.
- **El diseño de la reconexión tiene un defecto importante.** El reintento de WiFi y MQTT duplica la espera hasta 300 s y solo vuelve a 5 s después de conectar. Según el propio informe, "con un corte de más de ≈ 20 min, el objeto no vuelve a conectarse hasta reiniciarlo".
- **El servo alimentado desde 3V3** es una decisión de montaje que afecta la estabilidad (3 reinicios en 10 min, F1).
- **Los permisos de la cuenta son amplios:** la política de IoT es `iot:*` sobre `*`, y el rol del backend tiene `AWSIoTFullAccess` y `AmazonDynamoDBFullAccess`. Está documentado y las plantillas mínimas existen, pero el aislamiento por *Thing* no está activo.
- El firmware no imprime la causa del reinicio (`esp_reset_reason()`) ni el heap libre, y por eso F1 no se pudo diagnosticar.

### 3.3 Pruebas y validaciones — **3 / 4 (Satisfactorio)**

**Fortalezas**
- **Plan completo:** 8 pruebas funcionales (PF), 6 no funcionales (PNF) y 3 suites automáticas (PA-01 a PA-03, con 108/108 pruebas de las Lambdas). Cada prueba tiene procedimiento, repeticiones, indicador, criterio y evidencia.
- **Se informan los resultados negativos.** De los 13 RNF, el informe declara **5 como "No cumple"**: estabilidad, respuesta por voz, reconexión, integridad (78.7 %) y latencia del histórico. No se maquillan los resultados.
- **El análisis de fallas es sobresaliente** (§4.4, F1–F13). Cada falla tiene una ficha: qué se planificó, qué se midió, la comparación, la causa (separando el **hecho comprobado** de la **causa probable**), las consecuencias, lo que sí queda garantizado, la acción correctiva y cómo volver a medir. Por ejemplo, F6 demuestra que las 12 pérdidas de eventos coinciden exactamente con la cola de plazas llena (16 eventos, 1 cada 10 s).
- **La respuesta del Edge se midió cuadro a cuadro en el video** con una herramienta propia (`medir_videos.py`): máximo 0.167 s.
- **La integridad se reconstruyó con ingenio.** Como no había log serie, se usó el número de secuencia del `eventId`.

**Observaciones (bajan el nivel)**
- **La ejecución de las pruebas fue débil, y el propio informe lo reconoce:**
  - una sola sesión en vivo (22-Nov), sin log serie ni CloudWatch;
  - estabilidad medida 10 min en lugar de 15;
  - respuesta por voz con cronómetro en segundos enteros;
  - cortes de red sin cronometrar, anotados en minutos;
  - 7 de las 40 transiciones IR planificadas;
  - Δ1 (latencia de almacenamiento en AWS) no medido.
- **Hay pruebas solo cubiertas por pruebas automáticas:** operación sin conexión (RNF10), E2, E3, E4 y vinculación (PF-03).
- **Ninguna falla se volvió a medir después de identificar su causa.** Todas las fichas dicen "Nueva medición no realizada", aunque el informe se entregó 17 horas antes del cierre.

### 3.4 Resultados, conclusiones y recomendaciones — **4 / 4 (Excelente)**

**Fortalezas**
- **Matriz de cumplimiento con una convención de estados única** (✅, ⚠️, ❌, no ejecutada, verificada con prueba automática, no aplica). La aplica a los 15 RF, las 4 reglas y los 13 RNF.
- **Análisis crítico de la decisión Edge / Nube con datos** (§5.4): el viaje por la Nube tarda 1–4 s frente a 0.167 s en el Edge. Se analizan la carrera que habría con E2 en la Nube y el compromiso costo / latencia del histórico, y cuándo convendría mover reglas a la Nube.
- **Doce desviaciones con su impacto en el requisito y en el usuario del parqueo** (§5.5). Por ejemplo: "No sabe cuántos conductores encontraron el parqueo lleno".
- **Recomendaciones muy completas** (§7): cambios técnicos, reglas de la Nube para una versión real, seguridad y costo, extensiones, montaje eléctrico (regulador de 5 V para el servo) y una corrección para cada falla de §4.4.
- Anexos con glosario, referencias e índice de evidencias por prueba.

---

## 4. Recomendaciones para próximas entregas

1. **Volver a medir después de diagnosticar.** El informe identifica la causa de cada falla y propone cómo medir de nuevo, pero no lo hizo, aunque se entregó con 17 horas de margen. Alimentar el servo con 5 V y repetir PNF-01 habría confirmado o descartado el *brownout*.
2. **Guardar siempre el log serie y exportar CloudWatch durante las pruebas.** Sin ellos, varias mediciones quedaron reconstruidas o sin hacer.
3. **Alimentar el servo con una fuente de 5 V propia y masa común.** El pin 3V3 no está pensado para un SG90.
4. **Terminar la migración a V2 en la skill** para que la voz se registre como `voz` y no como `legado`, y publicar en el histórico las aperturas rechazadas por E2.
5. **Limitar la espera de reconexión** para que el objeto se recupere solo después de un corte largo.
6. **Equilibrar el trabajo.** Un integrante tiene más de 100 commits y escribió todo el informe; otro solo subió videos.

---

## 5. Aspectos a tomar en cuenta para la defensa individual

El informe es de Carlos, el firmware de Henry y las evidencias en video de Isabella. **En la defensa cada integrante debe demostrar dominio del conjunto:**

- **Isabella** debe poder explicar el firmware (las reglas E1–E4, `openingBlocked()`, la tarea `smartpark-aws` y sus colas) y el procesador del histórico (`validate_event()`, `PutItem` condicional).
- **Carlos** debe poder explicar el circuito (por qué el servo en 3V3 provoca *brownout* y cómo se alimentaría correctamente; los IR en GPIO 34/36/39 sin pull-up interno) y el código de `HistoryPublisher`.
- **Henry** debe poder explicar el análisis de fallas: cómo se reconstruyó la integridad con el `eventId`, por qué la cola de 16 eventos causó las pérdidas, y el defecto del *backoff* de reconexión.
- **Shadow:** formato V1 frente a V2; por qué la voz se registra como `legado`; cómo funciona E4 (órdenes vencidas) y la deduplicación de órdenes en la NVS.
- **DynamoDB:** la clave `eventKey`, el `PutItem` condicional y el patrón de acceso de cada mockup.
- **Edge / Nube:** por qué E2 no debe estar en la Nube y qué reglas sí convendría poner allí.
- **Seguridad:** qué implica la política `iot:*` sobre `*` y por qué el endpoint en la plantilla no es una credencial.
