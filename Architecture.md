* `arcgis-charts-app-container/components/arcgis-charts-app-container.tsx` creates `arcgis-charts-bar-chart`.

* `arcgis-charts-config-components/src/components/arcgis-charts-config-create-flow/arcgis-charts-config-create-flow.tsx` creates `arcgis-charts-config-bar-chart`.

***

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

***

1. `componentWillLoad`
   * configChange; getDefaultBarChart(dataSource);
   * usePopupTemplateFieldsInfoChange -> updateFetchFeatureLayerFieldsInfo -> 
    ```TSX
     this.featureLayerFieldsInfo = await getFieldsByFeatureLayerSource(
        featureLayerProp,
        this.usePopupTemplateFieldsInfo
      );```
2. `componentWillRender`
   * barChartInternalModel is created.
   ```TSX
    const barChartInternalModelProps: BarChartInternalModelProps = {
      config: this.currentConfig,
      featureLayer: this.featureLayer,
      featureLayerFieldsInfo: this.featureLayerFieldsInfo,
      selectedSeries: this.selectedSeries,
      changedDataProp: this.dataPropsChanged,
      changedSeriesProp: this.seriesPropsChanged,
      changedGuide: this.guidesChanged,
      changedFormat: this.formatChanged,
      guideOpts
    };
   ```
   * barChartInternalModel -> 'dataProps', 'seriesProps', 'guideProps', 'formatProps'
   * `this.barChartInternalModel.setupAsyncValues`

3. `featureLayerFieldsInfo` is then passed to BarChartState in render which is then passed to `render` -> `renderFlowPanel`.

   ```TSX
   <Host>
      <BarChartTunnel.Provider state={barChartState}>
         <arcgis-charts-config-bar-chart-data></arcgis-charts-config-bar-chart-data>
       </BarChartTunnel.Provider>
   </Host>
   ```