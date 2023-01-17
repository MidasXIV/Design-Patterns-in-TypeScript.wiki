arcgis-charts-config-select-chart-type-popover.tsx:onChartTypeClick
arcgis-charts-config-create-flow.tsx:onSelectChartTypeChange

***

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


*** 

## State Management with State Tunnel in StencilJS

`npm install --save @stencil/state-tunnel`

1. Create the Tunnel
```TSX
import { createProviderConsumer } from '@stencil/state-tunnel';
export interface State {
  username: string;
}
export default createProviderConsumer <
  State >
  ({
    username: null,
  },
  (subscribe, child) => (
    <context-consumer subscribe={subscribe} renderer={child} />
  ));
```
2. Pass State to the Tunnel

```TSX
import Tunnel from '../data/user';
...
<Tunnel.Provider state={state}>
  <ion-nav />
</Tunnel.Provider>

```

> The important part here is that any child of <Tunnel.Provider>, at any level of nesting, will be able to access data/methods from the tunnel.

3. Consume State from the Tunnel

```TSX
export class AppProfile {
  @Element() el: AppProfile;
  @Prop() username: string;
}
Tunnel.injectProps(AppProfile, ['username']);
```

> The injectProps method requires that the component has an @Element decorator (otherwise it can't inject the prop), and then we use the @Prop to hold the data that is being passed in through the tunnel.


***

The internal Model is responsible the "state" of flow panel pages; Meaning all methods and props in the "Data" / "Axes" / "Guide" panel gets it's data from the internal model.

![image](https://user-images.githubusercontent.com/24829816/211531532-829b0ad0-9f24-4a24-bde8-07089bfa7c0e.png)
![image](https://user-images.githubusercontent.com/24829816/211531713-6666aeae-2ce3-43f6-a93c-f7ac25399322.png)


***

How is data passed to chart
* `arcgis-charts-scatter-plot` calls createChart 
```TSX
this.processing = createChart({
          chartContainer: this.chartRef,
          chartConfig: this.config as WebChart,
          options: chartOptions,
          globalOptions: gatherComponentGlobalOptions(this)
        });
```
![image](https://user-images.githubusercontent.com/24829816/212895201-9637c25b-b35f-4d06-b92d-a73f60b04229.png)
![image](https://user-images.githubusercontent.com/24829816/212908948-5779cf5a-3c87-421a-aa67-dbb41bd0e243.png)
![image](https://user-images.githubusercontent.com/24829816/212913066-fb9df6e1-66ea-4c06-9bae-d22696a88abc.png)
![image](https://user-images.githubusercontent.com/24829816/212913487-ce70d8d6-2478-426d-b50b-362739191688.png)
