## Research

### React

**Wat is React?**

ReactJS is een framework die wordt gebruikt voor het maken van interactieve gebruikersinterfaces. Het wordt gebruikt voor het maken van webapplicaties waarbij content wordt vervangen en waarbij je dus niet van de ene pagina naar de andere pagina wordt genavigeerd. React is open-source en daardoor kan iedereen er dus gebruik van maken.

In React kun je gebruik maken van componenten. Hierdoor controleert React het volgende: is de data die vanuit de back-end wordt gestuurd verandert. Hierop wordt dan weer de pagina aangepast. Hierbij rendert React alleen de noodzakelijke elementen in plaats van alle elementen en daardoor scheelt dit laadtijd en rekenkracht.

### Componenten

Zoals ik net benoemde kan je in React gebruik maken van componenten. Ik vind het zelf handig om voor de componenten een folder 'components' te maken en hier alle bestanden voor alle componenten in te plaatsen. Belangrijk bij een component is dat je hem moet importen in het bestand waar je hem wilt gebruiken. In onderstaande code zie je dat ik alle componenten, bijvoorbeeld Navbar importeer. Daardoor kan ik ze gebruiken in dit bestand. Vervolgens plaats ik de componenten die ik wil gebruiken in de return van dit bestand. Hierdoor zullen deze componenten ingeladen worden. Op deze manier kan je dan dus de componenten gebruiken.

```js
import './App.css';
import { BrowserRouter as Router, Route, Switch } from 'react-router-dom';
import Home from './components/Home.js'
import Navbar from './components/Navbar.js'
import Overview from './components/Overview.js'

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


### useState

```js 
const [state, setState] = useState(initialState);
```
De useState returned een 'stateful' waarde en een functie om deze waarbij bij te werken.
Tijdens de eerste render wordt de eerste waarde 'state' meegegeven als eerste argument, de initialState. 
De setState functie wordt dan gebruikt om de state te updaten. De functie accepteert een nieuwe waarde en zet een nieuwe weergave van het specifieke onderdeel dan in de wachtrij neer.

```js
setState(newState);
```
Tijdens volgende re-renders is de eerste waarde die wordt geretourneerd door useState altijd de meest recente status na het toepassen van updates.

### useEffect

Door gebruik te maken van useEffect, vertel je React dat je component nog iets moet doen na het renderen. React onthoudt dan de functie en roept het op na het uitvoeren van de DOM-updates. 

UseEffect wordt overigens gerund na elke render. Dit kan dus erg bruikbaar zijn. Als je namelijk iets update en je wilt dat daarna de data opnieuw wordt geladen dan kan je hier een useEffect voor gebruiken. 

### Reduce

De methode reduce() wordt gebruikt voor berekeningen. De methode voert een callback-functie uit op elk element van de array die wordt geleverd. Hiermee wordt de geretourneerde waarde van de berekening van het vorige element doorgegeven. Het resultaat van de reduce is uiteindelijk een enkele waarde, het totaal.

### Pie chart in D3

#### d3.pie()

De functie d3.pie() neemt een gegevensset op en maakt gegevens om een ​​cirkeldiagram in de SVG te genereren. Het berekent de beginhoek en eindhoek voor elke stukje van de pie chart. De begin- en eindhoeken van elk stukje kunnen vervolgens worden gebruikt om paden voor de stukjes in de SVG te maken.

#### d3.arc()

De d3.arc() genereert een boog. Dit zijn de paden die de stukjes van de pie chart zullen vormen. Bogen hebben een binnenradius en een buitenradius nodig. Wanneer de binnenradius 0 is, is het resultaat een cirkeldiagram, anders is het resultaat een ringdiagram.

### Bronnen:
* Ambrero Software. (2021, 6 juli). Wat is React en wat zijn de voordelen? Geraadpleegd op 24 november 2021, van https://ambrero.nl/kennis/react
* React. (z.d.-a). Components and Props –. Geraadpleegd op 24 november 2021, van https://reactjs.org/docs/components-and-props.html
* React. (z.d.). Hooks API Reference –. Geraadpleegd op 24 november 2021, van https://reactjs.org/docs/hooks-reference.html
* React. (z.d.-b). Using the Effect Hook –. Geraadpleegd op 24 november 2021, van https://reactjs.org/docs/hooks-effect.html
* MDN Web docs. (2021, 1 december). Array.prototype.reduce() - JavaScript | MDN. Geraadpleegd op 2 december 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce
* Tutorials Teacher. (z.d.-b). Piecharts with D3. Geraadpleegd op 25 november 2021, van https://www.tutorialsteacher.com/d3js/create-pie-chart-using-d3js