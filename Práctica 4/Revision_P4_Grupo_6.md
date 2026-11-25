# Revisión del Informe Técnico — Práctica 4

**Asignatura:** Internet de las Cosas [SIS-234] — 2-2026
**Actividad:** Integración de un objeto inteligente con AWS (IoT Core, IoT Rules, Lambda y DynamoDB) y Alexa, con procesamiento, almacenamiento y lógica de control en el Edge y/o en la Nube
**Repositorio:** https://github.com/Sam-J-R/IoT_practica3
**Informe:** `docs/INFORME_P4.md` (el de la P3 se conserva en `docs/INFORME.md`)
**Integrantes (según el informe):** Samuel Jarro Rodriguez · María Jesús Lozada Peralta · Katherine Montaño Mejia
**Caso de uso:** tendedero inteligente. Mantiene el sensor de lluvia MH y el servo de la P3, y agrega un LDR para detectar la noche y un LED como luz para recoger la ropa. Puede haber varios tendederos por usuario.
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
| Último commit en `main` | 24-Nov 17:40 (UTC-4), *merge* `359f5b6` (PR #7, rama `practica_4`) |
| Commits posteriores a la fecha límite | Ninguno |
| Commits de la P4 por autor | María Lozada (dos cuentas): 20 · Sam-J-R (Samuel Jarro): 8 · KathM00 (Katherine Montaño): 7 |

- Se evaluó el commit **`359f5b6`**.
- **Se continuó en el repositorio de la P3.** El informe de la P3 (`docs/INFORME.md`) no se modificó, y el de la P4 está en su propio archivo.
- **El trabajo está repartido y el informe lo declara:**
  - Samuel: hardware, firmware y pruebas del ESP32.
  - María: AWS IoT, reglas, Lambdas de la Nube y DynamoDB.
  - Katherine: skill, evidencias de la skill e informe.

  El historial lo confirma.
- **El estado final dependió de un commit de último minuto.** El PR "Practica4-maria" se revirtió el 22-Nov (`3b29d3f`) y volvió a aplicarse a las 17:38 del 24-Nov (`01fa59a`, "Revert 'Revert…'"): 120 archivos y unas 13 000 líneas, con las herramientas de prueba (`tools/`), las pruebas locales y resultados. El informe se subió a las 17:26 y se apoya en esos archivos. Si ese merge no hubiera entrado a las 17:40, varias afirmaciones del informe no tendrían respaldo en el repositorio.
- **Las mediciones con el ESP32 se hicieron el día de la entrega.** Entre las 13:55 y las 16:51 del 24-Nov se subieron las pruebas de almacenamiento, de la ventana de lecturas y del tiempo de respuesta de R2.
- No se encontraron certificados, claves privadas, credenciales WiFi ni *access keys* en los archivos ni en el historial. Las plantillas `*.example.h` no tienen valores reales. Sigue versionado `lambda/lambda_deployment_p3.zip`, un binario que no debería estar en el repositorio.

---

## 3. Observaciones por criterio

### 3.1 Requerimientos, análisis y diseño — **4 / 4 (Excelente)**

**Fortalezas**
- **El problema y la ampliación están bien justificados** (§1.1–1.2). La ropa se moja con un chubasco o con el sereno de la noche. El LDR mide la luz real en lugar de usar la hora, que cambia con la estación y no sabe si el día está nublado. El LED tiene una función concreta (luz para recoger la ropa, que se apaga sola a los 10 min). Los cambios respecto a la P3 están en `CAMBIOS.md`.
- **Los RNF tienen el valor declarado y el medido en la misma tabla** (§1.4), con tiempos separados para el Edge (R1, R5) y la Nube (R2, R3). La frecuencia de reporte se justifica con números: 60 s dan unos 88 500 mensajes al mes; con los 5 s de la P3 serían más de 500 000.
- **Cinco reglas, cada una con su ubicación justificada** (§2.10):
  - **en el Edge**, R1 (lluvia) y R5 (noche, confirmada durante 5 min), porque protegen la ropa y deben funcionar sin Internet;
  - **en la Nube**, R2 (volver a exponer, usa el histórico), R3 (equipo sin reportar, que el objeto no puede detectar) y R4 (exceso de movimientos).

  R2 y R3 corren en una **Lambda programada con EventBridge**, la opción que sugiere la consigna para lo que no se dispara con un mensaje.
- **La convivencia entre la voz y la lógica automática está bien pensada.** En modo `automatico`, "resguardar" siempre se cumple y "exponer" se rechaza con una explicación si hay agua o es de noche. R2 no deshace un resguardo pedido por voz (solo actúa si `origen = edge`). Si una orden llega igual al ESP32, el objeto la rechaza.
- **Están todos los diagramas que pide §4.2:**
  - bloques, arquitectura y circuito en SVG, con foto del montaje;
  - clases del firmware y módulos de las Lambdas;
  - secuencias de consulta, comando y almacenamiento, más tres secuencias de las reglas automáticas (R1/R5, R2/R3 y R4);
  - diagrama de estados.
- **Modelo de DynamoDB a partir de los patrones de acceso** (§2.12):
  - el histórico usa `thingName` + `sk` con prefijos `lectura#`, `evento#` y `alerta#`;
  - el TTL es de 30 días para las lecturas y de 365 para los eventos y alertas;
  - una tabla de dispositivos tiene un GSI por código de vinculación;
  - la tabla de vínculos usa `userId` + `thingName`, para varios tendederos por usuario.
- **Tres reglas de AWS IoT.** Dos de ellas usan `update/documents` para comparar el estado anterior con el actual. Se explica por qué la comparación de `tendedero_cambios` se hace en la Lambda y no en el SQL.
- **Cuatro mockups orientados a decisiones**: ¿la ropa recibió suficiente sol?, ¿a qué hora tender?, ¿puedo confiar en el modo automático?, ¿hay que revisar el WiFi? Cada uno tiene su consulta en `MOCKUPS.md` y una versión HTML interactiva.

### 3.2 Desarrollo e implementación — **4 / 4 (Excelente)**

**Fortalezas**
- **El firmware es modular:** `SensorAgua`, `SensorLuz`, `CalibracionSensor`, `ConfiguracionOperacion`, `ServoTendedero`, `LuzLed` y `ClienteShadow`. **`LogicaEdge` tiene las reglas como funciones puras**, que se prueban en la PC sin hardware. El modo, la espera y la calibración se guardan en la NVS.
- **Cuatro Lambdas, cada una con su propio rol y permisos mínimos aplicados, no solo documentados:**
  - almacenamiento: solo `PutItem` en el histórico;
  - lógica (R4): `Query`, `PutItem` y `UpdateThingShadow`;
  - supervisor (R2 y R3);
  - skill.

  La política de IoT limita cada certificado a su propio Shadow con `${iot:Connection.Thing.ThingName}`. Es de los mejores manejos de permisos del curso.
- **Se exportó toda la configuración como CloudFormation** (`tendedero-base.yaml`, `tendedero-p4.yaml`), además de las reglas, las tablas, las políticas IAM y los eventos de prueba.
- **Fragmentos clave bien elegidos** (§3.1):
  - qué pasa si R1 actúa sin red: al reconectar se descarta el `desired` viejo y se publica primero la decisión del Edge;
  - la reasociación WiFi cada 20 s, un defecto encontrado en las pruebas;
  - cómo evita R4 la carrera con la Lambda de almacenamiento.
- La skill pregunta "¿En cuál tendedero?" (`Dialog.ElicitSlot`) cuando el usuario tiene varios y no dice el nombre.

**Observaciones menores**
- Los fragmentos clave se describen en viñetas, sin enlaces a las líneas exactas del código.
- La Lambda supervisor usa `Scan` sobre la tabla de dispositivos. Con pocos tendederos no es un problema, pero conviene mencionarlo como límite de escala.

### 3.3 Pruebas y validaciones — **3 / 4 (Satisfactorio)**

**Fortalezas**
- **Cobertura amplia:**
  - 149 pruebas locales;
  - 30/30 frases en el simulador, con 40 capturas, incluidos varios tendederos, convivencia voz / automático y calibración;
  - 25/25 pruebas de AWS desde la consola;
  - corridas del ESP32 con scripts (`probar_esp32.py`), cada una con su log CSV y su resumen.
- **Se probaron escenarios difíciles:** la reconexión con una orden pendiente (tres intentos), R1 sin red y **un corte real del hotspot**. Ese corte encontró un defecto: el ESP32 quedaba en `WL_IDLE_STATUS` y no volvía a conectarse. Se corrigió con la reasociación cada 20 s y se volvió a probar.
- **Hay una tabla de errores encontrados** (§4.8): R5 fallaba si el ESP32 arrancaba con poca luz; una orden de 10 se perdió por una caída breve de MQTT; el error del sensor bajó del 10 % al 5 % después de recalibrarlo. Cada error tiene su causa y su tratamiento.

**Observaciones (bajan el nivel)**
- **Las reglas automáticas se midieron una sola vez:** R1 (1088 ms), R5 (228.6 s), R2 (51 s) y R3 (5.1 min, después de una corrida que dio 13.7 min por un error de medición). El archivo de R2 llama "**Media**" a un valor de una sola corrida.
- **La integridad no se contó uno a uno.** La salida de `07-20-almacenamiento.txt` dice: "Reportes aceptados por AWS (log): 38 · Lecturas en DynamoDB: 39 · **Aviso: hay más lecturas que reportes aceptados. ¿Ventana o log incompletos?**". El informe presenta "100 %" sin mencionar ese aviso. Si hay más filas que reportes, la ventana o el log no coinciden y la integridad no está bien medida. Además, la ventana es de 16.3 min con 38 reportes, una muestra pequeña.
- **La exactitud del sensor queda en el límite:** 19/20 (5.0 %) frente a una meta de ≤ 5 %, con 20 muestras.
- **R4 solo se probó desde la consola y en el caso negativo** (3 movimientos, no actúa). No se verificó que duplique la espera al superar 6 movimientos.

### 3.4 Resultados, conclusiones y recomendaciones — **4 / 4 (Excelente)**

**Fortalezas**
- **Resultados cuantificables en todos los RNF:** integridad, latencia (media 0.9 s, p95 1.4 s, máx. 2.0 s), respuesta del Edge y de la Nube, tiempo de orden → servo (media 1.86 s), reconexión y costo (USD 0.21–1.37 al mes; las reglas llegan al 53 % de su límite gratuito).
- **Hay datos de DynamoDB:** 39 lecturas en la ventana, y capturas de eventos con su origen y de las alertas `sin_reporte` de R3.
- **El análisis Edge / Nube es breve pero concreto.** Si R1 estuviera en la Nube, sumaría unos 2–3 s y no funcionaría sin Internet. R2 tarda hasta 5 min por el período del supervisor, y eso es aceptable porque exponer la ropa un poco tarde no la daña. La mayor parte del costo viene de las reglas de almacenamiento, no de la lógica.
- **Las conclusiones se apoyan en lo que se hizo**: "las pruebas con el equipo real encontraron defectos que la simulación no mostraba".
- **Las recomendaciones son técnicas y apuntan a un uso real:** esperar lecturas estables del LDR al arrancar, disparar R2 con el evento de agua para que responda antes, guardar eventos sin conexión, Fleet Provisioning, botón físico para probar la posesión del objeto, pronóstico del clima como dato externo de R2, tira LED de 12 V y caja estanca.
- Anexos completos. Los 92 enlaces internos del informe funcionan.

**Observaciones menores**
- El informe es más compacto que la documentación que lo respalda. Muchos resultados remiten a archivos de `resultados_p4/` sin discutirlos en el texto, como el aviso de integridad mencionado en §3.3.

---

## 4. Recomendaciones para próximas entregas

1. **Repetir las mediciones de las reglas automáticas** (R1, R2, R3 y R5) al menos 5–10 veces e informar la media y el máximo. Una sola corrida no permite hablar de "media".
2. **Contar la integridad por identificador, no por cantidad.** Si DynamoDB tiene más filas que reportes en el log, hay que cruzarlas una a una (por ejemplo con un contador `seq` en cada reporte) antes de declarar 100 %.
3. **Leer las advertencias de las propias herramientas.** El script de almacenamiento avisó que la ventana o el log estaban incompletos, y el informe no lo menciona.
4. **No depender de un merge de último minuto.** Revertir un PR el 22-Nov y volver a aplicarlo 7 minutos antes del cierre puso en riesgo que el repositorio respaldara el informe.
5. Quitar `lambda_deployment_p3.zip` del repositorio y agregar `*.zip` al `.gitignore`.

---

## 5. Aspectos a tomar en cuenta para la defensa individual

Cada integrante declaró su parte. **En la defensa cada uno debe poder explicar las partes de los otros:**

- **Samuel** debe poder explicar las Lambdas de la Nube:
  - por qué R2 y R3 están en una Lambda programada y R4 en una disparada por regla;
  - cómo decide R2 que debe exponer (incluido el `origen = edge`);
  - cómo evita R4 la carrera con la Lambda de almacenamiento;
  - qué permisos tiene cada rol.
- **María** debe poder explicar el firmware:
  - por qué `LogicaEdge` usa funciones puras;
  - cómo se confirma la noche durante 5 min;
  - qué hace el ESP32 al reconectar si R1 actuó sin red;
  - el defecto de `WL_IDLE_STATUS` y su corrección;
  - cómo se calibra el sensor de agua desde Alexa.
- **Katherine** debe poder explicar el modelo de DynamoDB (prefijos de `sk`, TTL distinto por tipo, GSI de códigos), las reglas que usan `update/documents` y el cálculo del costo.
- **Shadow:** por qué el ESP32 escribe en `desired` las decisiones del Edge y qué problema evita eso; cómo se borra `desired.calibracion_solicitada`.
- **Mediciones:** por qué el script dio 39 lecturas para 38 reportes y qué implica para el 100 % de integridad; cómo se midió la latencia (`ts_guardado − ts_dispositivo`) y qué relojes intervienen.
- **Circuito:** el divisor del LDR en GPIO35, por qué los dos sensores van al ADC1 y la alimentación del servo desde VIN.
- **Varios tendederos:** cómo resuelve la skill cuál usar cuando el usuario no dice el nombre.
