### Wat is Hoisting?
Hoisting is een javascript mechanisme die er voor zorgt dat variabelen en functie decleraties helemaal boven in hun scope komen te staan voordat de code wordt geexecute. Hierdoor kunnen de functies of variabelen gebruikt worden voordat ze gedeclareerd zijn.

Hieronder staan twee voorbeelden die beiden dezelfde uitkomst hebben. Dit werkt dus zo door hoisting, de variabelen worden naar de bovenkant van de scope verplaatst waardoor deze dus gebruikt kan worden voor zijn declaratie.

**voorbeeld #1 in js**

```js
test = "hallo"; // geef test de waarde hallo

elem = document.getElementById("randomElement"); // vind een element
elem.innerHTML = x;                     // laat "test" zien in het element

var test; // declareer test
```

**voorbeeld #2 in js**

```js
var test; // declareer test
test = hallo; // geef test de waarde hallo

elem = document.getElementById("randomElement"); // vind een element
elem.innerHTML = x;                     // laat "test" zien in het element
```

Bij beide is de uitkomst dus dat je hallo ziet in het HTML element.

### Verschil bij Let en Const

Let en const hebben een afwijkende werking als het aankomt op hoisting. Let en const worden ook naar het begin van de scope geplaatst maar worden niet gestart. Dit betekent dus dat de code de variabelen wel kent maar ze niet gebruikt kunnen worden voor dat ze gedeclareerd zijn. Hierdoor krijg je als je let gebruikt een refrenceError en bij const werkt de code uberhaupt niet omdat dit een syntax error is.

**Let voorbeeld in js**

```js
muziekGenre = "Pop";
let muziekGenre;

// het resultaat is hier dus een referenceError
```

**Const voorbeeld in js**

```js
muziekGenre = "Pop";
const muziekGenre;

// dit werkt niet
```

### Waarom hoisting?

Door te hoisten ontwijk je heel veel bugs, declareer ze aan het begin van de scope dan heb je verder minder problemen in je applicatie. Dus het is fijn dat javascript dit automatisch doet. Naast bugs voorkomt hoisting ook dat hele code niet werkt.


### Gebruikte bronnen

* JavaScript Hoisting. (z.d.). W3schools. https://www.w3schools.com/js/js_hoisting.asp

* Wakio, M. (2021, 25 april). Understanding Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript#:%7E:text=Hoisting%20is%20a%20JavaScript%20mechanism,scope%20is%20global%20or%20local