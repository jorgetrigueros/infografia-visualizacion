---
theme: dashboard
title: CO₂ por país
toc: false
---

# Evolución mundial de las emisiones de CO₂

**Exploración interactiva de las emisiones de dióxido de carbono por países entre 1950 y 2019.**

Esta visualización permite analizar la distribución geográfica de las emisiones, comparar diferentes indicadores y explorar su evolución histórica mediante filtros interactivos.

```js
// Importamos Observable Plot para crear las visualizaciones
import * as Plot from "npm:@observablehq/plot";

// Importamos Inputs para construir los controles interactivos
import * as Inputs from "npm:@observablehq/inputs";

// Cargamos los datos históricos de emisiones de CO₂
const datos = await FileAttachment("data/co2_clean.csv")
  .csv({typed: true});

// Cargamos la geometría de los países del mundo
const mundo = await FileAttachment("countries.geojson")
  .json();


// Obtenemos los años disponibles
const anios = datos
  .map(d => d.year)
  .filter(Number.isFinite);

// Obtenemos las propiedades de los países del GeoJSON
const propiedadesGeoJSON = Object.keys(
  mundo.features[0].properties
);

```
```js

// Selector del año que se mostrará en el mapa
const anioSeleccionado = view(
  Inputs.range([1950, 2019], {
    value: 2019,
    step: 1,
    label: "Año",
    width: 400
  })
);

// Selector de la variable que se representará en el mapa
const metricaSeleccionada = view(
  Inputs.radio(
    [
      "co2_per_capita",
      "co2",
      "share_global_co2"
    ],
    {
      value: "co2_per_capita",
      label: "Métrica",
      format: d => ({
        co2_per_capita: "Emisiones per cápita (t/hab)",
        co2: "Emisiones totales (Mt)",
        share_global_co2: "Cuota global (%)"
      })[d]
    }
  )
);

// Umbral mínimo de emisiones per cápita
const umbralMinimo = view(
  Inputs.range([0, 50], {
    value: 0,
    step: 0.1,
    label: "Umbral mínimo de CO₂ per cápita (t/hab)",
    width: 400
  })
);

// Obtenemos los nombres únicos de los países
const paisesDisponibles = Array.from(
  new Set(
    datos
      .filter(d => d.iso_code && d.country)
      .map(d => d.country)
  )
).sort((a, b) => a.localeCompare(b, "es"));

// Selector del país que queremos destacar
const paisSeleccionado = view(
  Inputs.select(
    ["Todos los países", ...paisesDisponibles],
    {
      value: "Todos los países",
      label: "País",
      width: 300
    }
  )
);


// Selector de la región geográfica del mapa
const regionSeleccionada = view(
  Inputs.select(
    [
      "Mundo completo",
      "Europa",
      "Asia",
      "América",
      "África",
      "Oriente Medio"
    ],
    {
      value: "Mundo completo",
      label: "Región",
      width: 300
    }
  )
);

```

```js
// Definimos las áreas geográficas que utilizaremos para encuadrar el mapa
const dominiosRegionales = {

  "Mundo completo": null,

  "Europa": {
    type: "MultiPoint",
    coordinates: [
      [-12, 34],
      [40, 72]
    ]
  },

  "Asia": {
    type: "MultiPoint",
    coordinates: [
      [25, -10],
      [180, 75]
    ]
  },

  "América": {
    type: "MultiPoint",
    coordinates: [
      [-170, -55],
      [-30, 75]
    ]
  },

  "África": {
    type: "MultiPoint",
    coordinates: [
      [-20, -35],
      [55, 38]
    ]
  },

  "Oriente Medio": {
    type: "MultiPoint",
    coordinates: [
      [25, 10],
      [65, 45]
    ]
  }

};

// Obtenemos la evolución histórica del país seleccionado  ---------------- NUEVO
const datosHistoricosPais = datos
  .filter(d =>
    d.iso_code === codigoISOSeleccionado &&
    d.year >= 1950 &&
    d.year <= 2019 &&
    Number.isFinite(d[metricaSeleccionada])
  )
  .sort((a, b) => a.year - b.year);

// Obtenemos el dominio geográfico correspondiente a la región seleccionada
const dominioSeleccionado = dominiosRegionales[regionSeleccionada];
```



```js
// Creamos un índice utilizando el código ISO y el año
const datosPorPaisAnio = new Map(
  datos
    .filter(d =>
      d.iso_code &&
      Number.isFinite(d.year)
    )
    .map(d => [
      `${d.iso_code}-${d.year}`,
      d
    ])
);
```

```js
// Incorporamos los datos del año seleccionado a las geometrías
const paisesAnio = {
  ...mundo,

  features: mundo.features.map(pais => {

    // Obtenemos el código ISO-3 del país
    const codigoISO =
      pais.properties["ISO3166-1-Alpha-3"];

    // Buscamos sus datos para el año seleccionado
    const registro = datosPorPaisAnio.get(
      `${codigoISO}-${anioSeleccionado}`
    );

    return {
      ...pais,

      properties: {
        ...pais.properties,

        // Código ISO
        iso_code: codigoISO,

        // Variables estadísticas
        co2: registro?.co2,
        co2_per_capita: registro?.co2_per_capita,
        share_global_co2: registro?.share_global_co2,
        population: registro?.population
      }
    };
  })
};

```

```js
// Países que cumplen el umbral mínimo de emisiones per cápita
const paisesFiltrados = {
  ...paisesAnio,

  features: paisesAnio.features.filter(pais =>
    Number.isFinite(pais.properties.co2_per_capita) &&
    pais.properties.co2_per_capita >= umbralMinimo
  )
};

// Países que no cumplen el umbral o no tienen datos
const paisesNoFiltrados = {
  ...paisesAnio,

  features: paisesAnio.features.filter(pais =>
    !Number.isFinite(pais.properties.co2_per_capita) ||
    pais.properties.co2_per_capita < umbralMinimo
  )
};
```
## Panel de controles

```js
// Creamos una correspondencia entre el nombre del país y su código ISO
const codigoISOSeleccionado = new Map(
  datos
    .filter(d => d.country && d.iso_code)
    .map(d => [d.country, d.iso_code])
).get(paisSeleccionado);

// Configuramos la información que se mostrará según la métrica seleccionada
const configuracionMetrica = {
  co2_per_capita: {
    etiqueta: "Emisiones per cápita",
    unidad: "t/hab"
  },

  co2: {
    etiqueta: "Emisiones totales",
    unidad: "Mt"
  },

  share_global_co2: {
    etiqueta: "Cuota global",
    unidad: "%"
  }
};

// Obtenemos la configuración de la métrica activa
const metricaActual = configuracionMetrica[metricaSeleccionada];

```

```js
// Filtramos los países que tienen un valor válido para la métrica seleccionada
const paisesConMetrica = {
  ...paisesAnio,

  features: paisesAnio.features.filter(pais =>
    Number.isFinite(pais.properties[metricaSeleccionada])
  )
};

// Países que superan el umbral y tienen datos de la métrica
const paisesMetricaFiltrados = {
  ...paisesConMetrica,

  features: paisesConMetrica.features.filter(pais =>
    Number.isFinite(pais.properties.co2_per_capita) &&
    pais.properties.co2_per_capita >= umbralMinimo
  )
};

// Países que no superan el umbral o no tienen datos de la métrica
const paisesMetricaNoFiltrados = {
  ...paisesAnio,

  features: paisesAnio.features.filter(pais =>
    !Number.isFinite(pais.properties[metricaSeleccionada]) ||
    !Number.isFinite(pais.properties.co2_per_capita) ||
    pais.properties.co2_per_capita < umbralMinimo
  )
};

// Identificamos el país seleccionado para destacarlo en el mapa
const paisDestacado = {
  ...paisesAnio,

  features: paisesAnio.features.filter(pais =>
    pais.properties.iso_code === codigoISOSeleccionado
  )
};
```

```js
// Creamos el mapa coroplético interactivo
display(

  Plot.plot({

    // Dimensiones y aspecto visual
    width: 1000,
    height: 550,

    margin: 10,

    style: {
      background: "#F5F3EE",
      color: "#171717",
      fontFamily: "Inter, sans-serif"
    },

    // Proyección cartográfica y encuadre de la región seleccionada
    projection: {
      type: "equal-earth",

      ...(dominioSeleccionado
        ? { domain: dominioSeleccionado }
        : {})
    },

    // Escala cromática
    color: {
      type: "quantile",
      n: 7,
      scheme: "YlOrRd",
      label: `${metricaActual.etiqueta} (${metricaActual.unidad})`,
      legend: true
    },

    marks: [

      // Países que no cumplen el umbral o carecen de datos
      Plot.geo(paisesMetricaNoFiltrados, {
        fill: "#D8D6D0",
        stroke: "#F5F3EE",
        strokeWidth: 0.4
      }),

      // Países que cumplen el umbral
      Plot.geo(paisesMetricaFiltrados, {
        fill: d => d.properties[metricaSeleccionada],
        stroke: "#F5F3EE",
        strokeWidth: 0.4,

        // Información al pasar el cursor
        title: d => {

          const p = d.properties;

          const formato = new Intl.NumberFormat("es-ES", {
            maximumFractionDigits: 2
          });

          const entero = new Intl.NumberFormat("es-ES", {
            maximumFractionDigits: 0
          });

          return [
            p.name,
            `Código ISO: ${p.iso_code}`,
            `CO₂ per cápita: ${Number.isFinite(p.co2_per_capita) ? formato.format(p.co2_per_capita) + " t/hab" : "Sin datos"}`,
            `CO₂ total: ${Number.isFinite(p.co2) ? formato.format(p.co2) + " Mt" : "Sin datos"}`,
            `Cuota global: ${Number.isFinite(p.share_global_co2) ? formato.format(p.share_global_co2) + " %" : "Sin datos"}`,
            `Población: ${Number.isFinite(p.population) ? entero.format(p.population) : "Sin datos"}`
          ].join("\n");
        }
      }),

      // Contorno del país seleccionado
      Plot.geo(paisDestacado, {
        fill: "none",
        stroke: "#171717",
        strokeWidth: 2.2
      })

    ]

  })

);
```

```js
// Mostramos un mensaje si no se ha seleccionado ningún país
if (paisSeleccionado === "Todos los países") {

  display("Selecciona un país para consultar su evolución histórica.");

} else if (datosHistoricosPais.length === 0) {

  display("No hay datos históricos disponibles para este país y esta métrica.");

} else {

  // Creamos el gráfico de evolución histórica
  display(

    Plot.plot({

      // Dimensiones
      width: 1000,
      height: 350,

      marginLeft: 75,
      marginBottom: 45,
      marginTop: 25,

// Estilo visual
style: {
  background: "#F5F3EE",
  color: "#171717",
  fontFamily: "Inter, sans-serif",

  // Fondo claro y texto oscuro para los tooltips
  "--plot-background": "#FFFFFF"
},

      // Configuración de los ejes
      x: {
        label: "Año",
        tickFormat: d => d,
        grid: false
      },

      y: {
        label: `${metricaActual.etiqueta} (${metricaActual.unidad})`,
        grid: true,
        zero: true
      },

      marks: [

        // Línea de referencia en el valor cero
        Plot.ruleY([0], {
          stroke: "#A8A69F",
          strokeWidth: 0.8
        }),

        // Evolución histórica de las emisiones
        Plot.lineY(datosHistoricosPais, {
          x: "year",
          y: d => d[metricaSeleccionada],
          stroke: "#D65A31",
          strokeWidth: 2.5
        }),

        // Puntos correspondientes a cada año
        /*
        Plot.dot(datosHistoricosPais, {
          x: "year",
          y: d => d[metricaSeleccionada],
          r: 2.5,
          fill: "#D65A31",
          tip: true,
          title: d =>
            `${d.country}\nAño: ${d.year}\n${metricaActual.etiqueta}: ${d[metricaSeleccionada]} ${metricaActual.unidad}`
        }),*/

// Puntos correspondientes a cada año
Plot.dot(datosHistoricosPais, {
  x: "year",
  y: d => d[metricaSeleccionada],
  r: 2.5,
  fill: "#D65A31"
}),

// Tooltip personalizado con fondo claro y texto oscuro
Plot.tip(
  datosHistoricosPais,
  Plot.pointer({

    x: "year",
    y: d => d[metricaSeleccionada],

    // Información que aparecerá al situar el cursor
    title: d => [
      d.country,
      `Año: ${d.year}`,
      `${metricaActual.etiqueta}: ${new Intl.NumberFormat("es-ES", {
        maximumFractionDigits: 2
      }).format(d[metricaSeleccionada])} ${metricaActual.unidad}`
    ].join("\n"),

    // Estilo del recuadro
    fill: "#FFFFFF",
    fillOpacity: 1,
    stroke: "#A8A69F",
    strokeWidth: 1,

    // Estilo del texto
    fontFamily: "Inter, sans-serif",
    fontSize: 12,
    lineHeight: 1.4,
    textPadding: 10

  })
),        

        // Indicador del año seleccionado en el mapa
        Plot.ruleX([anioSeleccionado], {
          stroke: "#171717",
          strokeDasharray: "4,4",
          strokeWidth: 1.5
        })

      ]

    })

  );

}
```

---

## Metodología y fuentes de datos

### Procedencia de los datos

Los datos estadísticos utilizados en esta visualización proceden de
[Our World in Data (OWID)](https://ourworldindata.org/),
una plataforma de investigación y divulgación que recopila,
procesa y publica conjuntos de datos sobre diferentes problemas
globales.

En particular, se ha utilizado el conjunto de datos
[CO₂ and Greenhouse Gas Emissions](https://catalog.ourworldindata.org/emissions/owid_co2/),
que reúne información histórica sobre las emisiones de dióxido
de carbono por países y otros indicadores relacionados.

Los datos originales de emisiones de CO₂ proceden principalmente
del Global Carbon Project, mientras que los indicadores derivados,
como las emisiones per cápita, incorporan también información
demográfica procedente de distintas fuentes.

### Periodo de análisis

La visualización comprende el periodo 1950-2019 y permite
explorar la evolución de las emisiones mediante un selector
temporal interactivo.

### Indicadores representados

Se han seleccionado tres indicadores:

- **Emisiones de CO₂ per cápita:** emisiones medias por habitante,
  expresadas en toneladas por habitante (t/hab).
- **Emisiones totales de CO₂:** volumen total de emisiones
  de un país, expresado en millones de toneladas (Mt).
- **Cuota global de emisiones:** porcentaje que representan
  las emisiones de cada país respecto al total mundial (%).

### Tratamiento y representación

Los datos se han organizado por país y año, utilizando los
códigos ISO de tres letras para relacionarlos con las geometrías
geográficas del mapa mundial.

Los registros sin valores disponibles se representan en gris.
Asimismo, se incorpora un umbral mínimo de emisiones per cápita
que permite filtrar los países según el valor seleccionado.

### Fuentes

- Our World in Data. *CO₂ and Greenhouse Gas Emissions Dataset*.
  https://catalog.ourworldindata.org/emissions/owid_co2/

- Global Carbon Project. *Global Carbon Budget*.
  https://globalcarbonbudget.org/








