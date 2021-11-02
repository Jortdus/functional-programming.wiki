## **Work done**

* Installed NPM in my work folder
* updated dependancies. 
* extracted data from JSON array into separate variable.
* cleaned, filtered and sorted data in separate array.
* made sure Github is up to date.


## **Recap**
Vandaag heb ik gekozen om data van de vraag "Kaas is ook een zoogdier?" te gebruiken en te sorteren, cleanen en filteren.
Daarnaast probeer ik zo goed mogelijk deze wiki met mijn progress bij te houden. 

```javascript
var cleaning = []

cleaning.push(data[i]["Kaas is ook een zoogdier?"].toString().toLowerCase())
```



Dit stukje code voegt data vanuit het JSON bestand toe aan een nieuwe array en transformeert de data naar een string en zet alle tekst om naar lowercase. 

```
cleaning.sort().reverse()
```

met sort() en reverse() sorteer je de waardes en met reverse draai je de volgorde om waardoor de data op alfabetische volgorde staat. 
