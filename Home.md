## FoodClimateImpact Project Proposal

### Background
 The way we eat has a tremendous impact on climate change; in fact, the food supply is responsible for 31% of total CO2-equivalent emissions.
 What we eat matters - but making an educated choice can feel overwhelming when presented with the seemingly unending list of trade-offs. 
 Enter the FoodClimateImpact. Use this as a resource to search for food products you consume, and compare meaningful indicators of their impact on the environment, including CO2 emissions, rainforest deforestation rating, and water footprint. While you're at it, learn more about these indicators, and why they are so significant.
 
### Functionality & MVP
   FoodClimateImpact will have a few major components: the search feature by which users search for a food product, the central data display component which dynamically changes as users compare foods and displays climate impact data in a chart, and the further information component, which illuminates bubbles of information pertaining to the data displayed. 
By order of importance, these features are:
   1. Data Display Component
   2. Food product search component
   3. Further Information feature
   4. Welcome Modal explaining how to use the site
   5. My developer info displayed at the bottom of the page
 
### Wireframes
   This project is a single page application which presents data as its central component. Facts and further information are displayed to the right as users navigate through the data, and click on elements on the chart to explore more in-depth. 
Upon first entering the site, the user will be taken to a modal, presenting a welcome message and info on how to use the site. 
My developer information will be displayed below, by clicking on a down arrow sending the user to the bottom of the page. 
![wireframe](https://github.com/brjohn/FoodClimatImpact/blob/master/Screen%20Shot%202021-03-01%20at%205.58.38%20PM.png)

### Architecture and Technologies
  The FoodClimateImpact will make use of the [Eaternity Database (EDB) API](https://eaternity.docs.apiary.io/#introduction/terms-&-conditions) to source up-to-date climate-related data about food products.
  I will build the frontend with Javascript, and make use of Chart.js to create exciting charts, along with HTML and CSS. 

### Implementation Timeline
**Day 1**: Set up project, connect api and build util/actions. Research Chart.js and any supplemental libraries/scripts needed to implement my chart styling/animating choices.

**Day 2**: Build search component, and begin constructing my chart.

**Day 3**: Build and style chart with Chart.js, adding onclick further information bubbles.

**Day 4**: Add welcome modal and dev component. 

