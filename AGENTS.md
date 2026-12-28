# AGENTS.md

Instrucciones operativas para cualquier agente de IA (Claude Code u otro) que trabaje en este repositorio.

## 1. Contexto del proyecto

Este repositorio implementa, en Python, **MoatScan**: un buscador de oportunidades de inversion con la filosofia de Warren Buffett. Recorre todas las empresas cotizadas en EE. UU. que presentan informes a la SEC, mide la calidad de cada negocio con 10 anios de estados financieros, estima su valor intrinseco por escenarios y lo compara con el precio. Cada semana genera un informe con las mejores candidatas y una ficha explicada de cada una.

Es un proyecto **de aprendizaje**: el objetivo es entender por que una empresa es buena o esta barata, no solo obtener una lista. Cada resultado tiene que poder explicarse.

Responsabilidades de MoatScan:

- Descarga masiva e incremental de los estados financieros de la SEC (EDGAR, XBRL), respetando su politica de acceso.
- Descarga del precio de cierre de cada accion y de la rentabilidad del bono del Tesoro a 10 anios (FRED).
- Normalizacion de los estados financieros a un modelo comun, con cada cifra trazable al informe de la SEC del que sale.
- Metricas de calidad (ROIC, margenes, deuda, conversion a caja, dilucion) y puntuacion de calidad con desglose.
- Valoracion: owner earnings, valor intrinseco en tres escenarios, margen de seguridad y comparacion con el bono.
- Filtro configurable y ranking semanal del universo completo.
- Fichas por empresa e informe semanal en lenguaje claro, con senales de alarma y argumentos en contra.
- Ejecucion programada, con registro de cada ejecucion y envio del informe.
- Vigilancia de la cartera propia y alertas de precio: **fuera del MVP**; se especificaran despues.

**Fuera de alcance de este repositorio**: comprar o vender acciones, conectarse a un broker, el analisis tecnico o de corto plazo, la prediccion de precios y cualquier recomendacion personalizada. MoatScan senala candidatas para estudiar; la decision es siempre del usuario.

**Plataforma.** Se desarrolla en Windows y corre en produccion en Linux sobre una Raspberry Pi de 64 bits (aarch64) o en el mismo PC, segun lo que decida la prueba de rendimiento. El mismo codigo funciona en las dos plataformas: no hay adaptadores exclusivos de un sistema operativo.

El repositorio se organiza con **arquitectura hexagonal**.

## 2. Estructura de carpetas

El proyecto usa arquitectura hexagonal (Ports & Adapters) organizada en tres paquetes dentro de `src/moatscan/`:

- **`domain/`** — Entidades, value objects y reglas puras: metricas, puntuacion, valoracion y reglas del filtro. Sin red, sin disco, sin base de datos y sin librerias de terceros: solo la biblioteca estandar. Define las interfaces (puertos) que el resto del sistema implementa o consume. Los puertos del dominio son cinco: estados financieros, precios, tipo libre de riesgo, almacen y publicacion del informe. El reloj se inyecta como dependencia. No se inventan puertos adicionales sin consultarlo.
- **`application/`** — Casos de uso que orquestan el dominio: actualizar datos, calcular metricas, valorar, filtrar y generar el informe. Depende de `domain/`, nunca de `infrastructure/`. No sabe si los datos vienen de la SEC, de un fichero o de un doble de prueba.
- **`infrastructure/`** — Adaptadores concretos: cliente de SEC EDGAR, fuente de precios, FRED, base de datos local, generacion y envio del informe, lectura de la configuracion y CLI. Implementa los puertos definidos en `domain/`. Es la unica capa que hace E/S y que puede depender de librerias externas. Aqui vive tambien el **composition root**, que decide que adaptador concreto (real o simulado con fixtures) se conecta a cada puerto. El punto de entrada (`__main__.py`) solo arranca el composition root y no contiene logica.

Regla de dependencia: `infrastructure` → `application` → `domain`, nunca al reves. `domain` no importa nada de los otros dos paquetes. Esta regla se verifica automaticamente en CI con `import-linter`.

La configuracion (umbrales, pesos y supuestos de valoracion) se lee y se valida en `infrastructure/` y llega al dominio como objetos de valor. El dominio no lee ficheros.

## 3. Manejo de Git

- El control de versiones lo maneja **unicamente el usuario**.
- El agente **puede**: leer el historial (`git log`), ver diffs (`git diff`), y revisar el estado (`git status`) para entender contexto o verificar cambios.
- El agente **no puede, bajo ninguna circunstancia**: hacer `git add`, `git commit`, `git push`, `git checkout` destructivo, ni ninguna otra operacion que modifique el historial o el estado del repositorio remoto/local.
- Si una tarea parece requerir un commit, el agente debe dejar los cambios listos en el working directory y pedirle al usuario que confirme y haga el commit el mismo.

## 4. Aprobacion de cambios de codigo

- Ninguna generacion de codigo (crear archivo nuevo, editar uno existente, refactor, etc.) se aplica sin aprobacion previa del usuario.
- La aprobacion es **por archivo individual**: el agente propone un archivo a la vez (contenido completo o el diff, segun corresponda) junto con una explicacion breve de que hace y por que. Solo tras la aprobacion explicita de ese archivo, el agente lo escribe/edita, y recien ahi pasa a proponer el siguiente.
- No se agrupan varios archivos en una sola propuesta, aunque pertenezcan a la misma tarea o historia.
- Esto aplica a todo el codigo de produccion y de tests. No aplica a lectura, exploracion o analisis del repo, que el agente puede hacer libremente para entender contexto.
- Agregar una dependencia de terceros o modificar `pyproject.toml`, el fichero de bloqueo de dependencias o el workflow del CI tambien requiere aprobacion previa. Toda dependencia debe tener paquetes precompilados (wheels) para Windows x86_64 y Linux aarch64, o ser Python puro.
- Los **fixtures** (datos congelados de la SEC) y la **hoja de referencia** de Coca-Cola tampoco se modifican sin aprobacion: los resultados esperados de los tests dependen de ellos.

## 5. Idioma

- **Documentacion del proyecto** (`docs/`, specs de features, READMEs, docstrings, textos del informe): en **espanol**, manteniendo un tono tecnico y directo.
- **Comentarios en el codigo**: en **espanol**, pero solo con caracteres ASCII: sin tildes (a, e, i, o, u) ni la letra enie (se escribe "ni", ej. "senal" -> "senial"). Evita errores de encoding en algunos IDEs y en la consola de Windows.
- **Comentarios sin referencias a documentos externos**: un comentario no debe mencionar `AGENTS.md`, ni archivos de specs (`spec.md`, `plan.md`, `tasks.md`, `constitution.md`), ni los documentos de metricas, valoracion o arquitectura, ni etiquetas que vienen de esos documentos o de Jira (`Principio 3`, `T015`, ni claves de historias como `DAT-1`, `MET-2`, `VAL-1` o `BASE-1`). El comentario explica el motivo directamente (la razon financiera o tecnica), sin apuntar a un documento externo para que el lector entienda por que.
- **Resto del codigo** (nombres de modulos, clases, funciones, variables, tipos, mensajes de error y de log, etc.): en **ingles**, siguiendo PEP 8 (ver seccion 6). Es decir, el codigo se lee en ingles; se explica en espanol.
- **Terminos financieros en el codigo**: el nombre estandar en ingles (`owner_earnings`, `free_cash_flow`, `margin_of_safety`, `roic`), sin traducir ni abreviar de forma propia.

## 6. Convenciones de codigo Python

### 6.1 Nombres y visibilidad

- Modulos, funciones, metodos y variables en `snake_case`; clases en `PascalCase`; constantes de modulo en `SCREAMING_SNAKE_CASE`.
- Acronimos tratados como palabras en las clases: `SecEdgarClient`, `XbrlConcept`, `FredClient` — nunca `SECEdgarClient` ni `XBRLConcept`.
- Lo que no forma parte de la interfaz de un modulo empieza por `_`. Cada paquete declara lo que exporta en su `__init__.py`.
- Brevedad en alcances pequenos (`i`, `row`); nombres mas descriptivos cuanto mayor el alcance.

### 6.2 Paquetes y modulos

- Todo en minusculas, sin guiones; guion bajo solo si mejora mucho la lectura.
- Nombres cortos y descriptivos, basados en lo que el modulo *provee*, no en lo que *contiene*.
- Evitar nombres genericos: `utils`, `common`, `helpers`, `misc`, `base`.
- Un modulo por responsabilidad; nada de modulos de cientos de funciones sueltas.

### 6.3 Tipos e inmutabilidad

- Tipado estatico en todo el codigo, verificado con `mypy --strict`. Sin `Any` salvo en el borde con librerias externas, y comentado.
- Modelos del dominio como `@dataclass(frozen=True, slots=True)`, tambien para los valores con significado (importe, porcentaje, anio fiscal, ticker).
- Jerarquias cerradas para estados, resultados y errores, de modo que los `match` sean exhaustivos (`typing.assert_never` en la rama final).
- Un valor ausente se modela de forma explicita (`None` tipado o un tipo `NotApplicable`), nunca con `0`, `NaN` ni `-1`.
- Colecciones expuestas como tipos inmutables (`tuple`, `Mapping`); nada de listas mutables compartidas.

### 6.4 Manejo de errores

- Los errores esperados (fuente no disponible, limite de peticiones, respuesta malformada, dato faltante, configuracion invalida) son **errores tipados**: una jerarquia propia de excepciones, distinguibles con `except` por tipo.
- Manejo temprano con guard clauses y retorno temprano, sin anidar el flujo normal.
- Nunca tragar excepciones con un `except` vacio ni con `except Exception: pass`. Si se ignora un error a proposito, se comenta por que y se registra.
- Mensajes de error en ingles, en minuscula y sin punto final, con el ticker o el CIK afectado cuando aplique: `raise MissingFactError(f"no revenue fact for cik {cik} in fy {year}")`.
- Se encadena la causa original con `raise ... from err`.
- Un fallo en una empresa concreta no detiene el ciclo: se registra, se cuenta y se sigue con la siguiente.

### 6.5 E/S, red y concurrencia

- Toda peticion de red tiene timeout y reintentos acotados con espera exponencial, y falla con un error tipado.
- El dominio y la aplicacion son sincronos. La concurrencia, si se usa, se limita a la descarga y vive en `infrastructure/`.
- El universo se procesa por empresa o por lotes, sin cargarlo entero en memoria: tiene que caber en una Raspberry Pi.
- El contacto del User-Agent de la SEC, las claves de API y las credenciales de envio se leen de configuracion local fuera del repositorio. Nunca se escriben en el codigo, en los tests ni en los logs.
- Cada recurso (conexion HTTP, fichero, base de datos) se abre con `with` y tiene un dueno claro.

### 6.6 Plataforma

- El mismo codigo corre en Windows x86_64 y en Linux aarch64, sin ramas por sistema operativo salvo que sea inevitable (y entonces ambas variantes son reales y se prueban en CI).
- Rutas con `pathlib`, nunca concatenando cadenas ni con separadores escritos a mano.
- Ficheros de texto siempre con `encoding="utf-8"` explicito.
- Nada depende de la shell: la programacion semanal (cron o el Programador de tareas) solo llama a la CLI.

### 6.7 Datos de la SEC y calculo financiero

- El mapeo de conceptos XBRL a partidas del modelo comun vive en un unico lugar del adaptador de la SEC. Ningun modulo fuera de ese adaptador interpreta etiquetas, unidades ni periodos de XBRL.
- La normalizacion es explicita: unidades (USD, acciones), periodo (anual por fecha de cierre) y cifra reexpresada (se usa la ultima presentada), segun el modelo de datos.
- Las formulas viven en el dominio como funciones puras, una por metrica, y siguen exactamente las especificadas en `docs/METRICAS.md` y `docs/VALORACION.md`.
- La division por cero, el patrimonio negativo y los anios con perdidas se tratan de forma explicita segun la spec; nunca producen `inf`, `NaN` ni un numero enganoso.
- Las cifras por accion usan acciones diluidas, salvo que la spec diga otra cosa.

### 6.8 Formato, logging y herramientas

- `ruff format` para formato y `ruff check` como linter: no hay debate de estilo, se aplica automatico.
- `mypy --strict` y `import-linter` antes de dar por terminada cualquier tarea de codigo.
- Logging con `logging` de la biblioteca estandar, con atributos en `extra` en vez de concatenar texto. Sin `print` fuera de la CLI. El dominio no registra logs: devuelve resultados y errores.

### 6.9 Tests

- `pytest`, parametrizados (`pytest.mark.parametrize`) siempre que aplique. La suite normal no sale a internet.
- Los tests de `domain/` y `application/` son puros: sin red, sin disco real y sin base de datos real.
- Los adaptadores se prueban contra los **fixtures** de la SEC (Coca-Cola, Johnson & Johnson y una empresa con perdidas y datos incompletos) o contra servidores simulados.
- Los **tests de referencia** comparan el calculo con la hoja de Coca-Cola resuelta a mano, con la tolerancia definida en la spec. Si no coinciden, el error esta en el codigo o en la hoja y se revisa; nunca se ajusta el valor esperado para que el test pase.
- Deterministas: el reloj se inyecta como dependencia (nunca `datetime.now()` ni `date.today()` directo en `domain/` ni `application/`) y no hay esperas reales ni dependencia del orden de ejecucion.
- Se ejecutan en CI en Linux y en Windows.
- Las pruebas contra las fuentes reales van marcadas (`pytest -m live`) y quedan fuera de CI.

### 6.10 Resumen rapido

| Concepto | Recomendado | Evitar |
|---|---|---|
| Mutabilidad | `dataclass(frozen=True)`, `tuple` | Listas y diccionarios mutables compartidos |
| Datos faltantes | `None` tipado o `NotApplicable` explicito | `0`, `NaN`, `-1`, rellenar o interpolar |
| Errores | Jerarquia tipada, un fallo por empresa no para el ciclo | `except` vacio, cadenas magicas |
| Umbrales | Fichero de configuracion versionado | Numeros magicos en el codigo |
| XBRL | Mapeo en un solo lugar del adaptador | Etiquetas XBRL repartidas por el codigo |
| Hora | Reloj inyectado | `datetime.now()` en dominio o aplicacion |
| Red | Timeout, reintentos, politica de la SEC | Bucles de peticiones sin limite |
| Secretos | Configuracion local fuera del repo | Contactos o claves en el codigo o en logs |

## 7. Reglas del dominio que no se pueden violar

- **Nunca se inventan datos.** Un dato que falta no se rellena, no se interpola y no se estima. La metrica afectada queda como "no aplicable" y la empresa como incompleta, con el motivo visible.
- **Cada cifra es trazable.** Toda cifra normalizada guarda su referencia al informe de la SEC del que sale (numero de acceso, concepto XBRL y periodo). La ficha enlaza a ese informe.
- **Calidad primero, precio despues.** La puntuacion de calidad no usa el precio. El precio solo entra en la valoracion y el margen de seguridad. Una empresa mediocre no se vuelve candidata por estar barata.
- **El valor intrinseco es un rango.** Se calcula siempre en tres escenarios (prudente, base y optimista) con los supuestos visibles. Nunca se presenta un unico numero como "el valor".
- **Prudencia ante la duda.** El margen de seguridad se mide sobre los escenarios prudente y base. Una empresa con owner earnings negativos o dificil de prever sale como "no valorable" o "baja confianza", nunca con un valor absurdo.
- **Fuera del circulo de competencia.** Bancos, aseguradoras y REIT se excluyen por su codigo SIC, porque sus estados financieros no encajan en estas metricas.
- **Reglas en configuracion.** Umbrales, pesos, supuestos de escenarios y margen de seguridad viven en el fichero de configuracion, no en el codigo.
- **Reproducibilidad.** Cada ejecucion guarda la fecha de los datos, la version de las reglas y la version del programa. Un informe se puede regenerar a partir de lo guardado.
- **Explicacion siempre.** Cada empresa descartada indica la regla que no cumple. Cada ficha incluye el desglose de la puntuacion, las senales de alarma y los argumentos en contra, aunque sean pocos.
- **Oportunidades, no ordenes.** MoatScan senala y ordena oportunidades y explica por que, pero no dice "comprar" ni "vender" ni da consejo personalizado: habla de candidatas y de margen de seguridad. El informe lleva un aviso de que no es asesoramiento financiero.
- **Datos personales fuera del repositorio.** La cartera propia, el contacto del User-Agent y las credenciales viven en ficheros locales ignorados por Git.

## 8. Fuente de verdad y vacios de especificacion

- Los informes presentados a la SEC son la fuente de verdad de las cifras. Si un dato de XBRL no cuadra con el informe anual (10-K), se avisa al usuario; no se corrige en silencio.
- Las specs aprobadas de modelo de datos, metricas y valoracion mandan sobre cualquier otra descripcion. Si el codigo y la spec difieren, se avisa al usuario; no se resuelve en silencio.
- Si algo no esta definido, el agente **pregunta y no lo inventa**. Pendientes conocidos:
  - Version minima de Python y gestor de dependencias (BASE-1).
  - Base de datos: SQLite o DuckDB (DAT-1).
  - Tipo numerico para los importes: `float` o `Decimal` (DAT-1).
  - Fuente de precios (DAT-5).
  - Formato del fichero de reglas: YAML o TOML (SCR-1).
  - Formato del informe y canal de envio (INF-2, OPS-3).
  - Hardware de produccion (OPS-2).
- Si una decision de diseno no esta cubierta por los documentos de referencia, se consulta antes de implementar.
- El agente no da opiniones de inversion sobre empresas concretas al trabajar en el codigo: los ejemplos son vectores de prueba, no recomendaciones.

## 9. Flujo de trabajo SDD

- Se trabaja **una historia a la vez**, en el orden de dependencias del documento de historias. Se pueden trabajar juntas varias historias agrupadas en una spec cuando el usuario lo decide; cada una conserva sus propios criterios de aceptacion y su propio estado de "hecha", y las tareas se etiquetan por historia.
- Antes de proponer codigo, el agente lee los criterios de aceptacion de la historia y confirma que entiende el alcance.
- No se toca nada fuera del alcance de la historia o del grupo en curso. Si se detecta un problema ajeno, se reporta sin corregirlo.
- Una historia esta terminada cuando cumple todos sus criterios de aceptacion y pasan `ruff`, `mypy`, `import-linter` y los tests.
- Las historias de tipo SPEC producen documentacion en `docs/`, no codigo.
- La constitucion vive en `.specify/memory/constitution.md`. Todo `plan.md` se revisa contra ella antes de pasar a `tasks.md`.

## 10. Documentos de referencia

Estan en la carpeta `docs/`:

- `HISTORIAS_SDD.md` — desglose de historias y specs, con criterios de aceptacion, subtareas, dependencias y ruta por oleadas.
- `ARCHITECTURE.md` — arquitectura tecnica: capas, puertos, adaptadores, composition root y tabla de decisiones.

Se crean con las historias SPEC:

- `MODELO_DATOS.md` — partidas, conceptos XBRL y alternativas, reglas de anio fiscal, reexpresiones y datos faltantes, y esquema de la base de datos.
- `METRICAS.md` — formula y casos limite de cada metrica, con la hoja de referencia de Coca-Cola y su tolerancia.
- `VALORACION.md` — metodo, escenarios, tasa de descuento y margen de seguridad, con el ejemplo resuelto de Coca-Cola.

### Fuentes externas de referencia

- SEC EDGAR: API de datos XBRL (`companyfacts`, descarga masiva) y su politica de acceso justo (User-Agent con contacto y limite de peticiones por segundo).
- FRED: serie de la rentabilidad del bono del Tesoro a 10 anios.
- Informes anuales (10-K) de Coca-Cola: base de la hoja de referencia. Son una fuente de comprobacion, no un contrato: si difieren de XBRL, se avisa al usuario.

## 11. Comandos del repositorio

Son los comandos previstos para la base del proyecto; se confirman en BASE-1 junto con el gestor de dependencias y deben coincidir con lo que corra el CI (`.github/workflows/ci.yml`). Funcionan igual en PowerShell y en una shell POSIX.

```
# formato y lint
ruff format --check .
ruff format .
ruff check .

# tipos (configuracion en pyproject.toml)
mypy

# limites entre capas
lint-imports

# tests (sin red)
pytest

# pruebas contra las fuentes reales (fuera del CI)
pytest -m live

# ejecutar con adaptadores simulados (fixtures, sin red)
python -m moatscan --simulated
```

Notas:

- La regla de capas vive en los contratos de `import-linter` dentro de `pyproject.toml`. Al tocar esos contratos hay que probar una violacion deliberada (por ejemplo, importar `infrastructure` desde `domain`) y comprobar que la herramienta la detecta.
- La prohibicion de `datetime.now()` y `date.today()` en `domain/` y `application/` se hace cumplir con una regla de lint o un test de arquitectura que se define en BASE-1, y se prueba de la misma forma con una violacion deliberada.
- El flag `--simulated` conecta los adaptadores de fixtures en el composition root; sin el, MoatScan usa las fuentes reales y necesita la configuracion local (contacto del User-Agent).
