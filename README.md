\---

##### \# Efecto del presupuesto y la segmentación demográfica en el Costo por Clic (CPC) de campañas digitales: una corrección por selección de muestra

##### 

##### \*\*Econometría I — Facultad de Ciencias, UNAM \*\*

##### 

##### \*\*Equipo:\*\* Rigel Salaices Alba

##### 

##### \---

##### 

##### \## Pregunta empírica

##### «Si aumentamos el presupuesto de nuestras campañas digitales y ajustamos la segmentación por edad y género, ¿cuánto nos termina costando cada clic y cuánto dinero necesitamos invertir para conseguir 500 clics adicionales (tomando en cuenta los anuncios que no generan ningún clic)?»

##### 

##### \---

##### 

##### \## Datos

##### 

##### | Atributo | Detalle |

##### | :--- | :--- |

##### | \*\*Fuente\*\* | Conjunto de datos públicos \*Sales Conversion Optimization\* (campañas reales en redes sociales), repositorio público en \[GitHub (chrisbow)](https://github.com) / \[Kaggle](https://kaggle.com). |

##### | \*\*Archivo\*\* | `datos/KAG\_conversion\_data.csv` (versionado directamente en el repositorio) |

##### | \*\*Unidad de observación\*\* | Anuncio individual ($i$) dentro de una campaña publicitaria |

##### | \*\*N\*\* | 1,143 anuncios totales (936 con $\\text{Clicks} > 0$ y $\\text{Spent} > 0$) |

##### | \*\*Periodo\*\* | Corte transversal de tres campañas digitales (`916`, `936`, `1178`) |

##### 

##### | Variable | Significado | Unidades |

##### | :--- | :--- | :--- |

##### | `ad\_id` | Identificador único del anuncio | Entero |

##### | `xyz\_campaign\_id` | Identificador de la campaña publicitaria | Categórica (`916`, `936`, `1178`) |

##### | `age` | Rango de edad de la audiencia objetivo | Categórica (`30-34`, `35-39`, `40-44`, `45-49`) |

##### | `gender` | Género de la audiencia objetivo | Binaria (`M`, `F`) |

##### | `Impressions` | Número de veces que se mostró el anuncio | Conteo (impresiones) |

##### | `Clicks` | Número de clics recibidos por el anuncio | Conteo (clics) |

##### | `Spent` | Presupuesto total gastado en el anuncio | Dólares estadounidenses (USD) |

##### | `CPC` | Costo por clic efectivo ($\\text{Spent} / \\text{Clicks}$) | USD por clic |

##### 

##### \---

##### 

##### \## Modelo y estimador

##### 

##### Dado que $\\text{CPC}\_i = \\text{Spent}\_i / \\text{Clicks}\_i$ sólo se observa cuando el anuncio obtiene al menos un clic ($\\text{Clicks}\_i > 0$), estimar por MCO únicamente sobre la submuestra positiva induce sesgo de selección muestral. Asimismo, incluir el gasto en la ecuación de selección genera separación perfecta (ya que $\\text{Spent}\_i = 0 \\implies \\text{Clicks}\_i = 0$). Por ello, implementamos el \*\*estimador de Heckman (1979) en dos etapas\*\* (Notas de Clase, cap. 8, Clase\_09) y lo contrastamos contra \*\*MCO ingenuo\*\*:

##### 

##### 1\. \*\*Ecuación de selección (Etapa 1 — Probit):\*\*

##### &#x20;  $$\\Pr(S\_i = 1 \\mid W\_i) = \\Phi\\left(\\gamma\_0 + \\gamma\_1 \\ln(\\text{Impressions}\_i) + \\mathbf{X}\_{i,\\text{demo}}'\\boldsymbol{\\gamma}\_2\\right)$$

##### &#x20;  donde $S\_i = \\mathbb{I}(\\text{Clicks}\_i > 0 \\land \\text{Spent}\_i > 0)$. Reportamos los \*\*efectos marginales promedio (AME)\*\* porque resumen la respuesta esperada de la probabilidad de clic a lo largo de la distribución real de anuncios observados, evitando evaluar en un anuncio ficticio promedio (MEM).

##### 

##### 2\. \*\*Ecuación de resultado (Etapa 2 — MCO con Razón Inversa de Mills):\*\*

##### &#x20;  $$\\ln(\\text{CPC}\_i) = \\beta\_0 + \\beta\_1 \\ln(\\text{Spent}\_i) + \\mathbf{X}\_{i,\\text{demo}}'\\boldsymbol{\\beta}\_2 + \\theta \\hat{\\lambda}\_i + \\varepsilon\_i, \\quad \\text{para } S\_i = 1$$

##### &#x20;  donde $\\hat{\\lambda}\_i = \\frac{\\phi(W\_i'\\hat{\\gamma})}{\\Phi(W\_i'\\hat{\\gamma})}$ es la Razón Inversa de Mills y $\\theta = \\rho \\sigma\_\\varepsilon$.

##### 

##### \* \*\*Errores estándar:\*\* En la Etapa 2 de Heckman se calculan los \*\*errores estándar asintóticos corregidos por regresor generado (Heckman, 1979)\*\* utilizando la matriz de covarianzas de la Etapa 1 (`V\_probit`), ya que $\\hat{\\lambda}\_i$ es una variable estimada y el truncamiento induce heterocedasticidad. En el modelo MCO ingenuo de comparación se reportan errores robustos a heterocedasticidad (`HC3`) a nivel de anuncio individual, dado que la puja y el presupuesto se asignan a ese nivel.

##### 

##### \---

##### 

##### \## Estrategia de identificación

##### 

##### \* \*\*Supuesto de identificación (Restricción de exclusión):\*\* Excluimos el volumen de exposición $\\ln(\\text{Impressions}\_i)$ de la ecuación estructural del precio $\\ln(\\text{CPC}\_i)$, incluyéndola únicamente en la ecuación de selección $\\Pr(S\_i = 1)$ (ver DAG en `resultados/01\_dag\_identificacion.png`). El supuesto es que, condicional al segmento demográfico (`age`, `gender`, `xyz\_campaign\_id`), un mayor alcance en impresiones incrementa la probabilidad de recibir al menos un clic, pero no altera directamente el costo unitario de equilibrio por clic una vez que el anuncio compite en dicha subasta.

##### \* \*\*Qué lo pondría en duda:\*\* Si dentro de un mismo segmento demográfico el algoritmo de subasta asignara bloques de impresiones de menor calidad (mayor volumen de impresiones pero menor propensión al clic) a precios unitarios sistemáticamente distintos, $\\ln(\\text{Impressions}\_i)$ se correlacionaría con $\\varepsilon\_i$, violando la exclusión.

##### \* \*\*Evidencia y postura metodológica:\*\* En la primera etapa verificamos la relevancia estadística del instrumento excluido ($\\ln(\\text{Impressions}\_i)$, $z = 11.8033$, $p = 3.7509 \\times 10^{-32}$) y en la segunda etapa contrastamos la hipótesis nula de ausencia de sesgo de selección $H\_0: \\theta = 0$ ($\\rho = 0$). Al tratarse de datos observacionales sin asignación aleatoria experimental del presupuesto, interpretamos los resultados como \*\*asociaciones condicionales corregidas por selección\*\*, evitando afirmaciones causales estrictas.

##### 

##### \---

##### 

##### \## Resultados principales y conclusión

##### 

##### 1\. \*\*Probabilidad de interacción y selección muestral:\*\* En la ecuación de selección (Probit), un incremento del 10 % en las impresiones ($\\Delta \\ln \\approx 0.0953$) aumenta la probabilidad promedio (AME) de obtener al menos un clic en \*\*1.12 puntos porcentuales\*\* ($\\text{AME} = 0.1180$, $\\text{EE} = 0.003$, $p < 0.001$). En la segunda etapa, el coeficiente de la Razón Inversa de Mills ($\\hat{\\theta} = -0.1551$, $\\text{EE corregido} = 0.0050$, $p < 0.001$) confirma un sesgo de selección negativo y estadísticamente significativo: los anuncios con factores no observables favorables a generar clics enfrentan un menor costo por clic, lo que sesgaba al alza la estimación por MCO ingenuo ($\\hat{\\beta}\_{\\ln(\\text{Spent}), \\text{MCO}} = 0.0424$, $\\text{EE} = 0.0077$).

##### 2\. \*\*Respuesta del CPC al presupuesto y segmentación demográfica:\*\* Una vez corregida la selección muestral, un incremento del 1 % en el presupuesto invertido (`Spent`) se asocia con un aumento de apenas \*\*0.0331 %\*\* en el Costo por Clic efectivo ($\\pm 0.0466\\text %$ al 95 % de confianza con errores corregidos de Heckman, $\\text{EE} = 0.0238$), mostrando rendimientos marginales prácticamente constantes al escalar el gasto. En cuanto a demografía, dirigirse a hombres (`M`) encarece el CPC en \~9.8 % ($\\hat{\\beta} = 0.0939$, $p = 0.0081$) respecto a mujeres, mientras que los rangos de edad de 40–44 y 45–49 años presentan costos \~4 % menores que el grupo base de 30–34 años.

##### 3\. \*\*Presupuesto necesario para conseguir 500 clics adicionales:\*\* Aplicando la retransformación no paramétrica de Duan (1983) ($\\hat{\\phi}\_{\\text{Duan}} = 1.0121$) para evitar el sesgo de Jensen al regresar de $\\ln(\\text{CPC})$ a dólares, en el segmento de referencia (mujeres de 30–34 años, campaña `1178`, con un gasto base de $50 USD) el CPC esperado es de \*\*$1.5221 USD\*\*. En consecuencia, para conseguir \*\*500 clics adicionales\*\*, se requiere invertir aproximadamente \*\*$761.03 USD\*\* (ver curva de escalamiento en `resultados/02\_curva\_presupuesto\_cpc.png`).

##### 

##### \---

##### 

##### \## Verificación

##### 

##### Se combinaron \*\*dos verificaciones independientes\*\* (Rubro 3 de la rúbrica):

##### 

##### 1\. \*\*Dos implementaciones independientes que coinciden:\*\* Se contrastó la estimación de segunda etapa en `statsmodels.formula.api.ols` frente a una implementación matricial independiente en `numpy` que calcula la Razón Inversa de Mills mediante la función de error de Gauss (`scipy.special.erf`) y resuelve el sistema por descomposición en valores singulares (`np.linalg.lstsq`). La diferencia máxima absoluta entre ambos vectores de coeficientes fue de \*\*1.27e-15\*\* (tolerancia `< 1e-12`).

##### 2\. \*\*Identidad matemática comprobada numéricamente:\*\* Se verificó la condición de ortogonalidad de los residuos en muestra seleccionada $\\frac{1}{N\_1}\\sum\_{i: S\_i=1}(y\_i - X\_i'\\hat{\\beta} - \\hat{\\theta}\\hat{\\lambda}\_i) = 0$, obteniendo un valor numérico de \*\*-7.31e-17\*\* (cero a precisión de máquina).

##### 

##### \---

##### 

##### \## Cómo reproducir

##### 

##### ```bash

##### git clone https://github.com

##### cd ProyectoFinal-RigelSalaicesAlba

##### pip install -r requirements.txt

##### ```

##### 

##### Después, ejecutar el cuaderno de principio a fin (`Kernel > Restart \& Run All` o vía terminal):

##### 

##### 1\. `codigo/analisis\_cpc.ipynb` — Carga `datos/KAG\_conversion\_data.csv`, construye las variables logarítmicas y de selección, guarda `datos/datos\_procesados.csv`, genera el DAG (`resultados/01\_dag\_identificacion.png`), estima MCO ingenuo, Probit (AME) y Heckman en dos etapas con errores estándar corregidos (`resultados/02\_comparacion\_modelos.csv`), ejecuta la doble verificación y exporta la curva de presupuesto (`resultados/02\_curva\_presupuesto\_cpc.png`).

##### 

##### \* \*\*Semilla aleatoria:\*\* `2027` (`np.random.seed(2027)`).

##### \* \*\*Tiempo de ejecución:\*\* \~10 segundos.

##### 

##### \---

##### 

##### \## Declaración del uso de inteligencia artificial

##### 

##### \* \*\*En qué se usó:\*\* Se empleó un modelo de lenguaje (LLM) como asistente de programación para estructurar la sintaxis de `statsmodels` y `matplotlib`, implementar en `numpy` la matriz de varianza-covarianza asintótica de dos etapas de Heckman (1979) y revisar la redacción técnica del documento.

##### \* \*\*Confirmación:\*\* Confirmamos que toda referencia bibliográfica citada fue verificada directamente contra su fuente real, que ningún resultado numérico proviene de un modelo generativo (todos los valores provienen exclusivamente de la ejecución reproducible del cuaderno `codigo/analisis\_cpc.ipynb` sobre `datos/KAG\_conversion\_data.csv`), y que el integrante comprende y puede explicar cualquier línea del código entregado.

##### 

##### \*Lista de verificación de `05\_Reproducibilidad/lista\_de\_verificacion.md`: recorrida y adjunta.\*

##### 

##### \---

##### 

##### \## Contribuciones

##### 

##### | Rigel Salaices Alba | Planteamiento de la pregunta empírica y estrategia de identificación, limpieza y preparación de datos, estimación econométrica (MCO, Probit AME y Heckman 2 etapas), doble verificación independiente y redacción del informe |

