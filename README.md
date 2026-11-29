# Monitor de Coyuntura y Proyección del Tipo de Cambio USD/CLP

**Ciencia de Datos para Economía (ICO09425) — Trabajo Semestral por Equipos — UDP**

## 1. Descripción

**Variable objetivo:** tipo de cambio nominal peso/dólar (dólar observado, CLP por USD), en promedio mensual.

**Pregunta de proyección:** ¿cuál será la trayectoria del tipo de cambio peso/dólar en Chile durante 2026–2028, considerando el diferencial de tasas de interés entre Chile y Estados Unidos, el precio del cobre, los flujos de capital y el contexto de riesgo internacional?

**Horizonte:** 24 meses (octubre 2026 a septiembre 2028).

**Integrantes:** Lukas Arriaza, Felipe Alviña, Javier Vidal, Matías Vidal.

## 2. Requisitos

- Python 3.12 o 3.13.
- Librerías del proyecto, listadas en `requirements.txt`.

Desde la raíz del repositorio:

```bash
py -3.13 -m venv .venv                      # crear el entorno virtual (una vez)
source .venv/Scripts/activate               # activarlo en Windows (Git Bash), cada vez que se abre una terminal
source .venv/bin/activate                   # activarlo en Mac o Linux
python -m pip install -r requirements.txt   # instalar las librerías (una vez)
```

Si el comando `py` no existe, usar `python -m venv .venv` (o `python3 -m venv .venv` en Mac).

## 3. Credenciales

Las claves de las APIs se leen desde un archivo `.env` que **no se sube al repositorio** (está excluido en `.gitignore`).

1. Copiar `.env.example` y renombrar la copia como `.env`.
2. Completar con las credenciales propias de cada integrante:
   - `BCCH_USUARIO` y `BCCH_PASSWORD`: registro gratuito en https://si3.bcentral.cl/Siete/es/Siete/API
   - `FRED_API_KEY`: clave gratuita en https://fred.stlouisfed.org/docs/api/api_key.html

El índice de riesgo geopolítico (GPR) no requiere credenciales.

## 4. Reproducción

Desde la raíz del repositorio, con el entorno activo, correr en este orden:

```bash
python src/carga_db.py --hasta 2026-09-30   # Hito 2: descarga y carga de la base
python src/preparacion.py                   # Hito 2: base mensual preparada
python src/coyuntura.py                     # Hito 3: análisis histórico y de coyuntura (figuras 01-07)
python src/relaciones.py                    # Hito 3: correlaciones y rezagos (figuras 08-09)
python src/modelos.py                       # Hito 3: ADF, ARIMA, MCO y Lasso (figura 10)
python src/evaluacion.py                    # Hito 3: evaluación fuera de muestra (figura 11)
python src/proyeccion.py                    # Hito 3: proyección a 24 meses (figura 12)
python src/dashboard.py                     # Hito 3: dashboard en una imagen (figura 13)
```

**Fecha de corte: 30 de septiembre de 2026.** Fijarla hace que todos los integrantes obtengan exactamente la misma base, aunque corran la carga en días distintos.

1. `carga_db.py` descarga las 17 series desde las APIs y las carga en `data/coyuntura.db`. Debe terminar con 17 líneas `[OK]` y ninguna `[ERROR]`.
2. `preparacion.py` lee la base mediante las consultas de `sql/03_consultas_proyecto.sql`, revisa las series y guarda la base mensual preparada en `data/base_mensual.parquet`.
3. Los scripts del Hito 3 leen la base preparada (y `coyuntura.py` también las consultas de `sql/04_consultas_coyuntura.sql`) y guardan sus gráficos en `figuras/`.
4. `evaluacion.py` y `proyeccion.py` guardan sus pronósticos, métricas y proyección en `resultados/` (archivos `.csv`). `dashboard.py` los lee desde ahí, por lo que debe correrse después de ambos.
5. La salida de consola de cada script está guardada en `resultados/*.txt`. Para regenerarla: `python src/modelos.py > resultados/modelos.txt` (en Windows, ejecutar antes `export PYTHONUTF8=1` para conservar las tildes).

**Verificación de datos reales.** La base debe cargarse sin la opción `--demo`. Si la TPM aparece con valores cercanos o superiores a 100, la base contiene datos sintéticos del modo demo: borrar `data/coyuntura.db` y volver a correr la carga.

La carpeta `data/` (base de datos y archivos Parquet) existe solo en el computador de cada integrante y no se sube al repositorio.

## 5. Estructura del repositorio

```
├── README.md
├── requirements.txt
├── .env.example                   <- plantilla de credenciales (sin claves)
├── .gitignore
├── src/
│   ├── config.py                  <- catálogo de series y rutas del proyecto
│   ├── extraccion.py              <- descarga desde BCCh, FRED y GPR
│   ├── carga_db.py                <- crea la base y carga las series
│   ├── preparacion.py             <- revisión y preparación de la base mensual
│   ├── coyuntura.py               <- análisis histórico, contexto, estacionalidad y cuenta corriente
│   ├── relaciones.py              <- correlaciones contemporáneas y con rezagos
│   ├── predictores.py             <- transformaciones y predictores compartidos por los modelos
│   ├── modelos.py                 <- ADF, ACF/PACF, ARIMA, MCO con errores HAC y Lasso
│   ├── evaluacion.py              <- walk-forward, RMSE, MAE, R² fuera de muestra y Clark-West
│   ├── proyeccion.py              <- proyección a 24 meses con bandas de incertidumbre
│   └── dashboard.py               <- dashboard: historia, indicador, evaluación y proyección
├── sql/
│   ├── 01_esquema.sql             <- estructura de la base (3 tablas)
│   ├── 03_consultas_proyecto.sql  <- consultas del Hito 2 (1 a 6)
│   └── 04_consultas_coyuntura.sql <- consultas del Hito 3 (7 y 8)
├── figuras/                       <- gráficos generados por los scripts (01 a 13; 13 = dashboard)
├── resultados/                    <- salidas de los scripts (.txt) y pronósticos, métricas y proyección (.csv)
├── PowerBi/
│   └── PowerBI.pbix               <- dashboard interactivo en Power BI (5 páginas)
└── data/                          <- base local (no se sube a GitHub)
```

El proyecto parte del kit de inicio del curso. Sobre el kit se agregaron: el catálogo propio de series, la fuente externa GPR (`extraccion.py` y `carga_db.py`), el tema Fiscal en el esquema, las consultas propias y los scripts de preparación, análisis, modelos, evaluación, proyección y dashboard.

## 6. Guía del código

Esta sección acompaña la lectura del código en VSCode. Cada script empieza con un comentario que lista sus bloques, y dentro del archivo cada bloque se marca con `# Bloque N:` seguido de la decisión que toma y por qué. Los scripts se ejecutan en el orden de la sección 4: cada uno usa lo que guardó el anterior.

### 6.1. Flujo de los datos

```
APIs (BCCh, FRED) + Excel GPR
        │  extraccion.py  (descarga)      config.py  (catálogo de series)
        ▼
data/coyuntura.db  ← carga_db.py + sql/01_esquema.sql   (base SQL: temas, series, observaciones)
        │  sql/03_consultas_proyecto.sql  (consultas 1 a 6: diario a mensual, diferencial, etc.)
        ▼
preparacion.py  →  data/base_mensual.parquet   (período común 2012-01 a 2026-09, sin vacíos)
                   data/mensual_completa.parquet (toda la historia, solo para contexto)
        │
        ├── coyuntura.py   (+ sql/04_consultas_coyuntura.sql)  →  figuras 01-07
        ├── relaciones.py                                      →  figuras 08-09
        ├── modelos.py     (usa predictores.py)                →  figura 10
        ├── evaluacion.py  (usa predictores.py)                →  figura 11 + resultados/*.csv
        └── proyeccion.py  (usa predictores.py)                →  figura 12 + resultados/proyeccion.csv
                    │
                    ▼
            dashboard.py  (base SQL + resultados/*.csv)  →  figura 13
```

### 6.2. Qué hace cada archivo

**`config.py`: catálogo y rutas.** No calcula nada. Define las rutas del proyecto (`RAIZ`, `RUTA_DB`, `RUTA_SQL`, `RUTA_DATOS`), lee las credenciales desde `.env` y guarda el catálogo de las 17 series en tres listas (`SERIES_BCCH`, `SERIES_FRED`, `SERIES_OTRAS`), cada serie con su código, nombre, frecuencia, unidad y tema. Sobre cada serie hay un comentario con el mecanismo económico y el signo esperado. Para agregar o cambiar una serie basta con editar este archivo.

**`extraccion.py`: descarga desde las APIs.** Tiene una función por fuente (`extraer_serie_bcch`, `extraer_serie_fred`, `extraer_serie_gpr`), y todas devuelven la misma tabla (`fecha`, `valor`). `extraer_todo` recorre el catálogo: si una serie falla, informa `[ERROR]` con el motivo y sigue con las demás, para que un código equivocado no detenga la carga completa. `enmascarar` oculta las claves en los mensajes de error, para que nunca aparezcan en la terminal. El GPR no tiene API: se lee directamente desde el Excel público de los autores.

**`carga_db.py`: base de datos.** Crea la base SQLite ejecutando `sql/01_esquema.sql`, registra el catálogo en la tabla `series` y guarda las observaciones. La opción `--hasta` fija la fecha de corte, para que todos los integrantes obtengan la misma base aunque la carguen en días distintos. Su función `obtener_engine` es la que usan los demás scripts para conectarse.

**`preparacion.py`: base mensual lista para analizar.**
- *Bloque 1.* Lee la base ya llevada a mensual en SQL (consulta 3) y el diferencial de tasas (consulta 6), y la pasa a formato ancho: una columna por serie. Los datos fiscales se usan desde 2012.
- *Bloque 2.* Diagnóstico de cada serie: primer dato, último dato y huecos internos (sección 10).
- *Bloque 3.* Revisa cambios de base en los índices: grafica el nivel y la variación mensual, y marca variaciones mayores a ±15%.
- *Bloque 4.* Recorta al período común y rellena huecos de hasta 2 meses con el último dato conocido. No interpola, para no usar información futura.
- *Bloque 5.* Verifica que todas las series empiecen y terminen en el mismo mes, sin vacíos. Si algo falla, el programa se detiene y no guarda nada, para que nunca llegue a los modelos una base defectuosa.
- *Bloque 6.* Guarda las dos bases en Parquet.

**`coyuntura.py`: diagnóstico de coyuntura (figuras 01 a 07).** Lee desde SQL (consultas 3, 4, 6, 7 y 8).
- *Bloque 2.* El dólar frente a su historia: promedio, percentil, rango de 12 meses y alzas en tres episodios (estallido social, pandemia, intervención del BCCh en 2022).
- *Bloque 3.* Dólar nominal frente al tipo de cambio real (TCR = dólar × IPC EE.UU. / IPC Chile, base 2018 = 100). Separa cuánto del alza se debe solo a la mayor inflación de Chile.
- *Bloque 4.* Variación en 12 meses y volatilidad (desviación estándar de la variación mensual en 12 meses).
- *Bloque 5.* Indicadores de contexto con su signo esperado. La balanza y la IED se muestran también en suma de 12 meses, porque mes a mes son muy irregulares.
- *Bloque 6.* Estacionalidad con `seasonal_decompose` y STL. El efecto calendario del dólar es menor que su movimiento típico de un mes, así que no se desestacionaliza. El del Imacec es grande, así que sí.
- *Bloque 7.* Cuenta corriente en su frecuencia trimestral, solo como contexto.

**`relaciones.py`: qué se mueve con el dólar y qué lo anticipa (figuras 08 y 09).**
- *Bloque 1.* Lleva todas las series a variaciones, para evitar correlaciones espurias entre series que crecen en el tiempo: log-diferencias para precios e índices, diferencias para tasas, niveles para flujos en millones de USD.
- *Bloque 2.* Correlación del dólar en t con cada variable en t−k, para k de 0 a 12. Umbral de significancia: 2/√n.
- *Bloques 3 y 4.* Gráfico del mismo mes (¿se cumplen los signos del Hito 1?) y mapa de calor variable × rezago.
- *Bloque 5.* Resumen: qué variables anticipan al dólar con el signo esperado. Advierte que, con 156 pruebas, se esperan unas 8 significativas por azar. Por eso las candidatas pasan a dos caminos (MCO y Lasso) y la decisión final la toma la evaluación fuera de muestra.

**`predictores.py`: transformaciones compartidas.** Contiene las transformaciones y matrices de predictores que usan `modelos.py`, `evaluacion.py` y `proyeccion.py`. Al estar en un solo archivo, los tres scripts usan exactamente las mismas variables. Solo entran rezagos (t−1, t−2, …), porque para pronosticar un mes solo puede usarse información de meses anteriores.
- `VARIABLES_MCO`: camino econométrico, con 4 predictores elegidos por teoría y por `relaciones.py` (dólar t−1, balanza t−1, cobre t−1, bono a 10 años t−6).
- `matriz_lasso`: camino de ciencia de datos, con 14 variables × 6 rezagos = 84 predictores.

**`modelos.py`: especificación con la muestra de entrenamiento (figura 10).** Todas las decisiones se toman solo con 2012-2021, para no usar información del período de evaluación.
- *Bloque 2.* Test ADF: el dólar en nivel no es estacionario (p = 0,797) y su variación sí. Por eso se modela la variación mensual.
- *Bloque 3.* ACF y PACF: casi toda la autocorrelación está dentro de la banda, o sea, el dólar tiene poca memoria.
- *Bloque 4.* ARIMA con p y q de 0 a 2, elegido por AIC (AR(1)) y por BIC (solo la media), con diagnóstico de Ljung-Box.
- *Bloque 5.* MCO con errores HAC de Newey-West con 12 rezagos, que corrigen la autocorrelación y la heterocedasticidad para no confiar en p-values inflados.
- *Bloque 6.* Lasso con validación cruzada temporal (`TimeSeriesSplit`, 5 particiones) y una grilla de 50 valores de λ. La estandarización va dentro de un `Pipeline`, para no usar la media ni la varianza del futuro.

**`evaluacion.py`: evaluación fuera de muestra (figura 11).**
- *Bloque 2.* Walk-forward con ventana expansiva: para cada mes de 2022-01 a 2026-09, cada modelo se re-estima solo con los meses anteriores y pronostica el mes siguiente. Así cada pronóstico se hace como si estuviéramos en ese momento. Lasso vuelve a elegir λ en cada mes.
- *Bloque 3.* RMSE, MAE, R² fuera de muestra frente al paseo aleatorio y test de Clark-West, que mide si la mejora es significativa corrigiendo el ruido de estimar parámetros.
- *Bloque 4.* RMSE relativo por subperíodo (2022, 2023-2024, 2025-2026), para ver si algún modelo gana solo en un tramo.
- *Bloque 6.* Guarda pronósticos y métricas en `resultados/`.

**`proyeccion.py`: proyección a 24 meses (figura 12).** Usa el resultado de `evaluacion.py`: como ningún modelo supera de forma significativa al paseo aleatorio, la proyección central es un ARIMA(0,1,0) sobre el log del dólar, estimado con toda la muestra.
- *Bloque 2.* Proyección central y bandas de 80% y 95%. Se usa el logaritmo para que las bandas sean porcentuales y el dólar proyectado nunca sea negativo.
- *Bloque 3.* Escenario alternativo con la deriva histórica (+0,36% mensual).
- *Bloque 4.* Señal de Lasso para el mes siguiente, solo como referencia. No se extiende a 24 meses, porque para eso habría que pronosticar también todos sus predictores.
- *Bloque 6.* Guarda la proyección en `resultados/proyeccion.csv`.

**`dashboard.py`: dashboard (figura 13).** Lee la historia del dólar directamente desde la base SQL (consulta 8), y los pronósticos y métricas desde `resultados/`, que generan `evaluacion.py` y `proyeccion.py`. No hay archivos editados a mano. Arma cuatro paneles: historia con el último dato destacado y la proyección con bandas, variación en 12 meses, pronóstico de Lasso frente al paseo aleatorio, y tabla de métricas.

### 6.3. Dónde está cada decisión

| Decisión | Archivo y bloque | Por qué |
|:---|:---|:---|
| Fecha de corte 30-09-2026 | `carga_db.py` (`--hasta`) | Misma base para todos los integrantes |
| Diario a mensual con promedio del mes | `sql/03_consultas_proyecto.sql`, consulta 3 | Representa el nivel típico del mes |
| Período común 2012-01 a 2026-09 | `preparacion.py`, bloques 4 y 5 | Todas las series con dato en todos los meses |
| Rellenar con `ffill` hasta 2 meses, sin interpolar | `preparacion.py`, bloque 4 | Interpolar usa el dato futuro |
| No desestacionalizar el dólar, sí el Imacec | `coyuntura.py`, bloque 6 | Efecto calendario del dólar menor que su movimiento típico |
| Modelar la variación y no el nivel | `modelos.py`, bloque 2 | ADF: nivel no estacionario; evitar regresión espuria |
| Solo predictores rezagados | `predictores.py` | Pronosticar solo con información disponible |
| Predictores del MCO | `relaciones.py`, bloque 5, y `predictores.py` | Anticipan al dólar con el signo esperado |
| Rezagos 1 a 6 en Lasso | `predictores.py` (`matriz_lasso`) | Medio año de historia por variable, como en U4-03 |
| λ de Lasso por validación temporal | `modelos.py`, bloque 6 | No validar con datos anteriores a los de entrenamiento |
| Errores HAC con 12 rezagos | `modelos.py`, bloque 5 | Un año de autocorrelación posible en datos mensuales |
| Entrenamiento 2012-2021, evaluación 2022-2026 | `modelos.py` y `evaluacion.py` (`FIN_ENTRENAMIENTO`) | La evaluación nunca se usa para elegir modelos |
| Walk-forward con ventana expansiva | `evaluacion.py`, bloque 2 | Cada pronóstico usa solo el pasado |
| Proyección central = paseo aleatorio | `proyeccion.py`, bloque 2 | Ningún modelo le gana de forma significativa |

## 7. Catálogo de series

Signo esperado sobre el dólar: (+) deprecia el peso; (−) aprecia el peso.

| Serie | Código | Fuente | Frec. | Rol | Mecanismo y signo esperado |
|:---|:---|:---|:---:|:---|:---|
| Tipo de cambio observado | `F073.TCO.PRE.Z.D` | BCCh | D | Objetivo | — |
| TPM | `F022.TPM.TIN.D001.NO.Z.D` | BCCh | D | Explicativa | Paridad de tasas: una TPM más alta atrae capitales (−) |
| IPC Chile (2023 = 100) | `F074.IPC.IND.Z.EP23.C.M` | BCCh | M | Explicativa | Paridad de poder de compra: más inflación en Chile (+) |
| Imacec (2018 = 100) | `F032.IMC.IND.Z.Z.EP18.Z.Z.0.M` | BCCh | M | Explicativa | Ciclo y productividad: mayor actividad relativa (−) |
| Precio del cobre | `F019.PPB.PRE.40.M` | BCCh | M | Explicativa | Commodity currency: cobre más caro trae dólares (−) |
| Exportaciones de cobre (volumen) | `F034.ECUM.FLU.COCHILCO.Z.0.M` | BCCh | M | Explicativa | Más cobre exportado aumenta la oferta de dólares (−) |
| Cuenta corriente | `F068.A.FLU.Z.0.S.N.Z.Z.Z.Z.6.0.T` | BCCh | T | Explicativa | Un déficit mayor exige financiamiento externo (+) |
| Balanza comercial | `F068.B1.VAR.T0.0.S.N.Z.Z.Z.Z.6.0.M` | BCCh | M | Explicativa | Más exportaciones netas aumentan la oferta de dólares (−) |
| Inversión extranjera directa, pasivos (flujo) | `F068.G1.FLU.Z.0.S.P.Z.T.Z.Z.6.0.M` | BCCh | M | Explicativa | Balance de portafolio: entradas de inversión demandan pesos (−) |
| Ingresos Gobierno Central | `F051.BT02.FLU.C.D.CLP.M` | BCCh (Dipres) | M | Explicativa | Con los gastos forma el balance fiscal |
| Gastos Gobierno Central | `F051.BT03.FLU.C.D.CLP.M` | BCCh (Dipres) | M | Explicativa | Mundell-Fleming: signo ambiguo |
| Tasa Fed Funds | `FEDFUNDS` | FRED | M | Explicativa | Alzas de la Fed generan salidas de capital (+) |
| Tesoro EE.UU. 10 años | `GS10` | FRED | M | Explicativa | Mayor rendimiento en EE.UU. atrae capitales (+) |
| IPC EE.UU. | `CPIAUCSL` | FRED | M | Explicativa | Contraparte del diferencial de inflación (−) |
| VIX | `VIXCLS` | FRED | D | Explicativa | Aversión al riesgo: el dólar actúa como refugio (+) |
| Índice dólar amplio | `DTWEXBGS` | FRED | D | Explicativa | Fortaleza global del dólar (+) |
| Riesgo geopolítico (GPR) | `GPR` | Caldara e Iacoviello | M | Explicativa | Fuga de capitales desde emergentes (+) |

Notas:
- El Hito 1 mencionaba el índice DXY. Ese índice es de ICE y no está en FRED; se usa en su lugar el índice dólar amplio de la Reserva Federal (`DTWEXBGS`), que cubre más monedas.
- En el Hito 3 la IED se cambió del stock (`F068.T6.STO...`) al flujo mensual de pasivos (`F068.G1.FLU...`), en millones de USD. El flujo mide las entradas de cada mes, que es lo que mueve la oferta de dólares; puede ser negativo (desinversión), por lo que se trabaja en niveles y en suma de 12 meses, no en variación porcentual.
- Los datos fiscales provienen de la Dipres y se descargan desde la base del Banco Central, por lo que no requieren una fuente adicional.
- El GPR se descarga directamente desde el archivo público de los autores: https://www.matteoiacoviello.com/gpr.htm

## 8. Base de datos

Base SQLite (`data/coyuntura.db`) con tres tablas relacionadas, definidas en `sql/01_esquema.sql`:

| Tabla | Contenido | Llaves |
|:---|:---|:---|
| `temas` | Grupos temáticos (Actividad, Precios, Política monetaria, Sector externo, Internacional, Fiscal) | Primaria: `id_tema` |
| `series` | Catálogo: código, nombre, fuente, frecuencia, unidad y tema | Primaria: `id_serie`; foránea: `id_tema` |
| `observaciones` | Un valor por serie y fecha | Primaria: (`id_serie`, `fecha`); foránea: `id_serie` |

La llave primaria de `observaciones` impide que una serie tenga dos valores en la misma fecha. La base guarda los datos tal como vienen de las APIs; las transformaciones se hacen en las consultas y en los scripts, sin modificar los datos originales.

## 9. Consultas SQL

Archivo `sql/03_consultas_proyecto.sql` (Hito 2):

| # | Qué calcula | Técnica |
|:---:|:---|:---|
| 1 | Revisión: observaciones, primer y último dato de cada serie | JOIN + GROUP BY |
| 2 | Meses faltantes dentro del período de cada serie | GROUP BY |
| 3 | Todas las series en frecuencia mensual (promedio del mes) | JOIN + GROUP BY |
| 4 | Cambio en 12 meses: diferencia en puntos para tasas, diferencia en millones de USD para flujos, variación % para el resto | Función de ventana (`LAG` con `PARTITION BY`) |
| 5 | Balance fiscal (ingresos − gastos) y su acumulado en 12 meses | GROUP BY + función de ventana |
| 6 | Diferencial de tasas TPM − Fed Funds | GROUP BY |

Archivo `sql/04_consultas_coyuntura.sql` (Hito 3):

| # | Qué calcula | Técnica |
|:---:|:---|:---|
| 7 | Tipo de cambio real: dólar × IPC EE.UU. / IPC Chile, índice con promedio 2018 = 100 | JOIN + GROUP BY + función de ventana (`AVG ... OVER ()`) |
| 8 | Dólar mensual, variación mensual y promedio, mínimo y máximo de 12 meses | Funciones de ventana (`LAG`, `WINDOW ... ROWS BETWEEN 11 PRECEDING AND CURRENT ROW`) |

Las funciones de ventana se calculan dentro de cada serie (`PARTITION BY`) y en orden temporal (`ORDER BY`), sobre series ya llevadas a frecuencia mensual. `LAG(valor, 12)` retrocede 12 filas, no 12 meses: el resultado es correcto solo si la serie no tiene meses faltantes (lo revisa la consulta 2).

## 10. Decisiones de procesamiento

- **Manejo de errores en la carga.** Si una serie falla (código equivocado o API caída), `carga_db.py` informa `[ERROR]` con el motivo y continúa con las demás. Hay que contar los `[OK]`.
- **Datos faltantes en la descarga.** Los días sin dato (fines de semana y feriados en las series diarias) no se guardan en la base.
- **Diario a mensual.** Las series diarias (dólar, TPM, VIX, índice dólar) se llevan a promedio del mes en SQL (consulta 3).
- **Diagnóstico de faltantes.** Se cuentan solo los meses vacíos entre el primer y el último dato de cada serie ("huecos internos"). Un `isna().sum()` sobre la tabla completa contaría como faltantes los meses anteriores al inicio de una serie, que no son datos perdidos.
- **Período común.** Va desde el primer mes en que todas las series mensuales tienen dato hasta el último mes en que todas lo tienen (2012-01 a 2026-09). `preparacion.py` informa qué serie fija cada extremo. La cuenta corriente (trimestral) queda fuera de este cálculo.
- **Faltantes dentro del período común.** Se rellenan arrastrando el último dato conocido (`ffill`), hasta 2 meses seguidos. No se interpola, porque la interpolación usa el dato siguiente y eso introduce sesgo de anticipación al pronosticar. Si un hueco es más largo, el script lo informa para revisarlo a mano.
- **Cambios de base.** El IPC de Chile (`...EP23...`) es la serie empalmada oficial del Banco Central (base 2023 = 100) y el Imacec (`...EP18...`) viene con año de referencia 2018. `preparacion.py` revisa todos los índices y grafica su nivel y su variación mensual, marcando cualquier variación mayor a ±15% para verificar que no sea un cambio de base sin empalmar. El GPR es un solo índice, sin cambios de base.
- **Cuenta corriente.** Se analiza en su frecuencia trimestral, con la suma de los últimos 4 trimestres, en `coyuntura.py`. No entra a los modelos mensuales.
- **Estacionalidad.** `coyuntura.py` la revisa con descomposición clásica y STL (U2-04): el dólar no tiene estacionalidad relevante (±1,4%); el Imacec sí. Los modelos usan el Imacec en variación de 12 meses, que elimina la estacionalidad.
- **Variables en variaciones.** Los modelos usan variaciones (log-diferencias para precios e índices; diferencias para tasas; niveles para flujos en millones de USD), porque el dólar en nivel no es estacionario (ADF, p = 0,797) y una regresión entre series en nivel puede ser espuria (U2-05).

## 11. Metodología y resultados del Hito 3

**Separación de la muestra.** Entrenamiento 2012-02 a 2021-12 (119 meses) para elegir los modelos; evaluación 2022-01 a 2026-09 (57 meses), que los modelos no ven al elegirse.

**Modelos (`modelos.py`).**
- ARIMA sobre la variación mensual del dólar (U2-03): AIC elige AR(1) (φ = 0,20; p = 0,060) y BIC elige la media; los residuos son ruido blanco (Ljung-Box).
- MCO con predictores rezagados y errores HAC (U2-05), con variables elegidas por teoría y por `relaciones.py`: la balanza comercial t−1 es significativa al 5% y el cobre t−1 al 10%; los cuatro signos son los esperados.
- Lasso con 84 predictores (14 variables × 6 rezagos) y validación cruzada temporal (U4-03): mantiene 5 activos; el principal es la balanza comercial t−1.

**Evaluación fuera de muestra (`evaluacion.py`).** Walk-forward con ventana expansiva (U4-02 a U4-06), pronósticos a un mes:

| Modelo | RMSE | R² fuera de muestra vs. paseo aleatorio | Clark-West (p) |
|:---|:---:|:---:|:---:|
| Paseo aleatorio | 3,202 | — | — |
| Media histórica | 3,214 | −0,8% | 0,410 |
| AR(1) | 3,260 | −3,6% | 0,469 |
| MCO | 3,234 | −2,0% | 0,125 |
| Lasso | 3,171 | +1,9% | 0,112 |

Lasso es el único modelo que mejora al paseo aleatorio, pero la mejora no es significativa. A un mes, el dólar se comporta prácticamente como un paseo aleatorio.

**Proyección (`proyeccion.py`).** ARIMA(0,1,0) sobre el log del dólar con toda la muestra:

| Mes | Central | Banda 80% | Banda 95% | Escenario con deriva |
|:---|:---:|:---:|:---:|:---:|
| 2026-12 | 947 | 894 – 1.004 | 866 – 1.036 | 958 |
| 2027-12 | 947 | 831 – 1.079 | 776 – 1.157 | 1.000 |
| 2028-09 | 947 | 803 – 1.117 | 736 – 1.219 | 1.033 |

**Dashboard (`dashboard.py`).** Figura 13: dólar con su historia y el último dato destacado, variación en 12 meses, pronósticos fuera de muestra frente al paseo aleatorio, tabla de métricas y proyección con bandas de 80% y 95%. La historia del dólar se lee directamente de la base SQL (consulta 8).

**Dashboard en Power BI (`PowerBi/PowerBI.pbix`).** Versión interactiva del monitor, en 5 páginas: (1) Resumen, con tarjetas, historia y proyección con bandas de 80% y 95%, y semáforo de determinantes; (2) Coyuntura, con la variación en 12 meses, el dólar nominal frente al real y un selector de indicadores en nivel o variación; (3) Contexto, con cada indicador frente a su historia, la volatilidad del dólar y la inversión extranjera directa; (4) Determinantes, con el mapa de calor de correlaciones por rezago; (5) Evaluación y proyección, con los pronósticos fuera de muestra, la tabla de métricas (recalculable por años) y la proyección. Lee `data/mensual_completa.parquet` y los archivos de `resultados/`, por lo que muestra las mismas cifras que los scripts. Las consultas apuntan a la carpeta local de quien lo armó: para actualizar los datos en otro computador, cambiar la ruta en *Transformar datos*.

**Reproducibilidad.** El pipeline completo se ejecutó en macOS y en Windows con la misma fecha de corte y entregó cifras idénticas.

## 12. Limitaciones

- **Valores nominales.** Los ingresos y gastos fiscales están en millones de pesos nominales y no entran a los modelos.
- **Rezago de publicación.** La cuenta corriente y los datos fiscales se publican con meses de atraso respecto del dólar. Los modelos usan solo predictores rezagados, pero no reconstruyen la información disponible en cada fecha de publicación.
- **Horizonte de los modelos con predictores.** MCO y Lasso pronostican solo un mes, porque usan valores rezagados de las variables. Para 24 meses habría que proyectar también esas variables; por eso la proyección central es el paseo aleatorio y Lasso se informa como señal de corto plazo.