Last updated: 08.07.2024

## Task 1: Habitat Potential Indices
* calls and communications 

## Task 2: Data Visualization Phase 2

### Subtask 2.A Expansion of Embayment Habitat Capabilities
* HPI scores + color-coded embayments + color scale bar
  * pre-click, have the embayments color coded according to HPI scores (similar to diadromous fish, where they are assigned according to data)
  * colorbar categories
    * make the scales <https://stackoverflow.com/questions/48773519/create-color-scale-between-two-colors>
    * unanswered question for interpolation <https://stackoverflow.com/questions/60780393/how-to-create-a-color-scale-legend-with-vue-js-and-d3>
    * ggplot <https://stackoverflow.com/questions/21537782/how-to-set-fixed-continuous-colour-values-in-ggplot2>
    * potential js color pack <https://v2.vuetifyjs.com/en/styles/colors/#material-colors>
* embayment statistic tooltip/popup
  * can be similar to wq popup or wq station tooltip 
  * bootstrap tooltip <https://bootstrap-vue.org/docs/components/tooltip#tooltips>
  * bootstrap popover <https://bootstrap-vue.org/docs/components/popover>
* ecotype-grouped embayment habitat extent graphs (what are the ecotypes?)
  * more data filtering
* add benchmarks/datasets

### Subtask 2.B Expansion of Water Quality Capabilities
* add water quality parameters
* water quality graph dynamic filtering 
  * filter by date range <https://www.highcharts.com/docs/stock/range-selector>
  * add date range filter <https://stackoverflow.com/questions/22971239/adding-date-range-filter-to-highcharts-chart>
  * filter data <https://stackoverflow.com/questions/47354334/dynamically-filter-an-array-of-objects-in-vue-js>
* add datasets (user can drag & drop? or behind the scenes we add more data they give us?)

### Subtask 2.C View 1 & 2 Save Capabilities
* enable download of visualizations (including graphs and maps)
   * highcharts export module <https://www.highcharts.com/docs/export-module/export-module-overview>
* create shareable links to recreate the current view (current view of the chart? or webpage)
  * not direct, maintain selected option on page load <https://webdesign.tutsplus.com/dropdown-navigation-how-to-maintain-the-selected-option-on-page-load--cms-32210t>
  * youtube share link @ specific time <https://youtu.be/pxn0wL_uSm4?feature=shared&t=368> (start video at time = 368 seconds)
    * optional input of time to start video (normal is 0 sec)
    * only add &t=368 to overwrite the default time value, so perhaps do this with the inputted vals (habitat, embayment selected, etc) and use that in generating a new link for access
    * could perhaps make a form with its inputs linked to the different selections, which you can then "submit" into generating a link

### Subtask 2.D Development of HTML Only Views
* create three static HTML views
* ecosystem service explanation, habitat type explanation, reference material  
  * basically text documents with html displays

### Subtask 2.E Development of View 6
* embayment report card [pending further information]
  * drop down individual embayments
    * bootstrap dropdown <https://bootstrap-vue.org/docs/components/dropdown>
  * all habitats
  * show habitat extent metrics & HPI scores that link to ES info

## Task 3: Diadromous Fish Habitat Targets
* no role [completed]

## Task 4: Additional ETT Updates
* incorporate Diadromous Fish into the ETT [completed]
* probably minor edits after meeting: change colors, edit legend, fix clickability highlight

## Task 5: ETT Website Support
* after previous tasks, offer up to 40 hours of website support

