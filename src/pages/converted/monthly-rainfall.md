# Monthly rainfall
Using Data files from *ftp://chg-ftpout.geog.ucsb.edu/pub/org/chg/products/CHIRPS-2.0/global_monthly/tifs/* we attempt to create a datadriven animation of total monthly precipation 2019

The world is a bit cut off due to some strange formatting of the source files, but this is only a prototype to test the concept after all.

```js
const chart = (() => {
  const context = DOM.context2d(width, height);
  const path = d3.geoPath(projection, context).pointRadius(width * 0.002);

  context.clearRect(0, 0, width, height);
  context.fillStyle = `rgba(0, 0, 0, 1)`;

  geoJSON.features.forEach(f => {
    context.beginPath(),
      path(f),
      (context.fillStyle = f.properties.color),
      context.fill();
  });
  // draw the month
  context.font = "16px sans-serif";
  context.fillStyle = `rgba(0, 0, 0, 1)`;
  context.fillText(`${monthNames[currentMonth]} 2019`, `${width - 150}`, 20);
  // draw the legend header
  context.font = "16px sans-serif";
  context.fillStyle = `rgba(0, 0, 0, 1)`;
  context.fillText("Totalt månedlig regn (mm)", 10, 20);
  precipationDomain.forEach((v, i) => {
    context.font = "normal 10px sans-serif";
    context.fillStyle = `rgba(0, 0, 0, 1)`;
    if (i == 0) {
      context.fillText(`> ${v}`, 25, 50 + 14 * i);
    } else {
      context.fillText(`< ${v}`, 25, 50 + 14 * i);
    }
    (context.fillStyle = colorScale(v)),
      (context.strokeStyle = "#5F7569"),
      context.stroke();
    context.fillRect(10, 41 + 14 * i, 10, 10);
  });

  context.onclick = function(e) {
    var rect = this.getBoundingClientRect(), // adjust click coordinates
      x = e.clientX - rect.left,
      y = e.clientY - rect.top;
    console.log(x, y);
  };
  return d3.select(context.canvas).node();
})();
display(chart);
```

## Methods

```js
// data is gridded ASCII, so a kinky parse is needed
const parse = (asc) => {
  const lines = asc.split("\n");
  return {
    header: lines
      .slice(0, 6)
      .map(l => l.split(/\s+/))
      .reduce((acc, cur) => Object.assign(acc, { [cur[0]]: +cur[1] }), {}),
    data: lines
      .slice(6)
      .map(l => l.split(/\s+/))
      .map(row => row.map(d => +d))
  };
};
```

```js
const colorScale = d3
  .scaleThreshold()
  .domain(precipationDomain)
  .range(d3.schemeBlues[precipationDomain.length]);
```

```js
const projection = (() => {
  return d3
    .geoEquirectangular(geoJSON)
    .fitExtent([[0, 0], [width, height]], geoJSON);
})();
```

## Magic values and global vars

```js
const startMonth = 0;
```

```js
const endMonth = 11;
```

```js
const monthNames = [
  "Januar",
  "Februar",
  "Mars",
  "April",
  "Mai",
  "Juni",
  "Juli",
  "August",
  "September",
  "Oktober",
  "November",
  "Desember"
];
```

```js
// iterates all dates, one day per second
currentMonth = {
  //replay;
  let mnt = startMonth;
  yield mnt;
  while (true) {
    // loop Forever
    mnt += 1;
    mnt = mnt === 12 ? (mnt = 0) : mnt;

    yield Promises.delay(1000, mnt);
  }
}
```

```js
width
```

```js
const height = width / 2.6;
```

```js
const precipationDomain = [100, 400, 600, 900, 1100, 1500, 2000];
```

## Transformations

```js
// create a geojson object from the parsed ASCII file
// only including thise with a density higher than 0 (excluding nodata columns)
// we could of course use the nodata to color dots blue
const geoJSON = (() => {
  const dataset = monthDataset[currentMonth];
  const numRows = dataset.data.header.nrows;
  const numCols = dataset.data.header.ncols;
  const yFactor = 0.7;
  const xFactor = 0.6;
  const features = [];
  for (let y = 0; y < numRows; y++) {
    for (let x = 0; x < numCols; x++) {
      // divide density by 12000 (110 * 110) to get the number per km²
      const precipation = dataset.data.data[y][x];
      if (precipation > 0) {
        features.push({
          type: "Feature",
          geometry: {
            type: "Point",
            coordinates: [xFactor * x - 179.5, yFactor * y * -1 + 89.5]
          },
          properties: {
            density: precipation,
            color: colorScale(precipation)
          }
        });
      }
    }
  }
  return { type: "FeatureCollection", features };
})();
```

## Data

We had some issues getting all the data for this map. We use the [Global Monthly Precipation](ftp://chg-ftpout.geog.ucsb.edu/pub/org/chg/products/CHIRPS-2.0/global_monthly/tifs/) files, there are quite a few of these.

```js
const files = [
  FileAttachment("file_01.asc"),
  FileAttachment("file_02.asc"),
  FileAttachment("file_03.asc"),
  FileAttachment("file_04.asc"),
  FileAttachment("file_05.asc"),
  FileAttachment("file_06.asc"),
  FileAttachment("file_07.asc"),
  FileAttachment("file_08.asc"),
  FileAttachment("file_09.asc"),
  FileAttachment("file_10.asc"),
  FileAttachment("file_11.asc"),
  FileAttachment("file_12.asc")
]
```

```js
const monthDataset = await (async () => {
  let month = 1;
  const datasets = [];
  for (const file of files) {
    datasets.push({
      month: month,
      data: parse(await file.text())
    });
    month += 1;
  }
  return datasets;
})();
```

```js
const worldGrid = parse(await FileAttachment("file_02.asc").text());
```

## Imports

```js
import * as d3 from "d3";
```
