---
title: "Incentivos locales y evasión tributaria nacional: la respuesta de la minería ilegal a una reforma tributaria en Colombia"
lang: es-CO
translation: "Traducción por inteligencia artificial, sin revisión de los autores"
---

> **TRADUCCIÓN POR INTELIGENCIA ARTIFICIAL · SIN REVISIÓN DE LOS AUTORES**
>
> Esta traducción del original en inglés se generó y se verificó únicamente con modelos de inteligencia artificial: Claude Opus 5.6 y Claude Fable 5.2 (Anthropic) y GPT-6.2 Sol y GPT-6.3 Astra (OpenAI), el 29 de diciembre de 2026. Ningún autor la redactó ni la revisó, y puede contener errores. En caso de discrepancia, prevalece el original en inglés.
>
> **Cite el original en inglés:** Santiago Saavedra y Mauricio Romero (2021). Local incentives and national tax evasion: The response of illegal mining to a tax reform in Colombia. *European Economic Review*, 138, 103843. <https://doi.org/10.1016/j.euroecorev.2021.103843>
>
> Informe errores en mtromero@itam.mx.

# Incentivos locales y evasión tributaria nacional: la respuesta de la minería ilegal a una reforma tributaria en Colombia

Santiago Saavedra (Universidad del Rosario, Departamento de Economía, <santiago.saavedrap@urosario.edu.co>); Mauricio Romero (ITAM, Centro de Investigación Económica, <mtromero@itam.mx>)



# Resumen

Lograr una distribución justa de los recursos es uno de los objetivos de la política fiscal. Con este fin, los gobiernos suelen transferir recursos tributarios de zonas más ricas a zonas más marginadas. En el contexto de la minería en Colombia, estudiamos si unas transferencias menores a la localidad donde se realiza la actividad económica gravada debilitan los incentivos de las autoridades locales para frenar la evasión tributaria. El uso de predicciones de aprendizaje automático a partir de imágenes satelitales para identificar minas nos permite superar el reto de medir la evasión. Mediante estrategias de diferencias en diferencias, encontramos que reducir la proporción del recaudo que se transfiere de vuelta a los municipios mineros lleva a un aumento de la minería ilegal. Este resultado pone de relieve las dificultades inherentes a una redistribución adecuada del recaudo tributario.

**Palabras clave:** evasión tributaria; minería ilegal; imágenes satelitales; Colombia\
**Códigos JEL:** H26,O13,O17

*Nota de los autores:* Agradecemos a Prashant Bharadwaj, Arun Chandrasekhar, Pascaline Dupas, Larry Goulder y Melanie Morten su invaluable orientación. Este artículo se benefició de los agudos comentarios de Juan Castillo, Thomas Ginn, Marcel Fafchamps, Mounu Prem, Mark Rosenzweig, Jeff Weaver, evaluadores anónimos y participantes en seminarios de LACEA, NEUDC, la Universidad de Stanford, UC San Diego, el Banco de la República, la Universidad de los Andes, la Universidad del Rosario, PacDev y Ridge. Francisco Barrera, Muhammad Islam, Fabian Latorre, Sergio Perilla y Michael Wang brindaron una excelente asistencia en la construcción de los datos. Este estudio se realizó con el apoyo del Programa de Economía Ambiental para América Latina y el Caribe (LACEEP, por sus siglas en inglés) y del Policy Design and Evaluation Lab (PDEL). El código y los datos para replicar este artículo se encuentran en <https://doi.org/10.7910/DVN/NML0MG>. Saavedra agradece el apoyo del Stanford Institute for Economic Policy Research a través del Kohlhagen Fellowship Fund. Romero agradece el apoyo financiero de la Asociación Mexicana de Cultura.

# 1. Introducción

Lograr una distribución justa de los recursos es uno de los objetivos de la política fiscal. Con este fin, los gobiernos suelen transferir recursos tributarios de zonas más ricas a zonas más marginadas. Sin embargo, una menor proporción del recaudo que se transfiere de vuelta a la localidad donde se realiza la actividad económica gravada podría debilitar los incentivos de las autoridades locales para frenar la evasión tributaria (Banerjee y Hanna, 2012). Este es un problema clásico de agencia entre el gobierno central y los niveles inferiores de gobierno en el recaudo de impuestos y el control de la evasión. Estudiamos esta dimensión de la evasión tributaria en el contexto de la minería ilegal en Colombia. Encontramos que reducir la proporción de las regalías mineras que se transfiere de vuelta a los municipios mineros lleva a un aumento de la minería ilegal.

Uno de los retos de estudiar la evasión tributaria (o cualquier actividad ilegal) es medir su magnitud (Banerjee y Hanna, 2012; Slemrod y Weber, 2012; Fisman y Wei, 2004). Para superar este problema, construimos una base de datos novedosa con predicciones de aprendizaje automático a partir de imágenes satelitales para detectar la actividad minera. Para evaluar la legalidad de la actividad minera identificada, utilizamos los títulos mineros georreferenciados que otorga el gobierno central.[^1] El mineral específico que se explota en cada lugar se determina de manera aproximada a partir de investigaciones de la Agencia Nacional de Minería sobre los recursos potenciales del subsuelo en todo el país (Agencia Nacional de Mineria, 2013). Nuestra medición de la minería ilegal nos permite estudiar el efecto de una reforma en Colombia que redujo de forma drástica la proporción del recaudo tributario minero que se transfiere de vuelta al municipio donde se ubica la mina.[^2] Dado que la fiscalización tributaria de la minería se delega en el gobierno local —una práctica común en países con federalismo fiscal (OECD, 2018; OECD, 2019a; OECD, 2019b)—, esta reforma redujo los incentivos de las autoridades locales para vigilar que los mineros cumplan las normas del gobierno central.[^3]

Los modelos tradicionales de evasión tributaria con fiscalización exógena, que no tienen en cuenta dónde se gasta el recaudo tributario, predicen un efecto nulo de la reforma (Slemrod, 2019). Por ello, presentamos un marco teórico sencillo —en el que un minero decide si opera legalmente o no— para ilustrar cómo la reforma afecta los incentivos de las autoridades locales para pasar por alto la minería ilegal. Suponemos que la autoridad local observa la actividad minera en su municipio.[^4] Así, para operar ilegalmente, el minero debe pagar un soborno, que se determina mediante una negociación con la autoridad local. Aunque la reforma no afecta el costo de operar legalmente, sí reduce el monto del recaudo tributario que recibe el municipio de las minas legales. Como la minería legal ofrece un pago menor a la autoridad local después de la reforma, disminuyen los incentivos para hacer cumplir las normas.

El modelo arroja cuatro predicciones.[^5] Primero, es más probable que las minas operen ilegalmente después de la reforma. Segundo, el efecto es mayor para los minerales con una tasa de regalías más alta. Tercero, el impacto de la reforma es mayor en las zonas donde la presencia del gobierno central es débil. Por último, la reforma no debería afectar la minería ilegal en los municipios donde los grupos armados ilegales son las autoridades locales *de facto*.

Empleamos dos estrategias de identificación distintas para poner a prueba estas predicciones. Aunque ninguna de las dos estrategias es perfecta, ambas sugieren que la reforma causó un aumento de la minería ilegal. Primero, una estrategia de diferencias en diferencias que compara minerales a lo largo del tiempo dentro de un mismo municipio colombiano permite evaluar si la minería ilegal aumentó más para los minerales con una tasa impositiva más alta. Por ejemplo, dado que el oro tiene una tasa de regalías más alta que el carbón, esperamos un mayor aumento de la minería ilegal en las zonas de extracción de oro que en las de extracción de carbón, incluso dentro del mismo municipio. Controlamos por efectos fijos de municipio-tiempo que capturan eventos que varían en el tiempo y pueden confundir la estimación, entre ellos la posesión de un nuevo alcalde, el proceso de paz con las guerrillas y los cambios en el sistema de solicitud de títulos mineros en Colombia.[^6] También controlamos por efectos fijos de municipio-mineral, que absorben las diferencias en la función de producción específica de cada mineral en cada municipio que son constantes en el tiempo.

Encontramos que, por cada punto porcentual de la tasa de regalías, hubo un aumento de 1.18 puntos porcentuales en el área explotada ilegalmente después de la reforma. Este aumento de la minería ilegal se traduce en aproximadamente 218 millones de USD de ingresos no percibidos por año, equivalentes al 37% de los 594 millones de USD de regalías mineras en 2015.

Para evaluar con mayor detalle si es más probable que las minas operen ilegalmente después de la reforma, volvemos a utilizar una estrategia de diferencias en diferencias, esta vez comparando la minería ilegal en Colombia y Perú antes y después de la reforma. Como proporción del área total explotada, la minería ilegal aumentó en Colombia 4.21 puntos porcentuales después de la reforma con respecto al cambio observado en Perú. Aunque otros cambios que podrían afectar la minería ilegal en cualquiera de los dos países pueden confundir la estimación del efecto del tratamiento, elegimos específicamente a Perú como control para minimizar este riesgo (la Sección 5.1 ofrece más detalles). Además, este resultado es robusto a distintas especificaciones y a varias formas de definir el grupo de control. Aunque ninguna evidencia por sí sola resuelve todas las inquietudes, en conjunto nuestros hallazgos ilustran que la reforma aumentó la minería ilegal en Colombia.

Por último, usamos la variación de corte transversal en las características de los municipios para identificar el efecto heterogéneo de la reforma en los municipios donde la presencia del gobierno central es débil (predicción 3) o donde un grupo armado ilegal tiene el control (predicción 4). Como predice el modelo, el impacto de la reforma es mayor en los municipios donde la presencia del gobierno central es débil. Asimismo, el efecto es menor en los municipios controlados por grupos armados ilegales (es decir, donde las autoridades locales no gobiernan de manera efectiva).

Hasta donde sabemos, este es el primer artículo que cuantifica la respuesta de la evasión tributaria a la proporción del recaudo tributario que se destina al gasto local.[^7] Nuestro estudio se suma a una amplia literatura sobre los determinantes de la evasión tributaria (véase Slemrod (2019) para una revisión). En particular, Khan et al. (2015) presentan evidencia experimental de que el pago por desempeño a los recaudadores de impuestos aumenta tanto el recaudo tributario como los sobornos reportados. Aunque en nuestro contexto las autoridades locales no recaudan impuestos directamente, encontramos un efecto similar cuando se reducen los incentivos para el recaudo tributario.

Los resultados de este artículo también se apoyan en la literatura de finanzas públicas sobre cómo se deben recaudar y distribuir los ingresos entre los distintos niveles de gobierno (Gadenne y Singhal, 2014). Estudios anteriores han mostrado que (i) los políticos valoran el gasto en proyectos para los ciudadanos de sus zonas de origen el doble que el gasto público general (Hoffman et al., 2017) y (ii) cuando los gobiernos locales recaudan directamente los impuestos (en lugar de recibir transferencias del gobierno central), gastan con mayor eficiencia (Gadenne, 2017). Nuestro artículo complementa estos dos hallazgos al mostrar que recaudar y gastar los impuestos localmente tiene la ventaja de reducir la evasión. Este resultado es similar en esencia al de Zhuravskaya (2000), quien demuestra que las ciudades de Rusia dedican poco esfuerzo al recaudo tributario, dado que transfieren al gobierno central la mayor parte de lo que recaudan.[^8]

Por último, este artículo contribuye a la literatura, pequeña pero en rápido crecimiento, sobre la economía política del manejo de los recursos naturales. Al igual que Burgess et al. (2012) y Lipscomb y Mobarak (2016), estudiamos un recurso de interés nacional cuya vigilancia depende de las autoridades locales. Ambos estudios muestran que los incentivos políticos de los funcionarios de los gobiernos locales aumentan la deforestación y la contaminación del agua. Complementamos sus hallazgos al demostrar que los incentivos fiscales también son un determinante importante de la minería ilegal, uno de los factores que impulsan la deforestación de la Amazonía (Swenson et al., 2011; Asner et al., 2013). En un artículo estrechamente relacionado, Shapiro y van den Eynde (en prensa) evalúan una reforma a las regalías en India que aumentó los impuestos al mineral de hierro, y encuentran que las minas legales aumentan la evasión. Nuestro contexto es diferente porque lo que cambió no fueron los impuestos, sino la asignación del recaudo.

En cuanto a la metodología, empleamos aprendizaje automático tanto para construir la variable dependiente como para estimar efectos causales. Al aplicar técnicas de aprendizaje automático a la inferencia causal (Belloni et al., 2014; Athey e Imbens, 2016), nos sumamos a la creciente literatura que utiliza observaciones satelitales para estudiar resultados económicos (por ejemplo, Foster et al. (2009); Jayachandran (2009); Henderson et al. (2012); Guiteras et al. (2015); Faber y Gaubert (2019)). En cambio, los estudios anteriores sobre minería ilegal utilizan medidas estáticas en sus análisis (Idrobo et al., 2014; Romero y Saavedra, 2015). Por tanto, nuestro panel de datos municipales sobre minería ilegal constituye en sí mismo una contribución. Lo mismo ocurre con el algoritmo que genera la base de datos, que podría utilizarse para generar datos comparables de otros países.

# 2. Contexto minero y detalles de la reforma

## 2.1. La minería en Colombia

La industria minera y de hidrocarburos generaba el 8–11% del producto interno bruto de Colombia en la época de la reforma.[^9] Aunque la extracción de minerales representa solo el 20% del recaudo de regalías, deja una huella extensa, tanto que sus impactos ambientales pueden rastrearse desde el espacio (Asner et al., 2013). En la extracción de minerales, el 77% de las regalías proviene del carbón, el 12% del níquel, el 10% de los metales preciosos (por ejemplo, oro, plata y platino) y la fracción restante de la sal, las esmeraldas y los materiales de construcción.

Según la Constitución de Colombia (artículo 332), el gobierno central es propietario de los recursos del subsuelo, incluidos los minerales. Este régimen de propiedad difiere del de otros países, como Estados Unidos, donde el propietario del terreno tiene los derechos sobre los recursos minerales que este contiene.[^10] El gobierno central de Colombia otorga los títulos mineros y fija las regalías por la extracción de minerales. El titular paga un canon superficiario equivalente a un salario mínimo diario por hectárea y por año.[^11] Además, los titulares deben pagar regalías según el valor bruto y el tipo de los minerales extraídos.[^12] Las regalías varían entre minerales y dependen de la cantidad extraída. Por ejemplo, la tasa para los materiales de construcción es del 1%, para el platino y el carbón es del 5% y para el oro de aluvión es del 6%. La Tabla A.1 del Apéndice detalla la tasa de regalías de cada mineral.

En términos generales, tener un título minero en el vecino país de Perú tiene las mismas implicaciones que en Colombia. En ambos países todos los recursos naturales pertenecen al gobierno central y los titulares mineros deben cumplir las normas ambientales y pagar las regalías correspondientes. Ministerio de Minas y Energia (2016) ofrece más detalles sobre la normativa peruana. En la Sección 5.1 explicamos por qué elegimos a Perú como país de control para una de las estrategias de identificación.

## 2.2. La reforma

Antes de 2012, un municipio en Colombia recibía alrededor del 55% de las regalías pagadas por las minas que operaban en su territorio. El Acto Legislativo 05 de 2011 cambió la fórmula de asignación, de modo que ahora solo el 10% de las regalías se transfiere directamente al municipio minero. Otro 40% del recaudo de regalías se destina a fondos regionales, y el resto debe ahorrarse. Los fondos regionales se distribuyen según la población y las tasas de pobreza y desempleo; por lo tanto, el impacto neto en el presupuesto de cada municipio varía según estas características.[^13]

El Congreso de Colombia aprobó la reforma en julio de 2011 y esta entró en vigor en enero de 2012. La reforma dio lugar a un aumento promedio del 4% en las transferencias de regalías que recibieron los municipios en relación con su presupuesto total (Tabla 1, Panel A). Aunque este promedio oculta la heterogeneidad en la forma en que el proceso de redistribución afectó a cada municipio —pues la reforma asignó parte de los fondos según la población y las tasas de pobreza y desempleo—, la variación que generó dicho proceso es relativamente pequeña. Es decir, el cambio marginal en los ingresos que generó el proceso de redistribución es un orden de magnitud menor que el cambio del 55% al 10% en las transferencias directas. Como la mayor parte de las regalías proviene del petróleo y el gas, los municipios que perdieron ingresos por la reforma fueron principalmente los que tenían yacimientos de petróleo o gas. La mayoría de los municipios mineros terminó recibiendo mayores transferencias de regalías después de la reforma (salvo si tenían petróleo o gas). Sin embargo, el ingreso marginal de una mina dada disminuyó considerablemente después de la reforma.

Los objetivos de la reforma eran reducir la pobreza y la desigualdad regional, ahorrar parte del aumento esperado de los ingresos mineros y mejorar el manejo de los recursos de regalías.[^14] La minería ilegal no se mencionó como motivación de la reforma, ni se contemplaron los impactos de la reforma en la minería ilegal.[^15]

La reforma no modificó el canon superficiario que se paga para operar legalmente ni la tasa de regalías que pagan las minas. Tampoco modificó las grandes categorías de gasto a las que los municipios pueden destinar los ingresos por regalías. Los gobiernos locales son responsables de prestar los servicios de educación, salud, agua potable y saneamiento.[^16] Los municipios deben utilizar más del 90% de las transferencias de regalías para atender las necesidades básicas relacionadas con estos servicios hasta que se cumplan ciertas metas.[^17]

## 2.3. Minería ilegal

Según diversas fuentes, la minería ilegal está muy extendida en Colombia. El gobierno central realizó el Censo Minero de 2010, que incluyó minas legales e ilegales (sin título minero). Según el censo, el 36% del área explotada reportada no estaba amparada por un título minero.[^18] La Oficina de las Naciones Unidas contra la Droga y el Delito (UNODC, por sus siglas en inglés) inspeccionó manualmente imágenes satelitales de 2014 y encontró que el 81% del área de extracción de oro se explotaba ilegalmente (UNODC, 2016). La estimación de UNODC (2016) del 81% del área explotada ilegalmente es comparable con la estimación del 84% que obtenemos mediante aprendizaje automático con imágenes satelitales (la Sección 4.2 ofrece más detalles sobre nuestras estimaciones). Tanto las estimaciones de minería ilegal de UNODC (2016) como las nuestras son superiores a las del censo. Este hecho es consistente con que algunos operadores de minas ilegales se hayan negado a responder el censo o hayan subreportado su área de explotación. No podemos utilizar directamente el censo de 2010 en nuestra estrategia empírica porque no es un panel.

En Colombia ha habido tres intentos de legalizar las minas ilegales, todos con poco éxito.[^19] Los incentivos del gobierno para legalizar las minas ilegales también han ido acompañados de medidas de control más estrictas: a finales de 2012, la Comunidad Andina, de la que son miembros Colombia y Perú, expidió una decisión que autorizó la destrucción de toda la maquinaria utilizada en minas sin título registrado.[^20]

Las autoridades locales en Colombia son responsables de hacer cumplir las leyes mineras en sus territorios. Esta responsabilidad incluye suspender cualquier actividad minera que se realice sin título, según la Ley 685 de 2001. Si la notificación de suspensión no surte efecto, las autoridades locales deben informar a la fuerza pública nacional (es decir, la policía y el ejército) que debe proceder con el decomiso o la destrucción de la maquinaria. Además, deben decomisar cualquier mineral que no tenga un certificado de origen de una mina legal. Sin embargo, hay varios casos documentados en los que las autoridades locales suelen conocer la existencia de minas ilegales y reciben sobornos de mineros ilegales (véanse, por ejemplo, Semana (2013); Pardo (2013); Solarte (2017); El Espectador (2017)). La *Procuraduría General de la Nación* está a cargo de investigar a las autoridades locales que no cumplen la ley. De 2009 a 2017 se iniciaron 37 procesos disciplinarios contra autoridades locales (alcaldes o gobernadores) por permitir (implícita o explícitamente) la minería ilegal en su jurisdicción. El número de procesos disciplinarios por año es mayor después de la reforma, lo que sugiere que se volvió más probable que las autoridades locales desatendieran sus deberes en relación con la minería ilegal (véase la Figura A.1).[^21]

El gobierno central financia tanto las fuerzas de policía locales como el ejército nacional, pero el alcalde está al mando de la fuerza de policía de cada municipio.[^22] Por lo tanto, la reforma no alteró el mecanismo de financiación de las entidades encargadas de hacer cumplir la ley. Aunque la aplicación de la ley no se vea afectada, la reforma aún puede afectar la minería ilegal porque las autoridades locales están más dispuestas a aceptar sobornos. Este canal es el que ilustramos a continuación con el marco teórico.

# 3. Marco teórico

Presentamos un marco sencillo para entender la decisión de un minero de operar legal o ilegalmente a partir de la negociación con la autoridad local. La decisión depende de los impuestos y cargos que se pagan si se opera legalmente, y de la sanción y la probabilidad de que el gobierno central detecte las minas ilegales. Derivamos cuatro predicciones teóricas a partir de supuestos razonables.

Intuitivamente, las autoridades locales están dispuestas a “pasar por alto” la minería ilegal si los mineros pagan un soborno proporcional al costo de operar legalmente. Como la reforma reduce la proporción de las regalías de la minería legal que se transfiere al municipio, más mineros pueden pagar a las autoridades locales el monto necesario para que “pasen por alto” las operaciones ilegales (**Predicción 1**). Como la reducción que trae la reforma es mayor para los minerales con tasas de regalías más altas, esperamos un mayor aumento de la minería ilegal para los minerales con tasas de regalías más altas (**Predicción 2**). En los municipios con menor supervisión nacional, el efecto de la reforma es mayor porque minas más grandes pueden operar ilegalmente sin ser detectadas (**Predicción 3**). Por último, si el gobierno local tiene poco poder para hacer cumplir la ley cuando las minas operan ilegalmente, la reforma no cambia los incentivos de las distintas partes. Por lo tanto, el efecto de la reforma es menor en los lugares donde los grupos armados ilegales tienen el poder de facto (**Predicción 4**).

Este modelo sencillo tiene algunas limitaciones. Primero, no considera la decisión de localización del minero. Si bien los recursos minerales están fijos en el subsuelo, un minero podría trasladar su capital a un municipio vecino donde las condiciones sean más favorables, a la manera de Burgess et al. (2012). La reasignación de capital entre municipios podría amplificar o reducir el efecto de la reforma, según el costo fijo de trasladar el capital.[^23] En la sección empírica, evaluamos si el resultado es diferente en los municipios cercanos a la frontera, donde podría haber más reasignación de capital. Segundo, hacemos abstracción de los efectos ingreso cuando una autoridad local recibe sobornos de muchos mineros. Por último, modelamos la decisión de obtener un título y pagar regalías como una sola elección. Aun así, algunas minas legales pueden evadir un porcentaje de los impuestos a la producción (es decir, evasión en el margen intensivo). Si bien nos concentramos principalmente en la evasión en el margen extensivo (es decir, tener un título), en la sección empírica evaluamos el efecto de la reforma sobre la cantidad reportada por las minas legales. Además, como la producción es difícil de vigilar, es probable que cualquier negociación entre el minero y la autoridad local sea sobre el área de la mina, que las autoridades locales pueden observar.

## 3.1. Planteamiento

El “excedente” de la minería ilegal para una mina con un capital dado $K$ es la diferencia entre los pagos para el minero y la autoridad local cuando la operación es legal o ilegal:[^24]

$$S(K) = \underbrace{T + \alpha pq(K)}_{\substack{\text{Cargos de la} \\ \text{minería legal}}} -  \underbrace{\ \beta \alpha pq(K) }_{\substack{\text{Ingresos} \\ \text{no percibidos}}} - \underbrace{Pr(K)\Theta(K)}_{\substack{\text{Castigo} \\ \text{esperado}}} \qquad (1)$$

donde $T$ es el canon superficiario, α es la tasa de regalías que paga la empresa, $p$ es el precio internacional del mineral y $q(K)$ es la cantidad extraída. Se supone que la función $q(\cdot)$ es creciente y cóncava.

$\beta$ es la proporción de las regalías asignada al municipio minero, el parámetro afectado por la reforma que se estudia en este artículo. $Pr(K)$ es la probabilidad de que el gobierno central detecte la mina ilegal de forma independiente de la autoridad local. Suponemos que $Pr(\cdot)$ es creciente, porque empíricamente las minas más grandes son más fáciles de observar. $\Theta(K)$ es la sanción para el minero y la autoridad local si se detecta la mina. Dado que la legislación colombiana ordena el decomiso o la destrucción de la maquinaria, la sanción para las minas más grandes es mayor (pues tienen más capital). Es decir, también suponemos que $\Theta(\cdot)$ es creciente.

Cualquier empresa con un capital $K$ tal que $S(K)\geq 0$ pagará el soborno y operará ilegalmente.[^25] Denotamos con $K^*$ el valor del capital tal que $S(K^*)= 0$. Cualquier empresa con $K>K^*$, y por lo tanto $S(K)<0$, operará legalmente (suponiendo que los rendimientos del capital no aumentan más rápido que el castigo esperado de destrucción del capital si se descubre que opera ilegalmente). La proporción del área explotada que se explota ilegalmente ($y$) es entonces:

$$y=\frac{\int_0^{K^*} \textit{Área}(K) dK}{\int_0^{K^{max}} \textit{Área}(K) dK} \qquad (2)$$

## 3.2. El efecto de la reforma sobre la minería ilegal

Como se mencionó antes, la reforma no cambió el canon superficiario que se paga para operar legalmente, ni cambió la tasa de regalías (α) que paga cada empresa minera. Es decir, la reforma no afecta la parte de “Cargos de la minería legal” de $S(K)$. En cuanto al término “Ingresos no percibidos”, una reducción de la proporción de las regalías que se transfiere de vuelta al municipio minero ($\beta$) reduce el pago que la autoridad local recibe de la minería legal. Esto se traduce en un mayor excedente de la minería ilegal para todos los tamaños de mina y en un $K^*$ mayor. Por lo tanto, en la Ecuación (2) el numerador es mayor. Este análisis lleva a la siguiente predicción:

**Predicción 1.** *La reforma aumenta la proporción del área explotada que se explota ilegalmente.*

Este modelo de decisión no solo se aplica al minero que decide abrir una nueva mina. También se aplica al minero que decide pasar a operar legalmente si actualmente no lo hace. En la sección empírica evaluaremos si cambian tanto el área acumulada como el área nueva de las minas ilegales.

La Figura 1 muestra cómo el efecto de la reforma sobre la minería ilegal depende de los supuestos sobre la probabilidad de detección ($Pr(K)$) y el castigo ($\Theta(K)$). Si el castigo y la probabilidad de detectar una mina ilegal son constantes, la minería ilegal es independiente de la proporción de los impuestos que corresponde al municipio. Pero con solo suponer que la probabilidad de detección es creciente, un $\beta$ menor aumenta la minería ilegal, ya que el excedente de la minería ilegal es mayor para cada nivel de capital.

En el Apéndice C.1 mostramos cómo distintas valoraciones del presupuesto municipal por parte de la autoridad local afectan este resultado. Aunque siempre suponemos que la valoración es positiva y creciente, los resultados varían según sea lineal o convexa. Si la valoración es lineal, el efecto de la reforma sobre la minería ilegal es el mismo para todos los municipios, independientemente de si experimentan una pérdida o una ganancia neta con la reforma (es decir, no hay efecto ingreso). Sin embargo, cuando la valoración es convexa, debería haber un mayor aumento de la minería ilegal en los municipios cuyo presupuesto se ve afectado negativamente por la reforma. La valoración es convexa cuando las autoridades locales capturan una proporción creciente del presupuesto (Brollo et al., 2013) o cuando hay rendimientos crecientes a escala de los ingresos por regalías.[^26] La Figura C.1 del Apéndice ilustra el efecto de la reforma para distintas formas de la valoración del presupuesto.

## 3.3. Efectos heterogéneos de la reforma

Consideremos el cambio en el excedente de la minería ilegal (Ecuación 1) antes y después de la reforma:

$$\Delta S(K)=\alpha_i p_i q_i ( \beta_{0}- \beta_{1}) \qquad (3)$$

El subíndice $i$ destaca que el valor de los parámetros es distinto para cada mineral $i$. Como la tasa de regalías ($\alpha_i$) multiplica el cambio en la proporción de las regalías que corresponde al municipio minero, el cambio en el área explotada ilegalmente debería ser mayor para los minerales con una tasa de regalías más alta.

**Predicción 2.** *Después de la reforma, el aumento de la proporción del área explotada ilegalmente es mayor para los minerales con una tasa de regalías más alta.*

Consideremos un municipio donde la probabilidad de detectar minas ilegales es baja debido a la débil presencia del gobierno central ($Pr_{WP}()<Pr()$). Con una menor probabilidad de detección, el excedente de la minería ilegal es mayor en estos municipios para cualquier tamaño de mina ($S_{WP}(K) \geq S(K), \forall K$). Cuando la reforma reduce la proporción de regalías que corresponde a los municipios mineros, el excedente de la minería ilegal es positivo para minas más grandes. Supongamos que la distribución del capital es suave en el umbral. En ese caso, esperamos que la reforma tenga un efecto mayor sobre la proporción del área explotada ilegalmente en municipios con baja probabilidad de detección.[^27]

**Predicción 3.** *Después de la reforma, el aumento de la proporción del área explotada ilegalmente es mayor en municipios donde la probabilidad de detectar minas ilegales es menor.*

Hasta ahora hemos supuesto que la autoridad local tiene cierto poder de negociación frente al minero. Por tanto, las regalías que recibe la autoridad local entran en el cálculo del excedente. Pero si el minero tiene todo el poder de negociación y puede ignorar por completo a la autoridad local, el cambio en $\beta$ no modifica su decisión de operar legal o ilegalmente. Este caso puede darse en municipios colombianos de zonas donde los grupos armados ilegales ejercen el poder local *de facto*.[^28] En un caso menos extremo, el efecto de la reforma es menor.

**Predicción 4.** *El efecto de la reforma es menor si la autoridad local tiene poco poder de negociación frente al minero.*

# 4. Datos

Utilizamos cuatro fuentes principales de datos para nuestro análisis. La primera es el panel de minería ilegal por municipio que construimos mediante aprendizaje automático, sobre el cual damos más detalles en la siguiente subsección. La segunda base de datos, sobre la producción reportada, proviene del Sistema de Información Minero Colombiano (SIMCO) del gobierno central de Colombia.[^29] También utilizamos el panel municipal del Centro de Estudios sobre Desarrollo Económico (CEDE) de la Universidad de los Andes. Contiene información sobre regalías, presupuestos municipales, presencia institucional del gobierno central, presencia de grupos armados y otras características de los municipios colombianos (Acevedo y Bornacelly, 2014). Por último, para Perú construimos un panel con características análogas para cada municipio.[^30]

Presentamos estadísticas descriptivas de los municipios de Colombia y Perú en los Paneles B y C de la Tabla 1, respectivamente. Los municipios mineros de ambos países tienen un área similar, pero los municipios colombianos tienen más habitantes y en Perú los títulos mineros cubren una mayor área. Excluimos del análisis los municipios sin potencial minero en el subsuelo, pues en ellos no puede haber minería.

## 4.1. Construcción del panel de minería ilegal

Contamos con información del Censo Minero de 2010, publicado por el Ministerio de Minas y Energía, sobre la ubicación de minas legales e ilegales en Colombia. Lamentablemente, no tenemos la misma información para Perú que nos permita entrenar el modelo con datos peruanos. El censo cubrió la mitad de los municipios colombianos (Tabla 1, Panel D). No encontramos evidencia de que los municipios incluidos en la muestra del censo se hayan seleccionado según características observables (la Tabla A.4 del Apéndice ofrece más detalles). Los municipios incluidos en el censo son similares a los que no se incluyeron en cuanto al cambio en las regalías debido a la reforma, la producción de distintos minerales, la presencia institucional del gobierno central y la presencia de grupos armados.

La mayoría de las minas del censo son a cielo abierto. Por tanto, pueden observarse desde satélites y nuestro algoritmo de aprendizaje automático puede detectarlas. Calibramos un algoritmo con esta información y lo utilizamos para predecir la actividad minera en otras regiones a lo largo de los años. La construcción del panel de minería ilegal por municipio consta de seis pasos principales: (i) Preparar las imágenes satelitales para utilizarlas en el modelo de predicción. (ii) Calibrar un algoritmo de aprendizaje automático con los datos del censo de 2010 para predecir si hay minería en cada píxel. (iii) Predecir la actividad minera en todos los píxeles para los años de 2004 a 2014 con el modelo construido en el paso anterior. (iv) Evaluar la legalidad de la explotación en cada píxel con minería mediante el mapa de títulos mineros. (v) Identificar el mineral que se extrae en cada lugar. Para ello, utilizamos el mapa de recursos potenciales del subsuelo elaborado por la Agencia Nacional de Minería (Agencia Nacional de Mineria, 2013). (vi) Agregar los resultados por municipio-mineral para el análisis de regresión.

Para entrenar el modelo en el paso (ii), tenemos la siguiente información para cada píxel (cuadrado) de 30 × 30 m de los municipios censados: una etiqueta que indica si el píxel tiene actividad minera, seis medidas satelitales de reflectancia de superficie en diferentes bandas (del satélite LANDSAT 7 de la NASA), el año de deforestación (Hansen et al., 2013) y el tipo de ecosistema (Etter, 2006).[^31] Dividimos la muestra y asignamos el 75% de las observaciones al entrenamiento (aprendizaje) y el 25% a la prueba.

El objetivo de nuestro algoritmo de aprendizaje automático es detectar la huella de una mina a cielo abierto (por ejemplo, la parte blanca de la Figura 2). Se podría imponer una regla para determinar si hay minería en un píxel o permitir que la máquina “aprenda” la regla óptima a partir de las características de las minas conocidas. Por ejemplo, podríamos imponer la siguiente regla: todo píxel sin bosque, ubicado fuera de un desierto y de color cercano al blanco es una mina. En cambio, dejamos que el computador pruebe distintas reglas de decisión binaria anidadas, conocidas como árboles en la literatura de aprendizaje automático.[^32] Buscamos un modelo con una tasa de verdaderos positivos alta (es decir, que clasifique como píxeles con minería los que realmente tienen minería), pero con una tasa de falsos positivos baja (es decir, que no clasifique como píxeles con minería los píxeles sin minería). Esperamos que la relación entre la existencia de una mina y las mediciones satelitales sea altamente no lineal y compleja, por lo que utilizamos bosques aleatorios, adecuados para este tipo de problema (James et al., 2014). Un bosque aleatorio, como su nombre indica, es un conjunto de muchos árboles de decisión binaria. Sin embargo, en cada nodo el subconjunto de variables explicativas candidatas para la partición binaria es aleatorio. Probamos un modelo logit, más familiar para los economistas, pero generó veinte veces más falsos positivos.

El modelo de bosque aleatorio asigna a cada píxel, en cada año, una probabilidad de que haya minería en él. Luego debemos determinar el umbral óptimo a partir del cual clasificamos un píxel en la categoría “con minería”.[^33] Para cada umbral, graficamos en la Figura A.2 la tasa de verdaderos positivos (TPR, por sus siglas en inglés) y la tasa de falsos positivos (FPR, por sus siglas en inglés) correspondientes en la muestra de prueba. Lo ideal es tener una TPR del 100% y una FPR del 0% (esquina superior izquierda). Cuando bajamos el umbral, detectamos más píxeles con minería (lo que mejora la TPR), pero a costa de clasificar erróneamente más píxeles sin minería (una FPR más alta). En la literatura de aprendizaje automático, lo habitual es elegir el umbral $\rho$ que maximiza $TPR(\rho)-FPR(\rho)$ (marcado con una estrella azul en la Figura A.2). Hay dos aspectos importantes de nuestro análisis y de nuestros datos que hacen que este umbral estándar sea menos apropiado. Primero, usamos las predicciones como variable dependiente. Segundo, nuestra muestra incluye muchos píxeles sin minería. Analizamos ambos aspectos en la subsección D.1 del Apéndice. En pocas palabras, la fórmula que usamos para elegir el umbral óptimo (véase la Ecuación (10) en el Apéndice D.1) minimiza la suma de los errores al cuadrado en las regresiones genéricas del efecto del tratamiento que estimamos. La fórmula da más peso a una FPR más baja, dado que la mayoría de los píxeles del país no tiene minería. Aunque usamos este umbral óptimo en nuestras regresiones principales, también mostramos que nuestras estimaciones son robustas al uso del umbral estándar (que tiene una tasa de verdaderos positivos más alta).

El área bajo la curva de nuestro modelo de predicción es del 87%, similar a la que se obtiene con una red neuronal convolucional para detectar infraestructura (Oshri et al., 2018). En la Tabla 2 presentamos la matriz de confusión para el umbral óptimo elegido. Esta matriz presenta el número de píxeles con y sin minería que se clasificaron correcta o incorrectamente. La tasa de precisión es del 79%. Es decir, según los datos de prueba, en casi cuatro quintas partes de los píxeles en los que el modelo predice que hay minería realmente la hay. Nuestro modelo clasifica correctamente el 32.45% de los píxeles que realmente tienen minería (TPR) y clasifica erróneamente como minas el 0.29% de los píxeles sin minería.[^34] Los errores de clasificación añaden ruido a nuestra variable de resultado, lo que disminuye la precisión de nuestras estimaciones. Sin embargo, como no vemos evidencia de diferencias en el error de clasificación entre las zonas de tratamiento y de control, es poco probable que el error introduzca sesgo en nuestras estimaciones. El Apéndice D ofrece más detalles sobre los pasos para construir el panel de minería ilegal.

## 4.2. De las predicciones por píxel al panel municipal

Después de predecir si hay minería en un píxel en cada año, superponemos el mapa de títulos mineros de ese año para determinar si la explotación en ese píxel es legal o ilegal.[^35] Obtenemos de Tierra Minada las ubicaciones y las formas exactas de las minas legales de Colombia.[^36] Los datos de Perú se obtuvieron del Instituto Geológico, Minero y Metalúrgico (INGEMMET) del Perú.[^37] Para determinar el mineral que se extrae en cada píxel colombiano clasificado en la categoría “con minería”, utilizamos el mapa de potencial minero (es decir, qué mineral se puede esperar en cada lugar) que elaboró la Agencia Nacional de Minería (Agencia Nacional de Mineria, 2013).[^38]

Por último, agregamos las predicciones al nivel de municipio-mineral. Calculamos el porcentaje del área explotada de cada mineral que se explota ilegalmente. Construimos dos medidas: “Acumulada” y “Nueva”. La medida acumulada abarca todos los píxeles con minería que el modelo detecta en la imagen de un año, independientemente de cuándo comenzó la actividad minera. La medida nueva abarca los píxeles clasificados como píxeles con minería que no se habían identificado el año anterior.

La Tabla 3 presenta las estadísticas descriptivas de nuestras predicciones. Estas estadísticas también anticipan nuestras dos estrategias de identificación: en las filas distinguimos entre antes y después de la reforma y en las columnas tenemos carbón y oro (Panel A) o Perú y Colombia (Panel B). Según nuestras estimaciones, el 84% del área de extracción de oro en Colombia se explota sin título después de la reforma. Aunque esta cifra parece alta, se acerca al 81% que estimó UNODC (2016) para la minería de oro en 2014 mediante inspección manual.

El panel final tiene datos de 2004 a 2014. Si bien hay imágenes satelitales que cubren años más recientes, no tenemos información sobre los títulos mineros otorgados en Perú después de 2014. Por lo tanto, no podemos evaluar la legalidad de las minas después de este período. Además, el 20 de diciembre de 2014, la guerrilla de las FARC en Colombia anunció un cese al fuego unilateral, que marcó el comienzo de un desescalamiento continuo del conflicto interno en Colombia hasta el acuerdo de paz final en 2016. El desescalamiento del conflicto cambió la dinámica de la minería ilegal en el país (Rettberg y Ortiz-Riomalo, 2016; Baptiste et al., 2017; Massé y Billon, 2018). Por lo tanto, restringimos el análisis principal al período 2004-2014. Sin embargo, en las Figuras A.8 y A.9 presentamos resultados que incluyen dos años adicionales, con los títulos de 2014 para evaluar la legalidad de las minas en 2015 y 2016.

# 5. El efecto de la reforma sobre la minería ilegal

## 5.1. Estrategias de identificación

Utilizamos dos estrategias de identificación distintas para poner a prueba las predicciones de nuestro modelo. Una estrategia de diferencias en diferencias compara minerales a lo largo del tiempo dentro del mismo municipio para evaluar si la minería ilegal aumentó más para los minerales con una tasa impositiva más alta. Además, para evaluar si es más probable que las minas operen ilegalmente después de la reforma en Colombia, utilizamos una estrategia de diferencias en diferencias que compara la minería ilegal en Colombia y Perú antes y después de la reforma. Luego aprovechamos la variación de corte transversal en las características de los municipios para identificar el efecto heterogéneo de la reforma en municipios con débil presencia del gobierno central (Predicción 3) y en municipios con presencia de grupos armados ilegales (Predicción 4).

Para poner a prueba la Predicción 1 —que la reforma aumentó la minería ilegal—, usamos un marco de diferencias en diferencias que compara Colombia y Perú, antes y después de la reforma. No podemos usar la variación dentro de Colombia porque el cambio en los incentivos afectó a todos los municipios colombianos. Usamos a Perú como control por varias razones: (i) es un país vecino que también está afectado por la minería ilegal; (ii) Perú tiene niveles de producción de minerales similares a los de Colombia según un análisis de agrupamiento jerárquico (véase la Figura A.4 del Apéndice), y (iii) Perú y Colombia adoptaron simultáneamente una norma de la Comunidad Andina que permite la destrucción de la maquinaria de minería ilegal en el sitio.[^39] La ecuación que estimamos es:

$$\widehat{y_{mt}}=\beta_A \textit{Después}_t\times Col_{m} + \gamma_m + \gamma_t + \varepsilon_{mt} , \qquad (4)$$

donde $\widehat{y_{mt}}$ es el porcentaje estimado del área explotada que se explota ilegalmente en el municipio $m$ en el año $t$. Nos centramos en la proporción del área explotada ilegalmente por dos razones principales. Primero, porque es la variable para la cual el modelo teórico tiene predicciones. Segundo, porque la proporción evita la confusión con posibles cambios generales en la actividad minera total. $\textit{Después}_{t}$ es una variable dicotómica igual a uno después de la reforma a las regalías (es decir, para $t \geq 2011$). $Col_{m}$ es una variable dicotómica que indica si el municipio es colombiano. $\gamma_{m}$ y $\gamma_{t}$ son efectos fijos de municipio y año, respectivamente. Los efectos fijos de municipio capturan características de los municipios que no varían en el tiempo, como los recursos minerales y la distancia a la capital. Los efectos fijos de tiempo capturan los choques comunes a ambos países en cada año, como la crisis financiera de 2008 o las fluctuaciones del precio internacional de los minerales. $\varepsilon_{mt}$ es un término de error que agrupamos a nivel de municipio.

La identificación de $\beta_A$ en la Ecuación (4) proviene de los cambios en la minería ilegal antes y después de la reforma, en Colombia en comparación con Perú. Si otros eventos que afectan la minería hubieran ocurrido más o menos al mismo tiempo que la reforma, $\beta_A$ confundiría el efecto de esos eventos con el efecto de la reforma. Aquí preocupan en particular dos de estos eventos simultáneos. Primero, en Colombia, el sistema del gobierno central para tramitar las solicitudes de títulos mineros estuvo fuera de servicio en la época de la reforma. Aunque se podría esperar que las empresas que querían obtener un título esperaran o se pusieran en regla una vez que se volvieran a aceptar solicitudes, no podemos separar por completo estos dos efectos. Para atender esta preocupación, definimos las áreas de minería ilegal como las áreas de minería que quedan fuera de los títulos legales al final del período de estudio, 18 meses después de que el sistema volvió a funcionar. Es decir, si un minero no pudo registrar un título mientras el sistema estaba fuera de servicio (en 2012 y 2013), pero obtuvo un título en los siguientes 18 meses (a más tardar al final de 2014), su actividad no contará como minería ilegal en nuestros datos.[^40]

El segundo evento simultáneo con la reforma fue un cambio en la norma, que permitió la destrucción de la maquinaria de minería ilegal en el sitio, en lugar del decomiso y un proceso judicial. Ambos países aprobaron esta norma y, por lo tanto, el estimador de diferencias en diferencias no se verá afectado. Sin embargo, un posible factor de confusión podría surgir de un grado diferencial de aplicación de esta norma. Si bien no tenemos datos sobre la destrucción de maquinaria en los dos países para estudiar esta pregunta directamente, esta preocupación no afecta las estimaciones del análisis dentro de los municipios que se usa para evaluar la heterogeneidad entre minerales (Predicción 2).

Otro problema que podría sesgar $\beta_A$ es que el modelo de aprendizaje automático usado para detectar la minería se entrenó solo con datos de Colombia. Por lo tanto, podría ser menos preciso para identificar minas en Perú. Si la variable dependiente fuera el área de minería ilegal y el algoritmo subreportara sistemáticamente el área de minería ilegal en Perú, entonces la estimación del efecto de la reforma estaría sesgada.[^41] Sin embargo, como usamos el porcentaje del área explotada que se explota ilegalmente como variable dependiente, este sesgo no se presenta si las tasas de detección de las minas legales e ilegales son iguales (para cada país, en cada año). La estimación de diferencias en diferencias no se ve afectada, ya que la medición diferencial en ambos países afecta tanto el numerador como el denominador, lo que deja inalterada la proporción de minería ilegal.

La Figura 3 muestra que Colombia y Perú tenían tendencias y niveles similares de minería ilegal antes de la reforma. También evaluamos la robustez de nuestros resultados siguiendo el enfoque de “diferencias en diferencias honestas” de Rambachan y Roth (2020). En general, nuestros resultados son robustos a violaciones plausibles del supuesto de tendencias paralelas (véase la Figura A.5).

Para poner a prueba la Predicción 2 —que el aumento de la minería ilegal es mayor para los minerales con una tasa de regalías más alta—, utilizamos una estrategia de identificación que se basa en la variación del aumento de la minería ilegal entre distintos minerales dentro de un mismo municipio de Colombia. Por ejemplo, dado que el oro tiene una tasa de regalías más alta que el carbón, esperamos un mayor aumento de la proporción de minería ilegal en las zonas de extracción de oro que en las de extracción de carbón del mismo municipio. Utilizamos efectos fijos de municipio-tiempo que capturan eventos municipales que varían en el tiempo, como la posesión de un nuevo alcalde y el proceso de paz, así como cambios nacionales, como la interrupción del sistema de solicitudes de títulos. Los efectos fijos de mineral-municipio capturan las diferencias constantes en la función de producción para extraer distintos minerales en cada municipio. Como identificamos la diferencia en la minería ilegal por mineral en cada municipio, la muestra no incluye municipios con un solo tipo de mineral. Nuestra especificación preferida utilizará únicamente oro y carbón, pues son los minerales que más se extraen según el censo minero (Tabla A.5). En el Apéndice incluimos otros minerales como prueba de robustez. En concreto, estimamos la siguiente ecuación:

$$\widehat{y_{imt}}=\beta \textit{Después}_t \times \alpha_i + \gamma_{mt} +  \gamma_{im}  + \varepsilon_{imt} , \qquad (5)$$

donde $\widehat{y_{imt}}$ es el porcentaje estimado del área explotada ilegalmente para el mineral $i$ en el municipio $m$ en el momento $t$. $\alpha_i$ es la tasa de regalías del mineral $i$. $\textit{Después}_{t}$ indica el período posterior a la reforma a las regalías. Por último, $\gamma_{mt}$ y $\gamma_{im}$ son efectos fijos de municipio-tiempo y mineral-municipio. La Figura 4b sugiere que el supuesto de tendencias paralelas también se cumple para esta estrategia de diferencias en diferencias. También evaluamos la robustez de nuestros resultados siguiendo el enfoque de “diferencias en diferencias honestas” de Rambachan y Roth (2020). Aunque estos resultados son más sensibles a violaciones plausibles del supuesto de tendencias paralelas (véase la Figura A.6), esto probablemente se debe al pequeño tamaño de las muestras y a la variabilidad muestral al utilizar efectos fijos muy exigentes.

Para estudiar la heterogeneidad del efecto de la reforma según las características de los municipios (es decir, las predicciones 3 y 4), estimamos la Ecuación (4) e interactuamos la variable dicotómica del período posterior a la reforma en Colombia con la característica correspondiente $Z_m$.[^42]

$$\widehat{y_{mt}}=\beta_{AZ} \textit{Después}_t\times Col_{m} +\beta_{Z} \textit{Después}_t\times Col_{m}\times Z_{m} + \gamma_m + \gamma_t + \varepsilon_{mt} , \qquad (6)$$

## 5.2. Predicción 1: efecto sobre la proporción de minería ilegal

Primero estudiamos cómo evoluciona la diferencia entre Colombia y Perú antes y después de la reforma (Figura 3) mediante un estudio de eventos (o diferencias en diferencias dinámicas). Como se mencionó antes, Colombia y Perú tenían niveles (y tendencias) similares de minería ilegal antes de la reforma, pero la minería ilegal es mayor en Colombia (en relación con Perú) después de la reforma. El porcentaje del área explotada que se explota ilegalmente disminuía de manera similar en ambos países antes de la reforma. Sin embargo, después de la reforma siguió disminuyendo en Perú, pero aumentó ligeramente en Colombia.

La Tabla 4 presenta los resultados de estimar la Ecuación (4). Como se predijo, la proporción del área total explotada que se explota ilegalmente aumentó 4.21 puntos porcentuales en Colombia con respecto a Perú después de la reforma (Columna 1). El efecto de la reforma es mayor cuando nos centramos en la fracción del área de nueva explotación que se explota ilegalmente (Columna 2 de la Tabla 4), porque esta medida excluye las minas existentes (que pueden ser menos sensibles a la reforma). Otra forma de confirmar nuestros resultados es estimar una regresión análoga con el área cubierta por títulos mineros como variable dependiente (Columna 3 de la Tabla 4). Esta medida no depende de nuestras predicciones del área explotada y se calcula con datos del gobierno. Encontramos una reducción del área cubierta por títulos mineros en Colombia con respecto a Perú después de la reforma. Como se mencionó antes, el gobierno colombiano no aceptó solicitudes de títulos mineros entre el 2 de febrero de 2011 y el 2 de julio de 2013, lo que podría explicar en parte la reducción del área cubierta por títulos mineros después de la reforma. La Figura A.7 muestra la evolución de los títulos mineros en ambos países antes y después de la reforma. La reducción relativa de los títulos mineros en Colombia persiste después de 2013, lo que sugiere que obedece a un aumento de la minería ilegal y no a la imposibilidad de obtener títulos. Además, si excluimos los años en que el gobierno no aceptó solicitudes de títulos mineros, los resultados son muy similares y sugieren que podemos estar subestimando el efecto de la reforma en la muestra completa (véase el Panel E de la Tabla A.6). Como la reforma a las regalías se aprobó a mediados de 2011, utilizamos dos especificaciones alternativas: una en la que definimos el inicio del tratamiento en 2012 (en vez de 2011) y otra en la que excluimos de la muestra los datos de 2011. Los resultados son robustos a ambas especificaciones y los efectos del tratamiento son cualitativamente similares (véase la Tabla A.6). Los resultados también son robustos a la ampliación de los datos (con algunos supuestos, véase la Sección 4.2) para incluir los años 2015 y 2016 (véase la Figura A.8).

Además de atender la preocupación de que no se aceptaban solicitudes de títulos en Colombia en el momento de la reforma, atendemos otros dos problemas. Primero, el cambio en las transferencias de regalías causado por la reforma puede alterar la capacidad de los gobiernos locales para hacer cumplir la ley. Sin embargo, como se mencionó antes, el gobierno central financia la policía local y el ejército nacional. Cuando controlamos por los cambios en el monto de las transferencias de regalías, el coeficiente es cualitativamente similar (véanse las Columnas 2-4 de la Tabla 5).

Segundo, como el modelo de aprendizaje automático que utilizamos para detectar la minería se entrenó únicamente con datos de Colombia, podría ser menos preciso al identificar minas en Perú. Aunque no tenemos datos para validar el desempeño entre países o a lo largo del tiempo, podemos evaluar si dentro de Colombia el efecto de la reforma es mayor en los municipios que se utilizaron para entrenar el modelo. Encontramos que el efecto de la reforma es menor en los municipios que se utilizaron para entrenar el modelo de aprendizaje automático (véase la Columna 5 de la Tabla 5). Por tanto, es poco probable que observemos más minería ilegal después de la reforma en Colombia debido a un sesgo inducido por los datos que utilizamos para entrenar el algoritmo de aprendizaje automático.

**Robustez**

En las Tablas A.7-A.8 presentamos pruebas de robustez adicionales de estos resultados. Primero evaluamos si nuestros resultados son robustos a la inclusión de otras covariables en la regresión. Como el conjunto de posibles controles es amplio, utilizamos un procedimiento de doble Lasso para seleccionar controles relevantes desde el punto de vista estadístico, sin elegirlos de manera ad hoc. El procedimiento Lasso es similar a una regresión por mínimos cuadrados ordinarios en la que se minimiza la suma de los residuos al cuadrado, pero también hay una penalización por el número de controles utilizados (James et al., 2014). Entre los controles posibles incluimos un índice de precios de distintos minerales, la población, los homicidios cometidos por grupos armados, los cuadrados y rezagos de estas variables y sus interacciones entre sí y con una tendencia lineal y una cuadrática. Utilizamos el programa de Stata que proporcionan Belloni et al. (2014) para implementar su procedimiento de doble Lasso (la Tabla A.7 del Apéndice presenta los resultados). El procedimiento selecciona, entre otros, el precio rezagado, lo que resulta intuitivo dado el tiempo que toma iniciar una explotación minera. El coeficiente de “Después x Colombia” es un 10% menor al incluir los controles óptimos, pero sigue siendo significativo al nivel de 1%.

En el modelo teórico, supusimos que el minero podría ponerse en regla si pagara el canon superficiario y las regalías. Sin embargo, no todas las minas ilegales pueden obtener un título minero. Por ejemplo, no se permite la minería dentro de un parque nacional y, por lo tanto, no deberían otorgarse títulos dentro de los límites de los parques. Así, esperamos que el aumento de la minería ilegal se concentre fuera de los parques nacionales, y eso es lo que encontramos (Tabla A.8, Columna 2). Los resultados con las probabilidades sin procesar de que haya minería en un píxel, en lugar de una variable dicotómica, son cualitativamente similares (Tabla A.8, Columna 3).

También estudiamos si hay efectos de derrame a través de la frontera (es decir, si la reforma a las regalías en Colombia afectó a las minas cercanas a la frontera en Perú). Para ello, estimamos un modelo de regresión que incluye una interacción con una variable dicotómica para los municipios situados a más de 1,000 km de la frontera (Tabla A.8, Columna 4). Como no podemos rechazar que el coeficiente de la interacción sea cero, interpretamos esto como evidencia de que los efectos de derrame no explican el resultado. También investigamos si los resultados son robustos al uso de un umbral distinto para las predicciones de aprendizaje automático (Tabla A.8, Columna 5). En particular, utilizamos el punto más cercano al ideal de predecir correctamente todas las minas (TPR del 100%) sin falsos positivos (FPR del 0%). Para nuestro modelo, es un umbral asociado con una TPR del 80% y una FPR del 20%. La magnitud del coeficiente estimado es casi el doble de la del coeficiente con el umbral óptimo. Este aumento se debe a que con el nuevo umbral la diferencia entre la TPR y la FPR es casi el doble de la que se obtiene con nuestro umbral óptimo conservador.[^43]

Por último, ponderar las observaciones por la fracción del área del municipio que se analiza no cambia la naturaleza de los resultados (Tabla A.8, Columna 7). En resumen, la naturaleza cualitativa del resultado es robusta a diferentes especificaciones (Tabla A.8).

Hasta ahora hemos examinado el margen extensivo de la evasión. Sin embargo, también puede haber evasión en el margen intensivo si las minas legales subreportan al gobierno central la cantidad producida. Estimamos la Ecuación (4) con la producción reportada por unidad de área como variable dependiente (véase la Tabla 6). No hay un efecto positivo (aumento de la cantidad reportada) significativo para ningún mineral (el valor p es 74% en el caso del oro). Al mismo tiempo, hay un efecto del tratamiento negativo (reducción de la cantidad reportada) y significativo para la plata (valor p de 0.05) y un efecto negativo pero no significativo para el carbón (valor p de 0.11). Por tanto, hay cierta evidencia débil de un aumento del subreporte. La ausencia de un efecto mayor en el margen intensivo podría explicarse por la dificultad de vigilar la cantidad extraída en comparación con el área explotada. Es probable que la autoridad local y el minero negocien sobre el área de la mina, que es lo que la autoridad puede observar. Aunque la magnitud del coeficiente para la plata es grande en relación con la media, suponemos de manera conservadora que no hay un aumento del subreporte al calcular el valor monetario del aumento de la evasión con la reforma.

## 5.3. Predicción 2: efecto de la reforma por mineral y tasa de regalías

La Tabla 7 presenta los resultados de estimar la Ecuación (5), es decir, los efectos diferenciales de la reforma por mineral. La Columna 1 confirma la Predicción 2: para un mineral con una tasa de regalías un punto porcentual más alta, hubo un aumento adicional de 1.18 puntos porcentuales en el área explotada ilegalmente. Como la reforma a las regalías se aprobó a mediados de 2011, utilizamos dos especificaciones alternativas: una en la que definimos el inicio del tratamiento en 2012 (en vez de 2011) y otra en la que excluimos de la muestra los datos de 2011. Los resultados son robustos a ambas especificaciones y los efectos del tratamiento son cualitativamente similares (véase la Tabla A.9).[^44] Los resultados también son robustos a la ampliación de los datos (con algunos supuestos, véase la Sección 4.2) para incluir 2015 y 2016 (véase la Figura A.9).

Los resultados de las Tablas 4 y 7 son difíciles de comparar. Además de formular supuestos sobre la validez externa e imponer una relación lineal con la dosis, habría que suponer que los resultados de la Tabla 7 —que estima el efecto de distintas tasas de regalías después de la reforma— se aplican a Perú, incluso en ausencia de una reforma a las regalías allí. Sin embargo, ambas estrategias de identificación se respaldan mutuamente en cuanto a las predicciones del modelo.

También estudiamos la evolución de la minería ilegal por mineral (Figura 4b) mediante un estudio de eventos (o diferencias en diferencias dinámicas). Como se mencionó antes, la tendencia de la minería ilegal en las zonas auríferas es paralela a la de las zonas carboníferas antes de la reforma, pero diverge inmediatamente después de la reforma. Probamos otras medidas de minería ilegal análogas a las que utilizamos en las diferencias en diferencias entre Colombia y Perú. La Columna 2 de la Tabla 7 presenta los resultados con el área de nueva explotación y la Columna 3 con el área en kilómetros cuadrados cubierta por un título minero. Los resultados para el área de nueva explotación concuerdan con los resultados principales, lo que sugiere un aumento después de la aprobación de la reforma. Sin embargo, no observamos ninguna diferencia en el área cubierta por títulos mineros.

**Robustez**

La Tabla 8 presenta ejercicios de robustez similares a los de la subsección 5.2. El coeficiente es similar y estadísticamente significativo al excluir los parques nacionales (Columna 2), utilizar la probabilidad continua de que haya minería en un píxel (Columna 3) o incluir ponderadores (Columna 6). Sin embargo, al cambiar el umbral para determinar si hay minería en un píxel (Columna 4) o ajustar las predicciones para tener en cuenta los falsos positivos (Columna 5), los resultados no difieren estadísticamente de cero. Esto puede explicarse porque el área con potencial minero es pequeña y, por tanto, los falsos positivos tienen mayor incidencia en los cálculos. Por último, en la Tabla A.10 presentamos la robustez de los resultados a la inclusión de otros minerales en la regresión. Recordemos que nuestra estimación preferida solo utiliza minas de oro y carbón, los dos minerales que más se extraen según el censo minero (Tabla A.5). Los resultados son robustos a la inclusión de platino y magnesio.[^45]

## 5.4. Predicción 3: efecto de la reforma en municipios con menor supervisión nacional

El marco teórico predice un efecto mayor de la reforma en los municipios con una baja probabilidad de que el gobierno central detecte las minas ilegales de forma independiente. Los municipios con una baja probabilidad de detección son aquellos con una presencia institucional débil, medida como el número de instituciones del gobierno central (por ejemplo, oficina de recaudo de impuestos o notaría) per cápita (Acevedo y Bornacelly, 2014). Como se predijo, el aumento de la minería ilegal es mayor en las zonas con presencia institucional débil, casi un 80% mayor ($(3.46+2.74)/3.46$) (véase la Tabla 5, Columna 6).

## 5.5. Predicción 4: efecto de la reforma en municipios con grupos armados ilegales

Esperamos un menor efecto de la reforma en municipios con grupos armados ilegales porque la autoridad local tiene poco o ningún poder de negociación. Medimos la presencia con una variable dicotómica que indica si en el municipio se reportó algún homicidio cometido por un grupo armado ilegal (Acevedo y Bornacelly, 2014). Aunque esta medida del control que ejercen los grupos armados ilegales es imperfecta, es una variable proxy objetiva y medible.[^46] El efecto es menor, aunque no es estadísticamente significativo (Tabla 5, Columna 7). Una explicación alternativa sería que la Policía Nacional ha concentrado sus esfuerzos contra la minería ilegal en zonas donde los grupos armados ilegales obtienen financiación de esta actividad.[^47]

## 5.6. Dólares perdidos por evasión después de la reforma

Después de evaluar las cuatro predicciones, estimamos en tres pasos los dólares perdidos por evasión con la reforma. Primero, convertimos nuestro coeficiente del efecto de la reforma en área explotada ilegalmente. Luego calculamos los dólares perdidos en regalías y, por último, los dólares perdidos en canon superficiario. El coeficiente de “$\textit{Después} \times \alpha$” es 1.18 (Columna 1, Tabla 7). Al multiplicar este coeficiente por el área explotada y por $\alpha_i$ de cada mineral, obtenemos el aumento del área explotada ilegalmente debido a la reforma. Luego estimamos la cantidad de mineral extraído por hectárea a partir del Censo Minero de 2010 de Colombia. Al multiplicar esta cantidad por la tasa de regalías y el precio de cada mineral, obtenemos el recaudo perdido en regalías. Para el oro, son 212 millones de USD al año y para el carbón, 6 millones de USD al año. Por tanto, después de la reforma se pierden al menos 218 millones de USD de recaudo de regalías al año. En comparación con las regalías mineras distribuidas —594 millones de USD en 2015—, esto equivale a $37$ centavos por dólar redistribuido. Véase la Tabla 9 para más detalles.

## 5.7. La proporción óptima de los impuestos que corresponde al municipio

Motivamos el artículo con el problema de una distribución justa de los recursos y la transferencia del recaudo tributario de las zonas ricas a las marginadas. El problema del gobierno central es distribuir un dólar de posible recaudo tributario entre los municipios que generan el recaudo y los demás municipios. Una mayor proporción asignada a los municipios mineros lleva a una menor evasión y a más recursos por distribuir (según nuestros resultados). Sin embargo, el gobierno central podría preferir asignar recursos a los municipios no mineros porque son más pobres o porque el gasto en el municipio no minero podría ser más eficiente. A partir del aumento de la proporción del área explotada ilegalmente con la reforma, hacemos un intento aproximado de calcular la proporción óptima de los impuestos que debería distribuirse al municipio que genera el recaudo.

Supongamos que el gasto es más eficiente en los municipios mineros o que se prefiere gastar allí. En ese caso, lo óptimo es asignar todos los impuestos mineros a los municipios mineros, pues así se minimiza la evasión y, en esos municipios, el gasto es más eficiente o goza de mayor preferencia. Sin embargo, Gallego et al. (2020) muestran que no hay efectos diferenciales por dólar gastado en municipios mineros y no mineros de Colombia. Como el gasto no es más eficiente en los municipios no mineros, el gobierno debe preferir gastar allí el recaudo tributario. Estimamos que el gobierno tendría que asignar al gasto en municipios no mineros el triple del valor que asigna al gasto en municipios mineros para que la reducción del recaudo tributario con la reforma fuera óptima.[^48] Esa relación de tres a uno parece alta, por lo que los municipios mineros deberían recibir una mayor proporción. De hecho, en diciembre de 2019 una nueva ley aumentó la proporción de las regalías que corresponde a los municipios mineros en Colombia (La Republica, 2019).

# 6. Conclusiones 

En este artículo estudiamos una reforma en Colombia que redujo la proporción del recaudo tributario que se asigna a los municipios mineros. La reforma redujo drásticamente los ingresos que reciben los gobiernos locales de la minería legal en su territorio y, en consecuencia, sus incentivos para reportar la minería ilegal. Estudiar la evasión tributaria y las actividades ilegales es difícil porque, casi por definición, estas actividades son difíciles de observar y los datos suelen ser escasos y poco confiables. Superamos este obstáculo al aplicar algoritmos de aprendizaje automático a datos satelitales para medir la minería ilegal a lo largo del tiempo.

Como proporción del área total explotada, la minería ilegal aumentó en Colombia 4.21 puntos porcentuales después de la reforma con respecto al cambio observado en Perú. Al comparar minerales, encontramos que, por cada punto porcentual de la tasa de regalías, hubo un aumento de 1.18 puntos porcentuales en la minería ilegal después de la reforma. Por tanto, por cada dólar de regalías que se redistribuye al gobierno central (en lugar de a los gobiernos locales), se pierden alrededor de 37 centavos por evasión. El aumento de la minería ilegal ilustra las dificultades de redistribuir recursos. Dada la tendencia hacia la descentralización del gasto (OECD, 2018), nuestros resultados señalan la importancia de vincular el recaudo tributario y el gasto. En resumen, existe una disyuntiva entre eficiencia y equidad. Aunque las consideraciones de equidad pueden impulsar el gasto en determinados lugares (por ejemplo, zonas marginadas), esto puede dar lugar a un menor recaudo a medida que las autoridades locales se vuelven más laxas con la evasión.

Nuestros resultados también muestran que vigilar la actividad ilegal mediante sensores remotos y aprendizaje automático es prometedor. De hecho, muchos países han comenzado a hacerlo. Por ejemplo, India anunció una política en este sentido y hay esfuerzos en curso en Colombia y Perú.[^49] Sin embargo, los mineros ilegales podrían responder recurriendo a la minería subterránea o camuflando sus minas, lo que haría más difícil la vigilancia. En ese caso, alinear los incentivos de los burócratas locales es aún más importante.

# Referencias

Acevedo, K. M. y Bornacelly, I. D. (2014, julio). *Panel municipal del CEDE* (Documentos CEDE n.º 012223). Universidad de los Andes-CEDE. Recuperado de <https://ideas.repec.org/p/col/000089/012223.html>

Agencia Nacional de Mineria. (2013). *Exploring opportunities: the answer is Colombia.* Recuperado de <http://www.anm.gov.co/sites/default/files/Documentos/exploringopportunities.pdf>

Asner, G. P., Llactayo, W., Tupayachi, R. y Luna, E. R. (2013). Elevated rates of gold mining in the amazon revealed through high-resolution monitoring. *Proceedings of the National Academy of Sciences, 110*(46), 18454-18459.

Athey, S. e Imbens, G. (2016). Recursive partitioning for heterogeneous causal effects. *Proceedings of the National Academy of Sciences, 113*(27), 7353–7360.

Banerjee, A. y Hanna, R. (2012, junio). Corruption. En S. Mullainathan, R. Gibbons y J. Roberts (Eds.), *The Handbook of Organizational Economics.* Princeton University Press.

Baptiste, B., Pinedo-Vasquez, M., Gutierrez-Velez, V. H., Andrade, G. I., Vieira, P., Estupiñán-Suárez, L. M., … Lee, T. M. (2017). Greening peace in colombia. *Nature Ecology & Evolution, 1*(4), 1–3.

Belloni, A., Chernozhukov, V. y Hansen, C. (2014). High-dimensional methods and inference on structural and treatment effects. *Journal of Economic Perspectives, 28*(2), 29-50.

Brollo, F., Nannicini, T., Perotti, R. y Tabellini, G. (2013). The political resource curse. *The American Economic Review, 103*(5), 1759–1796.

Burgess, R., Hansen, M., Olken, B. A., Potapov, P. y Sieber, S. (2012). The political economy of deforestation in the tropics. *The Quarterly Journal of Economics, 127*(4), 1707–1754.

Cai, H. y Treisman, D. (2004). State corroding federalism. *Journal of Public Economics, 88*(3), 819–843.

Cullen, J. B., Turner, N. y Washington, E. L. (en prensa). Political alignment, attitudes toward government and tax evasion. *American Economic Journal: Economic Policy*.

Departamento Nacional de Planeación. (2007). *Actualización de la cartilla “Las Regalías en Colombia”.*

Echeverry, J. C., Alonso, G. y García, A. (2011). *Por qué es necesaria la creación de un sistema general de regalías.* (Nota Fiscal n.º 2). Ministerio de Hacienda y Crédito Público. Recuperado de <https://ideas.repec.org/p/col/000089/012223.html>

El Espectador. (2017). *Ofensiva de la fiscalía contra la minería ilegal de oro.* Recuperado de <https://www.elespectador.com/noticias/judicial/ofensiva-de-la-fiscalia-contra-la-mineria-ilegal-de-oro-articulo-685872>

Etter, A. (2006). *Ecosistemas generales de Colombia.* (Descargado de http://capacitacion.siac.ideam.gov.co/SIAC/home/Catalogo_mapas.html)

Faber, B. y Gaubert, C. (2019, junio). Tourism and economic development: Evidence from Mexico’s coastline. *American Economic Review, 109*(6), 2245-93.

Falkinger, J. et al.  (1988). Tax evasion and equity: a theoretical analysis. *Public Finance Finances publiques, 43*(3), 388–395.

Fedesarrollo. (2014). *Mineria y medio ambiente en Colombia.*

Fisman, R. y Wei, S.-J. (2004). Tax rates and tax evasion: Evidence from “missing imports” in China. *Journal of Political Economy, 112*(2), 471-500.

Fletcher, R. y Saavedra, S. (2019). *Job migration in a rivalry setting.* (mimeo)

Foster, A., Gutierrez, E. y Kumar, N. (2009). Voluntary compliance, pollution levels, and infant mortality in Mexico. *American Economic Review, 99*(2), 191-97.

Gadenne, L. (2017). Tax me, but spend wisely? sources of public finance and government accountability. *American Economic Journal: Applied Economics, 9*(1), 274–314.

Gadenne, L. y Singhal, M. (2014). Decentralization in developing economies. *Annual Review of Economics, 6*(1), 581-604.

Gallego, J., Maldonado, S. y Trujillo, L. (2020). From curse to blessing? institutional reform and resource booms in Colombia. *Journal of Economic Behavior & Organization, 178*, 174-193.

Giraldo, J. (2013). *El gobierno del oro en el Bajo Cauca, una lectura weberiana sobre la explotación aurífera aluvial no legal.* (Economía Criminal y Poder Político, Medellín: Universidad EAFIT)

Guiteras, R., Jina, A. y Mobarak, A. M. (2015, mayo). Satellites, self-reports, and submersion: Exposure to floods in Bangladesh. *American Economic Review, 105*(5), 232-36.

Hansen, M. C., Potapov, P. V., Moore, R., Hancher, M., Turubanova, S. A., Tyukavina, A., … Townshend, J. R. G. (2013). High-resolution global maps of 21st-century forest cover change. *Science, 342*(6160), 850–853.

Henderson, J. V., Storeygard, A. y Weil, D. N. (2012, abril). Measuring economic growth from outer space. *American Economic Review, 102*(2), 994-1028.

Hoffman, V., Jakiela, P., Kremer, M. y Sheely, R. (2017). *There is no place like home: Theory and evidence on decentralization and politician preferences.* Inédito.

Idrobo, N., Mejia, D. y Tribin, A. (2014). Illegal gold mining and violence in Colombia. *Peace Economics, Peace Science and Public Policy, 20*, 83-111.

James, G., Witten, D., Hastie, T. y Tibshirani, R. (2014). *An introduction to statistical learning with applications in R.* (Springer)

Jayachandran, S. (2009). Air quality and early-life mortality evidence from Indonesia’s wildfires. *Journal of Human Resources, 44*(4), 916–954.

Jensen, J. (2007). *Remote sensing of the environment: an earth resource perspective*. Pearson Prentice Hall.

Khan, A. Q., Khwaja, A. I. y Olken, B. A. (2015). Tax farming redux: Experimental evidence on performance pay for tax collectors. *The Quarterly Journal of Economics, 131*(1), 219–271.

La Republica. (2019). *Reform al sistema de regalias.* Recuperado de <https://www.larepublica.co/analisis/anif-2941063/reforma-al-sistema-general-de-regalias-acto-legislativo-no-05-de-2019-2958694?>

Lipscomb, M. y Mobarak, A. M. (2016). Decentralization and pollution spillovers: evidence from the re-drawing of county borders in Brazil. *The Review of Economic Studies, 84*(1), 464–502.

Martinez, L. R. (2019). Sources of revenue and government performance: Evidence from Colombia. *Disponible en SSRN 3273001*.

Massé, F. y Billon, P. L. (2018). Gold mining in colombia, post-war crime and the peace agreement with the farc. *Third World Thematics: A TWQ Journal, 3*(1), 116-134. Recuperado de <https://doi.org/10.1080/23802014.2017.1362322>

Ministerio de Minas y Energia. (1995). *Decreto 1747 de 1995.*

Ministerio de Minas y Energia. (2003). *Glosario tecnico minero.*

Ministerio de Minas y Energia. (2011). *Resolución no. 180099 del 02 de febrero de 2011.*

Ministerio de Minas y Energia. (2016). *Política minera de Colombia.*

OECD. (2018). *Fiscal decentralisation and inclusive growth* (K. Junghun y S. Dougherty, Eds.). OECD Fiscal Federalism Studies.

OECD. (2019a). *Asymmetric decentralisation: Policy implications in colombia* (A. Moisio, Ed.). OECD Multi-Level Governance Studies.

OECD. (2019b). *Making decentralisation work: A handbook for policy-makers* (I. C. Dorothée Allain-Dupré y A. Moisio, Eds.). OECD Multi-Level Governance Studies.

Oshri, B., Hu, A., Adelson, P., Chen, X., Dupas, P., Weinstein, J., … Ermon, S. (2018). Infrastructure quality assessment in Africa using satellite imagery and deep learning. *Proceedings of the 24th ACM SIGKDD International Conference on Knowledge Discovery & Data Mining*, 616–625.

Pardo, A. (2013). *Vacíos que motivan la corrupción minera siguen vigentes.* Recuperado de <https://www.razonpublica.com/index.php/econom-y-sociedad-temas-29/7164-vacios-que-motivan-la-corrupcion-minera-siguen-vigentes.html>

Rambachan, A. y Roth, J. (2020). *An honest approach to parallel trends.* (mimeo)

Rettberg, A. y Ortiz-Riomalo, J. F. (2016). Golden opportunity, or a new twist on the resource–conflict relationship: Links between the drug trade and illegal gold mining in colombia. *World Development, 84*, 82–96.

Romero, M. y Saavedra, S. (2015). *The effect of gold mining on the health of newborns.*

Sánchez de la Sierra, R. (2020). On the origins of the state: Stationary bandits and taxation in eastern congo. *Journal of Political Economy, 128*(1), 32-74.

Semana, R. (2013). Oro y crimen. *Edición del 1 de abril de 2013*.

Shapiro, J. y van den Eynde, O. (en prensa). Fiscal incentives for conflict: Evidence from India’s red corridor. *Review of Economics and Statistics*.

Slemrod, J. (2019, diciembre). Tax compliance and enforcement. *Journal of Economic Literature, 57*(4), 904-54.

Slemrod, J. y Weber, C. (2012). Evidence of the invisible: toward a credibility revolution in the empirical analysis of tax evasion and the informal economy. *International Tax and Public Finance, 19*(1), 25–53.

Slemrod, J. y Yitzhaki, S. (2002). Tax avoidance, evasion, and administration. En *Handbook of public economics* (Vol. 3, pp. 1423–1470). Elsevier.

Solarte, L. (2017). *Redes de minería ilegal en el Cauca y revocatoria.* Recuperado de <https://www.las2orillas.co/redes-mineria-ilegal-cauca-revocatoria/>

Swenson, J. J., Carter, C. E., Domec, J.-C. y Delgado, C. I. (2011, 04). Gold mining in the Peruvian Amazon: Global prices, deforestation, and mercury imports. *PLoS ONE, 6*(4), e18875.

The Global Initiative Against Transnational Organized Crime. (2016). *Organized crime and illegally mined gold in Latin America.*

Unidad de Planeación Minero Energética. (2014). *Indicadores de minería en Colombia, 2014.*

UNODC, U. N. O. o. D. C. (2016). *Colombia: Explotación de oro de aluvión. evidencias a partir de percepción remota.*

World Bank. (2017). *Total natural resources rents (% of gdp).* (datos obtenidos de World Development Indicators, <https://data.worldbank.org/indicator/NY.GDP.TOTL.RT.ZS?locations=XM>)

Zhuravskaya, E. V. (2000). Incentives to provide local public goods: fiscal federalism, Russian style. *Journal of Public Economics, 76*(3), 337 - 368. Recuperado de <http://www.sciencedirect.com/science/article/pii/S0047272799000900> <https://doi.org/10.1016/S0047-2727(99)00090-0>

**Figura 1: Proporción de las regalías que corresponde al municipio y minería ilegal**

[Imagen: véase el PDF.]

*Notas:* El gráfico muestra la relación entre la proporción de regalías que se asigna al municipio y la minería ilegal. El eje x representa la proporción de regalías que se asigna al municipio, $\beta$ en el marco teórico de la Sección 3. Un punto más a la derecha indica un mayor $\beta$. El eje y representa el porcentaje del área explotada que se explota ilegalmente: un punto más alto representa una mayor proporción de minería ilegal. La línea roja continua representa el caso de probabilidad de detección constante $Pr(\cdot)$ y sanción constante $\Theta(\cdot)$ en la Ecuación (1), independientemente del tamaño de la mina. Los puntos verdes representan el caso de una probabilidad de detección creciente para minas más grandes. La línea azul discontinua presenta el caso de sanción y probabilidad de detección crecientes para minas más grandes. Las minas más grandes son más fáciles de observar y, dado que la legislación colombiana permite decomisar o destruir la maquinaria, la sanción es mayor para las minas más grandes. Por consiguiente, la línea azul discontinua representa nuestros supuestos de referencia. Palabras en inglés en la imagen: “Percentage illegal area” (porcentaje de área ilegal), “Share royalties for local municiaplity” (proporción de las regalías que corresponde al municipio), “Constant Pr()” (probabilidad de detección constante), “Increasing Pr()” (probabilidad de detección creciente), “Pen()” (sanción).

**Figura 2: Imagen de la huella de una mina**

[Imagen: véase el PDF. Palabras sobre la imagen: Mina, Río, Vegetación.]

*Notas:* Ejemplo de una mina que buscamos detectar con el algoritmo de aprendizaje automático. La parte blanca de la imagen es la huella de la mina, en contraste con el río (marrón) y la vegetación (verde). Fuente: Digital Globe-Google Maps.

**Figura 3: Tendencias paralelas entre Colombia y Perú**

*(a) Datos sin procesar*

[Imagen: véase el PDF.]

*(b) Estudio de eventos*

[Imagen: véase el PDF.]

*Notas:* Ambos paneles utilizan datos de municipio-año de 2004 a 2014 para Colombia y Perú. La Figura 3a muestra la evolución del porcentaje promedio del área explotada que se explota ilegalmente en cada país de 2004 a 2014. Las estimaciones de la Figura 3b provienen de una regresión de estudio de eventos para el porcentaje del área explotada que se explota ilegalmente. El eje x representa el tiempo en años y el eje y, el coeficiente de la variable indicadora de Colombia interactuada con el año correspondiente. Se grafican las estimaciones puntuales y los intervalos de confianza del 95%. El año base es 2010. La caída del coeficiente de 2012 se debe a nuestro supuesto conservador de definir las áreas de minería ilegal en 2012 y 2013 (mientras el sistema de títulos estuvo fuera de servicio) como las áreas de minería que quedaban fuera de los títulos legales al final de 2014, 18 meses después de que el sistema volvió a funcionar. Véase la Figura A.10 para una versión de este gráfico sin dicho supuesto, es decir, con los títulos vigentes en cada año. Palabras en inglés en las imágenes: “% of mined area mined illegaly” (porcentaje del área explotada que se explota ilegalmente), “Year” y “Years” (año, años), “Coefficient” (coeficiente).

**Figura 4: Tendencias paralelas entre el oro y el carbón**

*(a) Datos sin procesar*

[Imagen: véase el PDF.]

*(b) Estudio de eventos para la regresión por minerales*

[Imagen: véase el PDF.]

*Notas:* Ambos paneles utilizan datos de municipio-mineral-año de 2004 a 2014 para los municipios colombianos. La Figura 4a muestra la evolución del porcentaje promedio del área explotada que se explota ilegalmente entre municipios para la minería de oro y carbón en cada año. Las estimaciones de la Figura 4b provienen de una regresión de estudio de eventos para el porcentaje del área explotada que se explota ilegalmente por mineral. El eje x representa el tiempo en años y el eje y, el coeficiente de la tasa de regalías interactuada con el año correspondiente. El año base es 2010. Se grafican las estimaciones puntuales y los intervalos de confianza del 95%. Palabras en inglés en las imágenes: “% of mined area mined illegaly” (porcentaje del área explotada que se explota ilegalmente), “Year” y “Years” (año, años), “Coefficient” (coeficiente), “Gold” (oro), “Coal” (carbón).

**Tabla 1: Estadísticas descriptivas de los municipios incluidos en el análisis**

|  | (1) | (2) | (3) | (4) | (5) | (6) |
|---|---|---|---|---|---|---|
|  | Media | Mediana | Desv. est. | Mín. | Máx. | N |
| **Panel A: cambio presupuestal de los municipios colombianos después de la reforma** |  |  |  |  |  |  |
| % de cambio presupuestal | 4.11 | 7.51 | 11.66 | -62.5 | 52.3 | 927 |
| % de pérdida presupuestal si hubo pérdida | -16.91 | -12.52 | 15.02 | -62.5 | -0.0 | 150 |
| % de ganancia presupuestal si hubo ganancia | 8.17 | 8.24 | 4.13 | 0.0 | 52.3 | 777 |
| **Panel B: características de los municipios mineros colombianos** |  |  |  |  |  |  |
| Población | 23,471.53 | 12,796.00 | 36,282.56 | 861.0 | 377,693.0 | 927 |
| Área (km2) | 641.72 | 269.28 | 1,328.02 | 15.4 | 17,266.0 | 927 |
| Área de títulos mineros (km2) | 11.60 | 0.76 | 54.84 | 0.0 | 1,295.4 | 927 |
| **Panel C: características de los municipios peruanos** |  |  |  |  |  |  |
| Población | 14,864.54 | 4,442.00 | 44,595.66 | 191.0 | 860,107 | 1,787 |
| Área (km2) | 627.27 | 207.44 | 1,624.63 | 1.9 | 22,184 | 1,806 |
| Área de títulos mineros (km2) | 20.21 | 0.81 | 71.11 | 0.0 | 2,020 | 1,806 |
| **Panel D: datos de entrenamiento para el aprendizaje automático** |  |  |  |  |  |  |
| En el Censo Minero de 2010 | 0.55 | 1.00 | 0.50 | 0.0 | 1.0 | 927 |
| % de área ilegal (censo) | 36.49 | 8.84 | 42.34 | 0.0 | 100.0 | 505 |
| % de minas a cielo abierto (censo) | 78.19 | 100.00 | 35.09 | 0.0 | 100.0 | 505 |
| % de área ilegal \| a cielo abierto (censo) | 40.09 | 13.39 | 43.73 | 0.0 | 100.0 | 472 |
| % de área ilegal (UNODC) | 80.79 | 94.79 | 23.32 | 0.0 | 100.0 | 913 |
| % de área ilegal (UNODC) \| censados | 80.29 | 92.02 | 22.74 | 0.3 | 100.0 | 500 |

*Notas:* En los Paneles A, B y D, una observación es un municipio colombiano. Aunque hay 1,122 municipios en Colombia, incluimos solo los que tienen minerales en el subsuelo: 927 municipios. En el Panel A, el % de cambio presupuestal se refiere al cambio en las regalías recibidas por el municipio en 2013-2014 en comparación con 2010-2011, como porcentaje del presupuesto del municipio en 2010-2011. Las dos filas siguientes separan los municipios con cambio negativo (“pérdida”) y con cambio positivo (“ganancia”). En el Panel B, la población proviene del Censo de Población de 2005; el área de títulos mineros se calculó con datos de la Agencia Nacional de Minería. En el Panel D, las filas relacionadas con el censo solo tienen información de los municipios cubiertos por el Censo Minero de 2010. UNODC (Oficina de las Naciones Unidas contra la Droga y el Delito) se refiere al mapa de minas ilegales de oro elaborado por esta entidad con validación manual. Fuente: datos del panel del CEDE, Censo Minero de 2010 y UNODC. En el Panel C, una observación es un municipio peruano. Hay 1,787 municipios. Los datos de población son de 2004. Fuente: Instituto Nacional de Estadística e Informática (INEI) del Perú.

**Tabla 2: Matriz de confusión del modelo de detección de minería**

|  | Sin minería | Con minería |
|---|---|---|
| Predicho sin minería | 131,747 | 2,972 |
| Predicho con minería | 382 | 1,428 |

*Notas:* La matriz de confusión presenta la exactitud del modelo de predicción al usar el umbral óptimo para clasificar los píxeles según la presencia de minería. Las columnas muestran si los píxeles realmente tienen minería según los datos de entrenamiento, mientras que las filas muestran lo que predice el modelo. La tasa de precisión es del 79%, es decir, de los píxeles en los que el modelo predice que hay minería (fila “Predicho con minería”), el 79% realmente la tiene.

**Tabla 3: Estadísticas descriptivas del panel de minería ilegal**

**Panel A: extracción de minerales en Colombia**

| % del área explotada que se explota ilegalmente | Carbón | Oro | Diferencia |
|---|---|---|---|
| Antes de la reforma | 85.07 | 88.67 | 3.6*** |
|  | (26.75) | (24.75) | (.66) |
| Después de la reforma | 79.88 | 83.95 | 4.07*** |
|  | (27.85) | (26.21) | (.8) |
| Diferencia | -5.2*** | -4.73*** | .47 |
|  | (.82) | (.64) | (1.03) |

**Panel B: toda la minería en Colombia y Perú**

| % del área explotada que se explota ilegalmente | Perú | Colombia | Diferencia |
|---|---|---|---|
| Antes de la reforma | 88.66 | 88.5 | -.16 |
|  | (20.56) | (23.4) | (.36) |
| Después de la reforma | 78.02 | 82.33 | 4.31*** |
|  | (26.94) | (25.55) | (.55) |
| Diferencia | -10.64*** | -6.17*** | 4.47*** |
|  | (.36) | (.53) | (.63) |

*Notas:* La tabla presenta las estadísticas descriptivas del panel de minería ilegal que construimos con el modelo de aprendizaje automático. El Panel A presenta el porcentaje promedio del área explotada del municipio que se explota ilegalmente, por mineral para Colombia. Las columnas presentan los resultados para el oro y el carbón y las filas los presentan para los años anteriores a la reforma (2004-2010) y posteriores a la reforma (2011-2014). Las estimaciones de UNODC (2016) para Colombia y nuestras estimaciones del “% del área explotada que se explota ilegalmente” son superiores a las estimaciones del censo que presenta la Tabla 1. Probablemente algunas minas ilegales se negaron a responder el censo o subreportaron su área de explotación. El Panel B presenta el porcentaje promedio de toda el área explotada del municipio que se explota ilegalmente para Colombia y Perú. Las columnas presentan los resultados por país y las filas los presentan para los años anteriores y posteriores a la reforma. Fuente: autores.

**Tabla 4: Efecto de la reforma sobre la minería ilegal**

| Variable dependiente: | % del área explotada que se explota ilegalmente |  | Área de títulos mineros ($km^2$) |
|---|---|---|---|
|  | Acumulada | Nueva | Acumulada |
|  | (1) | (2) | (3) |
| Después x Colombia | 4.21*** | 5.12*** | -11.8*** |
|  | (0.60) | (0.67) | (2.80) |
| Núm. de obs. | 26,323 | 10,679 | 26,323 |
| Municipios colombianos | 904 | 741 | 904 |
| Municipios peruanos | 1797 | 714 | 1797 |
| Media de la var. dep. | 85.1 | 88.1 | 46.7 |
| $R^2$ | 0.73 | 0.73 | 0.87 |
| $R^2$ intragrupo | 0.0058 | 0.012 | 0.0038 |

*Notas:* Coeficientes estimados mediante la Ecuación (4) con distintas variables dependientes. Las estimaciones utilizan datos de municipio-año de 2004 a 2014 para Colombia y Perú. En la primera columna, la variable dependiente es el porcentaje del área explotada acumulada que se explota ilegalmente en el municipio. Por lo tanto, la Columna 1 solo incluye municipios donde se detectó minería. En la Columna 2, calculamos este porcentaje únicamente en el área de nueva explotación de ese año. El número de observaciones es menor porque la estimación requiere una imagen sin nubes en años consecutivos; además, no podemos utilizar las observaciones de 2004 porque no tenemos imágenes satelitales del año anterior. En la última columna, la variable dependiente es el área total de los títulos mineros, medida en kilómetros cuadrados. Todas las regresiones incluyen efectos fijos de municipio y de tiempo. Los errores estándar, agrupados por municipio, aparecen entre paréntesis. \* p \< 0.10, \*\* p \< 0.05, \*\*\* p \< 0.01

**Tabla 5: Efectos heterogéneos de la reforma**

| Variable dependiente: | % del área explotada que se explota ilegalmente |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|
|  | (1) | (2) | (3) | (4) | (5) | (6) | (7) |
| Después x Colombia | 4.13*** | 3.89*** | 4.38*** | 4.25*** | 6.06*** | 3.46*** | 4.55*** |
|  | (0.60) | (0.66) | (0.57) | (1.04) | (0.76) | (0.68) | (0.70) |
| Después X Col X Perdedor |  | 1.37 |  |  |  |  |  |
|  |  | (0.98) |  |  |  |  |  |
| Después X Col X % de pérdida presupuestal |  |  | 0.071*** |  |  |  |  |
|  |  |  | (0.025) |  |  |  |  |
| Después X Col X % de pérdida presupuestal si hubo pérdida |  |  |  | 0.077** |  |  |  |
|  |  |  |  | (0.034) |  |  |  |
| Después X Col X % de ganancia presupuestal si hubo ganancia |  |  |  | -0.054 |  |  |  |
|  |  |  |  | (0.12) |  |  |  |
| Después X Col X Censado |  |  |  |  | -3.36*** |  |  |
|  |  |  |  |  | (0.93) |  |  |
| Después X Col X Instituciones débiles |  |  |  |  |  | 2.74*** |  |
|  |  |  |  |  |  | (0.96) |  |
| Después X Col X Grupos armados |  |  |  |  |  |  | -1.05 |
|  |  |  |  |  |  |  | (0.97) |
| Núm. de obs. | 25,982 | 25,982 | 25,982 | 25,982 | 25,982 | 25,982 | 25,982 |
| Municipios colombianos | 867 | 867 | 867 | 867 | 867 | 867 | 867 |
| Municipios peruanos | 1797 | 1797 | 1797 | 1797 | 1797 | 1797 | 1797 |
| Media de la var. dep. | 85.1 | 85.1 | 85.1 | 85.1 | 85.1 | 85.1 | 85.1 |
| $R^2$ | 0.73 | 0.73 | 0.73 | 0.73 | 0.73 | 0.73 | 0.73 |
| $R^2$ intragrupo | 0.0055 | 0.0057 | 0.0059 | 0.0059 | 0.0069 | 0.0062 | 0.0057 |

*Notas:* Las cifras de la tabla son los coeficientes estimados de la Ecuación (4) con la heterogeneidad añadida en cada caso. Las estimaciones utilizan datos de municipio-año de 2004 a 2014 para Colombia y Perú. Todas las regresiones incluyen efectos fijos de municipio y de año. La Columna 1 repite la especificación de la Columna 1 de la Tabla 4, pero restringida para que todas las columnas tengan el mismo número de observaciones. El % de pérdida presupuestal se refiere al cambio negativo en las regalías recibidas por el municipio en 2013-2014 en comparación con 2010-2011, como porcentaje del presupuesto del municipio en 2010-2011. Si el municipio tiene más regalías, la pérdida es negativa. “Perdedor” es una variable dicotómica que indica si el municipio recibe menos transferencias de regalías después de la reforma. La Columna 4 separa los municipios con cambio negativo (“pérdida”) y con cambio positivo (“ganancia”). “Censado” es una variable dicotómica que indica si el municipio fue parte del Censo Minero de 2010. “Instituciones débiles” es una variable dicotómica que toma el valor de 1 si el municipio tiene un número de instituciones (por ejemplo, oficina de recaudo de impuestos o notaría) per cápita por debajo de la mediana (Acevedo y Bornacelly, 2014). Medimos la presencia de grupos armados ilegales con una variable dicotómica que indica si en el municipio se reportó algún homicidio cometido por un grupo armado (Acevedo y Bornacelly, 2014). Los errores estándar, agrupados por municipio, aparecen entre paréntesis. \* p \< 0.10, \*\* p \< 0.05, \*\*\* p \< 0.01

**Tabla 6: Efecto de la reforma sobre la cantidad reportada**

| Variable dependiente: producción reportada por unidad de área |  |  |  |
|---|---|---|---|
|  | Carbón | Oro | Plata |
|  | (1) | (2) | (3) |
| Después x Colombia | -3.33 | 6.33 | -9.26** |
|  | (2.02) | (19.0) | (4.62) |
| Núm. de obs. | 791 | 2,066 | 1,976 |
| Municipios colombianos | 101 | 205 | 177 |
| Municipios peruanos | 13 | 104 | 121 |
| Media de la var. dep. | 3.92 | 20.7 | 4.42 |
| $R^2$ | 0.33 | 0.29 | 0.27 |
| $R^2$ intragrupo | 0.00033 | 0.000072 | 0.0033 |

*Notas:* Coeficientes estimados de la Ecuación (4), con la producción reportada de cada mineral por unidad de área como variable dependiente. Las estimaciones utilizan datos de municipio-año de 2004 a 2014. Todas las regresiones incluyen efectos fijos de municipio y de tiempo. Los errores estándar, agrupados por municipio, aparecen entre paréntesis. \* p \< 0.10, \*\* p \< 0.05, \*\*\* p \< 0.01

**Tabla 7: Efecto de la reforma sobre la minería ilegal por mineral**

| Variable dependiente: | % del área explotada que se explota ilegalmente |  | Área de títulos mineros ($km^2$) |
|---|---|---|---|
|  | Acumulada | Nueva | Acumulada |
|  | (1) | (2) | (3) |
| Después $\times \alpha$ | 1.18** | 1.29* | 3.41 |
|  | (0.58) | (0.76) | (2.19) |
| Núm. de obs. | 6,774 | 4,918 | 6,774 |
| Municipios | 390 | 378 | 390 |
| Media de la var. dep. | 83.85 | 86.47 | 10.63 |
| $R^2$ | 0.96 | 0.90 | 0.90 |
| $R^2$ intragrupo | 0.0030 | 0.0016 | 0.0039 |

*Notas:* Las cifras de la Tabla 7 son los coeficientes estimados de la Ecuación (5), donde la variable dependiente es el porcentaje del área explotada que se explota ilegalmente en la zona del municipio con potencial para extraer un mineral dado. El área se mide en kilómetros cuadrados. Las estimaciones utilizan datos de municipio-mineral-año para los municipios colombianos de 2004 a 2014. Todas las regresiones incluyen efectos fijos de municipio-tiempo y de municipio-mineral. Los errores estándar, agrupados por municipio, aparecen entre paréntesis. $^{*}$ p \< 0.10, $^{**}$ p \< 0.05, $^{***}$ p \< 0.01

**Tabla 8: Robustez de los resultados de minería ilegal por mineral**

| Variable dependiente: | % del área explotada que se explota ilegalmente |  |  |  |  |  |
|---|---|---|---|---|---|---|
|  | Todos | Sin | Prob. | Umbral | Ajustada | Ponderadores |
|  |  | parques nac. |  |  |  |  |
|  | (1) | (2) | (3) | (4) | (5) | (6) |
| Después $\times \alpha$ | 1.18** | 1.05* | 1.36** | 0.095 | -0.24 | 0.97* |
|  | (0.58) | (0.57) | (0.57) | (0.27) | (0.48) | (0.58) |
| Núm. de obs. | 6,774 | 6,760 | 6,866 | 6,774 | 2,014 | 6,772 |
| Municipios | 390 | 389 | 395 | 390 | 156 | 390 |
| Media de la var. dep. | 83.9 | 83.8 | 83.9 | 91.1 | 80.7 | 83.8 |
| $R^2$ | 0.96 | 0.96 | 0.96 | 0.98 | 0.99 | 0.96 |
| $R^2$ intragrupo | 0.0030 | 0.0024 | 0.0039 | 0.00015 | 0.00052 | 0.0020 |

*Notas:* Las cifras de la Tabla 8 son los coeficientes estimados de la Ecuación (5). Las estimaciones utilizan datos de municipio-mineral-año para los municipios colombianos de 2004 a 2014. La variable dependiente es el porcentaje del área explotada que se explota ilegalmente en el municipio para un mineral. La Columna (1) repite la especificación principal. La Columna (2) excluye las áreas explotadas en parques nacionales, que no se pueden legalizar aunque se pague el canon superficiario. La Columna (3) utiliza la probabilidad de que haya minería en un píxel en lugar de la variable dicotómica de presencia de minería. La Columna (4) cambia el umbral de las predicciones de minería. Utiliza el umbral que maximiza la diferencia entre la tasa de verdaderos positivos y la tasa de falsos positivos. La Columna (5) ajusta la medida del área explotada según la Ecuación (9). La Columna (6) pondera cada observación por la fracción del municipio que se analiza (es decir, sin nubes). Todas las regresiones incluyen efectos fijos de municipio-tiempo y de municipio-mineral. Los errores estándar, agrupados por municipio, aparecen entre paréntesis. $^{*}$ p \< 0.10, $^{**}$ p \< 0.05, $^{***}$ p \< 0.01

**Tabla 9: Datos para estimar los dólares perdidos con la reforma**

| Mineral | Unidad | Precio/unidad | Unidades/ha | Alfa | $ perdidos/ha | Total ha | Aumento en ha | Millones de $ perdidos |
|---|---|---|---|---|---|---|---|---|
| (1) | (2) | (3) | (4) | (5) | (6) | (7) | (8) | (9) |
| Oro | kg | 44000 | 14.77 | 6% | 38,992.80 | 76,894.92 | 5,444.10 | 212.28 |
| Carbón | t | 60 | 864.75 | 5% | 2,594.25 | 39,077.82 | 2,305.54 | 5.98 |

*Notas:* Los precios de la Columna (3) provienen del Banco de la República y de la Unidad de Planeación Minero Energética (UPME). Los datos de la Columna (4) provienen del Censo Minero de 2010 de Colombia. La Columna (5) presenta la tasa de regalías de cada mineral. La Columna (6) es el producto de las Columnas (3)-(5). Los datos de la Columna (7) se estiman con nuestro modelo de aprendizaje automático. La Columna (8) se obtiene al multiplicar las Columnas (5) y (7) por el coeficiente de la Columna (1) de la Tabla 7. La Columna (9) es el producto de las Columnas (6) y (8) en millones.

# Apéndice A. Figuras y tablas adicionales

**Figura A.1: Procesos disciplinarios relacionados con la minería ilegal contra alcaldes y gobernadores por año**

[Imagen: véase el PDF.]

*Notas:* Esta figura presenta el número de procesos disciplinarios relacionados con la minería ilegal que abrió la *Procuraduría General de la Nación* contra alcaldes y gobernadores entre 2009 y 2017. Los datos se solicitaron y se entregaron durante 2017. Por tanto, los datos no incluyen todos los procesos abiertos en 2017. Las palabras en las imágenes están en inglés.

**Figura A.2: Curva ROC del modelo de predicción de minería**

[Imagen: véase el PDF.]

*Notas:* La curva característica operativa del receptor (ROC, por sus siglas en inglés) representa el desempeño de un modelo de clasificación binaria al variar el umbral. En el eje x se encuentra la tasa de falsos positivos (FPR), el porcentaje de píxeles realmente sin minería que se clasifican erróneamente como píxeles con minería. En el eje y se encuentra la tasa de verdaderos positivos (TPR), el porcentaje de píxeles que realmente tienen minería y se clasifican correctamente. A medida que bajamos el umbral para identificar una mina, clasificamos correctamente como píxeles con minería más píxeles que realmente tienen minería, pero también aumenta el número de píxeles sin minería que clasificamos erróneamente como píxeles con minería. Las palabras en las imágenes están en inglés.

**Figura A.3: Curva ROC del modelo de predicción de minería entrenado para predecir la minería de oro**

[Imagen: véase el PDF.]

*Notas:* Véanse las notas de la Figura A.2 para una explicación de la curva ROC. Cuando entrenamos el modelo con datos de la UNODC solo para minas de oro, la clasificación no es tan buena como la de nuestro modelo general. En cuanto el modelo clasifica como minas algunos píxeles con extracción de oro, también clasifica erróneamente como píxeles con minería algunos en los que no se extrae oro. En otras palabras, la FPR es alta y la fórmula del umbral óptimo indica que lo mejor es no hacer ninguna predicción a menos que se asigne menor peso a la FPR. Las palabras en las imágenes están en inglés.

**Figura A.4: Agrupamiento jerárquico de países vecinos por producción de minerales**

[Imagen: véase el PDF.]

*Notas:* Este dendrograma ilustra la distancia entre los vectores normalizados de producción de cada país de la Tabla A.3. El eje vertical indica qué tan disímiles son las producciones de dos países. Por ejemplo, la producción de Brasil es relativamente diferente de la de los países andinos. Venezuela y Ecuador tienen niveles de producción de minerales similares a los de Colombia, pero no disponen de mapas de títulos mineros legales. Las palabras en las imágenes están en inglés.

**Figura A.5: Robustez de las estimaciones de diferencias en diferencias de la Predicción 1 a violaciones del supuesto de tendencias paralelas**

[Imagen: véase el PDF.]

*Notas:* Esta figura examina cómo cambian los conjuntos de confianza robustos para las estimaciones de diferencias en diferencias de la Tabla 4 al variar el parámetro M (en $\Delta(M)$) según Rambachan y Roth (2020). $M$ mide el cambio en la pendiente de la tendencia diferencial. Las estimaciones habituales de diferencias en diferencias suponen que $M=0$ (es decir, que no hay tendencia diferencial en ausencia de tratamiento). En nuestros datos, el cambio promedio de la pendiente en el período previo es $0.57$, lo que corresponde aproximadamente al valor máximo que puede tomar $M$ para que nuestros resultados sigan siendo estadísticamente significativos al 95%. Las palabras en las imágenes están en inglés.

**Figura A.6: Robustez de las estimaciones de diferencias en diferencias de la Predicción 2 a violaciones del supuesto de tendencias paralelas**

[Imagen: véase el PDF.]

*Notas: Esta figura examina cómo cambian los conjuntos de confianza robustos para las estimaciones de diferencias en diferencias de la Tabla 7 al variar el parámetro M (en $\Delta(M)$) según Rambachan y Roth (2020). $M$ mide el cambio en la pendiente de la tendencia diferencial. Las estimaciones habituales de diferencias en diferencias suponen que $M=0$ (es decir, que no hay tendencia diferencial en ausencia de tratamiento). En nuestros datos, el cambio promedio de la pendiente en el período previo es $0.67$. Dados los amplios intervalos de confianza de la Figura 4b, no sorprende que nuestros resultados dejen de ser estadísticamente significativos para valores pequeños de $M$. Sin embargo, como ambas estrategias de identificación se respaldan mutuamente en cuanto a las predicciones del modelo, no nos preocupa demasiado la sensibilidad de nuestros resultados a la elección de $M$. Las palabras en las imágenes están en inglés.*

**Figura A.7: Tendencias paralelas entre Colombia y Perú en el área ($km^2$) de los títulos mineros**

*(a) Datos sin procesar*

[Imagen: véase el PDF.]

*(b) Estudio de eventos*

[Imagen: véase el PDF.]

*Notas:* Ambos paneles utilizan datos de municipio-año de 2004 a 2014 para Colombia y Perú. La Figura A.7a muestra la evolución del área ($km^2$) de los títulos mineros en cada país de 2004 a 2014. Las estimaciones de la Figura A.7b provienen de una regresión de estudio de eventos para el área ($km^2$) de los títulos mineros. El eje x representa el tiempo en años y el eje y, el coeficiente de la variable indicadora de Colombia interactuada con el año correspondiente. Se grafican las estimaciones puntuales y los intervalos de confianza del 95%. El año base es 2010. Las palabras en las imágenes están en inglés.

**Figura A.8: Porcentaje del área explotada que se explota ilegalmente en Colombia y Perú, incluidos 2015 y 2016**

*(a) Datos sin procesar*

[Imagen: véase el PDF.]

*(b) Estudio de eventos*

[Imagen: véase el PDF.]

*Notas:* Ambos paneles utilizan datos de municipio-año de 2004 a 2016 para Colombia y Perú. La Figura A.8a muestra la evolución del porcentaje promedio del área explotada que se explota ilegalmente en cada país de 2004 a 2016. Las estimaciones de la Figura A.8 provienen de una regresión de estudio de eventos para el porcentaje del área explotada que se explota ilegalmente. El eje x representa el tiempo en años y el eje y, el coeficiente de la variable indicadora de Colombia interactuada con el año correspondiente. Se grafican las estimaciones puntuales y los intervalos de confianza del 95%. El año base es 2010. Como carecemos de información sobre los títulos mineros otorgados después de 2014 en Perú, evaluamos la legalidad en 2015 y 2016 con los títulos de 2014 en ambos países. Las palabras en las imágenes están en inglés.

**Figura A.9: Porcentaje del área explotada que se explota ilegalmente en Colombia (oro frente a carbón), incluidos 2015 y 2016**

*(a) Datos sin procesar*

[Imagen: véase el PDF.]

*(b) Estudio de eventos para la regresión por minerales*

[Imagen: véase el PDF.]

*Notas:* Ambos paneles utilizan datos de municipio-mineral-año de 2004 a 2016 para los municipios colombianos. La Figura A.9a muestra la evolución del porcentaje promedio del área explotada que se explota ilegalmente entre municipios para la minería de oro y carbón en cada año. Las estimaciones de la Figura A.9b provienen de una regresión de estudio de eventos para el porcentaje del área explotada que se explota ilegalmente por mineral. El eje x representa el tiempo en años y el eje y, el coeficiente de la tasa de regalías interactuada con el año correspondiente. El año base es 2010. Como carecemos de información sobre los títulos mineros otorgados después de 2014 en Perú, evaluamos la legalidad en 2015 y 2016 con los títulos de 2014 en ambos países. Se grafican las estimaciones puntuales y los intervalos de confianza del 95%. Las palabras en las imágenes están en inglés.

**Figura A.10: Estudio de eventos de Colombia frente a Perú: títulos vigentes en cada año**

[Imagen: véase el PDF.]

*Notas:* Las estimaciones provienen de una regresión de estudio de eventos para el porcentaje del área explotada que se explota ilegalmente, con los títulos vigentes en cada año. Este análisis es análogo al de la Figura 3, pero utiliza los títulos otorgados en el año correspondiente. El eje x representa el tiempo en años y el eje y, el coeficiente de la variable indicadora de Colombia interactuada con el año correspondiente. Se grafican las estimaciones puntuales y los intervalos de confianza del 95%. El año excluido es 2010. Las figuras difieren en si para 2012 y 2013 utilizamos los títulos otorgados en esos años o los de 2014, cuando se reabrió el sistema de registro de títulos. Antes de la reforma, no hay diferencias estadísticamente significativas entre los dos países. Después de la reforma, observamos un aumento diferencial en Colombia. Las palabras en las imágenes están en inglés.

**Tabla A.1: Regalías y proporción que corresponde al municipio por mineral**

| Mineral | Tasa de regalías ($\alpha$) | Proporción para el municipio ($\beta$) |
|---|---|---|
| Arcilla | 1% | 67% |
| Carbón (0-3 toneladas) | 5% | 45% |
| Carbón (>3 toneladas) | 10% | 32% |
| Materiales de construcción | 1% | 67% |
| Cobre | 5% | 40% |
| Esmeraldas | 1.5% | Variable\[1\] |
| Piedras preciosas | 1.5% | Variable\[1\] |
| Oro | 4% | 87% |
| Oro (de aluvión) | 6% | 87% |
| Grava | 1% | 67% |
| Hierro | 5% | 40% |
| Caliza | 1% | 67% |
| Magnesio | 5% | 40% |
| Mineral metálico | 5% | 40% |
| Níquel | 12% | 37% |
| Minerales no metálicos | 3% | 67% |
| Yeso | 1% | 67% |
| Platino | 5% | 87% |
| Minerales radiactivos | 10% | 63% |
| Sal | 12% | 60% |
| Plata | 4% | 87% |

\[1\] Artículo 20 de la Ley 756 de 2002 (que modificó el artículo 35 de la Ley 141 de 1994).

*Notas:* Regalías que se pagan por cada mineral y proporción del recaudo que se asigna al municipio. Datos tabulados a partir de la Ley 756 de 2002 (y de la Ley 141 de 1994, que la Ley 756 de 2002 modificó parcialmente).

**Tabla A.2: Cambio en la tasa de homicidios cometidos por grupos armados**

| Variable dependiente: tasa de homicidios cometidos por grupos armados |  |  |  |
|---|---|---|---|
|  | Todos | Sin grupos armados antes de la reforma | Con grupos armados antes de la reforma |
|  | (1) | (2) | (3) |
| Después X Col X % de pérdida presupuestal | -0.093 | -0.057 | 0.0016 |
|  | (0.19) | (0.046) | (0.38) |
| Índice de precios de minerales | 0.12 | 0.0079 | 0.26 |
|  | (0.11) | (0.022) | (0.29) |
| EF de tiempo | Sí | Sí | Sí |
| Núm. de obs. | 10,204 | 6,171 | 4,033 |
| Municipios | 940 | 568 | 372 |
| Media de la var. dep. | 24.4 | 1.65 | 59.3 |
| $R^2$ | 0.24 | 0.11 | 0.23 |

*Notas:* Las cifras de la Tabla A.2 son los coeficientes estimados de la Ecuación 4. La variable dependiente es el porcentaje del área explotada acumulada que se explota ilegalmente en el municipio. Los errores estándar, agrupados por municipio, aparecen entre paréntesis. \* p \< 0.10, \*\* p \< 0.05, \*\*\* p \< 0.01

**Tabla A.3: Producción de materias primas minerales en 2013**

| País | Alum. | Carbón | Cobre | Oro | Mineral de hierro | Acero | Níquel | Plata | Estaño |
|---|---|---|---|---|---|---|---|---|---|
| Brasil | 34,171 | 7,407 | 271 | 79,573 | 386,270 | 34,163 | 105 | – | 16,830 |
| Colombia | – | 103,885 | 1 | 55,745 | 710 | 1,297 | 70 | 14 | – |
| Ecuador | – | – | – | 2,800 | – | 562 | – | 1 | – |
| Panamá | – | – | – | 2,099 | – | – | – | – | – |
| Perú | – | 189 | 1,286 | 151,486 | 10,126 | 1,069 | – | 3,407 | 23,688 |
| Venezuela | 2,312 | 1,083 | – | 1,691 | 10,583 | 2,250 | 6 | – | – |

*Notas:* Alum. significa aluminio. Producción de oro en kilogramos. Producción de plata y estaño en toneladas métricas. Otros minerales en miles de toneladas métricas. Fuente: USGS <http://minerals.usgs.gov/minerals/pubs/country/sa.html>

**Tabla A.4: Estadísticas descriptivas de los municipios separados según si fueron censados**

|  | Todos | Censados | No censados | Diferencia |
|---|---|---|---|---|
| % de pérdida | -4.03 | -5.14 | -3.10 | 2.04\*\*\* |
|  | (11.6) | (10.3) | (12.5) | (0.76) |
| Produjo metales preciosos | 0.29 | 0.31 | 0.27 | -0.042 |
|  | (0.45) | (0.46) | (0.44) | (0.030) |
| Producción de petróleo | 0.080 | 0.040 | 0.12 | 0.080\*\*\* |
|  | (0.28) | (0.20) | (0.33) | (0.018) |
| Presencia de grupos armados antes de la reforma | 0.40 | 0.39 | 0.40 | 0.0074 |
|  | (0.49) | (0.49) | (0.49) | (0.032) |
| Población | 25280.0 | 23160.5 | 27072.4 | 3911.9 |
|  | (40628.4) | (41049.0) | (40223.3) | (2685.3) |
| Área (km2) | 638.1 | 633.1 | 642.4 | 9.30 |
|  | (1330.7) | (1348.7) | (1316.7) | (88.1) |

*Notas:* Estadísticas descriptivas de los municipios, desagregadas según si el municipio fue incluido en el Censo Minero de 2010. Una observación es un municipio. Todos los datos provienen del panel municipal del CEDE. Cálculos: autores.

**Tabla A.5: Mineral extraído según el censo minero**

| Mineral | Núm. de minas | Porcentaje |
|---|---|---|
| Oro | 3734 | 27.25 |
| Carbón | 2778 | 20.28 |
| Arcilla | 2240 | 16.35 |
| Arena | 1994 | 14.55 |
| Grava | 1046 | 7.63 |
| Caliza para cemento | 461 | 3.36 |
| Plata | 302 | 2.20 |
| Esmeraldas | 268 | 1.96 |
| Otros | 253 | 1.85 |
| Sal | 220 | 1.61 |
| Rocas | 220 | 1.61 |
| Platino | 111 | 0.81 |
| Silicato de magnesio | 74 | 0.54 |
| Total | 13701 | 100.00 |

*Notas:* Número de minas por mineral extraído según el Censo Minero de 2010.

**Tabla A.6: Efecto de la reforma sobre la minería ilegal**

| Variable dependiente: | % del área explotada que se explota ilegalmente |  | Área de títulos mineros ($km^2$) |
|---|---|---|---|
|  | Acumulada | Nueva | Acumulada |
|  | (1) | (2) | (3) |
| **Panel A: resultados principales** |  |  |  |
| Después x Colombia | 4.21*** | 5.12*** | -11.8*** |
|  | (0.60) | (0.67) | (2.80) |
| Núm. de obs. | 26,323 | 10,679 | 26,323 |
| **Panel B: tratamiento a partir de 2012** |  |  |  |
| Después x Colombia | 4.47*** | 5.35*** | -12.6*** |
|  | (0.59) | (0.70) | (2.58) |
| Núm. de obs. | 26,323 | 11,592 | 30,021 |
| **Panel C: muestra sin el año 2011** |  |  |  |
| Después x Colombia | 4.78*** | 5.98*** | -13.4*** |
|  | (0.64) | (0.74) | (2.83) |
| Núm. de obs. | 23,921 | 10,209 | 27,291 |
| **Panel D: muestra restringida a $\textit{año}\in[2007,2014]$** |  |  |  |
| Después x Colombia | 4.05*** | 4.84*** | -11.4*** |
|  | (0.53) | (0.62) | (2.03) |
| Núm. de obs. | 19,520 | 8,664 | 21,799 |
| **Panel E: muestra restringida a $\textit{año}\in[2004,2010] \cup \lbrace 2014 \rbrace$** |  |  |  |
| Después x Colombia | 9.01*** | 6.72*** | -21.6*** |
|  | (0.74) | (0.99) | (3.18) |
| Núm. de obs. | 18,719 | 8,165 | 21,797 |
| **Panel F: muestra completa con tendencias específicas de cada municipio** |  |  |  |
| Después x Colombia | 1.85*** | 2.43*** | -7.26*** |
|  | (0.64) | (0.80) | (1.34) |
| Núm. de obs. | 26,323 | 11,592 | 30,021 |

*Notas:* Coeficientes estimados mediante la Ecuación (4) con distintas variables dependientes. Las estimaciones utilizan datos de municipio-año de 2004 a 2014 para Colombia y Perú. En la primera columna, la variable dependiente es el porcentaje del área explotada acumulada que se explota ilegalmente en el municipio. Por lo tanto, la Columna 1 solo incluye municipios donde se detectó minería. En la Columna 2, calculamos este porcentaje únicamente en el área de nueva explotación de ese año. El número de observaciones es menor porque la estimación requiere una imagen sin nubes en años consecutivos; además, no podemos utilizar las observaciones de 2004 porque no tenemos imágenes satelitales del año anterior. En la última columna, la variable dependiente es el área total de los títulos mineros, medida en kilómetros cuadrados. El Panel A replica los resultados de la Tabla 4 con la muestra completa y el inicio del tratamiento en 2011. El Panel B utiliza la muestra completa, pero el tratamiento comienza en 2012. El Panel C excluye el año 2011 de la muestra y el tratamiento comienza en 2012. El Panel D restringe la muestra a los años entre 2007 y 2014 para tener el mismo número de períodos antes y después del tratamiento. El Panel E restringe la muestra a los años entre 2007 y 2010, además de 2014. El Panel F utiliza la muestra completa e incluye tendencias específicas de cada municipio. Todas las regresiones incluyen efectos fijos de municipio y de tiempo. Los errores estándar, agrupados por municipio, aparecen entre paréntesis. \* p \< 0.10, \*\* p \< 0.05, \*\*\* p \< 0.01

**Tabla A.7: Resultados de la selección de controles óptimos con el procedimiento de doble Lasso**

| Variable dependiente: | % del área explotada que se explota ilegalmente |  |  |
|---|---|---|---|
|  | (1) | (2) | (3) |
| Después x Colombia | 5.09*** | 4.98*** | 5.46*** |
|  | (0.59) | (0.65) | (0.64) |
| Controles | Principal | Todos | DLasso |
| Núm. de obs. | 22,459 | 22,459 | 22,459 |
| Municipios | 2,517 | 2,517 | 2,517 |
| Media de la var. dep. | 83.84 | 83.84 | 83.84 |
| $R^2$ | 0.75 | 0.75 | 0.75 |
| Controles | Principal | Todos | DLasso |

*Notas:* Las cifras de la Tabla A.7 son los coeficientes estimados de la Ecuación 4. La variable dependiente es el porcentaje del área explotada acumulada que se explota ilegalmente en el municipio. “Principal” repite las estimaciones de la especificación principal de diferencias en diferencias (Columna 1). El número de observaciones difiere del de la Tabla 4 porque al incluir variables rezagadas perdemos el primer año de la muestra y no tenemos controles para todos los municipios. “Todos” incluye el índice de precios, la población, los homicidios cometidos por grupos armados y todas estas variables al cuadrado, rezagadas, interactuadas entre sí, con una tendencia lineal y con la tendencia cuadrática. “DLasso” incluye las variables de “Todos” seleccionadas mediante un procedimiento de doble Lasso: en este caso, el modelo selecciona los homicidios, el precio, el precio rezagado, el precio rezagado al cuadrado, los homicidios rezagados y el precio interactuado con la población. Los errores estándar, agrupados por municipio, aparecen entre paréntesis. \* p \< 0.10, \*\* p \< 0.05, \*\*\* p \< 0.01

**Tabla A.8: Robustez de los resultados a distintas especificaciones**

| Variable dependiente: | % del área explotada que se explota ilegalmente |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|
|  | Todos | Sin | Prob. | Frontera | Umbral | Ajustada | Ponderadores |
|  |  | parques nac. |  |  |  |  |  |
|  | (1) | (2) | (3) | (4) | (5) | (6) | (7) |
| Después x Colombia | 4.21*** | 4.43*** | 4.66*** | 4.12*** | 4.79*** | 6.52*** | 5.58*** |
|  | (0.60) | (0.61) | (0.41) | (0.61) | (0.41) | (0.70) | (0.63) |
| Después x Col x Lejos |  |  |  | 0.97 |  |  |  |
|  |  |  |  | (1.63) |  |  |  |
| Núm. de obs. | 26,323 | 25,910 | 28,813 | 26,323 | 28,959 | 17,594 | 26,139 |
| Municipios | 2,701 | 2,671 | 2,748 | 2,701 | 2,748 | 2,018 | 2,697 |
| Media de la var. dep. | 85.1 | 84.7 | 88.5 | 85.1 | 88.2 | 83.7 | 85.0 |
| $R^2$ | 0.73 | 0.73 | 0.78 | 0.73 | 0.76 | 0.78 | 0.77 |

*Notas:* Las cifras de la Tabla A.8 son los coeficientes estimados de la Ecuación 4. La variable dependiente es el porcentaje del área explotada acumulada que se explota ilegalmente en el municipio. La Columna (1) es la especificación principal. La Columna (2) excluye las áreas explotadas en parques nacionales, que no se pueden legalizar aunque se pague el canon superficiario. La Columna (3) utiliza la probabilidad de que haya minería en un píxel en lugar de la variable dicotómica de presencia de minería. La Columna (4) incluye una interacción con una variable indicadora de que el municipio colombiano está a más de 1,000 km de la frontera con Perú. La Columna (5) cambia el umbral de las predicciones de minería. Utiliza el umbral que maximiza $TPR(\rho)-FPR(\rho)$. La Columna (6) ajusta la medida del área explotada según la Ecuación (9). La Columna (7) pondera cada observación por la fracción del municipio que se analiza (es decir, sin nubes). Todas las regresiones incluyen efectos fijos de municipio y de año. Los errores estándar, agrupados por municipio, aparecen entre paréntesis. $^{*}$ p \< 0.10, $^{**}$ p \< 0.05, $^{***}$ p \< 0.01

**Tabla A.9: Efecto de la reforma sobre la minería ilegal por mineral**

| Variable dependiente: | % del área explotada que se explota ilegalmente |  | Área de títulos mineros ($km^2$) |
|---|---|---|---|
|  | Acumulada | Nueva | Acumulada |
|  | (1) | (2) | (3) |
| **Panel A: resultados principales** |  |  |  |
| Después $\times \alpha$ | 1.18** | 1.29* | 3.41 |
|  | (0.58) | (0.76) | (2.19) |
| Núm. de obs. | 6,774 | 4,918 | 6,774 |
| **Panel B: tratamiento a partir de 2012** |  |  |  |
| Después $\times \alpha$ | 1.57** | 1.16 | 3.23 |
|  | (0.64) | (0.86) | (1.98) |
| Núm. de obs. | 6,774 | 4,918 | 6,774 |
| **Panel C: muestra sin el año 2011** |  |  |  |
| Después $\times \alpha$ | 1.47** | 1.22 | 3.70 |
|  | (0.67) | (0.88) | (2.27) |
| Núm. de obs. | 6,088 | 4,394 | 6,088 |
| **Panel D: muestra restringida a $\textit{año}\in[2007,2014]$** |  |  |  |
| Después $\times \alpha$ | 1.04* | 1.11 | 4.56*** |
|  | (0.57) | (0.87) | (1.63) |
| Núm. de obs. | 5,370 | 4,108 | 4,684 |
| **Panel E: muestra restringida a $\textit{año}\in[2007,2010] \cup \lbrace 2014 \rbrace$** |  |  |  |
| Después $\times \alpha$ | 1.54* | 1.00 | 3.43 |
|  | (0.83) | (1.17) | (2.34) |
| Núm. de obs. | 4,512 | 3,174 | 4,512 |
| **Panel F: muestra completa con tendencias específicas de cada municipio** |  |  |  |
| Después $\times \alpha$ | 1.18** | 1.29 | 3.70 |
|  | (0.60) | (0.80) | (2.35) |
| Núm. de obs. | 6,774 | 4,918 | 6,088 |

*Notas:* Las cifras de la Tabla 7 son los coeficientes estimados de la Ecuación (5), donde la variable dependiente es el porcentaje del área explotada que se explota ilegalmente en la zona del municipio con potencial para extraer un mineral dado. Las estimaciones utilizan datos de municipio-mineral-año para los municipios colombianos de 2004 a 2014. El Panel A replica los resultados de la Tabla 7 con la muestra completa y el inicio del tratamiento en 2011. El Panel B utiliza la muestra completa, pero el tratamiento comienza en 2012. El Panel C excluye el año 2011 de la muestra y el tratamiento comienza en 2012. El Panel D restringe la muestra a los años entre 2007 y 2014 para tener el mismo número de períodos antes y después del tratamiento. El Panel E restringe la muestra a los años entre 2007 y 2010, además de 2014. El Panel F utiliza la muestra completa e incluye tendencias específicas de cada municipio. Todas las regresiones incluyen efectos fijos de municipio-tiempo y de municipio-mineral. Los errores estándar, agrupados por municipio, aparecen entre paréntesis. $^{*}$ p \< 0.10, $^{**}$ p \< 0.05, $^{***}$ p \< 0.01

**Tabla A.10: Efecto de la reforma sobre la minería ilegal por mineral**

| Variable dependiente: | % del área explotada del mineral |  |  |
|---|---|---|---|
|  | que se explota ilegalmente |  |  |
|  | (1) | (2) | (3) |
| Después $\times \alpha$ | 1.18** | 0.91** | 0.51 |
|  | (0.58) | (0.42) | (0.33) |
| Núm. de obs. | 6,774 | 11,905 | 12,680 |
| Municipios | 390 | 551 | 556 |
| Media de la var. dep. | 83.85 | 84.26 | 83.98 |
| $R^2$ | .96 | .96 | .95 |
| Minerales: | Oro | Oro | Oro |
|  | Carbón | Carbón | Carbón |
|  |  | Pt | Pt |
|  |  |  | Mg |

*Notas:* Las cifras de la Tabla A.10 son los coeficientes estimados de la Ecuación (5), donde la variable dependiente es el porcentaje del área explotada que se explota ilegalmente en el municipio para un mineral. La primera columna incluye efectos fijos de municipio-tiempo y de municipio-mineral y restringe la muestra a las minas de oro y carbón. La segunda columna añade datos de minas de platino (Pt) (el tercer mineral de mayor extracción según la Tabla A.5 para el que tenemos datos). La tercera columna añade datos de magnesio (Mg) (el siguiente mineral de mayor extracción para el que tenemos datos). Los errores estándar, agrupados por municipio, aparecen entre paréntesis. $^{*}$ p \< 0.10, $^{**}$ p \< 0.05, $^{***}$ p \< 0.01

# Apéndice B. Contexto institucional adicional

## B.1. Detalles adicionales de la reforma en Colombia

La reforma a las regalías en Colombia se describe en el Acto Legislativo 05 de 2011 (una reforma constitucional) y en la Ley 1530 de 2012. Sin embargo, la mayor parte de la motivación de la reforma se encuentra en Echeverry et al. (2011). Ese artículo fue escrito por el entonces ministro de Hacienda y Crédito Público de Colombia (uno de los principales promotores de la reforma), el director de Política Macroeconómica del mismo ministerio y el director de Regalías del Departamento Nacional de Planeación. El resumen dice:

“Este memorando de política acompañó el proyecto de reforma constitucional presentado al Congreso para crear el Sistema General de Regalías, que se basa en cuatro principios: 1) equidad social y regional; 2) ahorro para el futuro; 3) competitividad regional y 4) buen gobierno.

Con base en los derechos de propiedad del pueblo sobre los recursos no renovables del país, los ingresos provenientes de dichos recursos deben distribuirse entre toda la población. El gobierno presenta una propuesta para rediseñar el marco constitucional que rige la distribución de las regalías en Colombia, en particular los artículos 360 y 361 de la Constitución, y reemplazar el sistema actual por el Sistema General de Regalías, con el fin de emplear estos recursos (que se espera que crezcan en los próximos años) para promover la actividad económica y la equidad entre las regiones del país, combatir la pobreza y aumentar la competitividad. Los principios de ahorro macroeconómico y de equidad regional y social guiarán el nuevo diseño del sistema de regalías”. \[Este pasaje se tradujo de la versión en inglés del artículo. No corresponde a la redacción del documento original en español.\]

El proyecto de reforma constitucional (que finalmente se conoció como Acto Legislativo 05 de 2011) se envió al Congreso el 31 de agosto de 2010 y se aprobó el 18 de julio de ese año. La ley que reglamenta el nuevo sistema (Ley 1530 de 2012) se envió al Congreso el 14 de octubre de 2011 y se aprobó el 17 de mayo de 2012. Por tanto, el nuevo sistema entró en vigor después de mayo de 2012.

## B.2. Suspensión del otorgamiento de nuevos títulos mineros

Entre el 2 de febrero de 2011 y el 31 de diciembre de 2012, el gobierno colombiano no aceptó solicitudes de nuevos títulos mineros. Esto fue consecuencia de la Ley 1382 de 2010, que ordenó actualizar la plataforma utilizada para otorgar y archivar los títulos (Ministerio de Minas y Energia, 2011). Sin embargo, creemos que este cierre de la “ventanilla minera” no guarda relación con el aumento inmediato de la minería ilegal.

La agencia minera del gobierno central ha tardado en responder a las solicitudes de títulos desde antes de la suspensión. El número de solicitudes ha superado la capacidad institucional desde principios de la década de 2000.[^50] Al 2 de febrero de 2011 había 19,629 solicitudes pendientes (no se habían aprobado ni rechazado). De ellas, alrededor del 86% se radicó entre 2006 y 2010 (y el resto antes de 2006). En 2010, la agencia tardaba en promedio 514 días en responder a una solicitud de título (Unidad de Planeación Minero Energética, 2014). Durante el período en que estuvo cerrada la “ventanilla minera”, la agencia procuró resolver muchas de las solicitudes pendientes y presumiblemente pudo tramitar las solicitudes con mayor rapidez una vez que reabrió la ventanilla (aunque no pudimos encontrar datos concretos al respecto).

Si se tienen en cuenta a) el lapso entre una solicitud y el otorgamiento de un título y b) el hecho de que la agencia presumiblemente pudo responder con mayor prontitud a las solicitudes después de 2012, no creemos que este cambio se reflejara en los datos de 2011. Aunque el cierre de la ventanilla minera afectó a todos los minerales, la estrategia de identificación que se basa en la variación entre minerales (y entre municipios que pueden extraerlos) para identificar el efecto de la reforma también muestra un aumento de la minería ilegal después de la reforma.

# Apéndice C. Marco teórico

## C.1. La decisión de operar legalmente

Consideremos un minero con capital $K$ que debe decidir si opera legalmente. Si opera legalmente ($L$), tiene que pagar las regalías correspondientes α y el canon superficiario $T(\textit{Área}(K))$ al gobierno central. Pero si decide operar ilegalmente ($I$), hace un pago lateral $b(K)$ a la autoridad local[^51] y enfrenta una probabilidad de que la Policía Nacional detecte la mina ilegal $Pr(K)$. Esta probabilidad es creciente en el tamaño de la mina.

Los beneficios esperados, en cada caso, pueden expresarse como: $$\Pi_L=pq(K)(1-\alpha)-C(q(K))-T(\textit{Área}(K))$$ $$\Pi_I=pq(K)-C(q(K))-Pr(K) p_K K -b$$ donde $p$ es el precio internacional del mineral, $q(K)$ la cantidad extraída en función de $K$, α es el impuesto a la producción que paga la empresa, $C(\cdot)$ el costo de extracción asociado y $p_K$ el precio del capital. El costo de la ilegalidad es $Pr(K) p_K K$, porque cuando se detecta una mina ilegal, su capital se decomisa o se destruye conforme a la ley (la Sección 2 ofrece más detalles). El pago lateral se determina endógenamente en la negociación de cada minero con la autoridad local, según los pagos para ambos cuando la operación es legal o ilegal.[^52] Modelamos a la autoridad local como un único agente que valora el presupuesto del municipio, las externalidades locales de la minería y el soborno que puede obtener.[^53] Los pagos de la autoridad local en cada caso son $$G_L=f(pq\alpha \beta + B) - \gamma_L q$$ $$G_I=f(B) - \gamma_I q - Pr(K) V +b$$ donde $\beta$ es la proporción de las regalías que se asigna al municipio minero, $B$ es el presupuesto del municipio sin incluir las regalías mineras, $\gamma_i$ es el daño ambiental local asociado con cada tipo de minería y $V$ es el costo para la autoridad local si el gobierno central descubre la mina ilegal y confirma en un juicio la existencia de colusión. Este costo sería una sanción monetaria o una pena de prisión si se encuentran pruebas de que la autoridad local recibió un soborno.[^54] La función $f$ refleja la valoración del presupuesto municipal por parte de la autoridad local. Suponemos que $f'>0$, ya sea porque la autoridad local recibe una parte de los contratos o porque, por altruismo, le importa más invertir en proyectos locales que en proyectos fuera del municipio.

El “excedente” de la minería ilegal es la diferencia entre los pagos para el minero y la autoridad local cuando la operación es legal o ilegal: $$S(K)=\Pi_I-\Pi_L+G_I-G_L=$$ $$\underbrace{T + pq(K)\alpha}_{\text{Cargos por legalidad}} +  \underbrace{f(B)-f(pq(K)\alpha \beta +B )}_{\text{Ingresos no percibidos}} - \underbrace{Pr(K)(p_K K+V)}_{\text{Castigo esperado}} -\underbrace{q(K)(\gamma_I - \gamma_L)}_{\text{Contaminación adicional}}$$

## C.2. El efecto ingreso de la reforma

El efecto de la reforma sobre el presupuesto depende de la transferencia/pérdida ($B_1$) basada en criterios socioeconómicos. El cambio en el excedente de la minería ilegal debido a los ingresos perdidos con la reforma puede escribirse como: $$\Delta S(K)= \left( f(B+B_1)-f(pq(K)\alpha \beta_{1} +B+B_1 ) \right) -\left( f(B)-f(pq(K)\alpha \beta_{0} +B ) \right)$$ El signo de $\Delta S(K)$ depende de la concavidad de $f(\cdot)$. Para ver esto, separamos $f(\cdot)$ en dos componentes: $f(B)=\delta (B) B + g((1-\delta (B) ) B)$, donde el primer término es la proporción del presupuesto que la autoridad local captura para sí misma y el segundo término es la valoración del presupuesto que realmente se invierte en bienes públicos. Si suponemos que la autoridad local captura una proporción constante del presupuesto $\delta (B)=\delta$ y que $g(\cdot)$ es lineal, entonces $f(\cdot)$ es lineal. En ese caso, $\Delta S=pq\alpha(\beta_0- \beta_1)$, que no depende de $B_1$, y el efecto de la reforma sobre la minería ilegal es el mismo para todos los municipios, independientemente de si experimentan una pérdida o una ganancia neta con la reforma (es decir, no hay efecto ingreso). Sin embargo, cuando la autoridad local tiene una función convexa $f(\cdot)$, el excedente de la minería ilegal para cualquier tamaño $K$ es ahora mayor para los municipios cuyo presupuesto disminuyó con la reforma.[^55] En consecuencia, el tamaño promedio de las minas ilegales es mayor para los municipios afectados negativamente por la reforma, y debería haber un mayor aumento de la minería ilegal en estos municipios. Ocurre lo contrario si la función es cóncava: el aumento de la minería ilegal es mayor en los municipios cuyo presupuesto aumentó con la reforma. Intuitivamente, esto ocurre cuando la valoración de los ingresos por regalías es decreciente a escala. En resumen, el efecto ingreso de la reforma depende de la concavidad de $f$.

**Figura C.1: Predicciones teóricas del efecto ingreso de la reforma**

[Imagen: véase el PDF.]

Cambio en el porcentaje del área explotada ilegalmente entre antes y después de la reforma, según la función que utiliza la autoridad local para valorar el presupuesto municipal. Las palabras en las imágenes están en inglés.

## C.3. La proporción óptima de los impuestos que corresponde al municipio

A partir del aumento del área explotada ilegalmente con la reforma, hacemos un primer intento de calcular la proporción óptima de los impuestos que corresponde al municipio. Consideremos el problema de un gobierno central que quiere distribuir un dólar de recaudo tributario potencial entre municipios mineros y no mineros. Sea $\beta$ la proporción de los impuestos que se asigna a los municipios mineros. Sea $e(\beta)$ la función que relaciona la evasión ($e$) con esta proporción, de modo que solo $1-e(\beta)$ está disponible para distribuir entre los municipios. Dados el modelo de la Sección 3 y los resultados, $e'(\cdot)<0$: cuanto mayor sea la proporción que se asigna a los municipios mineros, menor será el monto evadido. El objetivo es

$$\max_{\beta} \left( \lambda \beta + (1-\beta) \right) (1-e(\beta)) , \qquad (7)$$

donde $\lambda$ es el peso del municipio minero o la eficiencia de un dólar gastado en el municipio minero en comparación con un dólar gastado en el municipio no minero. Si $\lambda  \geq 1$, lo óptimo es asignar todos los impuestos mineros al municipio minero ($\beta=1$), pues se minimiza la evasión y, en estos municipios, el gasto es más eficiente o goza de mayor preferencia. Si $\lambda<1$, entonces:

$$\lambda= 1 + \frac{e'(\beta^*)}{1-e(\beta^*)- \beta^* e'(\beta^*)} \qquad (8)$$

Ahora sustituimos los valores estimados en las secciones anteriores. Después de la reforma tenemos lo siguiente: $\beta=10\%$, $e(\beta)=84\%$ (de la Tabla 3) y $e'(\beta)=-0.11$ (de la Tabla 4, dividido por el cambio en $\beta$ con la reforma). Por tanto, $\lambda=0.35$. Es decir, para que esto sea óptimo, la eficiencia del gasto en municipios no mineros debe ser el triple de la del gasto en municipios mineros. Sin embargo, Gallego et al. (2020) muestran que no hay efectos diferenciales por dólar gastado en municipios no mineros. Por consiguiente, se debería asignar una mayor proporción de los impuestos a los municipios mineros, a menos que el gasto allí se valore el triple.

# Apéndice D. Construcción de los datos de minería ilegal

El área conjunta de Colombia y Perú es de $2.42$ millones de kilómetros cuadrados. Por tanto, analizamos un total de $2.7 \times 10^{10}$ píxeles. En cada píxel determinamos si hay minería ilegal. A continuación describimos paso a paso el proceso que utilizamos. El código completo para construir los datos de minería ilegal se encuentra en <https://dataverse.harvard.edu/dataverse/illegal_mining/>.

1.  Utilizamos imágenes del satélite Landsat-7. El satélite toma una imagen de cada punto de la superficie terrestre cada dos semanas. Utilizamos la página web del Servicio Geológico de los Estados Unidos (USGS, por sus siglas en inglés) <http://earthexplorer.usgs.gov/> para identificar las imágenes que cubren Colombia de 2004 a 2014. La Figura D.1 muestra los identificadores de las imágenes (escenas) que cubren Colombia.

    **Figura D.1: Escenas (órbita, fila) de Landsat-7 que cubren Colombia**

    [Imagen: véase el PDF.]

2.  Descargamos las imágenes de reflectancia de superficie necesarias de <http://espa.cr.usgs.gov/>. Solicitamos todas las imágenes en proyección UTM-18. Hay en promedio 550 imágenes por año, cada una de alrededor de 230 MB (comprimida). Un total de \~1.5 TB de datos sin procesar.

3.  Dada la presencia de nubes, debemos construir una imagen compuesta sin nubes para cada año. Es decir, buscamos una imagen sin nubes de cada píxel y creamos una imagen en mosaico con la información libre de nubes de todas las imágenes de un año dado. La Figura D.2 presenta un ejemplo simplificado de cómo creamos un mosaico sin nubes. Utilizamos el paquete teamlucc de R (<http://azvoleff.com/teamlucc.html>), con pequeñas modificaciones, para eliminar las nubes, ajustar por la topografía y crear el mosaico. Este proceso requiere alrededor de 120 días de cómputo.

    **Figura D.2: Creación de un mosaico sin nubes**

    [Imagen: véase el PDF.]

4.  La resolución de Landsat es de 30x30 m, por lo que no podemos utilizar el reconocimiento de formas. Véase la Figura D.3 para una ilustración. En su lugar, utilizamos información de reflectancia de superficie para entrenar un algoritmo de vectores.

    **Figura D.3: Ilustración de imágenes satelitales del mismo lugar con distintas resoluciones. Las imágenes que utilizamos (Landsat) tienen una resolución de 30 × 30 m, por lo que no podemos utilizar el reconocimiento de formas.**

    [Imagen: véase el PDF.]

    Fuente: (Jensen, 2007). Las palabras en las imágenes están en inglés.

5.  Para entrenar el modelo de predicción necesitamos asignar a los píxeles las etiquetas “con minería” o “sin minería”. Para ello usamos el Censo Minero de 2010, que nos da la ubicación y el área de todas las minas en la mitad de los municipios del país.[^56] Solo incluimos las minas a cielo abierto, ya que son aquellas en las que esperamos observar evidencia de minería con las imágenes satelitales.

6.  Confirmamos la presencia de minas en las coordenadas que indica el censo mediante imágenes de alta resolución de Digital Globe (<https://www.digitalglobe.com/>). Esto nos permite trazar la forma exacta de la mina.

7.  También utilizamos la forma de las minas identificada en Open Street Map (<https://www.openstreetmap.org>) para complementar el censo minero.

8.  Nuestro marco de datos de entrenamiento consiste en una matriz con 9 columnas (variables) y 168,000 filas (observaciones o píxeles). Las columnas son las 6 bandas de la información satelital[^57], la información sobre cuánto tiempo ha pasado desde la deforestación del píxel (Hansen et al., 2013), el tipo de ecosistema (Etter, 2006) y una variable indicadora de si hay minería en el píxel (del paso anterior). La Figura D.4 muestra cómo se transforma la información geoespacial satelital en un marco de datos.

    **Figura D.4: Representación visual de la transformación de los datos satelitales en un marco de datos**

    [Imagen: véase el PDF.]

    *Notas:* Las palabras en las imágenes están en inglés.

9.  Excluimos del análisis los píxeles con cobertura boscosa mediante los datos de deforestación de Hansen et al. (2013).

10. Para separar las muestras de entrenamiento y de prueba, dividimos el país en cuadrados de 40 km × 40 km. A su vez, subdividimos cada cuadrado en 4 cuadrados más pequeños y elegimos aleatoriamente uno para la prueba y los otros tres para el entrenamiento. No tomamos una muestra aleatoria del 25% para la prueba porque cada píxel es similar a sus vecinos, por lo que es mejor estratificar de esta manera.

    **Figura D.5: Representación visual de los datos de entrenamiento y de prueba**

    [Imagen: véase el PDF.]

    *Notas:* Las palabras en las imágenes están en inglés.

11. Probamos modelos de boosting, de máquinas de vectores de soporte con kernels radiales y de bosque aleatorio en una submuestra pequeña de los datos. Para los tres modelos probamos el submuestreo y SMOTE. Elegimos los mejores parámetros para cada caso mediante validación cruzada de 10 particiones. Con base en los resultados de la submuestra, decidimos ajustar un bosque aleatorio con submuestreo en toda la base de datos.

12. El bosque aleatorio consta de 100 árboles, por lo que es difícil representar su estructura. Sin embargo, la Figura D.6 muestra la “importancia” relativa de cada variable (en qué proporción de árboles aparece).

    **Figura D.6: Importancia de cada variable en el conjunto de árboles de decisión del bosque aleatorio para estimar si hay minería en un píxel. band2, la banda de color verde, es la que más ayuda a distinguir entre píxeles con minería y sin minería. Esto tiene sentido porque los píxeles con minería carecen de vegetación.**

    [Imagen: véase el PDF.]

    *Notas:* Las palabras en las imágenes están en inglés.

13. Una vez que clasificamos los píxeles en las categorías “con minería” y “sin minería”, el último paso es clasificarlos según el mineral que se extrae en ellos. Para determinar el mineral que se extrae en cada píxel colombiano, utilizamos el mapa de potencial minero que elaboró la Agencia Nacional de Minería (Agencia Nacional de Mineria, 2013). Este mapa se basa en investigaciones del Servicio Geológico Colombiano, institución científica y técnica encargada de determinar los recursos potenciales del subsuelo. Si un píxel con minería se ubica en una zona con un solo mineral (véase la Figura D.7), le asignamos ese mineral. Si un píxel con minería se ubica en una zona con más de un mineral potencial, resolvemos los conflictos mediante la siguiente regla de prioridad: 1) oro, 2) platino, 3) cobre, 4) carbón, 5) columbita-tantalita y 6) todos los demás en orden alfabético. Por ejemplo, si un píxel con minería se ubica en una zona con platino y carbón, le asignamos platino.

    **Figura D.7: Potencial minero**

    [Imagen: véase el PDF.]

    Fuente: reproducido de Agencia Nacional de Mineria (2013) \[p.10\]. Las palabras en las imágenes están en inglés.

## D.1. Análisis econométrico del término de error e implicaciones para el umbral óptimo

Es importante analizar cómo los errores en la predicción de cada píxel podrían afectar nuestra estimación del efecto de la reforma sobre la minería ilegal. En esta subsección explicamos cómo se acumulan los errores a nivel de píxel en nuestra medida del área de minería ilegal por municipio y, a su vez, cómo esto podría afectar las estimaciones de los coeficientes de la regresión. Nuestra medida estimada del área explotada ($\widehat{y_{mt}}$) en el municipio $m$ en el momento $t$ se puede expresar como la suma de los píxeles que realmente tienen minería y se identificaron correctamente más los píxeles realmente sin minería que se clasificaron erróneamente:

$$\widehat{y_{mt}}=\sum_{i \in \textit{Minas}}(Pred(pix_i)=1) + \sum_{i \notin \textit{Minas}}(Pred(pix_i)=1)$$

En cada píxel que realmente tiene minería, la probabilidad de predecir una mina es igual a la TPR, y en cada píxel que realmente no tiene minería, la probabilidad de predecir una mina es la FPR, donde $TPR$ y $FPR$ son las tasas de verdaderos positivos y de falsos positivos del modelo de predicción, respectivamente. La variable aleatoria de cada píxel puede modelarse como una variable de Bernoulli y, si suponemos que estas variables son independientes e idénticamente distribuidas, su suma tiene una distribución binomial.[^58] Como el número de píxeles es grande, podemos aproximar la suma con una normal. Así, $\widehat{y_{mt}}=y_{mt}TPR+y_{Nmt}FPR+\epsilon_{mt}$, donde $y_{mt}$ es el número real de píxeles con minería, $y_{Nmt}$ el número real de píxeles sin minería y $\epsilon_{mt} \sim N(0,y_{mt}TPR(1-TPR)+y_{Nmt}FPR(1-FPR))$. Por último, como el área total del municipio ($Y_m$) es fija ($y_{Nmt}=Y_m-y_{mt}$), podemos expresar así la fracción del área del municipio en la que el modelo predice que hay minería:

$$\frac{\widehat{y_{mt}}}{Y_m}= \frac{y_{mt}}{Y_m}\left( TPR-FPR \right)+ FPR+\upsilon_{mt} \qquad (9)$$

donde

$$\upsilon_{mt} \sim N \left(0,\frac{y_{mt}TPR(1-TPR)+y_{Nmt}FPR(1-FPR)}{Y^2_m} \right)$$

La fracción predicha sin procesar del área total del municipio que está explotada subestima la verdadera fracción explotada por un factor de (TPR-FPR) más un término de error aditivo de FPR. Por lo tanto, el coeficiente de la regresión subestimará el efecto de la reforma. Cuando usamos las predicciones como variable dependiente en nuestro análisis de regresión, los efectos fijos de municipio absorberán una FPR constante.

Para minimizar la suma de los errores al cuadrado, según la fórmula (9), el umbral óptimo para determinar si hay minería en un píxel es:

$$\rho^*= \operatorname*{arg\,min}_{\rho} \sum_m \left( TPR(\rho)\frac{y_{m,2010}}{Y_{m,2010}}+ FPR(\rho)\left(1-\frac{y_{m,2010}}{Y_{m,2010}} \right) -\frac{y_{m,2010}}{Y_{m,2010}} \right)^2 \qquad (10)$$

ya que 2010 es nuestro año de entrenamiento a partir del censo minero. Como la fracción del área total del municipio que está explotada es de alrededor del 1%, el error de nuestras predicciones es aproximadamente $1\% TPR+99\% FPR$. Por eso nuestro umbral (que se muestra como el punto grande en la Figura A.2) prioriza tener una FPR pequeña. Para que el análisis sea completo, en la sección de resultados presentamos regresiones tanto con las predicciones sin procesar como con las predicciones ajustadas mediante la fórmula (9).

## D.2. Ley débil de los grandes números para variables aleatorias de Bernoulli correlacionadas entre píxeles

El supuesto de independencia no es necesario para demostrar una versión más débil de la ley de los grandes números. Supongamos que $|cov(X_i,X_j)| \leq c^{dist(i,j)}$. Debemos encontrar una cota para $\sum_{j=1}^n cov(X_i,X_j)$. La mayor suma de covarianzas corresponderá a un píxel ubicado justo en el centro porque estará a la menor distancia de los demás píxeles. Para facilitar la exposición, supongamos que $n=(2k+1)^2$ y consideremos el píxel $i$ del centro. Este píxel tendrá sus 8 vecinos, los 16 píxeles que los rodean y así sucesivamente. La expresión exacta es:

$$\sum_{j=1}^n cov(X_i,X_j) \leq c+8c^2+16c^3+\ldots +8kc^{k+1}$$

Con algunas manipulaciones algebraicas se puede mostrar que

$$\sum_{j=1}^n cov(X_i,X_j) \leq c+\frac{8c^2(1-c^k)k}{1-c}$$

Mediante la desigualdad de Chebyshev obtenemos el resultado deseado.

[^1]: Medimos la minería ilegal según la definición del gobierno colombiano: “Es la minería desarrollada sin estar inscrita en el Registro Minero Nacional y, por lo tanto, sin título minero.” (Ministerio de Minas y Energia, 2003) \[p. 108\]. Según el Censo Minero de 2010, entre las minas sin título, el 85% evade el pago de regalías.

[^2]: El gobierno central distribuye el recaudo de regalías que no transfiere a los municipios mineros entre todos los municipios del país según indicadores socioeconómicos.

[^3]: Como se explica más adelante, la reforma no alteró la capacidad de los municipios para vigilar el cumplimiento de las normas, ya que es el gobierno central el que financia las fuerzas de policía locales y el ejército nacional.

[^4]: Esto tiene respaldo empírico en una encuesta a 18 autoridades locales; todas confirmaron que conocían la presencia de minería ilegal en sus jurisdicciones (Fedesarrollo, 2014).

[^5]: Al igual que en Slemrod y Yitzhaki (2002), el efecto de la reforma sobre la evasión depende de los supuestos sobre la forma funcional. Si la probabilidad de detección por parte del gobierno central y la sanción fueran constantes independientemente del tamaño de la mina, la reforma no tendría efecto. Sin embargo, las minas más grandes son más fáciles de observar y la legislación colombiana permite decomisar o destruir la maquinaria de las minas ilegales. Por tanto, suponemos que las minas más grandes tienen mayor probabilidad de ser detectadas y reciben una sanción mayor si las descubren (es decir, tienen más maquinaria).

[^6]: Esta estrategia de identificación es muy similar a la que emplea Sánchez de la Sierra (2020) en su estudio de la tributación de los minerales en la República Democrática del Congo. Sin embargo, aprovechamos la variación dentro de cada municipio en lugar de la variación entre municipios.

[^7]: Mientras que Cai y Treisman (2004) ofrecen ejemplos de casos concretos en los que los gobiernos locales ayudaron a las empresas a evadir impuestos y normas federales, aportamos evidencia causal mediante variación cuasiexperimental.

[^8]: En principio, la moral tributaria también podría explicar nuestros resultados; es decir, los ciudadanos evaden más porque el recaudo no se gasta en su municipio (Falkinger et al., 1988; Cullen et al., en prensa). Sin embargo, en nuestro contexto, menos del 20% de los dueños de minas son del municipio colombiano donde se ubica su mina (Fletcher y Saavedra, 2019), por lo que es poco probable que la moral tributaria explique nuestros resultados.

[^9]: Esto es común en los países en desarrollo. Las rentas totales de los recursos naturales representaron el 11.7% del PIB en los países de ingreso bajo (World Bank, 2017).

[^10]: Sin embargo, esto es común en muchos países. Por ejemplo, además de Colombia y Perú, en Brasil, Ecuador y Guyana todos los recursos minerales son propiedad del Estado, incluidos los minerales en la superficie y el subsuelo de los territorios indígenas. Véase <https://publications.wri.org/undermining_rights/data-and-findings>.

[^11]: Si el área del título está entre 2,000 y 5,000 hectáreas, el titular paga dos veces el salario mínimo legal por hectárea. En cambio, quienes tienen títulos mineros que cubren más de 5,000 hectáreas pagan tres veces el salario mínimo por hectárea (Agencia Nacional de Mineria, 2013).

[^12]: El precio que se utiliza para calcular el valor bruto es el precio promedio mensual de la Bolsa de Metales de Londres. Se considera que Colombia es tomadora de precios en todos los mercados de minerales, dada la escala de su producción (Fedesarrollo, 2014). Por ejemplo, Colombia representa el \~1% de la producción mundial de carbón y oro.

[^13]: La reforma exige destinar el 10% de las regalías a un fondo de ciencia, tecnología e innovación, el 10% a pensiones con financiación insuficiente y hasta el 30% a un fondo de ahorro y estabilización.

[^14]: Véase <https://www.sgr.gov.co/LinkClick.aspx?fileticket=bsf8qrvGVOg%3D&tabid=181> para la motivación de la reforma. Martinez (2019) presenta evidencia del mal manejo de los recursos de regalías.

[^15]: El Congreso aprobó la reforma seis meses antes de su implementación. Por tanto, no podemos descartar que los gobiernos locales hayan anticipado en alguna medida sus efectos. Sin embargo, sostenemos que el momento de la reforma es exógeno a la evolución de la minería ilegal. El Apéndice B.1 presenta una cronología detallada de la reforma.

[^16]: Aproximadamente el 90% de los ingresos de las autoridades locales proviene de transferencias del gobierno central, incluidas las regalías. La principal fuente de ingresos que recaudan las autoridades locales —sobre cuyo uso tienen discrecionalidad casi total— es el impuesto predial (Martinez, 2019).

[^17]: Las metas son una mortalidad infantil inferior al 1%, cobertura universal de salud, matrícula neta en primaria superior al 90%, acceso a agua potable superior al 70% y acceso a alcantarillado superior al 70%. Una vez cumplidas estas metas, los municipios deben destinar el 75% de los ingresos a estos servicios básicos y pueden utilizar el resto para la conservación y restauración ambiental, otros proyectos de educación y salud u otras obras públicas (Ministerio de Minas y Energia, 1995; Departamento Nacional de Planeación, 2007).

[^18]: Aunque una persona sea propietaria del terreno, necesita un título para extraer minerales porque el gobierno central es propietario de los minerales del subsuelo.

[^19]: Los requisitos de legalización del Código de Minas de 2001 eran estrictos y de las 2,845 solicitudes de legalización recibidas solo se aprobaron 23. De manera similar, el Código de Minas de 2010 generó 700 solicitudes, pero solo se aprobó una legalización. Finalmente, de las 150 explotaciones mineras con las que empezó un programa piloto de legalización en 2012, solo 25 seguían en el proceso al cabo de tres años y ninguna había cumplido todos los requisitos (The Global Initiative Against Transnational Organized Crime, 2016).

[^20]: Antes de que se expidiera la decisión de 2012, se debía decomisar la maquinaria, medida difícil de aplicar en regiones apartadas.

[^21]: Un aumento de los procesos disciplinarios también podría reflejar una respuesta del gobierno central para contrarrestar el menor esfuerzo de vigilancia de las autoridades locales. Sin embargo, dado que la Procuraduría es independiente del gobierno central, el aumento probablemente refleja un cambio en el comportamiento de las autoridades locales.

[^22]: Véase el artículo 315 de la Constitución de Colombia.

[^23]: El capital podría desplazarse entre países o minerales a causa de la reforma. Supongamos que solo se desplaza capital de minas legales (de lugares o minerales “de control” a lugares o minerales “tratados”). Ese desplazamiento iría en contra de las predicciones del modelo, pues aumentaría la proporción de minas ilegales en los lugares “de control”. Ocurre lo contrario si solo se desplaza capital ilegal.

[^24]: El Apéndice C.1 presenta una derivación detallada de esta expresión.

[^25]: El modelo supone que $K$ es exógeno y sigue una distribución uniforme. Las empresas no pueden fusionarse.

[^26]: Las inversiones discretas ilustran el caso de una valoración convexa. Por ejemplo, con un presupuesto pequeño solo se podría financiar una campaña de vacunación, mientras que con un presupuesto grande se podría construir un hospital, que es políticamente más visible. El municipio colombiano mediano gastó el 53% de los ingresos en proyectos “indivisibles”, como la construcción de un hospital o un puente.

[^27]: En el caso extremo en que los grupos armados tienen el control total y el gobierno central no puede destruir la maquinaria de la minería ilegal, todas las minas deberían ser ilegales ($S_{WP}(K) \geq 0, \forall K$), los mineros no pagan regalías y la reforma no debería tener ningún efecto. Sin embargo, este caso extremo no es lo que observamos en los datos: hay minas legales y se pagan regalías en municipios con grupos armados.

[^28]: Hacemos abstracción de una respuesta endógena de los grupos armados. No hay evidencia de que los grupos armados se hayan trasladado en respuesta a los cambios presupuestales de la reforma (la Tabla A.2 del Apéndice ofrece más detalles).

[^29]: <http://www.simco.gov.co/>

[^30]: El panel utiliza datos del Instituto Nacional de Estadística e Informática (INEI) del Perú y del Ministerio de Energía y Minas del Perú. En concreto, obtenemos los datos de población de (<http://proyectos.inei.gob.pe/web/poblacion/>) y la producción de minerales por municipio de (<http://mineria.minem.gob.pe/detalle-estadistica/?id=12501>).

[^31]: LANDSAT 7 capta distintas longitudes de onda en distintas bandas. En concreto, utilizamos la banda 1 (azul), la banda 2 (verde), la banda 3 (rojo), la banda 4 (infrarrojo cercano), la banda 5 (infrarrojo de onda corta 1) y la banda 7 (infrarrojo de onda corta 2). El Land Processes Distributed Active Archive Center (LP DAAC), ubicado en USGS/EROS, Sioux Falls, Dakota del Sur, distribuye estos datos. Véase <http://lpdaac.usgs.gov> para más detalles.

[^32]: El nombre “árbol” proviene de la representación gráfica de las reglas de decisión binaria anidadas.

[^33]: La desventaja de usar las probabilidades sin procesar es que la medida de la fracción del área que se explota se verá afectada por la probabilidad que el modelo asigna a los píxeles sin minería. Como prueba de robustez, presentamos los resultados con la probabilidad sin procesar. Los resultados son cualitativamente similares.

[^34]: La TPR es similar (26%) cuando probamos nuestro modelo con las minas ilegales de oro que la UNODC identificó mediante inspección manual (UNODC, 2016).

[^35]: Suavizamos nuestras predicciones para evitar que los píxeles alternen repetidamente entre las categorías “con minería” y “sin minería” por errores de predicción. Para ello, calculamos la secuencia monótona de 0 (sin minería) y 1 (con minería) más cercana al vector de predicciones de cada píxel a lo largo del tiempo.

[^36]: Tierra Minada es una organización sin ánimo de lucro que digitalizó los registros oficiales del Catastro Minero Colombiano. La base de datos completa se puede descargar de <https://sites.google.com/site/tierraminada/>

[^37]: Consultado a través de Global Forest Watch el 22 de mayo de 2016. [www.globalforestwatch.org](https://www.globalforestwatch.org)

[^38]: Intentamos predecir qué mineral se extrae en cada zona con un modelo de aprendizaje automático, pero la predicción no fue suficientemente precisa. Véase la Figura A.3 del Apéndice.

[^39]: Brasil era otro candidato para servir de control, pero no es miembro de la Comunidad Andina y, por lo tanto, no está afectado por la norma que permite la destrucción de la maquinaria de minería ilegal en el sitio. Venezuela y Ecuador tienen niveles similares de producción de minerales, pero no tienen disponibles mapas/shapefiles de los títulos mineros legales.

[^40]: No se aceptaron solicitudes de títulos mineros entre el 2 de febrero de 2011 y el 2 de julio de 2013. Esto se debió a la Ley 1382 de 2010, que ordenó actualizar la plataforma que se utilizaba para otorgar y archivar los títulos. Es poco probable que esta interrupción haya tenido un efecto inmediato sobre la minería ilegal, debido al lapso entre la solicitud de un título y su otorgamiento o denegación (que en promedio superaba un año antes de la interrupción). El Apéndice B.2 ofrece más detalles.

[^41]: Aunque no tenemos datos de minas peruanas de 2010 para entrenar el modelo, encontramos algunos datos sobre la ubicación de 213 píxeles con minería en la Amazonía peruana en agosto de 2020 (<http://rami.servirglobal.net/>). Cuando comparamos las minas peruanas de 2020 con nuestras predicciones para 2014, la tasa de verdaderos positivos es un 20% menor que en Colombia.

[^42]: No tenemos datos de Perú sobre $Z_m$, por lo que no podemos incluir $\textit{Después}_t\times Z_{m}$. Como resultado, los coeficientes de la interacción deben interpretarse como el efecto en relación con el municipio promedio de Perú (y no en relación con un municipio con las mismas características).

[^43]: Sesenta por ciento frente al 32%. La diferencia entre la TPR y la FPR es directamente proporcional a la estimación del área explotada ilegalmente. Ajustar la medida sin procesar de la fracción del área del municipio que se explota, mediante la fórmula de la Ecuación (9), da resultados similares (Tabla A.8, Columna 6). El Apéndice D.1 ofrece más detalles.

[^44]: Una posible preocupación es que la norma de la Comunidad Andina que permite la destrucción de la maquinaria de minería ilegal en el sitio después de 2012 explique el cambio en la minería ilegal entre minerales. Sin embargo, en la mayoría de los casos, las acciones policiales contra la minería ilegal se dirigen contra la minería ilegal de oro. Por ejemplo, obtuvimos información de todos los operativos policiales contra la minería ilegal realizados entre enero de 2014 y agosto de 2014. De estos, ocho veces más acciones corresponden a sitios de extracción de oro que de carbón. La reforma hizo más eficaces estas acciones y, por tanto, si acaso, afectó más a la minería de oro.

[^45]: El mapa de potencial minero (Figura D.7) no contiene información sobre los demás minerales de mayor extracción de la Tabla A.5, como la arcilla o la arena.

[^46]: Los ataques solo se utilizan durante la conquista o la defensa militar y no necesariamente reflejan presencia. Por ejemplo, en Puerto Boyacá, municipio muy conocido por haber estado bajo control paramilitar durante muchos años, no hubo un solo ataque de los paramilitares mientras controlaron la zona.

[^47]: Se denegó nuestra solicitud de datos longitudinales sobre operativos de la Policía Nacional para estudiar estas conjeturas.

[^48]: Véase la Sección C.3 para los detalles del cálculo.

[^49]: <http://articles.economictimes.indiatimes.com/2016-04-12/news/72266895_1_minor-minerals-major-minerals-sand-mining>

[^50]: Esto también se refleja en la proporción de visitas de fiscalización —inspecciones en las que la agencia verifica que las empresas mineras cumplan la normativa—, que fue de alrededor del 60% en 2005 y del 70% en 2010.

[^51]: Suponemos que la autoridad local observa sin costo toda la actividad minera en su municipio. Una encuesta a 18 autoridades locales respalda empíricamente este supuesto, pues todas confirmaron que tenían conocimiento de la presencia de minería ilegal en sus jurisdicciones (Fedesarrollo, 2014). Para un caso detallado, véanse Giraldo (2013) y <http://www.elpais.com.co/elpais/colombia/noticias/informe-exclusivo-denuncian-mafia-detras-mina-san-antonio-santander-quilichao>. En teoría, en un modelo con esfuerzo endógeno para observar las minas ilegales, el nivel de minería ilegal es mayor, pero el cambio en la minería ilegal con la reforma es de magnitud similar.

[^52]: Las predicciones sobre el aumento del excedente de la minería ilegal no requieren supuestos sobre el modelo de negociación. En la Figura C.1 del Apéndice suponemos una negociación de Nash con poder de negociación constante antes y después de la reforma.

[^53]: Si el soborno se pagara a un agente cuyo pago no dependiera del presupuesto municipal, entonces la reforma no afectaría la minería ilegal en este marco.

[^54]: En la mayoría de los casos, la Policía Nacional destruye la maquinaria, pero no realiza más investigaciones. Por tanto, modelamos $V$ como cero.

[^55]: Lo mismo ocurre con una función cuyo punto de referencia se basa en lo que recibía el municipio antes de la reforma.

[^56]: Antes de utilizar los datos del censo, excluimos las minas con coordenadas fuera del municipio indicado, con datos faltantes o con coordenadas incoherentes (por ejemplo, valores de minutos o segundos que no están entre 0 y 60).

[^57]: Banda 1 (azul), banda 2 (verde), banda 3 (rojo), banda 4 (infrarrojo cercano), banda 5 (infrarrojo de onda corta 1) y banda 7 (infrarrojo de onda corta 2).

[^58]: No necesitamos suponer independencia para demostrar una versión más débil de la ley de los grandes números si suponemos que la correlación entre píxeles distantes disminuye geométricamente con la distancia. El Apéndice D.2 ofrece más detalles.
