# Scope

### Wat is de Scope?

Scope is een concept dat in de basis best lastig te begrijpen, maar als je het eenmaal leert kan je errors reduceren en goede code maken. Scope refereert naar welke variabelen, functies en objecten je kan bereiken in bepaalde stukken van de geschreven code.

Binnen Javascript zijn er twee verschillende type scope
* Globale scope, buiten een blok, bereikbaar in hele Javascript document
* Lokale scope, binnen een blok, bereikbaar binnen blok
 
### Waarom zou je scopen?

Maar waarom zou je niet gewoon alle variabelen, functies en objecten willen bereiken waar dan ook?:

* Scoping zorgt voor een betere beveiliging doordat gebruikers alleen bij code kunnen die zij echt nodig hebben op dat moment

* Scoping maakt je code efficienter

* Scoping helpt met het vinden en reduceren van bugs in je code

* Scoping zorgt ervoor dat je variabelen met dezelfde naam kan hebben in verschillende stukken van de code die allebei ergens anders voor staan

### Globale Scope

Er is in een javascript bestand maar 1 globale scope, alles wat niet in een blok staat staat dus in de global scope. Elke functie, variabele of object dat in deze scope staat is door de hele applicatie toegankelijk.

Voorbeeld van globale scope in Javascript:

```js 
var naam = "Julius";

console.log(name); // console logged naam oftwel "Julius"

let logNaam = () => {
    console.log(naam); // 'naam is overal toegankelijk'
}

logNaam(); // console logged naam "Julius"
```

De variabele "naam" staat in de globale scope en is hierdoor overal beschikbaar.

### Lokale Scope

Variabelen die binnen een functie gedefinieerd zijn, zijn niet beschikbaar buiten deze functie(dit blok). Ze staan dus lokaal in het specifieke blok. Zoals eerder vermeld kan je twee variabelen die in verschillende functies gedefinieerd zijn met dezelfde naam gewoon gebruiken.

Voorbeeld van lokale scope in Javascript:

```js
// Dit is de globale scope
const fruit = "appel";

let veranderFruit = () => {
    // Dit is de lokale scope
    const fruit = "banaan";
    console.log(fruit);
}

// Log globale en lokale variabele
console.log(fruit);
veranderFruit();
```

De output van deze code is: appel en fruit. Het is dus een variabele met dezelfde naam maar toch heeft hij een andere waarde.

Je hebt binnen de local scope twee scopes, namelijk de functie scope en block scope. Deze verschillen van elkaar doordat var, const en let anders reageren op block en functie ten opzichte van elkaar.

** Verschil in var, const en let **

Var en const+let verschillen van elkaar. Const en let zijn namelijk alleen toeganelijk binnen lokale scope (tenzij natuurlijk gedefinieerd in de globale scope). Var is overal in de code beschikbaar ook al staat hij gedefinieerd binnen een code blok. Dit gebeurt overigens alleen binnen een code blok. Binnen een functie staat var wel alleen binnen de scope.

### Gebruikte bronnen

* Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript
Scotch

* Rascia, T. (2021, 16 mei). Understanding Variables, Scope, and Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript#:%7E:text=Scope%20in%20JavaScript%20refers%20to,declared%20inside%20of%20a%20block

* Cardillo, J. (2018, 21 juni). The Difference Between Function and Block Scope in JavaScript. Medium. https://josephcardillo.medium.com/the-difference-between-function-and-block-scope-in-javascript-4296b2322abe