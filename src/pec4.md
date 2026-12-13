---
theme: dashboard
title: CO₂ per cápita (2019)
toc: false
---

# Emisiones de CO₂ per cápita en el mundo (2019)

**Distribución geográfica de las emisiones de dióxido de carbono por habitante durante 2019.**

La intensidad del color representa el nivel de emisiones de cada país. Los tonos más oscuros corresponden a valores más elevados.


```js
import * as Plot from "npm:@observablehq/plot";
```

```js
const datos = await FileAttachment("data/co2_2019_clean.csv")
  .csv({typed: true});

const mundo = await FileAttachment("countries.geojson")
  .json();
```

```js
const emisionesPorPais = new Map(
  datos
    .filter(d => d.year === 2019 && Number.isFinite(d.co2_per_capita))
    .map(d => [d.iso_code, d.co2_per_capita])
);

const paises = {
  ...mundo,
  features: mundo.features.map(pais => {
    const codigoISO = pais.properties["ISO3166-1-Alpha-3"];

    return {
      ...pais,
      properties: {
        ...pais.properties,
        co2_per_capita: emisionesPorPais.get(codigoISO)
      }
    };
  })
};
```

```js

// Separamos los países que tienen datos
const paisesConDatos = {
  ...paises,
  features: paises.features.filter(d =>
    Number.isFinite(d.properties.co2_per_capita)
  )
};

// Separamos los países que no tienen datos
const paisesSinDatos = {
  ...paises,
  features: paises.features.filter(d =>
    !Number.isFinite(d.properties.co2_per_capita)
  )
};

// Generamos y mostramos el mapa
display(
  Plot.plot({

    width: 1000,
    height: 550,
    margin: 25,

    projection: "equal-earth",

    color: {
      type: "quantile",
      n: 7,
      scheme: "YlOrRd",
      legend: true,
      label: "Emisiones de CO₂ per cápita"
    },

    marks: [

      // Países sin datos: color gris
      Plot.geo(paisesSinDatos, {
        fill: "#D9D9D9",
        stroke: "#FFFFFF",
        strokeWidth: 0.4
      }),

      // Países con datos: escala de colores
      Plot.geo(paisesConDatos, {
        fill: d => d.properties.co2_per_capita,
        stroke: "#FFFFFF",
        strokeWidth: 0.4,

        title: d =>
          `${d.properties.name}: ${d.properties.co2_per_capita.toFixed(2)}`,

        tip: true
      })

    ]

  })
);

```

## Los diez países con mayores emisiones per cápita


El gráfico muestra los diez países con los valores más elevados de emisiones de CO₂ por habitante en 2019. La ordenación permite comparar sus niveles e identificar las diferencias entre ellos.

```js

// Seleccionamos los diez países con mayores emisiones per cápita
const top10 = datos
  .filter(d =>
    d.year === 2019 &&
    Number.isFinite(d.co2_per_capita)
  )
  .sort((a, b) => b.co2_per_capita - a.co2_per_capita)
  .slice(0, 10);

// Generamos el gráfico de barras horizontal
display(
  Plot.plot({

    // Dimensiones y presentación general
    width: 1000,
    height: 430,
    marginLeft: 155,
    marginRight: 40,
    marginTop: 20,
    marginBottom: 55,

    style: {
      background: "#F5F3EE",
      color: "#ff0000",
      fontFamily: "Inter, sans-serif",
      fontSize: "13px"
    },

    // Configuración del eje horizontal
    x: {
      label: "Emisiones de CO₂ per cápita",
      grid: true,
      tickFormat: d => d.toLocaleString("es-ES", {
        maximumFractionDigits: 1
      })
    },

    // Configuración del eje vertical
    y: {
      label: null
    },

    // Elementos del gráfico
    marks: [

      // Línea de referencia en el valor cero
      Plot.ruleX([0], {
        stroke: "#252525",
        strokeOpacity: 0.5
      }),

      // Barras de los diez países
      Plot.barX(top10, {
        x: "co2_per_capita",
        y: "country",

        // Orden descendente según el valor de emisiones
        sort: {
          y: "x",
          reverse: true
        },

        // Estilo de las barras
        fill: "#D95F3D",
        rx: 3,

        // Información emergente
        title: d =>
          `${d.country}\n` +
          `CO₂ per cápita: ${d.co2_per_capita.toLocaleString("es-ES", {
            minimumFractionDigits: 2,
            maximumFractionDigits: 2
          })}`,

        tip: true
      })

    ]

  })
);

```


---

**Fuente de datos:** Archivo CSV `co2_2019_clean.csv` proporcionado para la práctica. Geometrías geográficas: Natural Earth.

**Metodología:** Cada país se representa mediante una escala cromática de siete categorías, calculadas mediante cuantiles sobre las emisiones de CO₂ per cápita correspondientes a 2019.

**Nota:** Los países sin información disponible aparecen en gris.

