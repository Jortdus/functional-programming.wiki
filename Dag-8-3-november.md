## **Work done**
Imported CBS dataset with town/city places matching the province
Cleaned up dataset 
Came up with the idea to visualise data from Corona dashboard data

```js
const provinceFetch = fetch('./datasets/province.json')
    .then(results => results.json())
```

## **Recap**

Mijn initiële plan was om op een kaart gemaakt met D3.js per plaats aan te geven hoeveel corona deeltjes er aanwezig waren in het rioolwater. 
Dit zou ik doen met behulp van Geocoding van Google. Echter door de schaal van de dataset (30.000+ waardes) zou ik heel snel over mijn 2500 requests per dag gaan. 

Na overleg met Suus heb ik besloten inplaats van plaatsen met data over te stappen naar gemiddeld aantal deeltjes per provincie. De RIVM dataset geeft alleen de plaatsnamen aan dus ik moet de plaatsnamen koppelen aan een provincie.
Dit ga ik doen met behulp van een dataset van het CBS, hierin staan de naamplaatsen met de toebehorende provincie. 

Als ik de twee datasets met elkaar kan vergelijk en met een functie de toebehorende provincie kan koppelen aan de naamplaats, kan ik dit visualiseren in een D3.js kaart met de gemiddelde aantal deeltjes. 

