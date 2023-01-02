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