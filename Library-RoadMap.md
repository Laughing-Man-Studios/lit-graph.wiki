# V1 - Current State
## API
Currently there isn't one since the library is still under development.
## Architecture
The component uses an SVG element to render the graphics of the graph. I am currently using mixins to divide the up the functionality of rendering the graph. I am using a single main component for the user to import and use, which is then extended by the mixins to add the graph rendering functionality. The rendering is divided into two different cycles: initial and final. The initial render is used to load all of the individual SVG components into the DOM with some components like the plot and lines in their final places, while other components like the labels are just rendered at the 0 coordinates of the graph. I am also rendering a loading screen that will cover the entire viewport of the graph. The final render will get the dimensions of the of the unplaced SVG elements and update their coordinates in relation to their respective dimensions.  
# V2 - Working Component (**RELEASED!**)
Will only support rendering line graphs.
## API
```
<lit-graph
  data="[{x: string | number, y: string | number}, ...]"
  y-label="string"
  x-label="string"
/>
```
## Architecture
The component architecture will roughly be the same as in V1. Some added improvements will include:
* Using properties and state in the main component to share data across the mixins.
* ~~Introducing custom converters for attributes so I can do type checking and format the data in a way that makes the most sense for the mixins to consume~~.
* Using CSS styles to control most of the layout and theming of the graph (won't be editable by the user)
# V3 - Multiple Graph Types
Will introduce support for bar and circle graphs as well as color theming and user type definition.
## API
```
<lit-graph
  type="line | circle | bar"
  data="[{x: String | Number, y: String | Number}, ...]"
  y-label="String"
  x-label="String"
  x-type="string | date | number"
  y-type="string | date | number"
  primary="Hex Value | Color Name"
  secondary="Hex Value | Color Name"
  tertiary="Hex Value | Color Name"
/>
```
## Architecture
I am planning to ditch the 2 phase rendering pattern for just a single render that will simplify the loading of the component. This will mean having set values for SVG viewport as well as set dimensions for the currently dynamic elements like axis labels. What I don't quite have a plan for yet is how to scale the text elements accordingly. Other major introductions will be:
* Clean up of typing across the different mixins. 
* Making render paths for different data types more simple (mostly for lit-axis and the various graph plotting)
* **Experimental** ~~Using composition for the actual plot rendering and breaking out different plot types into their own components. Tried a [CodePen](https://codepen.io/Rogibb111/pen/JjmYmEQ) to test this functionality. Unfortunately SVG elements do not accept slot elements as children, so this will not work.~~ Found [this Stack Overflow](https://stackoverflow.com/questions/68155960/slotting-a-svg-inside-another-svg-in-a-web-component) which describes how to do what I want using Web Components. I then adapted it to my [CodePen](https://codepen.io/Rogibb111/pen/JjmYmEQ) and got it working.

The last bullet point is a potential change that I may or may not stick with depending how it turns out. The idea behind it would be that instead of the main component rendering the actual SVG, it would instead only render the non-plot SVG elements and pass them into a sub-component specifically built for rendering the type of plot that was chosen by the user. This would cut down greatly on the mixin chain extended by the main component as more and more graph types are added to the library. Since Lit framework doesn't lend itself to using composition with SVG's due to every Lit component's render function generating a shadow DOM (which SVG elements ignore and do not render), I had decided to use mixins as a way to break up functionality. This new approach might be a way introduce some minor composition to make the library a little simpler and more readable. 
# V4 - Multiple Component Types
Will introduce multiple exported components to support different ways of importing data and theming information into the graphing library. Will also introduce functionality for multiple data plots for some graph types (bar, line, etc...)
## API
```
<lit-graph-json
  type="line | circle | bar"
  data="[{x: String | Number, y: String | Number}, ...]"
  y-label="String"
  x-label="String"
  x-type="string | date | number"
  y-type="string | date | number"
  primary="Hex Value | Color Name"
  secondary="Hex Value | Color Name"
  tertiary="Hex Value | Color Name"
/>
```
```
<lit-graph-xhr
  url="URL"
/>

returned json -> {
  type: "line" | "circle" | "bar",
  label: {x: String, y: String},
  type: {
    x: "string" | "date" | "number",
    y: "string" | "date" | "number",
  }
  data: [{x: String | Number, y: String | Number}, ...],
  theme: {
    primary: Hex Value | Color Name,
    secondary: Hex Value | Color Name,
    tertiary: Hex Value | Color Name,
  }
}
```
```
<lit-graph-html>
  <lg-line 
     x="string | date | number"
     y="string | date | number"
  >
    <lg-plot label="String">
      <lg-point> 
        <lg-x>3</lg-x>
        <lg-y>3</lg-y>
      </lg-point>
    </lg-plot>
    <lg-plot label="String">
      <lg-point> 
        <lg-x>5</lg-x>
        <lg-y>5</lg-y>
      </lg-point>
    </lg-plot>
  </lg-line>
</lit-graph-html>
```
## Architecture
TODO

Note: For API definitions, upper case started words are data types that can be used. Lower case started words are strings that can be used.