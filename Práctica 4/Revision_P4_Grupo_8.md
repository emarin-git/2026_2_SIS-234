# Revisión del Informe Técnico — Práctica 4

**Asignatura:** Internet de las Cosas [SIS-234] — 2-2026
**Actividad:** Integración de un objeto inteligente con AWS (IoT Core, IoT Rules, Lambda y DynamoDB) y Alexa, con procesamiento, almacenamiento y lógica de control en el Edge y/o en la Nube
**Repositorio:** https://github.com/JustAdrianMercado/Caja-De-Enigmas
**Informe:** `INFORME_P4.md`
**Integrantes (según el informe):** Santiago Torres · Adrián Mercado · Mateo Rojas · Lucía Escobar
**Caso de uso:** "Caja de los Enigmas", un módulo de *escape room* con tres desafíos físicos: memoria (4 pulsadores y 3 LEDs), distancia (HC-SR04) y luz (LDR). Un servo SG90 hace de cerradura y Alexa hace de *game master*.
**Fecha límite:** martes 24-Nov-2026, 17:45
**Componente evaluado:** Informe Técnico (1/3 de la nota). La Demo y la Defensa Individual se califican por separado.

---

## 1. Resumen de la calificación

| Criterio | Puntaje |
|---|:---:|
| Requerimientos, análisis y diseño | **4** / 4 |
| Desarrollo e implementación (código y documentación) | **4** / 4 |
| Pruebas y validaciones | **4** / 4 |
| Resultados, conclusiones y recomendaciones | **4** / 4 |
| **Total** | **16 / 16** |
| **Nota del componente** = (16 / 16) × 100 | **100** |

---

## 2. Estado del repositorio en la fecha límite

| Dato | Valor |
|---|---|
| Último commit en `main` | 24-Nov 17:35 (UTC-4), commit `1527ea3` |
| Commits posteriores a la fecha límite | Ninguno |
| Commits de la P4 por autor (sin *merges*) | Adrián Mercado (dos cuentas, mismo correo): 36 · Santiago Torres: 11 · Mateo Rojas: 6 · Lucía Escobar: 2 |

- Se evaluó el commit **`1527ea3`**.
- **Es un repositorio nuevo que conserva el historial de la P3.** El trabajo de la P4 se hizo entre el 20 y el 24-Nov con ramas por integrante y PR (#5 a #18), siguiendo una planificación por iteraciones (`docs/planificacion/`).
- **El reparto está declarado en el informe y el historial lo confirma:**
  - Santiago: montaje, sensores y desafíos.
  - Adrián: firmware de integración, Shadow, AWS IoT y Lambda de vigilancia.
  - Mateo: reglas, Lambda de almacenamiento y skill.
  - Lucía: modelo de interacción, pistas y mockups.

  **Lucía tiene solo 2 commits**, aunque de contenido amplio (skill, pistas y avance del informe).
- **Hubo una limpieza de último minuto.** El commit `187c18a` ("limpieza repositorio", 17:18) borró el informe de la P3 (`INFORME.md`), el informe parcial de Adrián, las guías de defensa y de pruebas, y capturas de la Lambda. Como es un repositorio nuevo y el informe de la P3 sigue en su repositorio original, no se considera una falta. Aun así, la consigna (§6) pide no sobrescribir el informe de la P3, y una limpieza a 27 minutos del cierre es un riesgo innecesario.
- El repositorio incluye `AGENTS.md` con instrucciones para agentes de IA. A diferencia de otros grupos, las reglas de ese archivo exigen código que "lo tienen que poder explicar todos los integrantes", y el informe no tiene rastros de texto sin revisar.
- No se encontraron certificados, claves privadas, credenciales WiFi ni *access keys* en los archivos ni en el historial. Solo se publican las plantillas `ConfiguracionAws.ejemplo.h` y `ConfiguracionWifi.ejemplo.h`.

---

## 3. Observaciones por criterio

### 3.1 Requerimientos, análisis y diseño — **4 / 4 (Excelente)**

**Fortalezas**
- **El caso de uso es real y está bien desarrollado** (§1.1). Tiene un contexto (un *game master* que vigila varias salas), dos actores (jugador y operador) y la secuencia de una partida. La tabla de ampliación justifica cada cambio, incluida la eliminación del *reed switch*: el informe aclara que desde entonces `reported.cerradura` es la posición ordenada y no una medición.
- **El uso del HC-SR04 está justificado,** como pide la consigna: el desafío necesita medir sin contacto entre 10 y 40 cm, con 1 cm de resolución, y un IR solo dice "cerca o lejos". Cada componente tiene su justificación y su GPIO (por ejemplo, la LDR en el ADC1 porque el ADC2 no funciona con el WiFi activo).
- **Requerimientos trazables.** Cada RF1–RF15 tiene su diseño, implementación y prueba. Los 11 RNF tienen valores medibles y su método de verificación. Destaca RNF-8 (respuesta de la regla de la Nube): declara con precisión qué cortes se detectan, cuáles pueden no detectarse y cuáles nunca generan alerta.
- **La ubicación de cada regla está justificada con los criterios de la consigna** (§2.7): latencia, operación sin conexión, necesidad del histórico, costo de mensajes y mantenimiento. También se explica por qué la regla de la Nube (caja sin reportar) no escribe en `desired`: el objeto está desconectado, así que su acción es dejar una alerta para el operador.
- **La convivencia con la voz está implementada en los dos lados.** La skill rechaza "abre la caja" en modo juego y el ESP32 ignora `cerradura` en ese modo. Al pasar a modo juego, la skill borra `desired.cerradura`, así una orden vieja no puede abrir la caja en medio de una partida.
- **Están todos los diagramas de §4.2:**
  - bloques y arquitectura;
  - circuito general y por módulo (6 SVG);
  - clases del firmware y de las tres Lambdas;
  - cinco diagramas de secuencia, incluidos el almacenamiento, las reglas del Edge y de la Nube, el inicio por voz y la operación sin conexión;
  - diagrama de estados de la partida y los modos.
- **El modelo de DynamoDB es de los mejores del curso** (§2.9):
  - una tabla de histórico con `thingName` + `ts` (`<fecha ISO con ms>#<tipo>`);
  - un GSI **disperso** `alertas-por-fecha` para la única consulta entre cajas;
  - TTL solo en las lecturas;
  - siete patrones de acceso, cada uno con su operación y quién lo usa;
  - ítems reales de ejemplo.
- **El mockup del panel del operador** relaciona cada elemento con su patrón, su consulta y la decisión que permite (por ejemplo, "Reescribir las instrucciones del desafío que más pistas necesita").

### 3.2 Desarrollo e implementación — **4 / 4 (Excelente)**

**Fortalezas**
- **El firmware está bien diseñado:**
  - la interfaz `Desafio` permite agregar un cuarto desafío sin tocar `PartidaEnigmas`, el Shadow ni la Nube;
  - `EstadoShadow` valida cada atributo del `delta`;
  - `ColaEventos` guarda hasta 20 eventos sin conexión;
  - `RelojUtc` da la hora NTP;
  - la configuración se guarda en la NVS.

  Hay **89 pruebas nativas en Unity** que se ejecutan en la PC.
- **Los fragmentos clave explican decisiones finas** (§3.2):
  - el orden de `aplicarOrdenes()`: primero la configuración y después la cerradura;
  - por qué `tomarLecturas()` no mide la distancia durante ese desafío;
  - por qué cada evento se convierte a JSON en el momento (así `tsObjeto` es la hora del evento y no la de la publicación);
  - el límite de 25 ms de `pulseIn`, para que `loop()` no se bloquee.
- **Tres Lambdas con la lógica separada de los clientes de AWS,** así las pruebas usan dobles. La vigilancia ni siquiera importa `boto3`. La skill hace que la solicitud de partida sea idempotente (valor reportado + 1).
- **Permisos mínimos aplicados y revisados con honestidad** (§3.6). Cada rol tiene su tabla de permisos, recursos, motivo y mínimo para producción. El propio grupo señala lo que sobra (`DescribeTable`) y lo que es más amplio de lo necesario (`AWSLambdaBasicExecutionRole`, `CreateLogGroup`).
- **Se exportaron todas las configuraciones:** política de IoT, las dos reglas, las tres políticas de rol, el permiso de invocación, la regla programada, las tablas y el modelo de interacción.

**Observaciones menores**
- Los comandos de banco `abrir` y `cerrar` de la consola serial mueven el servo en cualquier modo. El informe lo declara y explica que solo se usaron para probar el montaje.

### 3.3 Pruebas y validaciones — **4 / 4 (Excelente)**

**Fortalezas**
- **Hubo una sesión de pruebas de 3 h con la caja real**: 15 partidas y 8 cortes de red (44 min sin nube, el 25 % de la sesión). Se registró el puerto serie (8845 líneas), el Shadow, el simulador, DynamoDB y CloudWatch. El reloj de la PC se corrigió contra el NTP del ESP32 (1.68 s de desfase).
- **291 pruebas automáticas**: 89 del firmware, 155 de la skill, 27 de almacenamiento y 20 de vigilancia.
- **Reconocimiento de voz evaluado bien.** 114 frases del modelo sirven como regresión, y además se probaron **20 frases nuevas que no están en el modelo**: 80 % de intents correctos y 70 % con los slots completos. Se analizan las fallas, como los números con unidad que dejan el slot vacío.
- **18 pruebas funcionales** con hora y resultado observado.
- **Todos los RNF se midieron con datos de la sesión:**
  - integridad: 94/94 eventos y 182/182 lecturas, cruzados uno a uno, explicando por qué DynamoDB tiene 18 lecturas más;
  - exactitud del HC-SR04 a 10, 20 y 30 cm;
  - respuesta del Edge: 11–12 ms en las 12 partidas;
  - reconexión: 8 de 8, con dos órdenes pendientes aplicadas en menos de 1 s;
  - **una partida completa jugada sin red**, cuyos 7 eventos se publicaron en orden al volver la red;
  - la alerta de la Nube, a los 18 min 55 s, **sin alertas falsas** en los 6 cortes de menos de 15 min.
- **Los resultados negativos se informan.** RNF-7 queda "Parcial": 12 de 298 ítems tardaron 6.4–7.5 s por arranques en frío de la Lambda, y se explica la causa (9 mensajes juntos después de un corte, cada uno en un contenedor nuevo).
- **Hay un análisis de errores con 11 problemas** (§4.6): el cableado de los pulsadores, la luz ambiente que supera el umbral, lecturas aisladas del HC-SR04 sin causa determinada, un error de concordancia en una respuesta de la skill.

**Observaciones menores**
- **Pocas muestras en dos medidas**: 2 de voz → servo y 1 de la alerta de la Nube. El propio informe lo dice en sus conclusiones.
- **La prueba de varios usuarios (P-16) es "Parcial":** hay dos cuentas vinculadas a la misma caja, pero no se probaron dos cuentas con cajas distintas a la vez.

### 3.4 Resultados, conclusiones y recomendaciones — **4 / 4 (Excelente)**

**Fortalezas**
- **Indicadores del juego calculados con los datos reales de DynamoDB** (§5.1): partidas, tasa de éxito del 80 %, duración por desafío, fallos, pistas y luz ambiente. Son los mismos cálculos del mockup, así que **se demuestra que el modelo de datos entrega la información de los reportes**. De esos datos salen decisiones concretas: la luz no es un desafío en esa sala y la memoria concentra los fallos y las pistas.
- **El costo se calcula con las métricas reales de CloudWatch y los precios de lista** (≈ USD 0.25 al mes sin capa gratuita). Se explica que la vigilancia cuesta lo mismo con 1 o con 50 cajas.
- **Análisis crítico de la decisión Edge / Nube** (§5.4). El Edge responde en 12 ms y con la lógica en la Nube el juego se habría congelado en cada corte. La desventaja del Edge es la calibración, que depende de la sala.
- **Las conclusiones están fundamentadas e incluyen las limitaciones**: pocas muestras, arranques en frío, umbral de luz.
- **Las recomendaciones son técnicas y apuntan a un uso real:** escritura condicional, cola en la NVS, más memoria para la Lambda, una regla de la Nube que ajuste la dificultad según la tasa de éxito, SNS para las alertas, IoT Jobs, solenoide de 12 V con MOSFET y *account linking*.
- Anexos completos: fotos del montaje, configuraciones, matriz de 114 frases, hoja de pruebas en PDF y registros. Los 110 enlaces internos del informe funcionan.

---

## 4. Recomendaciones para próximas entregas

1. **No hacer limpiezas a minutos del cierre.** El commit de las 17:18 borró 30 archivos, incluido el informe de la P3. Si hubiera roto un enlace del informe, el error habría quedado en la entrega.
2. **Aumentar las muestras de voz → servo y de la alerta de la Nube.** Para la alerta, se puede bajar `MINUTOS_SIN_REPORTE` durante la prueba y repetirla varias veces.
3. **Probar dos cuentas de Alexa con cajas distintas a la vez** para cerrar RF8 de punta a punta.
4. **Equilibrar los commits.** Lucía tiene 2 commits frente a 36 de Adrián. Aunque sus aportes son amplios, el historial es la evidencia que se usa en la defensa individual.
5. Aplicar las mejoras que el propio grupo identificó: quitar `DescribeTable`, limitar los logs y subir la memoria de la Lambda de almacenamiento.

---

## 5. Aspectos a tomar en cuenta para la defensa individual

Cada integrante declaró su capa. **En la defensa cada uno debe poder explicar las de los otros:**

- **Santiago** debe poder explicar la Nube: la clave `ts` y el GSI disperso, cómo detecta la vigilancia una caja sin reportar y por qué no escribe en `desired`, y la validación de la Lambda de almacenamiento.
- **Adrián** debe poder explicar el hardware: el divisor de ECHO del HC-SR04, el error de cableado de los pulsadores, por qué la LDR va en el ADC1 y cómo se calibró el umbral de luz.
- **Mateo** debe poder explicar el firmware: `PartidaEnigmas`, el orden de `aplicarOrdenes()`, cómo funciona `ColaEventos` sin conexión y por qué `tsObjeto` se fija al ocurrir el evento.
- **Lucía (2 commits)** debe poder explicar cualquier parte del sistema, en especial la skill (intents, slots, por qué se usa el ID de la resolución de entidades), las pistas progresivas y cómo se calculó cada indicador del panel con DynamoDB.
- **Shadow:** por qué `solicitudPartida` es el valor reportado + 1; qué pasa si un `delta` trae `modo: manual` y `cerradura: abierta` a la vez.
- **Mediciones:** cómo se cruzaron las 182 lecturas y los 94 eventos con DynamoDB; por qué 12 ítems superaron los 5 s; por qué un corte de 16 min no generó alerta.
- **Edge / Nube:** por qué el juego no podría estar en la Nube y qué haría una regla de la Nube que ajuste la dificultad con el histórico.
