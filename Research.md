## Research

### React

**Wat is React?**

ReactJS is een framework die wordt gebruikt voor het maken van interactieve gebruikersinterfaces. Het wordt gebruikt voor het maken van webapplicaties waarbij content wordt vervangen en waarbij je dus niet van de ene pagina naar de andere pagina wordt genavigeerd. React is open-source en daardoor kan iedereen er dus gebruik van maken.

In React kun je gebruik maken van componenten. Hierdoor controleert React het volgende: is de data die vanuit de back-end wordt gestuurd verandert. Hierop wordt dan weer de pagina aangepast. Hierbij rendert React alleen de noodzakelijke elementen in plaats van alle elementen en daardoor scheelt dit laadtijd en rekenkracht.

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

### Bronnen:
* Ambrero Software. (2021, 6 juli). Wat is React en wat zijn de voordelen? Geraadpleegd op 24 november 2021, van https://ambrero.nl/kennis/react
* React. (z.d.). Hooks API Reference –. Geraadpleegd op 24 november 2021, van https://reactjs.org/docs/hooks-reference.html
React. (z.d.-b). Using the Effect Hook –. Geraadpleegd op 24 november 2021, van https://reactjs.org/docs/hooks-effect.html