# Revisión del Informe Técnico — Práctica 2 (Entrega de recuperación)

**Asignatura:** Internet de las Cosas [SIS-234] — 2-2026
**Actividad:** Integración de Objetos Inteligentes con TCP/IP
**Repositorio:** https://github.com/JustAdrianMercado/Integracion-de-Objetos-Inteligentes-con-TCP-IP
**Informe:** `INFORME.md`
**Integrantes (según el informe):** Santiago Javier Torres Vacaflores · Ariel Adrian Mercado Alegre
**Fecha límite original:** martes 13-Oct-2026
**Tipo de entrega:** **Recuperación del entregable** (nueva presentación, posterior a la fecha límite)
**Componente evaluado:** Informe Técnico (1/3 de la nota). La Demo y la Defensa Individual se califican por separado.

> **Nota sobre esta revisión:** la entrega original (commit `b008e9e`, 13-Oct) se calificó con **8/16 (50)** en [`Revision_P2_Grupo_8.md`](Revision_P2_Grupo_8.md), que se conserva sin cambios. Esta revisión califica la **nueva presentación**, según el estado del repositorio al 19-Nov-2026 (commit `c2a5aac`), con la misma rúbrica de la consigna (§5.2). Si se aplica alguna penalización o tope por tratarse de una recuperación, la decide el docente y no está incluida en el puntaje de abajo.

---

## 1. Resumen de la calificación

| Criterio | Entrega original (13-Oct) | **Recuperación (19-Nov)** |
|---|:---:|:---:|
| Requerimientos, análisis y diseño | 3 | **4** / 4 |
| Desarrollo e implementación (código y documentación) | 3 | **4** / 4 |
| Pruebas y validaciones | 1 | **3** / 4 |
| Resultados, conclusiones y recomendaciones | 1 | **3** / 4 |
| **Total** | 8 / 16 | **14 / 16** |
| **Nota del componente** | 50 | **87,5** |

La nota sube porque la nueva entrega:
- **ejecuta las pruebas físicas** con las dos placas y presenta resultados para RF1–RF4 y RNF1–RNF4;
- **corrige las diferencias entre el diseño y la implementación** del servidor que se observaron en la revisión original;
- agrega comentarios al código, la salida guardada de las pruebas automatizadas y la compilación de ambos firmwares en GitHub Actions;
- elimina los 112 marcadores `[PENDIENTE…]` y las evidencias de la Práctica 1.

---

## 2. Estado del repositorio en la entrega de recuperación

| Commit | Fecha (UTC-4) | Autor | Contenido |
|---|---|---|---|
| `3a25f24` | 15-Nov 21:48 | Santiago Torres | Cambio de rangos a 4 niveles, sincronización del estado Lejos, pruebas y documentación |
| `178e065` | 17-Nov 14:41 | Santiago Torres | Reescritura del informe con los resultados; PDF del registro de pruebas, fotos y video |
| `ae3d2a5` | 17-Nov 19:03 | Adrián Mercado | Servidor alineado con el diseño (`select()` con plazo desde la última línea, envío fuera del *lock*), CI, comentarios y limpieza de la P1 |
| `aefcb1d` | 17-Nov 19:06 | Adrián Mercado | Salidas de las pruebas automatizadas (`ctest.txt`, `python.txt`) |
| `adf4884` | 19-Nov 12:06 | Adrián Mercado | *Docstrings* del dominio, el protocolo y la entrada del servidor |

- Se evaluó el commit **`c2a5aac`** (merge del PR #10).
- Se mantiene el trabajo con ramas y *pull requests* (`correcciones-informe`, `documentacion-python`).
- Esta vez los dos integrantes hicieron commits de código y de documentación: Santiago tocó pruebas y firmware (`ControladorLeds`), y Adrián tocó el informe.

---

## 3. Observaciones por criterio

### 3.1 Requerimientos, análisis y diseño — **4 / 4 (Excelente)**

**Fortalezas**
- Se mantiene lo bueno de la entrega original: RF1–RF4 y RNF1–RNF5 con criterio, método de verificación y estado; matriz de trazabilidad; diagramas de arquitectura, clases (servidor y firmware) y secuencia; protocolo completamente especificado.
- **Se resolvieron las diferencias entre el diseño y la implementación** que impedían el nivel 4: el plazo de 2 s ahora se cuenta desde la última línea completa (`select()` con el tiempo restante) y los envíos se hacen fuera del bloqueo del estado (cola por cliente). El diseño ahora explica el sistema que se implementó.
- **Los circuitos ya no son "propuestos":** se incluyen las fotos del montaje del sensor y del actuador, con el divisor de ECHO (2,2 kΩ / 4,4 kΩ) y su cálculo.
- **Se justifica** que la lectura inválida y la falta de datos usen el mismo estado (todo apagado): es el estado seguro y la causa queda en los registros.
- **Rangos nuevos** de 4 niveles (`(0,5]`, `(5,15]`, `(15,25]`, `(25,+∞)`), contiguos, con las fronteras asignadas de forma explícita y comportamientos distintos (Lejos: los tres LEDs sincronizados a 2 Hz).

**Observaciones menores (no bajan el nivel)**
- RNF2 declara un intervalo de trabajo de **3 a 150 cm**, pero solo se ensayó entre 5 y 40 cm (ver §3.3). Conviene declarar como intervalo de trabajo el que se va a validar.
- La redacción sigue siendo muy extensa (≈ 1300 líneas) y en partes repetitiva. Un resumen ejecutivo al inicio ayudaría al lector.

### 3.2 Desarrollo e implementación — **4 / 4 (Excelente)**

**Fortalezas**
- Se mantiene la buena arquitectura: biblioteca C++ compartida (`ProtocoloAplicacion`, `ReceptorLineas`, `Tipos.h`), `ClienteTcp` común, clases que encapsulan hardware y un servidor separado en `dominio.py`, `protocolo.py` y `servidor.py`.
- **Se corrigieron los riesgos de concurrencia** señalados en la revisión original: un cliente lento ya no retrasa a los demás, y los fragmentos sin `LF` no renuevan el plazo. Las dos correcciones tienen pruebas (`test_servidor.py`).
- **Documentación del código mejorada:** `ReceptorLineas.cpp` pasó de 0 a 13 comentarios, `PrincipalSensor.cpp` de 2 a 11, y se agregaron *docstrings* en el servidor Python.
- **Evidencia de ejecución:** 230 comprobaciones C++ en 6 suites y 29 métodos Python, con la salida guardada (commit, fecha y enlace a la ejecución de GitHub Actions). El *workflow* `pruebas.yml` compila los entornos `sensor` y `actuador` en cada *push*.
- Credenciales fuera del repositorio (`ConfiguracionRed.example.h` + `__has_include`).

**Observaciones menores**
- El actuador sigue aplicando solo el último `SET` completo pendiente (puede descartar estados intermedios). Está documentado y justificado como decisión de diseño.

### 3.3 Pruebas y validaciones — **3 / 4 (Satisfactorio)**

**Fortalezas**
- **Se ejecutaron las pruebas físicas** con las dos placas (17-Nov): fotos con regla a 5, 10, 15 y 25 cm; capturas serie a 3, 10, 20 y 35 cm; lectura inválida con los LEDs apagados; registro del servidor con `POST` → `SET`; recuperación del registro tras un `role_busy`.
- **Los cuatro RNF tienen un resultado numérico:** RNF1 24 min sin reinicios ni desconexiones; RNF2 21 lecturas en 7 posiciones (5–40 cm) con un error máximo individual de 0,90 cm; RNF3 5 ensayos con un máximo de 0,62 s; RNF4 3,9 lecturas/s.
- Para RNF2 se usa correctamente el **error máximo individual** y no solo el promedio.
- La tabla PV-01 a PV-16 indica, para cada caso, si se verificó físicamente o con pruebas automatizadas. Las fronteras exactas (5,00 / 15,00 / 25,00) se prueban con entradas controladas, lo cual es correcto.

**Por qué no llega a 4**
- **Las pruebas no funcionales no tienen datos crudos.** RNF1, RNF2, RNF3 y RNF4 se presentan solo como tablas escritas en el PDF (pp. 5–6), sin el registro del servidor de los 24 min, sin la captura de las 39 lecturas y sin el video o instrumento de los tiempos de respuesta.
- **No se explica cómo se midió RNF3.** El criterio declarado exige "una grabación o instrumento de tiempo común", pero el informe no dice con qué se midió cada tiempo (¿cronómetro?, ¿video?), qué transiciones se probaron ni con qué resolución. Cinco ensayos sin método no permiten verificar el valor.
- **Los datos de exactitud no son coherentes con las capturas.** En la tabla de RNF2 las lecturas tienen un solo decimal y están por encima de la referencia (10 cm → 10,80; 20 cm → 20,70), mientras que las capturas del monitor serie muestran dos decimales y valores por debajo (10 cm → 9,88; 20 cm → 19,89). El informe lo atribuye a "momentos distintos", pero no explica la diferencia de signo ni de formato. Además, 3 lecturas por posición es una muestra pequeña.
- **El análisis de errores es superficial:** la tabla de incidencias (§4.7) no analiza el error sistemático de la medición ni la variación entre las dos series de datos.

### 3.4 Resultados, conclusiones y recomendaciones — **3 / 4 (Satisfactorio)**

**Fortalezas**
- **Resultados medibles** para todos los requisitos, en una tabla de cumplimiento (§5.1) con el resultado y su alcance.
- Conclusiones fundamentadas en números (24 min, 0,90 cm, 0,62 s, 3,9 lecturas/s, 230 + 29 pruebas) y coherentes con los datos presentados.
- **Las recomendaciones ahora son mejoras técnicas reales**, cada una con su justificación: histéresis o mediana cerca de los umbrales, acuse por cada `SET`, autenticación en `REGISTER`, mDNS, compensación por temperatura. Es la corrección más clara respecto a la entrega original.
- Anexos dentro del repositorio, con un índice de evidencias.

**Por qué no llega a 4**
- **Falta análisis crítico.** El informe concluye que "todos cumplen sus criterios" sin discutir las limitaciones de la evidencia: tiempos de respuesta sin método documentado, solo 5 ensayos, exactitud en 5–40 cm frente a los 3–150 cm declarados, y la diferencia entre las capturas y la tabla de RNF2. El nivel 4 pide separar lo que los datos demuestran de lo que no.
- El video de los LEDs dura unos 8 s y solo muestra el comportamiento cerca de 5 cm. No muestra el recorrido por los cuatro rangos.

---

## 4. Recomendaciones

1. **Guardar los datos crudos de cada ensayo no funcional:** el registro del servidor (`--registro`) de la sesión de estabilidad, la captura serie usada para contar las lecturas y el video de los tiempos de respuesta.
2. **Medir RNF3 con un método reproducible:** por ejemplo, filmar a 60 fps el objeto y los LEDs en el mismo cuadro, contar los cuadros entre el cambio de distancia y el cambio del LED, y repetir al menos 10 veces por transición.
3. **Hacer la serie de exactitud con más lecturas por punto** (10 o más), tomadas del monitor serie con todos sus decimales, y cubrir el intervalo declarado completo (o reducir el intervalo declarado a 5–40 cm).
4. **Agregar análisis crítico en los resultados:** qué permiten afirmar los datos, qué no, y por qué las dos series de exactitud difieren.
5. Grabar un video que recorra los cuatro rangos y el estado inválido.

---

## 5. Aspectos a tomar en cuenta para la defensa individual

- **Método de las pruebas físicas:** cómo se midieron los 0,42–0,62 s de RNF3, cómo se contaron las 39 lecturas en 10 s y cómo se comprobó que no hubo desconexiones en los 24 min. **Por qué las lecturas de la tabla de exactitud (10,80; 20,70) difieren de las capturas serie (9,88; 19,89).**
- **Correcciones del servidor:** cómo funciona `select()` con el tiempo restante, por qué un fragmento sin `LF` ya no renueva el plazo, y cómo la cola de `Cliente` permite enviar fuera del bloqueo de `EstadoSistema`.
- **Rangos y actuación:** por qué se cambiaron los rangos a 5/15/25 cm, cómo `ControladorLeds` sincroniza los tres LEDs al entrar en Lejos y conserva la fase ante `SET` repetidos.
- **Recuperación:** por qué apareció `role_busy` al reconectar el actuador y cómo se resolvió con el reintento.
- **Divisor de ECHO:** cálculo con 2,2 kΩ y 4,4 kΩ.
- **Aporte individual:** en la entrega original, Adrián escribió el código y Santiago la documentación; en la recuperación, ambos tocaron las dos partes. Aun así, **Santiago debe demostrar que puede explicar y modificar el servidor y `ClienteTcp`**, y **Adrián debe poder explicar los diagramas, el circuito y las pruebas físicas**.
