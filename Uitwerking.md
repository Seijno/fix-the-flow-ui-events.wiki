# Uitwerking
Hier zijn alle js schetsen met code en omschrijving van wat het moet doen.

## click
![20231213_130917](https://github.com/Seijno/fix-the-flow-ui-events/assets/104066080/e060564e-e5bb-490a-9e51-929ba82c5be7)

voor deze fuctie wordt gebruik gemaakt van de `click`. Dit voert een functie uit nadat er eenmalig wordt geklikt op heet element.

``` JS
let backgroundChange = document.getElementById('frontend');
backgroundChange.addEventListener('click', change );
function change(){
  backgroundChange.classList.toggle('change');
}
```
## dblclick
![20231213_130946](https://github.com/Seijno/fix-the-flow-ui-events/assets/104066080/b6c6b0c8-6529-4b1a-985d-fd583c8f3249)

Voor deze funcie wordt gebruik gemaakt van de `dblclick`. Hiermee wordt de functie uitgevoerd zodra er twee keer wordt gedrukt op het element.
``` JS
let interaction = document.getElementById('design')

interaction.addEventListener('dblclick', jumpHandler)
interaction.addEventListener('animationend', jumpHandler)

function jumpHandler() {
  interaction.classList.toggle('jump')
}
```