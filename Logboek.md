## Week 1

### Dag 1

Vandaag hebben we uitleg gekregen over React en hoe je dit kan installeren. Het was best een lange uitleg en op een gegeven moment was ik de weg een beetje kwijt. Maar na de uitleg ben ik zelf gaan proberen om React te installeren. Dit ging niet makkelijk. Ik kreeg nadat ik een React app had gecreëerd het niet voor elkaar dit te koppelen met mijn Github repository. Ik ben hier erg lang mee bezig geweest, maar gelukkig is het uiteindelijk wel gelukt door een repo aan te maken en in die repo pas de React app te creëeren.

### Dag 2

Vandaag uitleg gehad over useState() en useContext(). Het was voor mij een uitleg wat moeilijk te volgen was. Het ging allemaal behoorlijk snel en er werd van het ene bestand naar het andere bestand gewisseld, waardoor ik het op een gegeven moment niet meer kon volgen. Na de uitleg ben ik toen maar de documentatie gaan lezen. Hierdoor begreep ik het wel iets beter, maar nog steeds niet heel erg goed. 

Ik heb een component aangemaakt voor de fetch. 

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

En het component heb ik dan weer gebruikt in de App.js.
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

### Dag 3

Vandaag een korte uitleg gehad over hoe je D3 kan gebruiken met React. Daarna hiermee aan de slag gegaan. Het was best lastig om alles werkend te krijgen en hierbij heb ik hulp gehad van Sam en Angelo. Uiteindelijk is het gelukt door meer gebruik te maken van useState en useEffect.

Morgen wil ik de functies die nu nog in BarChart.js staan in hun eigen file neer te zetten, zodat dit niet allemaal in de BarChart.js hoeft te staan. Zoals je namelijk hieronder kan zien, is dit bestand nu erg groot.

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

### Dag 4

Vandaag vanuit huis moeten werken, omdat ik helaas ziek ben. Maar ik heb vandaag onderzoek gedaan naar hoe ik verschillende routes kon gebruiken en dat ben ik gaan toepassen in mijn code. 

```js
function App() {
  return (
    <Router>
      <div className="App">
        <Navbar />
        <div className="content">
          <Switch>
            <Route exact path="/">
              <Home />
            </Route>
            <Route path="/quiz">
              <Quiz />
            </Route>
          </Switch>
        </div>
      </div>
    </Router>
  );
}
```

Ik ben een home pagina en een quiz pagina gaan maken, maar de quiz pagina wordt denk ik een pagina waarop ik een andere datavisualisatie ga maken met de input van de gebruiker. Dus bijvoorbeeld dat de gebruiker een range kan instellen voor het aantal luisteraars en dat dan alleen de nummers die in die range vallen worden weergegeven.

### Dag 5

Vandaag ben ik bezig geweest met het maken van een pie chart. Ik ben hier een behoorlijke tijd mee bezig geweest en het is me helaas nog niet gelukt om hem werkend te krijgen. Ik denk dat het misgaat bij het aanmaken van de svg en g. Maar dit weet ik niet zeker. Helaas zat ik nog ziek thuis, dus heb het ook niet aan een docent kunnen vragen.

## Week 2

### Dag 1

Vandaag eindelijk weer vooruitgang geboekt. Heb de pie chart werkend gekregen met de gefilterde data van de range die door de gebruiker wordt gekozen. Het probleem wat ik nu nog heb, is dat de pie chart niet update wanneer er een filter verandert. En de tooltip is nog niet goed. Ik heb op de een of andere manier in mijn tooltip alleen nog maar data van het aantal luisteraars en bijvoorbeeld niet meer de naam van een nummer. Dit moet ik nog oplossen. Voor nu heb ik mij pie chart zo gemaakt:

```js
import React, { useEffect } from 'react'
import useD3 from '../providers/useD3'
import * as d3 from 'd3'

const PieChart = ({ data }) => {
	const dimensions = {
		width: 500,
		height: 500,
	}

	const ref = useD3(svg => {
		const width = dimensions.width,
			height = dimensions.height,
			radius = Math.min(width, height) / 3

		const g = svg
			.append('g')
			.attr('transform', 'translate(' + width / 2 + ',' + height / 2 + ')')

		const color = d3.scaleOrdinal(['#fd788b', '#feb1b7', '#fedcdb', '#febecc', '#fe6694'])

		const pie = d3.pie()
		const arc = d3.arc().innerRadius(0).outerRadius(radius)
		const arcs = g.selectAll('arc').data(pie(data.map(d => d.listeners))).enter().append('g')
		arcs.append('path')
			.attr('fill', function (i) {
				return color(i)
			})
			.attr('d', arc)

		const onMouseOver = (d, data) => {
			// d is the data of the mouse
			const xPosition = d.clientX // clientX and clientY are the position of the mouse
			const yPosition = d.clientY
			console.log(d)
			// set toolTipValue
			console.log(data)
			d3.select(d.target).attr('class', 'highlight') // class is set to highlight
			d3.select('#tooltip').classed('hidden', false) // class hidden is set to false, so the class is not used
			d3.select('#tooltip')
				.style('left', xPosition + 'px')
				.style('top', yPosition + 'px')
				.text(
					"nummer: " + data.nameSong + '\n' + 
					"luisteraars: " + data.data
				)

		}

		const onMouseOut = (mouse) => {
			d3.select(mouse.target).attr('class', 'path') // with d.target the rect.bar class will be set to bar
			d3.select('#tooltip').classed('hidden', true) // the class hidden will be set to true
		}

		arcs
			.on('mouseover', onMouseOver)
			.on('mouseout', onMouseOut)
	}, [])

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

### Dag 2

Vandaag een wat minder productieve dag gehad vanwege privé omstandigheden. Heb alsnog geprobeerd om mijn pie chart werkend te krijgen, maar is me niet gelukt. Ik heb verder wel mijn research uitgebreid, maar kon mij niet goed concentreren. Daarom wil ik morgen op school om hulp gaan vragen, zodat ik hopelijk morgen wel mijn pie chart werkend kan krijgen.

### Dag 3

Ik heb vandaag hulp gevraagd aan Angelo. Hij heeft me geholpen met het werkend krijgen van mijn pie chart. M'n pie chart wilde niet updaten en ik kon er zelf niet achterkomen waarom niet, maar het was heel eenvoudig op te lossen. Ik moest data meegegeven in de const ref. Zodat als mijn data update, de pie chart ook gaat updaten.

```js
[data]
```

Verder werkte de tooltip nog niet voor de pie chart. Dat kwam omdat ik dit deed:

```js
const arcs = g.selectAll('arc').data(pie(data.map(d => d.listeners))).enter().append('g')
```

Ik deed .data(pie(data.map), maar dit was niet de juiste manier. Ik moest de pie een value meegeven en de data. Dat kan je hieronder zien. Toen ik dit had aangepast kun ik weer bij de data die ik nodig had voor de tooltip.

```js
const arcs = g.selectAll('arc').data(pie.value(d => d.listeners)(data)).enter().append('g')
```

### Dag 4

Vandaag de puntjes op de i gezet en alles helemaal compleet gemaakt, zodat ik mijn werk compleet kan inleveren.