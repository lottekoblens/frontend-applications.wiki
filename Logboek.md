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

Morgen wil ik de functies die nu nog in BarChart.js staan in hun eigen file neer te zetten, zodat dit niet allemaal in de BarChart.js hoeft te staan.