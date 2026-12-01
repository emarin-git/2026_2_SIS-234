# Revisión del Informe Técnico — Práctica 2 (Entrega de recuperación)

**Asignatura:** Internet de las Cosas [SIS-234] — 2-2026
**Actividad:** Integración de Objetos Inteligentes con TCP/IP
**Repositorio:** https://github.com/LuEscobarG/Practica2-IoT
**Informe:** `informe.md`
**Integrantes (según el informe):** Mateo Rojas Campos · Lucia Escobar Galaburda
**Fecha límite original:** martes 13-Oct-2026
**Tipo de entrega:** **Recuperación del entregable** (nueva presentación, posterior a la fecha límite)
**Componente evaluado:** Informe Técnico (1/3 de la nota). La Demo y la Defensa Individual se califican por separado.

> **Nota sobre esta revisión:** el grupo no tenía una entrega evaluada a la fecha límite del 13-Oct (el primer commit del repositorio es del 12-Nov). Esta revisión califica la **nueva presentación**, según el estado del repositorio al 19-Nov-2026 (commit `3ea586a`), con la misma rúbrica de la consigna (§5.2). Si se aplica alguna penalización o tope por tratarse de una recuperación, la decide el docente y no está incluida en el puntaje de abajo.

---

## 1. Resumen de la calificación

| Criterio | Puntaje |
|---|:---:|
| Requerimientos, análisis y diseño | **3** / 4 |
| Desarrollo e implementación (código y documentación) | **3** / 4 |
| Pruebas y validaciones | **2** / 4 |
| Resultados, conclusiones y recomendaciones | **2** / 4 |
| **Total** | **10 / 16** |
| **Nota del componente** = (10 / 16) × 100 | **62,5** |

---

## 2. Estado del repositorio en la entrega de recuperación

| Commit | Fecha (UTC-4) | Autor | Contenido |
|---|---|---|---|
| `5476143` | 12-Nov 14:46 | LuEscobarG | Proyecto completo en un solo commit: firmware, servidor, pruebas, documentación e informe (78 archivos, ~4500 líneas) |
| `0506c79` | 12-Nov 15:46 | LuEscobarG | Elimina `firmware/include/Config.example.h` |
| `ef753ac` | 19-Nov 09:28 | LuEscobarG | Reescritura del informe (~1000 líneas), registro TCP real, métricas y salidas de pruebas |
| `3ea586a` | 19-Nov 09:51 | LuEscobarG | Video de demostración y ajustes de documentación |

- Se evaluó el commit **`3ea586a`**.
- **Los 4 commits son de LuEscobarG.** No hay ningún commit de Mateo Rojas, ni ramas ni *pull requests*. La consigna (§6) pide que cada integrante haga commits con su propia cuenta.
- Todo el código entró en **un único commit inicial** de ~4500 líneas, así que el historial no muestra cómo se desarrolló el proyecto.
- El propio informe aclara que "los resultados de noviembre son posteriores al plazo original". Es correcto declararlo.

---

## 3. Observaciones por criterio

### 3.1 Requerimientos, análisis y diseño — **3 / 4 (Satisfactorio)**

**Fortalezas**
- RF01–RF05 con criterio de verificación y RNF01–RNF05 con valor objetivo y método. Hay una **matriz de trazabilidad** (§1.4) que une requisito → código → prueba → evidencia.
- Rangos contiguos y sin solapamiento (`(0,20)`, `[20,40]`, `(40,+∞)`), con las fronteras asignadas de forma explícita y un comportamiento distinto en cada uno (rojo a 4 Hz, amarillo fijo, azul fijo). La lectura inválida tiene su propio tratamiento (todo apagado).
- Diagramas de arquitectura, de clases y de secuencia (Mermaid). El de secuencia incluye el registro, el ciclo `POST` → `SET` → `APPLIED`, la lectura inválida y la pérdida de comunicación.
- **Protocolo de aplicación completo** (§2.7): codificación ASCII, delimitación por `LF`, tamaño máximo (256 bytes), reconstrucción de fragmentos, mensajes con ejemplos (`REGISTER`, `OK`, `POST`, `SET`, `APPLIED`, `PING`/`PONG`, `ERROR`), códigos de error y política de falla segura. Incluye la relación con las capas del modelo TCP/IP.

**Por qué no llega a 4**
- **Los diagramas de circuito no están en el informe** y **no corresponden al montaje real.** Los SVG de `docs/diagramas/` y la guía de montaje muestran un divisor de ECHO (1 kΩ / 2 kΩ), pero el informe (§2.3) dice que en el prototipo **ECHO se conectó directamente a GPIO 18, sin divisor**: el ESP32 recibe 5 V en una entrada de 3,3 V. El mismo informe y `PENDIENTES_ENTREGA.md` lo dejan como "por verificar".
- **Los valores de las resistencias de los LEDs "quedan por confirmar"** (§2.4), y la posición de la resistencia en el esquema (antes del ánodo) no coincide con la del montaje descrito (después del cátodo). Un diseño de nivel 4 debe describir el circuito que se construyó.
- Hay restos de versiones anteriores que confunden: el LED azul se controla con el identificador `greenLed` "por compatibilidad".

### 3.2 Desarrollo e implementación — **3 / 4 (Satisfactorio)**

**Fortalezas**
- **Código modular y orientado a objetos:** `UltrasonicSensor` (con `Measurement` para distinguir lecturas válidas de inválidas), `LedController`, `WifiConnection`, `TcpConnection` y `ProtocolCodec` en bibliotecas compartidas por los dos firmwares. En el servidor: `TcpServer`, `ClientSession`, `DeviceRegistry`, `ControlService` y `DistanceClassifier`, con la clasificación separada de los sockets.
- Constantes con nombre en `Config.h` (pines, `SAMPLE_MS`, *timeouts*). El parpadeo usa `millis()`, sin `delay()`. Los envíos TCP son no bloqueantes y el DNS se resuelve en una tarea aparte.
- Servidor robusto: un rol activo por tipo (`ROLE_IN_USE`), plazo de registro, *heartbeat*, apagado por datos vencidos y *watchdog*.
- El informe explica la estructura del código **con enlaces** a los archivos, como pide la consigna.

**Por qué no llega a 4**
- **El proyecto no compila en un clon limpio del repositorio.** El commit `0506c79` borró `Config.example.h`, pero `Config.h` lo incluye cuando no existe `Config.local.h` (que, correctamente, está en `.gitignore`). Alguien que clone el repositorio no tiene la plantilla para configurar la red.
- **Documentación del código escasa:** los `.cpp` del firmware tienen entre 0 y 1 comentario cada uno (`ProtocolCodec.cpp`, `WifiConnection.cpp`, `UltrasonicSensor.cpp` y `sensor/main.cpp`, ninguno), y `tcp_server.py` casi no tiene *docstrings*.
- El propio informe indica que **"hay cambios sin commit"** en lo que se probó (§4.2): la versión del código que se ejecutó en las placas no se puede identificar con exactitud en el repositorio.

### 3.3 Pruebas y validaciones — **2 / 4 (Satisfactorio con recomendaciones)**

**Lo que hay**
- **Pruebas automatizadas con salida guardada:** 32 pruebas Python (clasificación, fronteras 19,99/20/20,01/39,99/40/40,01, fragmentación, roles duplicados, reconexión, *heartbeat*) y 34 casos de contrato compartidos con C++.
- **Una integración real con las dos placas** (19-Nov), con un registro JSONL de 195 eventos: 99 mediciones en 24,5 s, 89 válidas y 10 inválidas, los tres rangos presentes y **90 de 90 `SET` confirmados con `APPLIED`** de la misma secuencia. También un video de demostración.
- Una tabla de incidencias (§4.4) con causa, acción y límite de la conclusión.
- Un plan de pruebas detallado (PF01–PF12) con procedimientos y criterios para cada RNF.

**Por qué baja a 2**
- **No se verificó ningún RNF físico.** El propio informe los declara "no verificados":
  - RNF01 (estabilidad ≥ 10 min): el único registro dura **27 s**.
  - RNF02 (exactitud ≤ 3 cm): **no hay ninguna medición con cinta métrica**.
  - RNF03 (respuesta ≤ 1 s): no se midió.
  - RNF04 (≥ 2 lecturas/s): los 4,0 Hz se calcularon en el servidor durante 24 s; no es la captura de 60 s que el mismo plan exige.
- **PF04 a PF12 están "pendientes"**: corte de WiFi, reinicio del actuador y del servidor, exactitud, muestreo, respuesta y estabilidad.
- El 10 % de lecturas inválidas no se investigó. Con ECHO conectado directo a 5 V, es una pregunta que el análisis de errores debía responder.

### 3.4 Resultados, conclusiones y recomendaciones — **2 / 4 (Satisfactorio con recomendaciones)**

**Lo que hay**
- Tabla de resultados frente a requisitos (§5.1) con valor declarado, resultado y estado. Los datos que hay están bien calculados y respaldados por archivos (JSONL, métricas con SHA-256).
- **Honestidad en el reporte:** no se declara cumplido nada que no se midió, y se acotan bien los alcances (por ejemplo, que la red del iPhone es una LAN y no demuestra comunicación entre redes distintas).
- Conclusiones coherentes con lo que se probó, y anexos pertinentes.

**Por qué baja a 2**
- **Resultados limitados:** 4 de los 5 RNF quedan "no verificados" o con "evidencia parcial". La conclusión 4 lo dice: "No se ha demostrado todavía el cumplimiento numérico de RNF01, RNF02, RNF03 y RNF04".
- **Las recomendaciones son, en su mayoría, tareas pendientes de esta misma práctica** ("ejecutar las mediciones del plan", "verificar la adaptación de ECHO", "medir la frecuencia de parpadeo"), no mejoras técnicas a futuro.
- El informe tiene **texto dirigido al evaluador o propio de un borrador**, que no debería estar en un informe técnico: "No se asigna una calificación estimada al informe", "La revisión de Git local muestra nombre LuEscobarG configurado…", y `PENDIENTES_ENTREGA.md` habla de "observaciones de otra práctica". La redacción, muy cargada de salvedades ("no acredita", "no debe interpretarse", "sin atribuir"), dificulta la lectura.

---

## 4. Recomendaciones

1. **Corregir el circuito antes de seguir usando la placa:** poner el divisor de ECHO (o un adaptador de nivel) y medir la tensión en GPIO 18. Actualizar el informe para que el esquema, la descripción y las fotos del montaje coincidan, con los valores reales de las resistencias.
2. **Ejecutar las mediciones físicas que ya están planificadas** (PF08–PF11): exactitud con cinta métrica, 60 s de muestreo, respuesta con video y 15 min de estabilidad. Guardar los datos crudos en `docs/evidencias/`.
3. **Restaurar `Config.example.h`** para que el proyecto compile en un clon limpio, y hacer commit de todo lo que se probó.
4. **Comentar el código del firmware**, sobre todo `ProtocolCodec`, `TcpConnection` y la conversión del eco en `UltrasonicSensor`.
5. **Trabajar con commits de ambos integrantes**, en commits pequeños y con ramas, y no en un único commit con todo el proyecto.
6. Quitar del informe las notas dirigidas al evaluador y las listas de pendientes. Redactar con afirmaciones directas sobre lo que se hizo.

---

## 5. Aspectos a tomar en cuenta para la defensa individual

- **Aporte individual:** **todos los commits son de Lucia Escobar.** Mateo Rojas no aparece en el historial, así que **debe demostrar en la defensa que puede explicar y modificar** el firmware, el servidor y el protocolo. Lucia también debe poder explicar cualquier parte sin leer.
- **Circuito:** por qué el HC-SR04 necesita un divisor en ECHO, cómo se calcula (5 V × 2/3 ≈ 3,33 V) y qué riesgo tiene conectarlo directo como en el prototipo. Qué resistencias se usaron en los LEDs y cómo se calcula la corriente.
- **Protocolo:** por qué hace falta delimitar con `LF` en TCP, cómo `LineBuffer` maneja fragmentos y mensajes agrupados, para qué sirven `seq` y `APPLIED`, y por qué `APPLIED` no mide el tiempo extremo a extremo.
- **Servidor:** cómo se manejan varias conexiones, qué hace `DeviceRegistry` con un segundo cliente del mismo rol y cuándo se ordena el apagado por datos vencidos.
- **Firmware:** cómo funciona el parpadeo con `millis()` sin `delay()`, qué pasa en el bucle del sensor mientras `connect()` espera hasta 3 s, y por qué el DNS se resuelve en otra tarea.
- **Pruebas:** cómo se calcularon los 4,004 Hz y por qué no bastan para RNF04; qué explica las 10 lecturas inválidas.
