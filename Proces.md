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