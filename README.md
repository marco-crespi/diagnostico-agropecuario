# Diagnóstico de datos de un establecimiento agropecuario

**Caso de estudio · Proyecto personal · 10/2026–11/2026**

Marco Crespi · [LinkedIn](https://www.linkedin.com/in/marco-crespi-)

Dirigí el análisis y lo ejecuté con IA (Claude y Claude Code). Definí las preguntas, las reglas de validación y la escala de confianza, aporté los datos de campo y controlé la calidad. La IA escribió y ejecutó el código.

---

## Contexto y preguntas de decisión

Un establecimiento agrícola-ganadero de ~220 ha en la provincia de Buenos Aires tenía que elegir qué hacer con su tierra: mantener el esquema actual de uso, alquilarla o sembrarla por cuenta propia. Casi no había registros propios (rindes por lote, costos o ventas), así que el diagnóstico se armó con datos abiertos.

1. ¿Cuánta superficie se siembra de verdad, año tras año, y cuánta más se podría sembrar?
2. ¿Cómo cambió el uso del suelo y qué explica sus caídas?
3. ¿Dónde está el riesgo de siembra: en la sequía o en el exceso de agua?
4. ¿Qué camino conviene y con qué rango llegar a una negociación?

## Hallazgos

- **~65% del campo se siembra de forma estable**: tuvo ciclo de cultivo en al menos 3 de las últimas 5 campañas. La clasificación que da ese número coincide con MapBiomas: r = 0,89 entre los % de cultivo de cada lote en cada campaña. MapBiomas, por su lado, da ~65% de cultivo en 2025.
- **Entre 2005 y 2010 pasó de pasto a agricultura.** Los cultivos subieron de menos del 5% a ~70% de la superficie; hoy ocupan ~65%.
- **La caída de 2012–2015, de 73% a 51% cultivado, fue propia del establecimiento**, porque en la zona la soja siguió creciendo. La causa no está confirmada.
- **En 2016–2025, el 56% del campo se cultivó los 10 años y el 33% nunca.**
- **Entre el 7% y el 10% es suelo apto sin cultivo**, un margen que hay que evaluar en el terreno.
- **Solo ~47% tiene riesgo bajo de siembra y ~21% es valle no apto.** En las sequías, el pico de verdor cae entre 8% y 19% en las zonas altas y medias, y casi nada en el valle. Las zonas altas sufren la sequía y las bajas, el exceso de agua.
- **Económico:** comparé los tres caminos con un modelo de escenarios (pesimista, promedio y favorable) y propuse una zona de negociación. Las cifras no se publican.

## Gráficos

### 1. Uso del suelo, 1985–2025

![Evolución del uso del suelo 1985-2025](evolucion_uso_suelo.png)

#### Cómo leerlo
Muestra qué parte del campo tuvo cada uso en cada año; la franja azul es la agricultura. Sale de MapBiomas (píxeles de 30 m, con imágenes Landsat), contando solo la parte de cada píxel que cae dentro del campo. Limitación: MapBiomas no publica la precisión de cada clase, así que conviene no leer los cambios chicos de un año a otro.

### 2. Firma satelital del cultivo y de la cobertura permanente

![Firma satelital del cultivo y de la cobertura permanente](firma_satelital_ndvi.png)

#### Cómo leerlo
Muestra el verdor de dos zonas del campo en la campaña 2024/25: cuanto más alta la línea, más vegetación verde. Cada punto es el NDVI promedio de la zona en una imagen Sentinel-2 con al menos 80% de píxeles válidos. Limitación: son dos zonas con mezcla de usos (90% y 59%), no los píxeles de una sola clase, y es una sola campaña.

### 3. Coincidencia entre Sentinel-2 y MapBiomas

![Coincidencia entre Sentinel-2 y MapBiomas por campaña](validacion_fuentes.png)

#### Cómo leerlo
Muestra en qué % de los píxeles la clasificación por verdor y MapBiomas dicen lo mismo, en cada campaña. De los píxeles que MapBiomas marca como cultivo o como pastura/pastizal, se cuenta en cuántos el verdor da la clase equivalente: ciclo de cultivo o cobertura permanente. Limitación: compara dos estimaciones satelitales entre sí, no contra el terreno, y en sequías fuertes el verdor confunde pasturas con cultivos.

### 4. Riesgo de siembra

![Riesgo de siembra por clase](riesgo_siembra.png)

#### Cómo leerlo
Muestra qué parte del campo cae en cada clase de riesgo de siembra. Combina el riesgo de exceso de agua (según el relieve y el suelo) con el de sequía (cuánto cayó el verdor en las campañas secas 2017/18 y 2022/23); el suelo que se inunda seguido queda como valle no apto. Limitación: su confianza es de 2 sobre 5, porque hay solo dos campañas secas y el verdor no es rinde.

## Método

- **Fuentes abiertas:**
  - MapBiomas Argentina, Colección 3: uso del suelo de 1985 a 2025, con los píxeles recortados a los límites del campo.
  - Copernicus Sentinel-2 L2A, vía Microsoft Planetary Computer: de 554 fechas entre 2015 y 2026, se usaron las 382 que tenían al menos 80% de píxeles válidos.
  - Suelos INTA 1:50.000, relieve FABDEM y Copernicus GLO-30, y soja GLAD/UMD.
  - Como contexto, sin publicarlas: series climáticas, estadísticas agrícolas oficiales y modelos públicos de márgenes.
- **Reglas de clasificación con el NDVI (índice de verdor):**
  - *Ciclo de cultivo:* un pico de 0,65 o más, precedido de suelo desnudo (menos de 0,30) dentro de los 150 días anteriores.
  - *Cobertura permanente:* sin ciclo de cultivo y con un mínimo de 0,35 o más.
  - *Siembra estable:* con ciclo de cultivo en al menos 3 de las últimas 5 campañas.
- **Validación cruzada:** la clasificación por verdor se comparó con MapBiomas de dos formas: píxel a píxel en cada campaña, contra el mapa de su primer año (86–95% de coincidencia en 8 de 11 campañas), y por lote y campaña (r = 0,89 en 77 pares, con un error medio de 7,7 puntos porcentuales). Cuando las fuentes no coincidían, se buscó la causa antes de usar el número.
- **Escala de confianza de 1 a 5:** va de hipótesis (1) a documento original (5). Cada resultado hereda la confianza de su entrada más débil. Lo geoespacial quedó en 3, el riesgo de siembra en 2 y lo económico entre 1 y 2.

## Cómo dirigí el trabajo con IA

El código (Python) y las planillas los escribió y ejecutó la IA: Claude Code hizo lo geoespacial y Claude, los modelos económicos. Mi trabajo fue dirigir y controlar:

- **Preguntas:** definí las preguntas de decisión, el alcance y qué decisión alimenta cada análisis.
- **Reglas:**
  - los umbrales de clasificación;
  - qué cuenta como dato verificado;
  - "NO DOCUMENTADO" en lugar de suponer;
  - una versión nueva cada vez que se corrige un resultado ya entregado, sin pisar el anterior.
- **Matriz de comparaciones no válidas:** 38 casos que no se pueden comparar sin un ajuste previo. Por ejemplo, la superficie administrativa con la superficie medida, o el doble cultivo con MapBiomas, que no tiene esa clase.
- **Control de calidad:**
  - una ficha por análisis, con pregunta, fuentes, umbrales, controles, confianza y limitaciones;
  - validación cruzada entre fuentes;
  - revisión de cada resultado antes de usarlo.
- **Datos de campo:** aporté lo que no está en ninguna fuente abierta: conocimiento del terreno y registros propios.

## Entregable

Un informe de 15 páginas para decisores no técnicos, generado con IA bajo mi dirección. No se publica.

## Limitaciones

- **Alquilar contra sembrar:** la comparación es sensible a los costos fijos del dueño. Según qué parte de esos costos se siga pagando al alquilar, puede convenir uno u otro camino. Hay que separarlos antes de sacar una conclusión.
- **Lo económico sale de modelos públicos y referencias de mercado**, no de costos ni rindes reales del establecimiento. Además, no se pudo verificar ningún alquiler de mercado. Por eso su confianza es de 1 a 2.
- **El NDVI no dice qué cultivo hay** y sus umbrales son una regla del proyecto, sin validación en el terreno. En sequías fuertes, las pasturas que se secan y rebrotan parecen cultivo (2022/23). La campaña 2015/16 tiene pocas imágenes, y la baja coincidencia de 2021/22 no tiene una causa documentada.
- **MapBiomas Colección 3 no publica la precisión de cada clase.**
- **El gráfico de firma satelital usa dos áreas representativas del campo**, no el promedio de los píxeles de cada clase.
- **Las causas que se mencionan son asociaciones**, no relaciones probadas. Por ejemplo, la de la caída de 2012–2015.

## Qué no se publica y por qué

No se publican la ubicación, los límites ni los mapas del establecimiento, ni las superficies exactas, los montos, los datos crudos o el código. Es información económica privada de los propietarios y de terceros, y la forma de un campo alcanza para ubicarlo. Por eso todo se muestra en % de la superficie y sin mapas.

## Glosario

- **NDVI (índice de verdor):** número entre −1 y 1 que se calcula con la luz roja y la infrarroja que refleja la superficie: (infrarrojo − rojo) ÷ (infrarrojo + rojo). La vegetación verde y activa da valores altos, en general más de 0,6, y el suelo desnudo da valores bajos, menos de 0,3.
- **Sentinel-2:** dos satélites del programa europeo Copernicus que fotografían cada zona más o menos cada 5 días, con píxeles de 10 m. Las imágenes son gratuitas. Hasta 2017 había un solo satélite en órbita; por eso 2015/16 tiene pocas imágenes.
- **MapBiomas:** iniciativa de universidades, ONG y empresas que publica mapas anuales y gratuitos de uso y cobertura del suelo, hechos con imágenes Landsat de 30 m. Acá se usó la Colección 3 de Argentina, que va de 1985 a 2025.
- **Coincidencia píxel a píxel:** de los píxeles que MapBiomas marca como cultivo o como pastura/pastizal, el % en que la clasificación por verdor dice lo mismo. Los píxeles que el verdor no puede clasificar cuentan como desacuerdo.
- **r de Pearson:** mide si dos series de números suben y bajan juntas. Va de −1 a 1: 1 significa que se mueven juntas a la perfección y 0, que no hay relación lineal. No dice si los valores son iguales; para eso se mira el error medio.
