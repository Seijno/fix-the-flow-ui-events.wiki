# Uitwerking
Hier zijn alle js schetsen met code en omschrijving van wat het moet doen.

## algemene uitleg
Voor elke functie maak ik een let variable en koppel ik die aan de juiste ID. Daarna pas ik een `eventlistener` toe en die kijkt of er een bepaalde actie wordt gedaan. Vervolgens maak ik een functie en vertel ik binnen de functie dat als de juiste interactie (degene in de eventlistener) gebeurd met het element dat het dan een css class aan en uit zet.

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
## mousemove
![20231213_131027](https://github.com/Seijno/fix-the-flow-ui-events/assets/104066080/101537a1-ed13-4ea7-86bc-ef9aa8057c7f)

Deze functie gebruikt `mousemove` dat houd in dat de functie zich uitvoert als er beweging van de muis binnen het element is.

``` JS
let down = document.getElementById('and');
down.addEventListener('mousemove', sink );
function sink(){
  down.classList.toggle('sink');
} 
```
## mouseleave
![20231213_131159](https://github.com/Seijno/fix-the-flow-ui-events/assets/104066080/413c9054-97e9-4429-b2ee-9d03eb8ef330)

`mouseleave` zorgt ervoor dat de functie uitgevoerd wordt zodra de muis het element of ouders objecten verlaat.

``` JS
let development = document.querySelector('#development');
development.addEventListener('mouseleave', rotateRight);
function rotateRight() {
  development.classList.toggle('rotateRight')
}
```
## mouseenter
![20231213_131241](https://github.com/Seijno/fix-the-flow-ui-events/assets/104066080/130b17e5-b007-4cb0-a9e2-5d46d72f92bc)

`mouseenter` activeert de functie zodra de muis in het element komt.

``` JS
let sprint5 = document.querySelector('#sprint5');
sprint5.addEventListener('mouseenter', away);
function away() {
  sprint5.classList.toggle('away')
}
```
## mousedown
![20231213_131322](https://github.com/Seijno/fix-the-flow-ui-events/assets/104066080/ee928a86-e15b-496d-adb2-a785e74a451b)

`mousedown` voert de functie uit zodra je met je muis de linker of rechter knop indrukt.

``` JS
let fix = document.querySelector('#fix');
fix.addEventListener('mousedown', jumpdown);
function jumpdown() {
  fix.classList.toggle('jump')
}
```
## mouseout
![20231213_131411](https://github.com/Seijno/fix-the-flow-ui-events/assets/104066080/ff780e9b-6dac-4060-bbe1-c96b07dc4def)

`mouseout` lijkt heel erg op `mouseleave`. Het verschil tussen deze twee is dat `mouseout` activeert bij het verlaten van het element. **NIET** bij de ouders elementen.

``` JS
let the = document.querySelector('#the');
the.addEventListener('mouseout', bigBoy);
function bigBoy() {
  the.classList.toggle('bigBoy')
}
```
## mouseup
![20231213_131447](https://github.com/Seijno/fix-the-flow-ui-events/assets/104066080/76269aa7-bcef-48e7-963b-d9310b1d11c3)

`mouseup` is het broertje van `mousedown` want deze activeert zich zodra je juist los laat van de muis knop.

``` JS
let flow = document.querySelector('#flow');
flow.addEventListener('mouseup', color);
function color() {
  flow.classList.toggle('colorChange')
}
```
## keydown
![20231213_131516](https://github.com/Seijno/fix-the-flow-ui-events/assets/104066080/e6858ab8-5efb-4f4f-8526-eb4728766ce3)

`keydown` activeert zodra je een toets indrukt op het toetsenboord.

``` JS
let user = document.querySelector('#user');
user.addEventListener('keydown', rotateLeft);
function rotateLeft() {
  user.classList.toggle('rotateLeft')
}
```
## pointermove
![20231213_131546](https://github.com/Seijno/fix-the-flow-ui-events/assets/104066080/c8538c48-24f0-4f31-beb5-b27626cafb4d)

`pointermove` activeert zodra je enige interactie hebt tussen je muis/pointer en het element van zowel erin zitten, eruit gaan en erin komen.

``` JS
let interface = document.querySelector('#interface');
interface.addEventListener('pointermove', jumppointer);
function jumppointer() {
  interface.classList.toggle('borderGone')
}
```
