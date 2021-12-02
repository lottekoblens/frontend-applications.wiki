## Proces 

### Start

Wat is React en wat kan je ermee? Dat waren twee vragen die ik me aan het begin van dit vak afvroeg. Ik had nog nooit met React gewerkt en wist daarom ook eigenlijk nog niet wat het was. Maar we kregen hier uitleg over en daarna ging ik ermee aan de slag. Ik ging proberen om mijn Bar chart die ik in her vorige vak had gemaakt, werkend te krijgen in d3. Daarvoor moest ik eerst mijn data weer binnenhalen en dat was voor mij al de eerste uitdaging. Ik ging mijn eerste component aanmaken voor het binnenhalen van de data. 

```js
const getData = () => {
    return new Promise((resolve) => {
        fetch("http://ws.audioscrobbler.com/2.0/?method=geo.gettoptracks&country=netherlands&limit=20&api_key=f2ab12a57fcca396592451123c0c3ba1&format=json")
        .then(response => response.json())
        .then((data) => {
            
            const tracks = data.tracks.track
            .map(data => {
                delete data.image
                delete data.mbid
                delete data.streamable
                return data
              })
              .map(data => {
                Object.defineProperty(data, 'nameSong', Object.getOwnPropertyDescriptor(data, 'name'))
                // with the Object.defineProperty() method you can define a 
                // new property on an object or you can change an existing property on an object
                delete data.name
                return data
              })
              .map(data => {
                data.listeners = parseInt(data.listeners) // convert string to Integer for listeners and duration
                data.duration = parseInt(data.duration)
                return data
              })
              .sort((low, high) => high.duration - low.duration)
              .filter(data => {
                return data.duration > 0 // remove objects whose duration equals to 0
              })
              resolve(tracks)
        })    
})
}

export default getData
```

Toen dacht ik bij mezelf, hoe ga ik dan nu het component gebruiken. Daarvoor ben ik nog een keer om hulp gaan vragen omdat ik het gebruik van de useState() en het useEffect() nog niet echt begreep. Na wat extra uitleg ben ik het weer gaan proberen. 

```js
import logo from './logo.svg';
import './App.css';
import getData from './providers/fetch.js';
import { useEffect, useState } from 'react';


function App() {
  const [json, setJson] = useState(null);
  useEffect(() => {
    getData().then(data => setJson(data))
  })
  return (
    <div className="App">
      <header className="App-header">
        <img src={logo} className="App-logo" alt="logo" />
        <p>
          Hello World
        </p>
        <pre>{JSON.stringify(json, null, 3)}</pre>
        <a
          className="App-link"
          href="https://reactjs.org"
          target="_blank"
          rel="noopener noreferrer"
        >
          Learn React
        </a>
      </header>
    </div>
  ); 
}

export default App;
```

In de App.js gebruik ik een useState en useEffect om ervoor te zorgen wanneer er data wordt binnen gehaald met het getData component dat deze data dan wordt meegegeven in de functie setJson. Door dit te doen komt de data dan terecht in de json en kan ik het gaan gebruiken.

### Bar chart

Nadat ik mijn data goed werd ingeladen, ben ik mijn bar chart die ik in het vorige vak met D3 heb gemaakt gaan toevoegen aan het project van dit vak. Ik ben wederom een useState gaan toevoegen, zodat de bar chart pas gemaakt wordt als de data geïnitialiseerd is. Anders wordt er een lege bar chart gemaakt en dat willen we niet. 

```js
import useD3 from "../providers/useD3";
import React, { useEffect, useState } from "react";
import * as d3 from "d3";

function BarChart({ data, selection }) {
  const [initialised, setInitialised] = useState(false);
  const margin = { top: 40, bottom: 10, left: 200, right: 20 }
  const width = 1100 - margin.left - margin.right
  const height = 600 - margin.top - margin.bottom
  const ref = useD3(
    (svg) => {
      const xscale = d3.scaleLinear().range([0, width]) // scaleLinear makes the steps between the values on the xscale equal
      const yscale = d3.scaleBand().rangeRound([0, height]).paddingInner(0.1)
      // paddingInner is for the space between the bars

      // axis
      const xaxis = d3.axisTop().scale(xscale) // the xaxis will be displayed on the top
      const yaxis = d3.axisLeft().scale(yscale) // the yaxis will be displayed on the left

      if (!initialised) {
        const g = svg.select('g') // group used to enforce margin
          .attr('transform', `translate(${margin.left},${margin.top})`) // put svg on right place with the margin
          .attr('class', 'chart')

        const g_xaxis = g.append('g').attr('class', 'x axis')
        const g_yaxis = g.append('g').attr('class', 'y axis')
      }

      // with this function the other functions will be called, but in this way the function updateRect does not dependent of the second one
      const update = (data, selection) => {
        sortData(data, selection)
        updateXscale(data, selection)
        updateRect(data, selection)

        // render the axis
        // when the axis are rendered there is a transition that takes 800 milliseconds
        svg.select('g.x').transition().duration(800).call(xaxis)
        svg.select('g.y').transition().duration(800).call(yaxis)
      }

      // function to sort the data from high to low
      const sortData = (data, selection) => {
        data.sort((a, b) => {
          if (selection === 'listeners') {
            return b.listeners - a.listeners
          } else {
            return b.duration - a.duration
          }
        })
      }

      const updateXscale = (data, selection) => { //update the scales
        if (selection === 'listeners') {
          xscale.domain([0, d3.max(data, d => +d.listeners)])
        } else {
          xscale.domain([0, d3.max(data, d => +d.duration)])
        }
        yscale.domain(data.map((d) => d.nameSong)) // on the yscale the name of the song will be displayed
      }

      const updateRect = (data, selection) => {
        // render the chart with new data
        const rect = svg.select('.chart').selectAll('rect').data(data, (d) => d.nameSong).join(
          (enter) => { // entering new elements
            const rect_enter = enter.append('rect').attr('x', 0)
            rect_enter.append('title')
            return rect_enter
          }
        ) // on mouseouver, mousemove, mouseout the functions will be called
          .on('mouseover', onMouseOver)
          .on('mousemove', onMouseOver)
          .on('mouseout', onMouseOut)

        rect // set the height and width of the rectangles and added a transition
          .attr('height', yscale.bandwidth())
          .transition()
          .duration(800)
          .attr('y', (d) => yscale(d.nameSong))

        // when selection is listeners the listeners will be displayed on the xscale
        if (selection === 'listeners') {
          rect
            .attr('width', (d) => xscale(d.listeners))
        }
        // otherwise the duration will be displayed on the xscale
        else {
          rect
            .attr('width', (d) => xscale(d.duration))
        }
      }

      const onMouseOver = (d, data) => {
        // d is the data of the mouse
        const xPosition = d.clientX // clientX and clientY are the position of the mouse
        const yPosition = d.clientY

        let toolTipValue
        toolTipValue = data[selection] // set toolTipValue to the selection
        d3.select(d.target).attr('class', 'highlight') // class is set to highlight
        d3.select('#tooltip').classed('hidden', false) // class hidden is set to false, so the class is not used
        d3.select('#tooltip')
          .style('left', xPosition + 'px')
          .style('top', yPosition + 'px')
        d3.select('#name').text('Het nummer ' + data.nameSong) // set text for tooltip 
        if (selection === 'listeners') {
          d3.select('#value').text('heeft ' + toolTipValue + ' luisteraars.')
        } else {
          d3.select('#value').text('duurt: ' + toolTipValue + ' seconden.')
        }
      }

      const onMouseOut = (d) => {
        d3.select(d.target).attr('class', 'bar') // with d.target the rect.bar class will be set to bar
        d3.select('#tooltip').classed('hidden', true) // the class hidden will be set to true
      }

      update(data, selection)
    },
    [data.length, selection]
  );
  useEffect(() => {
    setInitialised(true)
  }, [])

  return (
    <svg
      ref={ref}
      style={{
        height: 600,
        width: 1100,
        marginRight: "0px",
        marginLeft: "0px"
      }}
    >
      <g className="plot-area" />
      <g className="x-axis" />
      <g className="y-axis" />
    </svg>
  );
}

export default BarChart;
```

Zoals hierboven te zien is maakt ik gebruik van selection. Deze selection geef ik mee met de radiobuttons. Als de radiobutton van de duur van een nummer is geselecteerd, dan geen ik als selection duration mee, waardoor de duration op de x-as getoond zal worden.

```js
<label><input type="radio" name="filter" value="duration" id="filter" checked={selection === 'duration'} onChange={onRadioButtonChange} />Duur van de nummers</label>
```

### Routes

Ik wilde twee visualisaties maken die beide op een eigen pagina stonden. Daarom ben ik Routes gaan toevoegen aan mijn project. Hierdoor is mijn App.js als volgt opgebouwd:

```js
import './App.css';
import { BrowserRouter as Router, Route, Switch } from 'react-router-dom';
import Home from './components/Home.js'
import Navbar from './components/Navbar.js'
import Overview from './components/Overview.js'

function App() {
  return (
    <Router> {/* use router so that different pages can be used */}
      <div className="App">
        <Navbar /> {/* use component Navbar*/}
        <div className="content">
          <Switch> {/* switch to other component based on path */}
            <Route exact path="/">
              <Home />
            </Route>
            <Route path="/overview">
              <Overview />
            </Route>
          </Switch>
        </div>
      </div>
    </Router>
  );
}

export default App;
```

Ik maak voor beide pagina's een route aan en zet deze in een switch, zodat het juiste component bij het juiste path kan worden gezet. Ik heb hierbij ook een Navbar toegevoegd, zodat er een navigatie menu op de pagina komt, waardoor de gebruiker naar de verschillende pagina's kan navigeren. 

### Pie chart

De tweede visualisatie die ik ging maken, was een pie chart. Om dit werkend te krijgen, vond ik wel een uitdaging. Ik wilde namelijk dat de pie chart gemaakt werd op basis van een range die door de gebruiker werd ingesteld. Maar het lukte me maar niet om de data die ik kreeg na het instellen van de range ook in de pie chart te krijgen. De data die werd ingesteld door de gebruiker stopte ik een variabele filtered. Uiteindelijk bleek het dat ik het met het volgende kon oplossen:

```js
{filtered && <PieChart data={filtered} />}
```
Hiermee zeg ik dat de data van filtered moet worden meegegeven aan het component PieChart wanneer de variabele filtered bestaat. 

Maar het is natuurlijk ook van belang om de pie chart zelf te maken. Dat zie je in onderstaande code. Ik maak de pie chart aan en geef de data mee aan PieChart. Dit is dus de data van filtered. Ik maak de pie chart aan en zeg dat de data van de listeners gebruikt moet worden voor de arcs. Vervolgens geef ik ook nog mee dat de percentages getoond moeten worden in de pie chart zelf. Deze percentage houden het percentage van het totaal in. Dus een nummer heeft een bepaald aantal luisteraars, dit aantal is een deel van het totaal aantal luisteraars van de pie chart. 
Vervolgens zorg ik er ook nog voor dat er meer informatie getoond wordt met een tooltip. Dus als de gebruiker met zijn muis over een arc heen hovert, dan komt er meer informatie tevoorschijn over de arc waar de gebruiker overheen hovert. 

```js
import useD3 from '../providers/useD3'
import * as d3 from 'd3'

const PieChart = ({ data }) => {
	const dimensions = {
		width: 500,
		height: 500,
	} // set the width and height for the svg of the pie chart

	const ref = useD3(svg => {
		const width = dimensions.width,
			height = dimensions.height,
			radius = Math.min(width, height) / 3
		// use with and height to set the radius, the radius is the half of the diameter

		svg.select('g').remove() // remove g so that when pie chart is updated the old pie is removed

		const g = svg
			.append('g') // add g to svg
			.attr('transform', 'translate(' + width / 2 + ',' + height / 2 + ')')

		const color = d3.scaleOrdinal(['#fd788b', '#feb1b7', '#fedcdb', '#febecc', '#fe6694']) // set colors for arcs of the pie chart

		const pie = d3.pie() // returns an array of object with angle information
		const arc = d3.arc().innerRadius(100).outerRadius(radius).padAngle(0.005) // returns an arc path generator
		const arcs = g.selectAll('.arc')
		arcs.data(pie.value(d => d.listeners)(data)) // add data to pie chart
			.enter()
			.append('path')
			.attr('class', 'arc')
			.attr('fill', function (d) {
				return color(d) // fill the arcs with the colors that has been set in the const color
				// it gets the data joined to it for the angle information it needs so that it can compute the path.
			})
			.attr('d', arc) // the d attribute is the value returned by arc. when the arc function is called for a path element, 

		arcs.data(pie.value(d => d.listeners)(data))
			.enter()
			.append('text') // add text to arcs
			.text(function (d) {
				const scores = data.map(d => d.listeners) // scores are all values of listeners that the pie chart consists off
				const totalScores = scores.reduce(
					(previousScore, currentScore) => previousScore + currentScore, 0 // calculate total
				)
				return Math.round((d.data.listeners / totalScores) * 100) + '%' // calculate the percentage of the arc of the total
			})
			.attr('transform', function (d) {
				return 'translate(' + arc.centroid(d) + ')'
			})
			.attr('fill', 'black')
			.attr('text-anchor', 'middle') // position the text in the middle
			.style('font-size', 12)

		const onMouseOver = (mouse, data) => {
			// d is the data of the mouse
			const xPosition = mouse.clientX // clientX and clientY are the position of the mouse
			const yPosition = mouse.clientY

			d3.select(mouse.target).attr('class', 'highlight') // class is set to highlight
			d3.select('#tooltip').classed('hidden', false) // class hidden is set to false, so the class is not used
			d3.select('#tooltip')
				.style('left', xPosition + 'px')
				.style('top', yPosition + 'px')
				.text(
					"Het nummer " + data.data.nameSong + ' van ' + data.data.artist.name +
					" heeft " + data.data.listeners + ' luisteraars' // give tooltip this text with the right data
				)
		}

		const onMouseOut = (mouse) => {
			d3.select(mouse.target).attr('class', 'path') // with d.target the rect.bar class will be set to bar
			d3.select('#tooltip').classed('hidden', true) // the class hidden will be set to true
		}

		g.selectAll('.arc').on('mouseover', null) // set mouseover to null to set mouseover off
			.on('mouseout', null)

		g.selectAll('.arc')
			.on('mouseover', onMouseOver) // when mouse moves over arc, call the function onMouseOver
			.on('mouseout', onMouseOut) // when mouse moves away from the arc, call the function onMouseOut
	}, [data])

	return (
		<svg
			ref={ref}
			style={{
				height: dimensions.height,
				width: dimensions.width,
			}}
		></svg>
	)
}

export default PieChart
```

Dit is in grote lijnen hoe mijn proces eruit zag.