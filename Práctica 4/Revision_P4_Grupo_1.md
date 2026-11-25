# Revisión del Informe Técnico — Práctica 4

**Asignatura:** Internet de las Cosas [SIS-234] — 2-2026
**Actividad:** Integración de un objeto inteligente con AWS (IoT Core, IoT Rules, Lambda y DynamoDB) y Alexa, con procesamiento, almacenamiento y lógica de control en el Edge y/o en la Nube
**Repositorio:** https://github.com/Andres004/FourthProject-AWS-IoT
**Informe:** `Informe_P4.md` (el de la P3 se conserva en `Informe.md`)
**Integrantes (según el informe):** Ricardo Andres Andrade Vargas · Dabner Eliezer Orozco Veizaga
**Caso de uso:** SmartLoft, un monoambiente con dos placas. La placa 1 tiene un MQ-2 y un servo SG90 que abre una ventana. La placa 2 tiene 5 LEDs (luces por zona) y un PIR AM312.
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
| Último commit en `main` | 24-Nov 17:44 (UTC-4), commit `8cae29f` |
| Commits posteriores a la fecha límite | Ninguno |
| Commits de la P4 por autor | dahbner (Dabner Orozco): 20 · Andres (Ricardo Andrade): 12 |

- Se evaluó el commit **`8cae29f`**.
- **El repositorio es una copia del de la P3**, con su historial. El informe de la P3 sigue en `Informe.md` y el código de la P3 quedó en el tag `p3-final`, como pide §6.
- **Toda la P4 se hizo en dos días**, el 23 y el 24-Nov (32 commits), igual que en la P3.
- **Esta vez el trabajo está mejor repartido.** Andres hizo las tres Lambdas, la skill, la exportación de AWS y los mockups. Dabner hizo la refactorización del firmware en dos placas, la lógica del Edge, las herramientas de prueba y casi todas las pruebas. Los dos escribieron el informe.
- **Hubo otra limpieza de último minuto.** A las 17:39 un commit borró el informe de la P3 y movió sus evidencias, y a las 17:44 se revirtió. El estado final es correcto, pero es lo mismo que se observó en la P3.
- No se encontraron certificados, claves privadas, credenciales WiFi ni *access keys* en los archivos ni en el historial. Solo se publican las plantillas `secrets_vent.example.h` y `secrets_lights.example.h`.
- **El endpoint de AWS IoT aparece en tres logs de evidencia** (`A05_con_aws_vent_ESP32.log`, `A09_vent_ESP32.log` y `A09_lights_ESP32.log`), en las líneas `DNS Failed for …-ats.iot.us-east-2.amazonaws.com`. El endpoint no es una credencial y la consigna no exige ocultarlo. Pero el informe dice que el endpoint "no aparece en el código ni en los logs publicados" (§3.6) y la prueba B03 da "0 secretos". B03 se ejecutó a las 07:35, antes de que se subieran esos logs (14:09 y 15:19).

---

## 3. Observaciones por criterio

### 3.1 Requerimientos, análisis y diseño — **4 / 4 (Excelente)**

**Fortalezas**
- **La ampliación del caso de uso está bien justificada** (§1.2). La puerta de la P3 se elimina porque "no tenía ninguna variable que justificara lógica automática ni histórico". El MQ-2 aporta esa variable. Se explica por qué se usan dos placas: la regla de seguridad (gas → ventana) no depende de la placa de luces ni de Internet. La tabla de §1.3 justifica cada componente y por qué el ultrasónico no se usa. También aclara que es un prototipo y no reemplaza a un detector de gas certificado.
- **El índice del MQ-2 se presenta con honestidad.** El informe no da ppm. Usa un índice relativo `gas_pct`, explica por qué basta para decidir y lo calibra con datos: 24 h de precalentamiento, 720 muestras en aire limpio y 11 ciclos con gas.
- **Requerimientos completos y trazables.** RF1–RF15 tienen un criterio observable. Los 12 RNF tienen un valor declarado, cómo se mide y qué prueba los verifica. Los tiempos de respuesta del Edge y de la Nube se declaran por separado, y cada uno se mide con un solo reloj. La matriz de trazabilidad (§1.6) une requisito → diseño → código → prueba.
- **Todos los diagramas que pide §4.2:**
  - bloques de las dos placas;
  - arquitectura con las dos reglas, las tres Lambdas y las dos tablas;
  - esquemáticos en SVG con el cálculo del divisor del MQ-2 y del filtro de 265 Hz;
  - clases del firmware y de las Lambdas;
  - seis diagramas de secuencia: consulta, comando, almacenamiento, C1, E1 y operación sin conexión;
  - diagrama de estados de los modos.
- **La ubicación de cada regla está justificada** (§2.6). E1–E3 van en el Edge (respuesta inmediata, sin Internet, solo datos locales). C1 va en la Nube porque necesita el histórico. También se dice qué se descartó y por qué; por ejemplo, encender luces durante una fuga de gas.
- **La convivencia entre la voz y la lógica automática está bien pensada.** Hay modos `auto` y `manual`, y no se puede cerrar la ventana mientras haya alarma. La skill responde con una explicación, y la placa vuelve a aplicar las mismas reglas. Así, ni un `desired` escrito a mano puede saltárselas.
- **Modelo de DynamoDB a partir de los patrones de acceso** (§2.9). La tabla `smartloft-data` usa `thingName` + `timestamp`. El índice `event-index` es **disperso** y solo contiene eventos, así C1 no recorre los heartbeats. El TTL es de 30 días para lecturas y de 365 para eventos. La tabla P1–P4 indica qué consulta usa cada mockup y cada Lambda.
- **Reglas de AWS IoT bien diseñadas** (§2.10). La regla de control filtra por **evento** (`gas_alarm_on`) y no por estado, así se dispara una vez por alarma. Una tabla explica cómo se evita cada bucle posible. También se resuelve la **carrera** entre las dos reglas: la alarma actual se excluye del conteo por su par (`seq`, `deviceTs`).
- **Cuatro mockups de reportes** (en HTML y PNG). Cada elemento indica la consulta de DynamoDB que lo alimenta y la decisión que apoya.

**Observaciones menores (no bajan el nivel)**
- La detección de placas que dejaron de reportar (la Lambda programada que sugiere la consigna) se descartó por tiempo. Hoy la skill solo lo advierte cuando el usuario pregunta.

### 3.2 Desarrollo e implementación — **4 / 4 (Excelente)**

**Fortalezas**
- **La arquitectura del firmware de la P3 escaló sin rediseño.** El código común pasó a la librería `lib/SmartObjectCore/`, y cada placa es una lista de componentes `DeviceComponent`. La placa 1 tiene `GasSensor`, `WindowActuator`, `VentilationController`, `SettingsStore` y `GasIndicatorLed`. La placa 2 tiene `ZoneLight` (×5) y `PresenceSensor`.
- **Tres Lambdas, cada una con una responsabilidad:**
  - **datos:** `ReportValidator`, `ItemBuilder` y `DataRecorder`;
  - **control:** `AlarmCounter` y `ShadowWriter`; la configuración de C1 está en variables de entorno;
  - **skill:** amplía la de la P3 con luces, ventana, modo, umbrales y dos *Things* por usuario.
- **Detalles bien resueltos:**
  - una cola de eventos por prioridad (`ReportQueue`), para no perder `mode_changed` cuando E1 actúa en el mismo segundo (D-01);
  - borrar solo las claves de `desired` que la placa consumió;
  - escribir en la NVS solo si el valor cambió;
  - un timeout de 15 s en las Lambdas de las reglas, justificado por un arranque en frío de 3.1 s.
- **Configuración de AWS y Alexa documentada** (§3.4–3.6). Hay una tabla de permisos asignados frente a mínimos, con el riesgo de cada uno, y se explica por qué C1 va en una Lambda aparte (si fallara, solo podría cambiar el modo). La carpeta `aws/` exporta las reglas, las tablas, las políticas usadas y mínimas, los permisos de invocación y el modelo de la skill.
- **Fragmentos clave explicados con enlaces a las líneas del código** (§3.8), sin copiar el código completo en el informe.

**Observaciones menores**
- **Las políticas mínimas siguen sin aplicarse.** La política de IoT sigue siendo `Allow * *`, y ahora el rol de las Lambdas tiene `PowerUserAccess`. Está documentado y la consigna lo acepta, pero es la misma observación de la P3. Esta vez la separación en tres Lambdas facilitaba aplicar los permisos mínimos.
- **La conexión MQTT sigue siendo sincrónica**, aunque en la P3 se recomendó cambiarla. Ahora el problema afecta a la lógica de seguridad: sin Internet, cada intento de conexión bloquea el bucle unos 7 s y el gas queda sin muestrear hasta 10.8 s (D-08). Está medido y reconocido, pero no se corrigió.
- Los comentarios del código citan una "technical guide" y una "guide V5" que no están en el repositorio.

### 3.3 Pruebas y validaciones — **4 / 4 (Excelente)**

**Fortalezas**
- **Plan completo** con 12 pruebas físicas (A01–A12) y 4 automáticas (B01–B04). Cada una tiene un responsable, un reloj de medición y una carpeta de evidencias con su `README.md`.
- **Se probaron las frases de la skill y la vinculación:** vinculación 10/10, luces 11/11, gas y ventana 6/6, modo y umbrales 7/7 (incluidos dos umbrales inválidos rechazados) y convivencia 7/7.
- **Se verificaron con números los RNF nuevos de la P4:**
  - **integridad del almacenamiento** de 100 % (96/96 y 80/80) en 66 min, contada por `seq`;
  - **latencia** de mediana 325 ms y máx. 655 ms;
  - **descarte** de 5/5 reportes inválidos, con 4 motivos distintos;
  - **respuesta del Edge** de 410–411 ms en 27 ciclos con gas real;
  - **operación sin conexión**: E1 funcionó sin Internet y las órdenes de voz encoladas se aplicaron al reconectar;
  - **costo** a partir del conteo real de A08. El cálculo muestra que el primer límite que se alcanzaría es la cuota gratuita de reglas (92 %), no el costo.
- **Las pruebas encontraron defectos** (D-01 a D-08) y se documentan los resultados negativos: el primer intento de A05 y las primeras tandas de A12.

**Observaciones menores**
- **La respuesta de la Nube (C1) tiene solo dos mediciones** (591 y 3959 ms). El propio criterio del grupo pide al menos 10. El informe lo reconoce, y la diferencia se atribuye a un arranque en frío que no se verificó en CloudWatch.
- **El segundo usuario de A01 se probó con *Things* sin hardware** (`smartloft-518306-*`) y no con otra cuenta de Alexa. Es la misma observación de la P3.
- B03 no se volvió a ejecutar después de subir los últimos logs (ver §2).

### 3.4 Resultados, conclusiones y recomendaciones — **4 / 4 (Excelente)**

**Fortalezas**
- **Tabla de RNF con valor declarado y medido** (§5.1) y **datos obtenidos de DynamoDB** (§5.3): ítems por tipo y por origen (`edge` 43, `voice` 24, `cloud` 1…) y mensajes por hora con y sin actividad.
- **Análisis crítico de la decisión Edge / Nube** (§5.4). La Nube solo agrega unos 0.2 s; la diferencia está en la **disponibilidad**, no en la velocidad. El cuello de botella es la química del sensor (1–3 s), no el software. Y la regla del Edge no depende de Internet, pero sí del bucle (D-08).
- **Las conclusiones se apoyan en las mediciones**: "filtrar por evento y no por estado evita bucles y costo" y "un índice relativo bien calibrado basta para decidir".
- **Cada recomendación está ligada a la prueba que la motiva**: buffer de eventos sin conexión, Lambda programada, aviso al usuario cuando la Nube cambia el modo, MQTT no bloqueante, ADC externo. Incluye extensiones hacia un uso real, como una válvula de corte y un detector certificado.
- Anexos completos e indexados. Los 142 enlaces internos del informe funcionan.

**Observaciones menores**
- La ventana de la maqueta no se montó a tiempo. Por eso no se declara la exactitud angular del servo, y `servo_angle` informa el ángulo ordenado, no el medido.

---

## 4. Recomendaciones para próximas entregas

1. **Pasar la conexión MQTT a una tarea aparte o a un cliente no bloqueante.** Ya se recomendó en la P3. En la P4 el bloqueo afecta a la lógica de seguridad: sin Internet, la alarma de gas puede demorarse hasta 11 s.
2. **Aplicar las políticas mínimas que ya están escritas** (`aws/iot-policy.json` y `aws/lambda-*-policy.json`) y repetir las pruebas. Separar el sistema en tres Lambdas no protege nada si las tres comparten `PowerUserAccess`.
3. **Volver a ejecutar las herramientas de verificación después del último cambio.** B03 se corrió antes de subir logs que contienen el endpoint. El commit de las 17:39 (revertido a las 17:44) repitió el riesgo de la P3.
4. **Medir la respuesta de la Nube al menos 10 veces.** Se puede bajar `GAS_EVENTS_LIMIT` o la ventana de C1 con las variables de entorno para repetir la prueba, y verificar en CloudWatch si hubo arranque en frío.
5. **Distribuir el proyecto en el tiempo.** Por segunda vez, todo se hizo en las 48 horas previas a la entrega.

---

## 5. Aspectos a tomar en cuenta para la defensa individual

Esta vez cada integrante tiene una parte técnica propia: Andres la Nube (Lambdas, skill, AWS y mockups) y Dabner el firmware y las pruebas. **En la defensa cada uno debe dominar la parte del otro:**

- **Dabner** debe poder explicar la Nube:
  - cómo C1 cuenta las alarmas con `event-index` y por qué ese índice es disperso;
  - cómo se resuelve la carrera entre las dos reglas;
  - por qué la regla de control filtra por `event` y no por `gas_alarm`;
  - qué permisos mínimos necesita cada Lambda.
- **Andres** debe poder explicar el firmware:
  - la histéresis de E1 y por qué se usa el promedio de 1 s;
  - `ReportQueue` y el defecto D-01;
  - por qué la placa borra solo `window` y `cmd_origin` de `desired`;
  - el defecto D-08 y cómo se corregiría.
- **Shadow:** qué pasa con un `desired.window` en modo `auto`, qué hace la placa al reconectarse (`/get`) y cómo se evita que la Lambda de control se dispare a sí misma.
- **DynamoDB:** por qué `thingName` + `timestamp` no se repite, por qué el TTL es distinto para lecturas y eventos, y qué consulta alimenta cada mockup.
- **Edge / Nube:** por qué E1 no podría estar en la Nube y C1 no podría estar en la placa.
- **Circuito:** el cálculo del divisor 10k/15k del MQ-2, por qué se usa el ADC1 (GPIO34) y no el ADC2, el capacitor de 1000 µF del servo y por qué el aire limpio queda en el piso no lineal del ADC.
- **Costo:** por qué la cuota de reglas disparadas se agota antes que las demás y qué pasaría con una tercera placa.
