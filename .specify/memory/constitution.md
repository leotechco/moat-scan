# Constitución del Proyecto

## Principio 1 — Separación estricta por capas (arquitectura hexagonal)

El dominio no conoce infraestructura. Ninguna entidad, value object, regla o interfaz de puerto en `domain/` puede depender de la red, del disco, de una base de datos, de una librería HTTP, de un formato de serialización o de cualquier framework externo, ni saber que los datos vienen de la SEC o de FRED. La dirección de dependencia es siempre `infrastructure` → `application` → `domain`. Un cambio de fuente de datos, de base de datos o de formato del informe nunca debe forzar un cambio en `domain/`.

Las métricas, la puntuación y la valoración son funciones puras del dominio: los mismos datos y la misma configuración dan siempre el mismo resultado.

## Principio 2 — El contrato externo es la fuente de verdad, no el código

Las cifras salen de los informes presentados a la SEC, y las fórmulas, supuestos y umbrales salen de las specs aprobadas de modelo de datos, métricas y valoración. El código no los reinterpreta unilateralmente: se adapta a ellos, nunca al revés. Cambiar una fórmula, un umbral o un supuesto es una decisión explícita que sube la versión de las reglas, no un ajuste silencioso. Si la spec no define algo, se pregunta y se documenta; no se inventa en el código.

Cuando los datos XBRL difieren del informe anual, o una empresa usa conceptos que el modelo no prevé, MoatScan no oculta la diferencia: se documenta, se avisa al usuario y se decide de forma explícita cómo tratarla.

## Principio 3 — Resiliencia ante fallas de dependencias externas

Cualquier fuente o servicio externo del que MoatScan dependa (la SEC, la fuente de precios, FRED, el canal de envío del informe) puede caerse, limitar peticiones, tardar en responder o devolver datos malformados en cualquier momento, y el programa debe seguir funcionando sin intervención manual. Toda petición tiene timeout y reintentos acotados; ninguna operación puede quedar esperando para siempre una respuesta que no llega. Una descarga interrumpida se reanuda sin empezar de cero.

El fallo de una empresa concreta no detiene el ciclo: se registra, se cuenta y aparece en el informe. Un fallo en el envío del informe no invalida el cálculo ya guardado.

El acceso a las fuentes es respetuoso: se cumple la política de acceso de la SEC, se prefiere la descarga masiva e incremental, y no se descarga dos veces lo que no ha cambiado.

## Principio 4 — Recursos acotados, nunca crecimiento silencioso

MoatScan tiene que funcionar en una Raspberry Pi. Procesa el universo por empresa o por lotes, sin cargarlo entero en memoria, y su consumo de memoria, disco y tiempo se mide y se mantiene dentro de lo que el hardware de producción permite. Memoria sin límite no es una opción.

Cada recurso (conexión, fichero, base de datos) tiene un dueño y un cierre claro. Lo que se descarta, se omite o falla queda contado y visible en el registro de la ejecución, nunca invisible.

## Principio 5 — Testeable sin los sistemas reales externos

Toda funcionalidad que dependa de un sistema externo (la SEC, la fuente de precios, FRED, el disco, el envío) debe poder verificarse contra un doble de prueba que implemente el mismo contrato, sin acceso a internet. `domain/` y `application/` se prueban como Python puro. El reloj se inyecta, de modo que las pruebas sean deterministas y sin esperas reales. Si una funcionalidad solo se puede probar contra la fuente real, está mal diseñada.

Los cálculos se validan contra una hoja de referencia resuelta a mano con datos reales congelados. Cuando el código y la hoja no coinciden, se busca el error; nunca se ajusta el valor esperado para que el test pase. Los fixtures no cambian sin una decisión explícita.

La misma suite de contrato debe poder ejecutarse también contra las fuentes reales, fuera de la integración continua, para comprobar que los dobles de prueba son fieles.

## Principio 6 — Versionado explícito y rechazo de lo no soportado

Cada ejecución guarda la fecha de los datos, la versión de las reglas y la versión del programa, de modo que cualquier informe se pueda regenerar y comparar. Los umbrales, pesos y supuestos viven en configuración versionada, no en el código. El programa sigue versionado semántico, y un cambio de reglas que altera los resultados se anuncia, no aparece en silencio.

MoatScan detecta y rechaza explícitamente lo que no sabe tratar, con un motivo claro, en vez de producir un resultado ambiguo: una configuración inválida detiene la ejecución antes de empezar, y una empresa cuyo tipo de estados financieros no encaja en el modelo (bancos, aseguradoras, REIT) queda excluida con su motivo.

## Principio 7 — Honestidad y trazabilidad de los datos

Un dato que falta no se inventa: no se rellena, no se interpola y no se sustituye por cero. La métrica afectada queda como "no aplicable" y la empresa como incompleta, con el motivo visible. Ningún cálculo produce un número engañoso en lugar de reconocer que no se puede calcular.

Cada cifra es trazable hasta el informe de la SEC del que sale, y el mapeo de conceptos XBRL a partidas del modelo vive en un solo lugar (el adaptador de la SEC), nunca repartido por el código. Quien lee una ficha puede comprobar cualquier número en su origen.

## Principio 8 — Prudencia por diseño

MoatScan sigue la disciplina de Buffett: calidad primero y precio después. La puntuación de calidad no usa el precio, y una empresa mediocre no se convierte en candidata por estar barata. El valor intrínseco se presenta siempre como un rango de escenarios con sus supuestos visibles, nunca como un número exacto, y el margen de seguridad se mide sobre los escenarios prudentes. Ante la duda, el programa se equivoca por el lado conservador: "no valorable" o "baja confianza" antes que un valor dudoso.

MoatScan señala y ordena oportunidades, y explica por qué cada una lo es. No da órdenes de compra o venta, no da consejo personalizado, no ejecuta operaciones ni se conecta a brókeres: la decisión es siempre de la persona. Los datos personales (cartera propia, contacto, credenciales) viven solo en la máquina del usuario, fuera del repositorio, y nunca aparecen en el código, en los tests ni en los logs.

## Principio 9 — Explicabilidad ante todo

MoatScan es una herramienta de aprendizaje: cada resultado explica su porqué. Cada empresa descartada indica la regla que no cumple. Cada ficha muestra el desglose de su puntuación, una explicación en lenguaje claro de cada métrica, sus señales de alarma y sus argumentos en contra. Una puntuación que no se puede explicar no se publica.

Se prefiere lo simple: un proceso, una base de datos local, un fichero de configuración y un informe. No se añade un servicio, una dependencia o una capa de abstracción que la historia en curso no necesite.

## Gobernanza

- Todo `plan.md` de una feature debe revisarse contra estos principios antes de pasar a `tasks.md`. Si un plan viola alguno, se corrige el plan — no se relaja el principio para acomodarlo.
- Un plan no puede contradecir las specs aprobadas de modelo de datos, métricas y valoración. Si el plan necesita algo que esas specs no definen, se vuelve a la spec; no se resuelve dentro del plan.
- Modificar esta constitución requiere una decisión explícita y documentada del usuario, no una inferencia del agente durante una tarea de implementación.
