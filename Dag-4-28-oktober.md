## **Work done**
Changed file into Promise function 
form keys simplified 
started looking into d3.js
Starting on preparing data to be put into data charts.

## **Recap**
Vandaag is het me gelukt mijn code in een staat te krijgen waarbij ik nu de volgende stap kan nemen in het visualiseren van mijn dataset.
De functies de data schoonmaakte is nu modulair en zodanig verwerkt in een Promise functie.

Hierdoor ben ik nu begonnen met het inlezen en oefenen met d3.js om een bar chart te maken en hierin waardes van de "zin" factor te visualiseren. 

```javascript
function graphCreation() {

	var margin = {
			top: 20,
			right: 20,
			bottom: 30,
			left: 40
		},
		width = 960 - margin.left - margin.right,
		height = 500 - margin.top - margin.bottom;

	// set the ranges
	var x = d3.scaleBand()
		.range([0, width])
		.padding(0.1);

	var y = d3.scaleBand()
		.range([0, height])
		.padding(0.1);

	var svg = d3.select("body").append("svg")
		.attr("width", width + margin.left + margin.right)
		.attr("height", height + margin.top + margin.bottom)
		.append("g")
		.attr("transform",
			"translate(" + margin.left + "," + margin.top + ")");

	x.domain(zininScale);
	y.domain(zininInts);

	// append the rectangles for the bar chart
	svg.selectAll(".bar")
		.data(zininInts)
		.enter().append("rect")
		.attr("class", "bar")
		.attr("x", function (d) {
			return x(d);
		})
		.attr("width", x.bandwidth())
		.attr("length", y.bandwidth())
		.attr("y", function (d) {
			return y(d);
		})
		.attr("height", function (d) {
			return height - y(d);
		});

	// add the x Axis
	svg.append("g")
		.attr("transform", "translate(0," + height + ")")
		.call(d3.axisBottom(x));

	// add the y Axis
	svg.append("g")
		.call(d3.axisLeft(y));

};
```