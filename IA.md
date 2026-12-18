# IA --- Uso de inteligencia artificial en el análisis GUNJOP

## 1. Objetivo de este documento

Registrar qué aportó la IA durante el desarrollo del análisis de
acarreo, qué aspectos se revisaron o corrigieron y qué decisiones
metodológicas se mantuvieron bajo validación humana.

La IA se utilizó como apoyo para estructurar el trabajo, proponer
código, explicar resultados, detectar errores y preparar materiales de
comunicación. **No sustituyó la validación de datos, la interpretación
del personal operacional ni la confirmación de unidades y definiciones
de las señales.**

## 2. Qué aportó la IA

### 2.1 Estructura metodológica

La IA ayudó a organizar el análisis en módulos:

-   Diagnóstico y caracterización de datos.
-   Producción y productividad.
-   Tiempos de ciclo.
-   Identificación de pérdidas operacionales.
-   Desempeño comparativo de equipos.
-   Rutas y telemetría.
-   Señales de combustible y caudal.
-   Análisis espacial de velocidad y pendiente relativa.
-   Diagnóstico integral y priorización.

Esta estructura permitió separar el análisis descriptivo, la
identificación de oportunidades y las validaciones pendientes.

### 2.2 Definiciones y cálculos operacionales

Se propusieron definiciones para descomponer el ciclo:

-   Duración total: `fin - llega_carguio`.
-   Espera en carguío: `sale_cargado - llega_carguio`.
-   Transporte cargado: `llega_descarga - sale_cargado`.
-   Espera en descarga: `sale_vacio - llega_descarga`.
-   Retorno vacío: `fin - sale_vacio`.

También se propuso describir las distribuciones con promedio, mediana,
percentiles y medidas de variabilidad, evitando depender únicamente de
promedios.

Estas definiciones deben mantenerse alineadas con los eventos reales
registrados por el sistema de despacho y validarse con el área
operacional.

### 2.3 Código y análisis

La IA apoyó en la elaboración y revisión de código Python/Pandas para:

-   Consultar datos desde PostgreSQL.
-   Normalizar identificadores de camiones.
-   Calcular indicadores por camión, turno, ruta y etapa.
-   Asociar temporalmente registros de telemetría con intervalos de
    ciclos.
-   Construir estadísticas y visualizaciones.
-   Exportar resultados a CSV y CSV comprimido.
-   Identificar registros y segmentos candidatos para revisión.

### 2.4 Interpretación y comunicación

La IA ayudó a convertir tablas e indicadores en mensajes operacionales,
por ejemplo:

-   La importancia de la variabilidad entre ciclos.
-   La participación del retorno vacío, transporte cargado y espera en
    carguío.
-   La priorización de rutas con tiempos elevados.
-   La necesidad de comparar camiones bajo condiciones equivalentes.
-   La distinción entre excedente estadístico y tiempo realmente
    recuperable.

También apoyó la elaboración de una presentación ejecutiva, organizando
los resultados en una secuencia: caracterización, productividad,
tiempos, pérdidas, rutas, equipos, telemetría y acciones.

## 3. Qué se corrigió o ajustó

La IA propuso soluciones iniciales que se tuvieron que revisar frente a
los datos, los errores de ejecución o las limitaciones de
interpretación. Los principales ajustes fueron:

### 3.1 Identificadores de camiones

**Situación encontrada:** en ciclos aparecen códigos como `CA01`,
mientras que en telemetría aparecen como `CA-01`.

**Ajuste:** se propuso normalizar los identificadores eliminando guiones
y espacios y convirtiéndolos a mayúsculas.

**Por qué importa:** sin una clave consistente, las uniones entre ciclos
y telemetría pueden perder registros o asociar equipos incorrectamente.

**Validación requerida:** comprobar que cada identificador normalizado
corresponda inequívocamente al mismo equipo.

### 3.2 Asociación temporal de telemetría y fases

**Problema:** un enfoque con bucles anidados y máscaras repetidas sobre
cientos de miles de registros produjo un error de memoria
(`MemoryError`).

**Corrección propuesta:** reemplazar la asignación repetitiva por una
asociación temporal con `pandas.merge_asof`, ordenando los registros por
tiempo y agrupando por camión.

**Precaución añadida:** `merge_asof` asigna el intervalo cuyo inicio es
el más reciente. Si existen intervalos superpuestos para un mismo
camión, la asignación puede ser ambigua. Por ello, debe comprobarse que
los intervalos no se solapen o establecer una regla explícita para
resolverlos.

### 3.3 Exportación de resultados

**Problema:** la exportación de múltiples DataFrames a CSV produjo
`OSError: [Errno 28] No space left on device`.

**Corrección propuesta:** comprimir las salidas como archivos `.csv.gz`,
mostrar el tamaño de cada archivo y reducir exportaciones voluminosas
cuando sea necesario.

**Precaución añadida:** la compresión no resuelve el problema si la
unidad de almacenamiento ya está llena. Se debe revisar el espacio
disponible y limpiar únicamente archivos temporales o salidas
prescindibles, nunca las tablas fuente.

### 3.4 Visualización de telemetría

**Problema:** graficar todos los registros de telemetría podía consumir
demasiada memoria.

**Ajuste:** utilizar muestras limitadas para las visualizaciones y
conservar las estadísticas calculadas sobre el conjunto que corresponda.

**Por qué importa:** evita que la generación de gráficos interrumpa el
notebook. La muestra debe documentarse y no confundirse con el conjunto
completo.

### 3.5 Interpretación de pendiente

**Problema:** el cálculo de `pendiente_pct` devolvía valores nulos
porque las banderas de confirmación de unidades y coordenadas estaban
desactivadas.

**Ajuste metodológico:** mantener la pendiente física sin validar y
permitir únicamente análisis exploratorios de pendiente relativa,
claramente etiquetados.

**Por qué importa:** no se conoce con certeza si X/Y están en metros ni
si la cota está expresada en metros. Calcular una razón numérica no
basta para afirmar que se trata de una pendiente física válida.

### 3.6 Interpretación de velocidad baja

**Riesgo identificado:** etiquetar registros de baja velocidad como
pérdidas operacionales confirmadas.

**Ajuste:** describirlos como registros bajo un umbral relativo por
camión y como candidatos de revisión.

**Por qué importa:** la baja velocidad puede deberse a condiciones
normales o necesarias de circulación, como curvas, pendientes,
intersecciones, colas o zonas de maniobra.

### 3.7 Interpretación de excedentes P50

**Riesgo identificado:** presentar las horas que superan una referencia
P50 como horas recuperables.

**Ajuste:** denominarlas excedentes estadísticos descriptivos.

**Por qué importa:** una diferencia frente a una referencia no demuestra
que todo el tiempo pueda eliminarse ni que pueda convertirse en
producción adicional.

### 3.8 Señales de combustible y caudal

**Riesgo identificado:** inferir consumo real a partir de nombres de
columnas sin confirmar su semántica ni unidades.

**Ajuste:** limitar el análisis a calidad, distribución, patrones
temporales y correlaciones exploratorias.

**Por qué importa:** no se deben calcular L/h, L/t o consumo por ciclo
sin conocer qué mide cada señal, su escala, unidad y comportamiento.

### 3.9 Comparación de camiones

**Riesgo identificado:** clasificar equipos por producción acumulada o
por una métrica global sin controlar las condiciones de operación.

**Ajuste:** priorizar comparaciones por ruta y turno, con muestras
suficientes.

**Por qué importa:** las diferencias observadas pueden deberse a la
asignación de rutas, palas, frentes, turnos o condiciones de trabajo y
no necesariamente al desempeño intrínseco del camión.

## 4. Qué no debe atribuirse a la IA como resultado validado

La IA puede sugerir hipótesis, código o interpretaciones, pero no
confirma por sí misma:

-   Que una ruta sea la causa de un ciclo prolongado.
-   Que un camión sea intrínsecamente más eficiente que otro.
-   Que las horas excedentes sean recuperables.
-   Que X/Y estén expresadas en metros o pertenezcan a un CRS
    específico.
-   Que la cota permita calcular pendientes físicas.
-   Que `caudal` sea consumo instantáneo en una unidad determinada.
-   Que `combustible` sea nivel, volumen o consumo acumulado.
-   Que una correlación represente una relación causal.
-   Que un notebook se haya ejecutado correctamente contra la base de
    datos solo porque el código haya sido generado o revisado.

## 5. Criterio de validación aplicado

Los aportes de IA deben pasar por estas comprobaciones antes de
incorporarse a resultados oficiales:

1.  **Datos:** confirmar que el resultado provenga de los registros y
    filtros correctos.
2.  **Definición:** comprobar que la fórmula corresponda al KPI
    operacional que se desea medir.
3.  **Unidades:** verificar unidades, escalas, referencias temporales y
    sistemas de coordenadas.
4.  **Código:** ejecutar el notebook y revisar errores, conteos y
    resultados intermedios.
5.  **Consistencia:** contrastar totales e indicadores entre notebooks.
6.  **Operación:** revisar con personal de mina si el patrón observado
    tiene sentido en el proceso real.
7.  **Impacto:** medir antes/después y cuantificar beneficios únicamente
    después de validar la oportunidad.

## 6. Balance del uso de IA

### Aportes

-   Aceleró la estructuración del proyecto y la elaboración de
    notebooks.
-   Facilitó el análisis exploratorio y la generación de
    visualizaciones.
-   Ayudó a depurar errores de memoria y exportación.
-   Mejoró la explicación de indicadores y limitaciones.
-   Permitió convertir resultados técnicos en una narrativa ejecutiva.

### Responsabilidad y límites

-   La IA no reemplaza la fuente de datos ni la validación del usuario.
-   Las cifras deben rastrearse hasta las salidas de los notebooks.
-   Las hipótesis deben contrastarse con la operación.
-   Las definiciones de señales y unidades requieren documentación o
    confirmación técnica.
-   Las conclusiones deben distinguir hechos observados, hipótesis y
    acciones por validar.

## 7. Declaración de uso

La inteligencia artificial se utilizó como herramienta de apoyo para
programación, análisis exploratorio, depuración, interpretación y
comunicación de resultados. Las conclusiones operacionales y los KPI
oficiales deben aprobarse únicamente después de verificar los datos, las
definiciones, la ejecución del código y su consistencia con la realidad
de la operación minera.
