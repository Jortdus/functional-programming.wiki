## **Work done**
Fetching raw data from RIVM 
creating script to take values from RIVM data and putting it in a clean array + object.


## **Recap**
Vandaag ben ik bezig geweest met het kiezen van een toepasselijke API. Na onderzoek heb ik besloten corona riooldeeltjes te gaan visualiseren met behulp van data van het RIVM. 

Ik heb de data weten te extracten op de manier die ik wil gebruiken in de visualisatie. 

```javascript
        data.forEach(e => {
            cityValue.push({
                particles: e['RNA_flow_per_100000'],
                date: e['Date_measurement'],
                location: e['RWZI_AWZI_name']
            })
        })
```

Ik ben van plan de informatie te visualiseren op een kaart van Nederland. 

