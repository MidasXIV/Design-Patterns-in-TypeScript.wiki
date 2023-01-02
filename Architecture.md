* `arcgis-charts-app-container/components/arcgis-charts-app-container.tsx` creates `arcgis-charts-bar-chart`.

* `arcgis-charts-config-components/src/components/arcgis-charts-config-create-flow/arcgis-charts-config-create-flow.tsx` creates `arcgis-charts-config-bar-chart`.

`arcgis-charts-config-bar-chart` creation.

```TSX
<arcgis-charts-config-bar-chart
   onArcgisChartsConfigWebChartChange={this.handleConfigChange}
   config={selectedConfig}
   usePopupTemplateFieldsInfo={this.usePopupTemplateFieldsInfo}
   featureLayer={this.featureLayer}
   page={this.selectedPanel ?? ChartAuthoringPages.Data}
   calculatedMinMaxBounds={this.calculatedMinMaxBounds}
   seriesColor={this.seriesColor as Map<number, ISimpleFillSymbol>}
/>
```