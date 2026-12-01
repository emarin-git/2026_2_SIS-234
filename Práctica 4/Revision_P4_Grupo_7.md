# Revisión del Informe Técnico — Práctica 4

**Asignatura:** Internet de las Cosas [SIS-234] — 2-2026
**Actividad:** Integración de un objeto inteligente con AWS (IoT Core, IoT Rules, Lambda y DynamoDB) y Alexa, con procesamiento, almacenamiento y lógica de control en el Edge y/o en la Nube
**Repositorio:** https://github.com/feliLuis/practica4PuertaInteligente
**Informe:** `Informe-Final-Practica-4-Grupo-7.md` (en la raíz; hay otra versión en `documentacion/`)
**Integrantes (según el informe):** Jesús Ariel Mamani Gutiérrez · Leonardo Koller Mejía · Luis Felipe Velasco López
**Caso de uso:** puerta inteligente con dos ESP32 unidos por ESP-NOW. El nodo de sensores lee un contacto Reed y un lector RFID RC522. El nodo de control autoriza las tarjetas, hace el autocierre, mueve un servo SG90 y publica en AWS IoT Core.
**Fecha límite:** martes 24-Nov-2026, 17:45. **Por excepción, se aceptó la entrega del lunes 01-Dic-2026** (ver §2).
**Componente evaluado:** Informe Técnico (1/3 de la nota). La Demo y la Defensa Individual se califican por separado.

---

## 1. Resumen de la calificación

| Criterio | Puntaje |
|---|:---:|
| Requerimientos, análisis y diseño | **3** / 4 |
| Desarrollo e implementación (código y documentación) | **2** / 4 |
| Pruebas y validaciones | **2** / 4 |
| Resultados, conclusiones y recomendaciones | **3** / 4 |
| **Total** | **10 / 16** |
| **Nota del componente** = (10 / 16) × 100 | **62.5** |

---

## 2. Estado del repositorio en la fecha de entrega

| Dato | Valor |
|---|---|
| Último commit en `main` | 01-Dic 17:43 (UTC-4), commit `17115d3` |
| Commits posteriores al 24-Nov 17:45 | 6, entre ellos `21fd9e9` del 01-Dic, con 107 archivos y +9646 / −760 líneas |
| Commits de la P4 por autor (sin *merges*) | Jesús Ariel Mamani: 13 · Luis Felipe Velasco: 5 (+1 inicial) · Leonardo Koller: 3 |

- **Excepción con la fecha límite.** El grupo no entregó el enlace en plazo. Por decisión del docente se revisó el estado del repositorio al **01-Dic 17:43**, commit **`17115d3`**. Las demás condiciones de la consigna se aplicaron igual que a los otros grupos.
- **Es un repositorio nuevo.** El de la P3 era `JesusxAriel/Practica3_Alexa_Aws_ESP32`.
- **El trabajo se concentró en el último momento:**
  - hasta el 24-Nov, salvo un commit de configuración del 23-Nov, todo se hizo el mismo día de la entrega (PR #1 a #8);
  - después, todo se subió en **un solo commit** el 01-Dic (`21fd9e9`), un minuto antes de renombrar el informe, subido desde la web como `Informe-Final-Practica-4-Grupo-7 (1).md`;
  - ese commit tiene la versión final del firmware, las Lambdas, las pruebas y la documentación, así que **el historial no muestra cómo se llegó a esa versión ni quién hizo cada parte**.
- **El aporte está desequilibrado:**
  - Jesús Ariel Mamani: unas 16 000 líneas agregadas;
  - Leonardo Koller: 3 commits, con el control del servo y ESP-NOW;
  - Luis Felipe Velasco: unas 1650 líneas, casi todas evidencias (fotos, capturas y videos) y el script de pruebas.
- **El repositorio está duplicado.** Conviven dos versiones de casi todo:
  - `firmware/` y `programas_embebidos/`;
  - `tests/` y `pruebas/`;
  - `shared/Protocol` y `compartido/Protocolo`;
  - `aws/config` y `aws/configuracion`;
  - dos Lambdas de almacenamiento (`chapa-almacenar-evento` y `chapa-almacenar-eventos`);
  - dos versiones de la Lambda de Alexa;
  - dos informes y dos documentos de mockups.

  Hay que leer el informe para saber cuál es la versión vigente.
- **Hay rastros de texto generado sin revisar en los documentos que acompañan al informe.** `documentacion/` incluye un "plan de cierre", una "guía de AWS en solo lectura" y una "auditoría del Device Shadow" escritos como instrucciones para quien opera la cuenta ("tras autorización", "Mantener el SG90 desconectado", "Bloqueo de evidencia"). El informe de la raíz quitó esos avisos (ver §3.2), pero los documentos siguen en el repositorio y se enlazan desde el anexo.
- No se encontraron certificados, claves privadas, contraseñas WiFi ni *access keys* en los archivos ni en el historial. El `.gitignore` es completo y solo se publican plantillas. Algunas capturas muestran el ID de la cuenta de AWS, que no es una credencial.

---

## 3. Observaciones por criterio

### 3.1 Requerimientos, análisis y diseño — **3 / 4 (Satisfactorio)**

**Fortalezas**
- **El caso de uso es real y su alcance está bien delimitado** (§1.1). El informe dice lo que el prototipo no hace: no confirma el pestillo, los UID se pueden clonar y ESP-NOW va sin cifrado. La tabla de evolución P3 → P4 (§1.2) justifica cada cambio.
- **Los componentes están justificados,** incluida la decisión de usar dos ESP32: así el WiFi y el MQTT no interrumpen la lectura de los sensores, y las reglas de seguridad quedan en el nodo que mueve el actuador.
- **Están casi todos los diagramas de §4.2:**
  - bloques y arquitectura;
  - clases del firmware de los dos nodos, del protocolo compartido y de las Lambdas;
  - **ocho diagramas de secuencia**, incluidos el almacenamiento, el autocierre en el Edge y la pérdida del enlace entre las placas;
  - dos diagramas de estados (modos y autocierre).
- **La lógica del Edge está bien pensada.** El autocierre pide al nodo de sensores el estado del Reed, correlaciona la respuesta por sesión y secuencia, y solo bloquea si la puerta está cerrada y la respuesta llega en menos de 750 ms. La ubicación de cada regla está justificada (§2.6).
- **La convivencia de la voz con la lógica automática está resuelta.** La orden de voz entra por el mismo `ControladorCerradura` que la tarjeta, así que el modo `bloqueado` la rechaza. Además, la orden tiene vencimiento (`venceEn`).
- **El modelo de DynamoDB es correcto.** La clave `nombreObjeto` + `claveEvento` (`<ISO con ms>#<32 hex>`) se acompaña de la escritura condicional para deduplicar, el TTL de 30 días y seis patrones de acceso con su consulta. El informe explica por qué no se necesita una Lambda de lógica en la Nube.

**Observaciones (bajan el nivel)**
- **La skill está atada a un solo *Thing* y, opcionalmente, a un solo usuario.** La Lambda solo acepta el *Thing* de la variable `NOMBRE_OBJETO` y puede rechazar a cualquier usuario que no sea `ALEXA_USUARIO_AUTORIZADO`. El modelo de interacción **no tiene un intent para vincular**: `vincular_usuario()` existe en el código, pero ninguna frase llega a esa función. El vínculo se cargó a mano en la tabla. Por eso RF7 y RF9 de la P3, que la P4 mantiene, quedan "Parciales". El propio informe lo declara.
- **RF5 y RF14 están incompletos por diseño.** Por voz solo se puede abrir la puerta: no se puede cerrar ni cambiar el modo o el tiempo de autocierre. RF14 pide expresamente que el modo y los parámetros se puedan **modificar** por voz.
- **El circuito es un diagrama de flujo Mermaid con los pines,** no un esquema eléctrico. No se ve, por ejemplo, el regulador de 5 V del servo.
- **Los mockups son dos tablas de texto con valores ficticios** (`documentacion/bocetos-reportes.md`). Sirven para el diseño, pero son los más simples del curso. Además, el enlace desde el informe no funciona (ver §3.2).

### 3.2 Desarrollo e implementación — **2 / 4 (Satisfactorio con recomendaciones)**

**Fortalezas**
- **El firmware es modular y está bien pensado:**
  - `SensorPuerta` filtra el Reed (100 ms de estabilidad y 3 s de vigencia);
  - `Protocolo` define una trama de 34 bytes validada;
  - `CanalConfiable` agrega sesiones, ACK y reintentos, con una cola FIFO de un solo envío en vuelo;
  - `TelemetriaAWS` corre en una tarea de FreeRTOS aparte, con una cola de 24 eventos.

  En §4.4 se explica bien un defecto que encontraron y corrigieron: con varios envíos pendientes, un latido posterior podía "adelantar" una apertura perdida y borrarla del historial.
- **La Lambda de almacenamiento valida tipos, enumeraciones y coherencia** y escribe con `attribute_not_exists`. Distingue un mensaje inválido (se descarta) de un error transitorio (se propaga para que se reintente).
- **La Lambda de Alexa no inventa estados.** Solo usa una instantánea del Shadow con menos de 60 s y nunca interpreta una puerta cerrada como un cerrojo bloqueado.
- **Los secretos están bien protegidos,** con plantillas `*.ejemplo.h` y un `.gitignore` completo.

**Observaciones (bajan el nivel)**
- **Ningún enlace del informe entregado funciona: 0 de 43.** El informe está en la raíz, pero sus enlaces empiezan con `../` (se copió desde `documentacion/` sin ajustar las rutas). Eso deja sin funcionar las 22 figuras, los enlaces al código, la regla, el modelo de la skill, los mockups y el anexo. Además:
  - **10 de las imágenes citadas no existen** en `evidencias/`: `shadow2.png`, `tablasDynamo.png`, `politicalOT.png`, `reglas.png`, `lambdaLista.png`, `alexaIntenciones.png`, `roles.png`, `tablaHistorialChapa.png`, `tablaVincularAlexa.png` y `alexaEndPoint.png`;
  - `CONTRATO_DATOS.md` y `LEEME.md`, que el informe cita varias veces, **no están en el repositorio**.
- **La configuración que describe el informe no coincide con la que muestran las evidencias.**

  | Recurso | Informe | Evidencias y `desplegado-sanitizado.json` |
  |---|---|---|
  | Regla | `ReglaEventosChapa`, proyección explícita, tema `chapa/chapa-inteligente-01/eventos` | `ChapaEventosRule`, `SELECT topic(2) AS thingName, timestamp() AS ts, *` sobre `chapa/+/events` |
  | Tabla de histórico | `HistorialChapa` (`nombreObjeto`, `claveEvento`) | `ChapaHistory` (`thingName`, `eventKey`) |
  | Política IoT | `PoliticaChapaInteligente` v3, con `Subscribe` sobre el `delta` | `chapa-inteligente-01-policy` v1 y v2, solo `Connect` y `Publish` |
  | Roles de las Lambdas | `RolSkillAlexaChapa` con permisos sobre el ARN exacto | Las **dos** Lambdas con `PowerUserRole` (`NotAction` `iam:*` sobre `*`) |
  | Shadow | `estadoPuerta`, `estadoCerrojo`, `desired.orden` | `puerta`, `cerradura`, `modo`, `autocierre_s`, con un `delta` de `cerradura` y `modo` sin aplicar |

  La versión de `documentacion/` lo explica: *"Refactorización lingüística local del 27/11/2026: los nombres del código y del contrato se actualizaron **sin desplegar recursos ni repetir las mediciones** de este informe"*. **El informe de la raíz quitó ese aviso** y presenta los nombres nuevos y los permisos mínimos como si fueran lo desplegado. PV-01 y PV-02 (28/11) y la política v3 (27/11) se apoyan justamente en las capturas que faltan. Con lo entregado, no se puede verificar que el sistema descrito sea el que funcionó.
- **No se aplicó el mínimo privilegio, y el informe tampoco lo documenta así.** La consigna (§3.3) acepta permisos amplios si se documenta qué se asignó y por qué. El informe hace lo contrario: describe permisos mínimos que la exportación no respalda. Para el rol de almacenamiento solo dice "los que se ven en la Figura 12", y esa figura no existe.
- **Las configuraciones exportadas son "propuestas"** (`*.propuesta.json`, generadas a partir de una plantilla) y no una exportación de lo desplegado. La única exportación real (`desplegado-sanitizado.json`) corresponde a la versión anterior.
- **El código está duplicado** (ver §2), y la rama `demo_integral_banco` es la única que consume el `delta`. El firmware principal (`esp32dev`) no recibe órdenes de voz.

### 3.3 Pruebas y validaciones — **2 / 4 (Satisfactorio con recomendaciones)**

**Fortalezas**
- **Hay muchas pruebas automáticas:** 113 de C++ con hardware simulado, 43 de Python con los clientes de AWS sustituidos y 12 de estabilidad del transporte. Cubren casos finos como un ACK obsoleto, el cambio de sesión, el desbordamiento de la secuencia y una orden vencida.
- **Hay una medición real en AWS:** 31 lecturas consecutivas a ~30 s, con una latencia de regla → DynamoDB de 0,695 a 2,413 s. El informe aclara que solo acota el tramo regla → tabla.
- **El error de permisos al abrir por voz** (`ForbiddenException`) está bien diagnosticado: la consulta funcionaba y la escritura no, así que faltaba `iot:UpdateThingShadow`.
- **El informe es honesto con lo que no midió** (§4.7) y no da valores inventados.

**Observaciones (bajan el nivel)**
- **No se midió casi ningún RNF con el objeto físico** (§4.7 y tabla de §1.5):
  - el tiempo de respuesta por voz;
  - la integridad del almacenamiento;
  - la exactitud del Reed y del RFID;
  - la reconexión con un corte real;
  - el tiempo de respuesta del autocierre.

  La operación sin conexión y la respuesta de la lógica automática solo se verificaron "en pruebas simuladas". Varios de estos RNF ya se habían pedido en la revisión de la P3 (recomendación 4).
- **Las evidencias no respaldan lo que dicen los pies de figura:**
  - la Figura 16 dice "filas almacenadas durante la medición del 24/11", pero la captura muestra **3 filas de accesos RFID** de `ChapaHistory`, no las 31 lecturas `borde` de PA-06;
  - no hay una exportación ni un log de esas 31 filas;
  - la captura del Shadow muestra un `delta` pendiente (`cerradura: desbloqueada`, `modo: bloqueado`) que el objeto no aplicó.
- **La prueba con el montaje (§4.5) es un párrafo con cinco fotos.** No tiene casos, procedimiento ni resultados registrados. La frase "en la demostración final el sistema funcionó de punta a punta" no corresponde a esta sección: la demo se evalúa aparte.
- **El costo** (≈ USD 0,52 al mes) se calcula, pero no se compara partida por partida con los límites de la capa gratuita.

### 3.4 Resultados, conclusiones y recomendaciones — **3 / 4 (Satisfactorio)**

**Fortalezas**
- **Los resultados se resumen en cifras** (§5.1) y el estado de cada requerimiento se declara con honestidad: 12 de 15 cumplidos y 3 parciales.
- **El análisis Edge / Nube es correcto** (§5.3). La autorización, el autocierre y los interbloqueos no pueden depender de Internet. La desventaja del Edge es que cambiar una regla obliga a reprogramar la placa, y una regla que necesite el histórico iría en una Lambda aparte.
- **Las conclusiones reconocen los límites:** "no afirmamos tiempos de respuesta, exactitud de los sensores ni integridad del 100 %".
- **Las recomendaciones son técnicas y concretas** (§7): un sensor de pestillo, autorización por usuario y objeto, cifrado de ESP-NOW, una cola persistente, una Lambda programada que detecte un objeto que dejó de reportar.

**Observaciones (bajan el nivel)**
- **No hay resultados obtenidos de los datos almacenados.** Los mockups usan valores ficticios y no se calcula ningún indicador con el histórico de DynamoDB. Por eso no se demuestra que el modelo de datos entrega la información de los reportes.
- Las cifras de AWS dependen de evidencias que no coinciden con lo descrito (ver §3.2 y §3.3).

---

## 4. Recomendaciones para el Proyecto Final

1. **Revisar el informe antes de entregarlo y comprobar los enlaces.** Un informe con 43 enlaces rotos y 10 figuras que no existen no se puede verificar. Ya se pidió en la P3: no entregar texto generado sin leerlo. Cada integrante debe poder defender lo que firma.
2. **Documentar lo que realmente está desplegado.** Si los recursos se renombraron solo en el código, el informe debe decirlo, o hay que desplegar los recursos nuevos y repetir las capturas y las mediciones. Exportar la configuración real (regla, política, roles y tablas), no las plantillas.
3. **Aplicar los roles mínimos o documentar `PowerUserRole`.** Las dos Lambdas comparten un rol con casi todos los permisos de la cuenta.
4. **Medir los RNF con el objeto físico:**
   - al menos 10 repeticiones de voz → servo y del autocierre;
   - integridad por `idEvento`, cruzando lo publicado con DynamoDB;
   - un corte real de red con una orden pendiente.

   Guardar los logs y las exportaciones en el repositorio.
5. **Completar RF7, RF9 y RF14:** un intent de vinculación que funcione para cualquier usuario y *Thing*, y la posibilidad de cambiar el modo y el autocierre por voz.
6. **Limpiar el repositorio:** dejar una sola versión del firmware, las pruebas, las Lambdas y el informe.
7. **Trabajar con Git durante todo el proyecto.** Un commit de 107 archivos el último día no permite verificar el aporte individual, y en el Proyecto Final la defensa individual pesa el 40 %.

---

## 5. Aspectos a tomar en cuenta para la defensa individual

El historial no muestra quién hizo cada parte de la versión final. **En la defensa, cada integrante debe demostrar dominio de todo el sistema:**

- **Leonardo Koller (3 commits)** debe poder explicar la Nube y la skill:
  - por qué la Lambda de Alexa solo acepta un *Thing* y qué habría que cambiar para varios usuarios y objetos;
  - cómo se valida un evento y qué hace `attribute_not_exists`;
  - qué rol tienen realmente las Lambdas.
- **Luis Felipe Velasco (evidencias y pruebas)** debe poder explicar el firmware:
  - el antirrebote y la vigencia del Reed;
  - la trama de 34 bytes, las sesiones y el ACK de `CanalConfiable`;
  - por qué el ACK sale después de entregar el mensaje al consumidor;
  - cómo funciona la confirmación de 750 ms del autocierre.
- **Jesús Ariel Mamani** debe poder explicar el circuito (alimentación del SG90, masa común, por qué el canal de ESP-NOW debe coincidir con el del punto de acceso) y el defecto del canal confiable que corrigieron.
- **Todos:**
  - **por qué los nombres de recursos del informe no coinciden con las capturas y la exportación,** y cuál es la configuración desplegada hoy;
  - qué muestra realmente la Figura 16;
  - por qué el Shadow de la captura tiene un `delta` sin aplicar.
- **Shadow:** cómo llega `desired.orden` al controlador, qué pasa con una orden vencida o en modo `bloqueado`, y por qué solo el entorno `demo_integral_banco` se suscribe al `delta`.
- **DynamoDB:** cómo se forma `claveEvento`, cómo se consultan los eventos de un rango de fechas y qué consulta alimenta cada mockup.
- **Edge / Nube:** por qué el autocierre no podría estar en la Nube y qué regla sí convendría poner allí.
