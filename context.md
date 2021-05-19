### Wat is Context?

Ten eerste is de implementatie van scope EN context een feature die Javascript uniek maakt. Ook maakt het de taal super flexibel in de basis. Context refereert naar het object dat een method bezit.

### This 
"this" is een verwijzing naar het object waar "this" bij hoort. "this" wordt eigenlijk op dezelfde manier gebruikt als hoe we het in het alledaagse praten gebruiken. In plaats van "De auto is kapot. Dat de auto kapot is vervelend" zeg je veel liever "De auto is kapot, DIT is vervelend". Dus doordat je weet wat de "context" van dit(this) is, kan je begrijpen wat er vervelend is. Dus zoals net gezegd wordt this als een soort shortcut/verwijzing gebruikt. This verwijst naar objecten in de context.

This heeft andere waardes die afhangen van waar hij wordt gebruikt:

**Voorbeelden in js:**

```js
var person = {
  firstName: "John",
  lastName : "Doe",
  id       : 5566,
  fullName : function() {
    return this.firstName + " " + this.lastName;
  }
};
```

* In een method, refereert this naar het owner object, hier refereert this dus naar person

```js
var x = this;
```

* Op zichzelf, refereert this naar het globale object, this refereert hier dus naar window

```js
function myFunction() {
  return this;
}
```

* In een functie, refereert this naar het globale object, in de code hierboven refereert this dus weer naar window

```js
"use strict";
function myFunction() {
  return this;
}
```
* In een functie, in strict mode, is this undefined

```js
<button onclick="this.style.display='none'">
  Click to Remove Me!
</button>
```

* In een event, refereert this naar het element dat de events heeft ontvangen, hier dus button


**This in een javascript voorbeeld**

```js 
var instrument = {
  instrument: "gitaar",
  instrumenten: function() {
      return this.instrument;
  }
    
};

console.log(instrument.instrumenten()); // console logged gitaar
```

Je ziet hier dat this verwijst naar het object instrument want hij console logged gitaar.

### Global context
Global context is het window object. This refereert hier dus naar het object window object dat in de globale scope staat en daardoor overal bereikbaar is.

### Function context
This kan in een functie zitten die weer in een object wordt uitgevoerd. This refereert hier naar het object dat de functie bevat.

### Verschil tussen scope en context
Scope gaat over de toegankelijkheid van variabelen. Context verwijst naar het object waar een methode eigendom van is. Dus functie(method) is eigendom van het bovenliggende object, wat in een variabele staat. Scope gaat over de toegankelijkheid van die variabele.

### Gebruikte bronnen:

* Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript

* Understanding Scope and Context in JavaScript | Ryan Morr. (2013, 16 augustus). Ryanmorr. http://ryanmorr.com/understanding-scope-and-context-in-javascript/#:%7E:text=Fundamentally%2C%20scope%20is%20function%2Dbased,owns%E2%80%9D%20the%20currently%20executing%20code

* JavaScript this. (z.d.). W3schools. https://www.w3schools.com/js/js_this.asp

* Kevin Chisholm. (2014, 22 oktober). What is the difference between scope and context in javascript. YouTube. https://www.youtube.com/watch?v=hDT3IbvH-9I&t=95s