# MoatScan: desglose de historias (SDD)

*Épicas: Base del proyecto Python · Datos y universo · Calidad del negocio · Valoración · Filtro y ranking · Fichas e informe · Operación · Vigilancia y alertas (posterior al MVP), para revisión y carga manual en Jira*

*Cada historia lleva criterios de aceptación medibles y subtareas sugeridas para Jira. Las historias SPEC cierran decisiones y no siguen el mismo desglose que las de implementación. «Depende de» indica el orden recomendado. Las claves (BASE, DAT, MET, VAL, SCR, INF, OPS y VIG) son provisionales.*

## Alcance, supuestos y puntos abiertos

- **Alcance:** MoatScan, un buscador semanal sobre las empresas de EE. UU. que reportan a la SEC, que señala y ordena las mejores oportunidades con fichas explicadas al estilo Buffett. Bancos, aseguradoras y REIT quedan fuera del MVP. No da órdenes de compra o venta, no da consejo personalizado ni ejecuta operaciones: la decisión es siempre del usuario.
- **Orden de arranque:** BASE-1 (estructura de carpetas y arquitectura del proyecto Python) y DAT-1 (modelo de datos) van primero. Todo el código se escribe sobre BASE-1.
- **Del desglose a Spec Kit:** cada historia, o un grupo de historias cuando se decida, se deriva en su `spec.md`, `plan.md` y `tasks.md`. Los criterios de aceptación de este documento pasan a la spec; el `plan.md` se revisa contra la constitución antes de pasar a `tasks.md`, y las tareas se etiquetan con la clave de su historia.
- **Plataformas:** producción en Linux (Raspberry Pi, aarch64) o en el PC. Desarrollo en Windows o Linux. Todo debe poder ejecutarse sin red con adaptadores simulados y fixtures (`python -m moatscan --simulated`).
- **Empresa de referencia:** Coca-Cola es el vector de prueba. Las cifras resueltas a mano en MET-1 y VAL-1 son la verdad contra la que se validan las métricas y la valoración.
- **Fixtures en lugar de stub:** los datos de 3 empresas de prueba se descargan una vez y se congelan (DAT-2). Los tests y el CI trabajan solo sobre ellos.
- **Vertical primero:** el ciclo completo funciona con Coca-Cola (INF-1) antes de escalar al universo completo (SCR-2).
- **Fuentes:** SEC EDGAR (estados financieros), una fuente de precios por decidir y FRED (bono a 10 años). La SEC exige identificarse con un User-Agent con contacto y respetar su límite de peticiones. El contacto vive en configuración local, fuera del repositorio.
- **Puntos abiertos:** versión mínima de Python y gestor de dependencias (BASE-1), base de datos y tipo numérico de los importes (DAT-1), fuente de precios (DAT-5), formato del fichero de reglas (SCR-1), formato y canal del informe (INF-2, OPS-3), hardware de producción (OPS-2) y universo inicial (S&P 500 o todo EE. UU., antes de SCR-2).
- **No es una recomendación:** ninguna ficha ni informe dice "comprar" ni "vender", y todos llevan un aviso de que no son asesoramiento financiero (INF-1, INF-2).

### Ruta sugerida de ejecución

Las historias de una misma oleada pueden avanzar en paralelo una vez cerradas las de oleadas anteriores de las que dependen. La vertical de Coca-Cola queda completa en la oleada 7.

| Oleada | Historias |
|---|---|
| 1 | BASE-1 · DAT-1 |
| 2 | DAT-2 · DAT-3 · DAT-5 · DAT-6 · MET-1 |
| 3 | DAT-4 · VAL-1 |
| 4 | MET-2 |
| 5 | MET-3 · VAL-2 |
| 6 | VAL-3 |
| 7 | INF-1 · SCR-1 |
| 8 | SCR-2 |
| 9 | INF-2 · OPS-2 |
| 10 | OPS-1 · OPS-3 |
| Posterior | VIG-1 · VIG-2 |

---

## Épica Base del proyecto Python

### BASE-1 · Base del proyecto Python: estructura de carpetas, arquitectura hexagonal y CI

Crear el esqueleto de MoatScan antes de escribir cualquier otra pieza: proyecto Python, paquete `moatscan` en `src/moatscan/` y la arquitectura hexagonal de `docs/ARCHITECTURE.md`. El dominio (métricas, valoración y reglas) no depende de nada externo y declara sus cinco puertos: estados financieros, precios, tipo libre de riesgo, almacén y publicación del informe; el reloj se inyecta. Application contiene los casos de uso e Infrastructure los adaptadores, con un composition root que conecta cada puerto con su adaptador real o con uno simulado, para que todo funcione sin red. Es el prerrequisito de todas las historias que escriben código. Se desarrolla en Windows y corre en Linux (Raspberry Pi, aarch64) o en el PC.

**Depende de:** Ninguna

**Subtareas sugeridas (Jira)**

1. Decidir la versión mínima de Python y el gestor de dependencias, comprobando que ambos funcionan en la Raspberry Pi.
2. Crear el proyecto (`pyproject.toml`) y la estructura de carpetas: `domain/`, `application/`, `infrastructure/` y el punto de entrada (`__main__.py`, que solo arranca el composition root).
3. Declarar los puertos del dominio como interfaces.
4. Implementar el composition root con adaptadores simulados para cada puerto y el flag `--simulated`.
5. Definir las convenciones: formato y lint (`ruff`), tipos (`mypy --strict`), manejo de errores y logging con la biblioteca estándar.
6. Añadir los contratos de `import-linter` que impiden que el dominio importe Application o Infrastructure, y la regla que prohíbe `datetime.now()` y `date.today()` en `domain/` y `application/`.
7. Configurar el CI en GitHub Actions con tests en Linux y en Windows, y comprobar que las dependencias tienen paquetes para aarch64.
8. Redactar `docs/ARCHITECTURE.md` con capas, puertos, adaptadores y la tabla de decisiones.

**Criterios de aceptación**

- El dominio no importa paquetes de Application ni de Infrastructure (verificado en CI con `import-linter`).
- Una violación deliberada de la regla de capas y otra de la regla del reloj hacen fallar el CI.
- `python -m moatscan --simulated` arranca y ejecuta un ciclo vacío con adaptadores simulados, sin red.
- `ruff`, `mypy` y los tests pasan en Linux y en Windows.
- Las dependencias se instalan en una Raspberry Pi (aarch64) sin compilar nada a mano.
- Las convenciones y la arquitectura están documentadas (`AGENTS.md`, `docs/ARCHITECTURE.md`) y se aplican en CI.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

---

## Épica Datos y universo

### DAT-1 · SPEC · Modelo de datos y mapeo de conceptos XBRL

Decidir qué dato contable usa el programa para cada partida y qué hace cuando falta. Las empresas no siempre usan la misma etiqueta XBRL: hay que fijar un concepto principal y alternativas por partida. Incluye el esquema de la base de datos, la elección entre SQLite y DuckDB y el tipo numérico de los importes. Produce `docs/MODELO_DATOS.md`. Es la historia que desbloquea al resto.

**Depende de:** Ninguna

**Subtareas sugeridas (Jira)**

1. Listar las partidas necesarias: ventas, beneficio operativo y neto, deuda, caja, patrimonio, flujo de caja operativo, inversiones (capex), amortizaciones, gastos financieros y acciones en circulación.
2. Asignar a cada partida su concepto XBRL principal y sus alternativas, revisando 3 empresas reales.
3. Definir la regla de años fiscales (etiqueta y fecha de cierre) y de cifras reexpresadas (se usa la última presentada).
4. Definir la regla de datos faltantes: se marca la empresa como incompleta, nunca se rellena.
5. Diseñar el esquema de la base de datos y decidir entre SQLite y DuckDB.
6. Decidir el tipo numérico de los importes (`float` o `Decimal`) y su precisión.
7. Redactar `docs/MODELO_DATOS.md`.
8. Revisión y aprobación.

**Criterios de aceptación**

- Cada partida tiene un concepto principal y alternativas documentados.
- Las reglas de año fiscal, reexpresiones y datos faltantes están escritas con un ejemplo cada una.
- El esquema, la base de datos elegida y el tipo numérico de los importes están documentados.
- `docs/MODELO_DATOS.md` existe y está aprobado.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

### DAT-2 · Spike y fixtures: datos congelados de 3 empresas de prueba

Descargar una sola vez los datos de la SEC de Coca-Cola, J&J y una empresa con años de pérdidas, y guardarlos como ficheros de prueba versionados. Hace el papel del simulador: permite desarrollar y probar todo sin red ni dependencia de la SEC, y es lo que carga el modo `--simulated`.

**Depende de:** DAT-1, BASE-1

**Subtareas sugeridas (Jira)**

1. Elegir la tercera empresa: con pérdidas y datos incompletos, para probar los casos límite.
2. Descargar los datos de las 3 empresas y guardarlos con su fecha de descarga.
3. Añadir los ficheros al repositorio con una suma de verificación.
4. Conectar los fixtures a los adaptadores simulados del composition root, para que `--simulated` los use.
5. Medir el tamaño de los datos y el tiempo de descarga, como base para estimar el universo completo.

**Criterios de aceptación**

- Hay datos de al menos 10 años para Coca-Cola y J&J.
- Los tests leen los fixtures sin acceso a la red.
- `python -m moatscan --simulated` arranca con los datos de las 3 empresas de prueba.
- Tamaño y tiempos medidos y anotados.

**Notas de revisión**

- Los fixtures no se actualizan en silencio: cualquier cambio requiere aprobación y un commit explícito del usuario, porque los resultados esperados de MET-1 y VAL-1 dependen de ellos.

### DAT-3 · Adaptador SEC EDGAR: descarga masiva e incremental

Implementar el adaptador que descarga los estados financieros de todas las empresas de la SEC, preferiblemente con su descarga masiva semanal en lugar de miles de consultas sueltas, y que solo procesa lo que ha cambiado desde la última ejecución.

**Depende de:** BASE-1, DAT-1

**Subtareas sugeridas (Jira)**

1. Implementar la descarga masiva con el User-Agent de la SEC, leyendo el contacto de la configuración local, y con su límite de peticiones.
2. Implementar la detección de cambios para procesar solo lo nuevo.
3. Implementar la reanudación tras un fallo de red.
4. Tests con un servidor simulado que devuelve los fixtures de DAT-2.

**Criterios de aceptación**

- Descarga el universo completo y lo deja listo para normalizar.
- Una segunda ejecución sin cambios en la SEC no vuelve a procesar nada.
- Un corte de red a mitad de descarga se recupera sin empezar de cero.
- Cumple la política de acceso de la SEC.
- El contacto del User-Agent no aparece en el código, en los tests ni en los logs.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

### DAT-4 · Normalización de los estados financieros al modelo común

Convertir los datos de la SEC al modelo de DAT-1: una fila por empresa, año fiscal y partida, con su origen trazable al informe del que sale.

**Depende de:** DAT-2, DAT-6

**Subtareas sugeridas (Jira)**

1. Implementar el mapeo de conceptos con sus alternativas.
2. Aplicar las reglas de año fiscal, reexpresiones y datos faltantes.
3. Guardar con cada cifra su referencia al informe de origen.
4. Tests sobre los 3 fixtures.

**Criterios de aceptación**

- Las partidas normalizadas de Coca-Cola coinciden con las de su informe anual (10-K) en los años usados en MET-1.
- La empresa con datos incompletos queda marcada, sin valores inventados.
- Cada cifra enlaza a su informe de la SEC.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

### DAT-5 · Adaptadores de precios y del bono a 10 años

Implementar los adaptadores del precio de cierre de cada acción y de la rentabilidad del bono del Tesoro a 10 años (FRED).

**Depende de:** BASE-1

**Subtareas sugeridas (Jira)**

1. Elegir la fuente de precios y documentar sus límites.
2. Implementar el adaptador de precios con el último cierre por ticker.
3. Implementar el adaptador del bono a 10 años.
4. Tests con respuestas simuladas.

**Criterios de aceptación**

- Devuelve el último cierre de cada ticker y la rentabilidad del bono del último día hábil.
- Un ticker sin precio queda registrado, sin detener el proceso.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

### DAT-6 · Almacén local y migraciones

Implementar la base de datos de DAT-1 con migraciones versionadas, y guardar con cada ejecución la fecha de los datos y la versión de las reglas usadas.

**Depende de:** BASE-1, DAT-1

**Subtareas sugeridas (Jira)**

1. Crear el esquema inicial y el sistema de migraciones.
2. Implementar el registro de ejecuciones con fecha de datos y versión de reglas.
3. Tests de migración desde una base vacía.

**Criterios de aceptación**

- Migraciones versionadas desde el primer esquema.
- Cada informe se puede reproducir a partir de lo guardado en su ejecución.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

---

## Épica Calidad del negocio

### MET-1 · SPEC · Fórmulas de las métricas con ejemplo resuelto

Fijar la fórmula exacta de cada métrica de calidad y resolverla a mano con las cifras reales de Coca-Cola. Esa hoja de referencia es el vector de prueba de MET-2: si el código no da los mismos números, se revisa el código o la hoja; nunca se ajusta el valor esperado. Produce `docs/METRICAS.md`.

**Depende de:** DAT-1

**Subtareas sugeridas (Jira)**

1. Escribir la fórmula de cada métrica: ROIC, ROE, margen operativo y neto, deuda neta / beneficio, flujo de caja libre / beneficio, crecimiento del beneficio por acción y evolución de las acciones en circulación.
2. Definir los casos límite: patrimonio negativo, años con pérdidas y partidas que faltan.
3. Resolver a mano las métricas de Coca-Cola de los 3 últimos años fiscales en una hoja de referencia, citando cada cifra de su informe anual.
4. Definir la tolerancia aceptada entre el código y la hoja.
5. Redactar `docs/METRICAS.md`.
6. Revisión y aprobación.

**Criterios de aceptación**

- Cada métrica tiene su fórmula y su tratamiento de casos límite documentados.
- La hoja de referencia de Coca-Cola existe y cada cifra cita su informe de origen.
- La tolerancia está definida (propuesta: ±0,5 puntos porcentuales).
- `docs/METRICAS.md` existe y está aprobado.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

### MET-2 · Cálculo de las métricas de calidad a 10 años

Implementar en el dominio el cálculo de las métricas de MET-1 para cada empresa y año, sobre los datos normalizados.

**Depende de:** MET-1, DAT-4

**Subtareas sugeridas (Jira)**

1. Implementar cada métrica como función pura del dominio.
2. Implementar los casos límite de MET-1.
3. Test de referencia contra la hoja de Coca-Cola.
4. Tests de casos límite con la empresa con pérdidas.

**Criterios de aceptación**

- Las métricas de Coca-Cola coinciden con la hoja de MET-1 dentro de la tolerancia.
- Con patrimonio negativo o datos faltantes, la métrica queda como "no aplicable", nunca con un número engañoso.
- Funciona solo con fixtures, sin red.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

### MET-3 · Puntuación de calidad de 0 a 10 con desglose

Combinar las métricas en una puntuación de calidad configurable, con un desglose que explique qué suma y qué resta.

**Depende de:** MET-2

**Subtareas sugeridas (Jira)**

1. Definir los criterios y sus pesos en el fichero de configuración.
2. Implementar el cálculo de la puntuación y su desglose.
3. Tests con las 3 empresas de prueba.

**Criterios de aceptación**

- La puntuación es reproducible con la misma configuración y los mismos datos.
- Cambiar un peso no requiere tocar código.
- El desglose muestra la aportación de cada criterio.
- Coca-Cola y J&J puntúan claramente por encima de la empresa con pérdidas.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

---

## Épica Valoración

### VAL-1 · SPEC · Método de valoración, escenarios y umbrales

Elegir el método de valoración principal y fijar sus supuestos por escenario (prudente, base y optimista), la tasa de descuento y el margen de seguridad mínimo. Se resuelve a mano con Coca-Cola, igual que MET-1, para tener el vector de prueba de VAL-2. Produce `docs/VALORACION.md`.

**Depende de:** MET-1

**Subtareas sugeridas (Jira)**

1. Comparar los métodos candidatos (owner earnings descontados, flujo de caja libre descontado, rentabilidad frente al bono) y elegir el principal.
2. Definir cómo se estima la inversión de mantenimiento para los owner earnings.
3. Definir los supuestos de cada escenario: crecimiento, años de proyección y valor terminal.
4. Definir la tasa de descuento: bono a 10 años más una prima, con un mínimo fijo.
5. Fijar el margen de seguridad inicial.
6. Resolver a mano la valoración de Coca-Cola en los tres escenarios.
7. Redactar `docs/VALORACION.md` y revisarlo.

**Criterios de aceptación**

- Método, supuestos y tasa de descuento documentados.
- Ejemplo de Coca-Cola resuelto en los tres escenarios, con cada supuesto visible.
- Margen de seguridad inicial fijado (propuesta: precio ≤ 70–75 % del valor base).
- `docs/VALORACION.md` existe y está aprobado.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

### VAL-2 · Owner earnings y valor intrínseco por escenarios

Implementar en el dominio el cálculo de los owner earnings y del valor intrínseco por acción en los tres escenarios de VAL-1.

**Depende de:** VAL-1, MET-2

**Subtareas sugeridas (Jira)**

1. Implementar los owner earnings.
2. Implementar el valor intrínseco por escenario con los supuestos de la configuración.
3. Devolver los supuestos junto al resultado, para que la ficha pueda explicarlos.
4. Test de referencia contra el ejemplo de Coca-Cola.

**Criterios de aceptación**

- El valor de Coca-Cola en cada escenario coincide con el ejemplo de VAL-1 (tolerancia propuesta: ±1 %).
- Una empresa con owner earnings negativos sale como "no valorable", nunca con un valor negativo o absurdo.
- Cambiar un supuesto no requiere tocar código.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

### VAL-3 · Margen de seguridad y comparación con el bono

Comparar el precio actual con el valor intrínseco y la rentabilidad del beneficio con la del bono a 10 años.

**Depende de:** VAL-2, DAT-5

**Subtareas sugeridas (Jira)**

1. Calcular el margen de seguridad sobre los escenarios prudente y base.
2. Calcular la rentabilidad del beneficio y compararla con el bono.
3. Tests con precios y bono simulados.

**Criterios de aceptación**

- Con el precio y el bono del ejemplo, el margen de Coca-Cola coincide con VAL-1.
- El resultado indica si la acción rinde más o menos que el bono, y por cuánto.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

---

## Épica Filtro y ranking

### SCR-1 · Motor de reglas configurable

Aplicar a cada empresa las reglas de calidad y valoración desde un fichero de configuración, y registrar por qué se descarta cada una.

**Depende de:** MET-2, VAL-3

**Subtareas sugeridas (Jira)**

1. Definir el formato del fichero de reglas (YAML o TOML) con umbrales y exclusiones por sector.
2. Implementar la lectura y validación del fichero en Infrastructure, que entrega al dominio objetos de valor ya validados.
3. Implementar la evaluación de reglas en orden.
4. Registrar la primera regla que no cumple cada empresa descartada.
5. Guardar la versión del fichero de reglas con cada ejecución.
6. Tests con las 3 empresas de prueba y con ficheros de reglas inválidos.

**Criterios de aceptación**

- Cambiar un umbral no requiere tocar código.
- Cada empresa descartada indica la regla que no cumple.
- Bancos, aseguradoras y REIT se excluyen por su código de sector (SIC), con su motivo.
- Un fichero de reglas inválido detiene la ejecución antes de empezar, con un error claro.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

### SCR-2 · Ranking semanal del universo completo

Ejecutar el ciclo entero sobre todas las empresas y devolver las N mejores oportunidades, ordenadas por calidad y margen de seguridad.

**Depende de:** SCR-1, DAT-3

**Subtareas sugeridas (Jira)**

1. Ejecutar el ciclo sobre el universo completo descargado en DAT-3.
2. Ordenar y seleccionar el top N configurable.
3. Guardar el ranking con su fecha.
4. Medir el tiempo total y la memoria usada.

**Criterios de aceptación**

- El ciclo termina sobre el universo completo y deja el ranking guardado.
- Tiempo y memoria medidos y anotados (dato de entrada para OPS-2).
- Un fallo en una empresa concreta no detiene el resto.

**Notas de revisión**

- Antes de fiarse del ranking, revisar a mano las 10 primeras: es la puerta de la fase 2 de la hoja de ruta.

---

## Épica Fichas e informe

### INF-1 · Ficha por empresa en lenguaje claro

Generar para cada candidata una ficha que explique sus métricas, su valoración, sus señales de alarma y sus argumentos en contra. Con esta historia termina la vertical completa de Coca-Cola.

**Depende de:** MET-3, VAL-3

**Subtareas sugeridas (Jira)**

1. Diseñar la plantilla de la ficha: calidad, valoración, margen, señales de alarma, nivel de confianza y argumentos en contra.
2. Explicar cada métrica con una frase en lenguaje claro.
3. Enlazar cada cifra a su informe de la SEC.
4. Añadir el aviso de que no es asesoramiento financiero.
5. Generar y revisar a mano la ficha de Coca-Cola.

**Criterios de aceptación**

- La ficha de Coca-Cola se genera de principio a fin desde los fixtures, sin red.
- Cada métrica lleva su explicación y su enlace al informe de origen.
- La ficha siempre incluye señales de alarma y argumentos en contra, aunque sean pocos.
- Las empresas difíciles de prever llevan la marca de "baja confianza".
- La ficha nunca dice "comprar" ni "vender" y lleva el aviso de que no es asesoramiento financiero.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

### INF-2 · Informe semanal con glosario

Reunir en un único informe el ranking de la semana, las fichas y los cambios respecto a la semana anterior, legible desde el móvil.

**Depende de:** INF-1, SCR-2

**Subtareas sugeridas (Jira)**

1. Generar el informe en HTML o Markdown.
2. Añadir la sección de altas y bajas respecto a la semana anterior.
3. Añadir el glosario de métricas.
4. Revisar la lectura en el móvil.

**Criterios de aceptación**

- El informe se lee correctamente en el móvil.
- Muestra qué empresas entran y salen del ranking respecto a la semana anterior.
- Cada métrica enlaza a su definición en el glosario.
- El informe lleva el aviso de que no es asesoramiento financiero y nunca dice "comprar" ni "vender".

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

---

## Épica Operación

### OPS-1 · Ejecución semanal programada, con registro y reintentos

Lanzar el ciclo completo cada semana sin intervención, en la Raspberry Pi o en el PC, con registro de cada ejecución y aviso si algo falla.

**Depende de:** INF-2

**Subtareas sugeridas (Jira)**

1. Programar la ejecución con cron (Linux) o el Programador de tareas (Windows).
2. Implementar el registro de ejecuciones y errores.
3. Implementar los reintentos ante fallos de red.
4. Avisar cuando una ejecución falla.

**Criterios de aceptación**

- El informe se genera solo cada semana.
- Un fallo de red se reintenta y, si persiste, se avisa.
- 4 semanas seguidas funcionando sin intervención (puerta de la fase 3).

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

### OPS-2 · Prueba de rendimiento en la Raspberry Pi

Medir en la Raspberry Pi una ejecución completa sobre el universo y decidir si sirve como servidor de producción.

**Depende de:** SCR-2

**Subtareas sugeridas (Jira)**

1. Instalar el programa en la Raspberry Pi con un SSD por USB.
2. Medir el tiempo total, la memoria máxima y el espacio en disco de una ejecución completa.
3. Documentar los resultados y la decisión de hardware.

**Criterios de aceptación**

- Tiempo, memoria y disco medidos y documentados.
- Decisión de hardware de producción registrada (Raspberry Pi o PC).

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

### OPS-3 · Envío del informe

Enviar el informe semanal por correo o por Telegram, para leerlo en el móvil sin entrar a la máquina.

**Depende de:** INF-2

**Subtareas sugeridas (Jira)**

1. Elegir el canal: correo o Telegram.
2. Implementar el envío con las credenciales fuera del código.
3. Tests con un canal simulado.

**Criterios de aceptación**

- El informe llega cada semana por el canal elegido.
- Las credenciales están en un fichero local, fuera del repositorio.
- Un fallo de envío no detiene el ciclo y queda registrado.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

---

## Épica Vigilancia y alertas (posterior al MVP)

### VIG-1 · Seguimiento de la cartera propia

Aplicar la misma lente a las acciones de la cartera: con cada informe nuevo de la SEC, comparar con el anterior y señalar si algo fundamental ha cambiado.

**Depende de:** INF-2

**Subtareas sugeridas (Jira)**

1. Definir el fichero de la cartera propia, local e ignorado por Git.
2. Comparar cada informe trimestral o anual nuevo con el anterior.
3. Resaltar los cambios que superan los umbrales configurados.

**Criterios de aceptación**

- Cada acción de la cartera tiene su ficha en el informe semanal.
- Un cambio relevante en calidad, deuda o valoración aparece resaltado con su motivo.
- Si no ha cambiado nada fundamental, la ficha lo dice explícitamente.
- El fichero de la cartera no está en el repositorio ni aparece en los logs.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)

### VIG-2 · Alertas del Señor Mercado

Avisar entre semanas cuando una empresa de calidad cae por debajo de su valor estimado, para aprovechar el pánico en lugar de seguirlo.

**Depende de:** SCR-2, DAT-5

**Subtareas sugeridas (Jira)**

1. Revisar a diario los precios de las empresas que superan el umbral de calidad.
2. Disparar la alerta cuando el margen de seguridad supera su umbral.
3. Limitar la frecuencia de las alertas.

**Criterios de aceptación**

- Solo alerta si la calidad y el margen superan sus umbrales a la vez.
- Como máximo una alerta por empresa y semana.
- Cada alerta enlaza a la ficha de la empresa.

**Notas de revisión**

(espacio para comentarios antes de cargar en Jira)
