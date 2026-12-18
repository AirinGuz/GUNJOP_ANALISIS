# GUNJOP --- Diagnóstico operacional del sistema de acarreo

## 1. Propósito

Este proyecto analiza información de ciclos de acarreo y telemetría de
camiones para identificar **dónde se concentran los tiempos prolongados,
qué condiciones merecen investigación y cómo orientar oportunidades de
mejora operacional**.

La pregunta que guía el trabajo es:

> ¿Dónde, cuándo y bajo qué condiciones se están generando pérdidas de
> productividad en el sistema de acarreo, y qué podemos hacer para
> reducirlas?

El análisis es principalmente descriptivo y exploratorio. Sus resultados
permiten priorizar investigaciones; no demuestran por sí solos causas
raíz ni beneficios recuperables.

## 2. Alcance de los datos revisados

-   Periodo de ciclos reportado en los resultados: **15 de agosto al 14
    de septiembre de 2026**.
-   Registros de ciclos: **8,747**.
-   Ciclos con tonelaje de referencia disponible: **8,697**.
-   Registros de telemetría: aproximadamente **2.26 millones**.
-   Camiones identificados: **6**.
-   Fuentes principales: tabla `public.ciclos` y tabla
    `public.telemetria` de PostgreSQL.

### Variables principales

**Ciclos:** camión, operador, turno, pala, carguío, frente, descarga,
tonelajes y marcas de tiempo de las etapas.

**Telemetría:** camión, fecha/hora, coordenadas X/Y, cota, velocidad,
rumbo, caudal y combustible.

La identificación del camión requiere normalización porque en ciclos
aparecen identificadores como `CA01` y en telemetría como `CA-01`. La
normalización propuesta elimina guiones y espacios, y convierte el
identificador a mayúsculas. La equivalencia debe comprobarse antes de
cada integración.

## 3. Qué encontramos y por qué importa

### 3.1 Variabilidad de los tiempos de ciclo

En los resultados revisados se reportaron:

  Indicador                    Resultado
  -------------------------- -----------
  Ciclo promedio               24.32 min
  Mediana (P50)                20.20 min
  P90                          38.92 min
  P95                          47.07 min
  Coeficiente de variación        47.60%

**Qué significa:** existe una dispersión relevante entre ciclos. El P90
es bastante mayor que la mediana, por lo que hay un conjunto de ciclos
prolongados que merece ser investigado.

**Por qué importa:** el promedio por sí solo no describe adecuadamente
la variabilidad operacional. Los percentiles ayudan a reconocer la cola
de ciclos largos y a definir focos de revisión.

### 3.2 Distribución del tiempo por etapa

  Etapa                   Mediana         P90   Participación del tiempo
  -------------------- ---------- ----------- --------------------------
  Retorno vacío          5.57 min   17.25 min                     34.59%
  Transporte cargado     5.80 min   15.54 min                     30.20%
  Espera en carguío      5.57 min   10.65 min                     27.07%
  Espera en descarga     1.27 min    3.17 min                      8.13%

**Qué encontramos:** retorno vacío, transporte cargado y espera en
carguío son las etapas con mayor participación temporal.

**Por qué importa:** permite orientar el trabajo hacia etapas que
concentran tiempo, en lugar de asumir que la principal oportunidad está
necesariamente en la descarga.

La espera en carguío se reportó con aproximadamente **959.76 horas
acumuladas**. Esta cifra representa tiempo observado bajo la definición
utilizada; no significa que todas esas horas sean eliminables.

### 3.3 Excedentes estadísticos frente a una referencia P50

  Etapa                  Horas excedentes   Participación
  -------------------- ------------------ ---------------
  Retorno vacío                  430.72 h          58.05%
  Espera en carguío              185.91 h          25.06%
  Transporte cargado              62.91 h           8.48%
  Espera en descarga              62.40 h           8.41%

**Qué encontramos:** el retorno vacío concentra la mayor parte del
excedente estadístico calculado respecto de la referencia P50 por ruta y
etapa.

**Por qué importa:** coincide con su elevada participación en el tiempo
total y lo convierte en un foco prioritario para investigar.

**Interpretación correcta:** el excedente es una diferencia estadística
frente a una referencia. No equivale automáticamente a tiempo
técnicamente recuperable, pérdida económica ni producción adicional.

### 3.4 Rutas con ciclos prolongados

Entre las rutas destacadas en los resultados se encuentran:

  -----------------------------------------------------------------------------
  Ruta                             Ciclos      P50 del ciclo      P90 del ciclo
  -------------------- ------------------ ------------------ ------------------
  EX04 \| MJ_464_C8 \|                133          38.57 min          53.51 min
  STK-738-SUL7                                               

  CF01 \| MM-680-C1 \|                 45          37.19 min          53.11 min
  STK-762-SUL05                                              

  EX04 \| MJ_464_C8 \|                184          37.19 min          53.11 min
  BOT-700-DES_CENTRO                                         

  PH03 \| MJ-776_C1 \|                 21          32.48 min          53.01 min
  DIQ-790-DES_DPS5                                           
  -----------------------------------------------------------------------------

**Qué encontramos:** existen combinaciones de ruta con medianas y P90
elevados.

**Por qué importa:** el análisis permite pasar de una observación
general de tiempos a casos concretos para contrastar con telemetría y
condiciones de operación.

**Precaución:** los tiempos elevados no prueban que la ruta sea la
causa. Deben revisarse distancia, geometría, condiciones de tránsito,
congestión, carguío, descarga y composición de la muestra.

### 3.5 Comparación entre camiones

Las medianas globales de duración de ciclo reportadas fueron cercanas,
aproximadamente entre **19.93 y 20.50 minutos**. Los P90 se ubicaron
aproximadamente entre **37.75 y 40.27 minutos**.

**Qué encontramos:** la mediana global no separa ampliamente a los
equipos, mientras que todos presentan dispersión entre ciclos.

**Por qué importa:** clasificar equipos solo por producción acumulada o
por mediana global puede ser engañoso. La comparación más útil es entre
camiones que operan en condiciones comparables, por ejemplo, misma ruta
y turno.

### 3.6 Telemetría y baja velocidad relativa

El análisis espacial clasificó registros de velocidad baja utilizando
umbrales relativos por camión. Las proporciones reportadas oscilaron
entre **40.16% y 57.20%** según el equipo.

**Qué encontramos:** hay diferencias en la proporción de registros que
cumplen el umbral relativo definido.

**Por qué importa:** permite seleccionar ubicaciones y periodos para una
revisión más detallada.

**Qué no significa:** no representa porcentaje de tiempo perdido,
congestión confirmada ni eficiencia global del camión. Una velocidad
baja puede responder a curvas, pendientes, intersecciones, colas, zonas
de carguío/descarga o condiciones normales de circulación.

### 3.7 Señales de caudal y combustible

Se reportaron asociaciones exploratorias:

  Variables                    Correlación reportada
  -------------------------- -----------------------
  Caudal -- velocidad                          0.307
  Combustible -- caudal                        0.110
  Combustible -- velocidad                    -0.042

**Qué encontramos:** las señales muestran asociaciones estadísticas de
distinta magnitud.

**Por qué importa:** la integración de señales puede habilitar análisis
energéticos más adelante.

**Limitación:** no se ha confirmado la semántica ni la unidad de
`caudal` y `combustible`. Por ello, estos valores no permiten calcular
consumo real, L/h, L/t ni eficiencia energética.

## 4. Cómo se verificó

La revisión se organizó en notebooks reproducibles y consultas de
lectura a PostgreSQL. La secuencia analítica fue:

1.  **Diagnóstico de datos:** inventario de tablas, cobertura temporal,
    tipos de datos, nulos, duplicados, rangos, catálogos y frecuencia de
    telemetría.
2.  **Producción y productividad:** ciclos, tonelajes, carga por ciclo y
    segmentación por camión, turno, pala, frente y ruta.
3.  **Tiempos de ciclo:** cálculo de duración total y por etapa;
    distribución, percentiles y variabilidad.
4.  **Pérdidas operacionales:** comparación con referencias
    estadísticas, análisis de ciclos prolongados y priorización por
    ruta-etapa.
5.  **Desempeño comparativo:** comparación de camiones y otros grupos
    operacionales, considerando la necesidad de controlar condiciones
    equivalentes.
6.  **Rutas y telemetría:** asociación temporal de registros con ciclos,
    trayectorias, desplazamientos y patrones de velocidad.
7.  **Señales de combustible:** análisis de calidad, distribución,
    comportamiento temporal y asociación de señales con fases del ciclo.
8.  **Análisis espacial:** exploración de coordenadas, velocidad y
    pendiente relativa, manteniendo explícitas las incertidumbres de
    unidades y sistema de referencia.
9.  **Diagnóstico integral:** consolidación de KPI, focos por
    etapa/ruta/equipo, limitaciones y prioridades.

### Validaciones técnicas consideradas

-   Normalización de identificadores de camión para integrar ciclos y
    telemetría.
-   Revisión de marcas temporales y duración de las etapas.
-   Separación de mediana, promedio y percentiles para describir la
    distribución.
-   Uso de comparaciones por ruta y turno cuando la muestra lo permite.
-   Tratamiento de excedentes P50 como indicadores descriptivos, no como
    ahorros garantizados.
-   Muestreo de telemetría para visualizaciones cuando el volumen
    completo podía generar problemas de memoria.
-   Asociación temporal de telemetría a intervalos de ciclo, con
    necesidad de comprobar que los intervalos por camión no se solapen.
-   Consultas a la base de datos planteadas en modo de lectura; no se
    contempla modificar tablas fuente.

## 5. Qué se descartó o no se afirmó

Se descartaron interpretaciones que los datos disponibles todavía no
permiten sostener:

1.  **Causalidad:** una correlación o diferencia entre grupos no
    demuestra que una variable cause el tiempo prolongado.
2.  **Tiempo recuperable:** las horas excedentes frente a P50 no se
    presentaron como ahorro garantizado.
3.  **Pendiente física:** no se afirmó que `pendiente_pct` represente
    una pendiente física válida, porque no están confirmadas las
    unidades de X/Y y cota ni el sistema de referencia.
4.  **Distancias físicas definitivas:** los desplazamientos
    reconstruidos con X/Y se consideran exploratorios hasta confirmar
    CRS y unidades.
5.  **Límites de velocidad:** el umbral relativo de baja velocidad no se
    presentó como límite de seguridad ni estándar operacional.
6.  **Consumo de combustible:** no se calcularon litros, L/h, L/t ni
    consumo por ciclo sin validar las señales.
7.  **Ranking simple de camiones:** no se declaró un equipo más
    eficiente solo por su producción acumulada o por su mediana global.
8.  **TPH como producción de planta:** el TPH derivado de ciclos no se
    equiparó al rendimiento de planta.
9.  **Comparaciones sin contexto:** se evitó interpretar diferencias
    entre rutas o equipos sin considerar turno, ruta, pala, frente,
    carga y condiciones operacionales.

## 6. Validaciones pendientes antes de cerrar KPI y conclusiones

  -----------------------------------------------------------------------
  Tema                    Pendiente               Riesgo si no se valida
  ----------------------- ----------------------- -----------------------
  Tonelaje                Definir si el KPI       Totales de producción
                          oficial usa `toneladas` no comparables.
                          o `toneladas_reales`.   

  Cobertura               Aclarar por qué hay     Denominadores
                          8,747 ciclos y 8,697    diferentes entre
                          con tonelaje de         indicadores.
                          referencia.             

  Totales entre notebooks Conciliar diferencias   Presentación de cifras
                          de tonelaje y TPH entre incompatibles.
                          análisis.               

  Coordenadas             Confirmar CRS y unidad  Distancias y mapas
                          de X/Y.                 físicos incorrectos.

  Cota                    Confirmar unidad, datum Pendientes no
                          y calidad.              interpretables
                                                  físicamente.

  Velocidad               Confirmar unidad y      Umbrales y
                          origen de la señal.     comparaciones
                                                  potencialmente
                                                  incorrectos.

  Combustible/caudal      Confirmar significado,  Consumo energético mal
                          unidad, escala y        calculado.
                          comportamiento de la    
                          señal.                  

  Fases                   Revisar intervalos      Asignación incorrecta
                          superpuestos por        de telemetría a fases.
                          camión.                 
  -----------------------------------------------------------------------

## 7. Prioridades recomendadas

1.  **Retorno vacío:** contrastar tiempos prolongados con rutas,
    velocidades, trayectorias y detenciones candidatas.
2.  **Espera en carguío:** estudiar interacción pala-camión, asignación,
    disponibilidad, colas y coordinación.
3.  **Rutas con P50/P90 elevados:** investigar primero los casos
    destacados y contrastarlos con condiciones reales de operación.
4.  **Comparación de equipos:** realizar benchmarking por ruta-turno y
    con tamaños de muestra suficientes.
5.  **Calidad de señales:** validar unidades y semántica para habilitar
    análisis espacial y energético confiables.

## 8. Cómo pasar del diagnóstico a una mejora medible

Para cada oportunidad priorizada:

1.  Confirmar el fenómeno con el área operativa y registros de campo.
2.  Identificar variables y condiciones asociadas.
3.  Separar factores controlables de restricciones externas.
4.  Definir una intervención concreta y un KPI de seguimiento.
5.  Establecer una línea base y comparar periodos equivalentes.
6.  Cuantificar únicamente el tiempo recuperado que haya sido
    demostrado.
7.  Traducir la mejora a producción o costo solo con supuestos
    operacionales y económicos validados.

## 9. Estructura de notebooks

-   `01_diagnostico_y_caracterizacion_datos.ipynb`
-   `02_produccion_y_productividad.ipynb`
-   `03_analisis_tiempos_de_ciclo.ipynb`
-   `04_identificacion_perdidas_operacionales.ipynb`
-   `05_desempeno_comparativo_equipos.ipynb`
-   `06_analisis_rutas_y_telemetria.ipynb`
-   `07_analisis_combustible_y_senales_telemetria.ipynb`
-   `08_analisis_espacial_velocidad_pendiente_relativa.ipynb`
-   `09_diagnostico_integral_y_priorizacion.ipynb`

> **Nota de reproducibilidad:** los valores de este README corresponden
> a los resultados reportados durante el análisis y deben contrastarse
> con los archivos de salida y la versión final de cada notebook antes
> de usarse como KPI oficial. La ejecución de un notebook debe
> realizarse en el entorno conectado a la base de datos y con las
> definiciones de variables validadas.
