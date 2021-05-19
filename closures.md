### Wat is Closures?
Closure is voor veel mensen een moeilijk concept om te begrijpen. Maar eigenlijk valt het heel erg mee vooral toen ik een javascript voorbeeld zag werd het allemaal duidelijk. Een closure is een feature van javascript waar een functie binnen een andere functie toegang heeft tot de variabelen van de buitenste functie oftewel een scope chain.

Closure heeft drie scope chains, namelijk:

* Toegang tot eigen scope, variabelen die staan in zijn curly brackets

* Toegang tot de variabele van de buitenste functie. Ook wel een lexical scope genoemd

* toegang tot de globale variabelen

Dus nog korter: de local scope 1, de outer function scope 2 en de global scope 3.

**Voorbeelden in javascript**

**Voorbeeld 1**

```js
function outer() {
   var b = 10;
   function inner() {
        
         var a = 20; 
         console.log(a+b);
    }
   return inner;
}
```

Dit voorbeeld bevat de eerste scope chain uit de lijst. Variabele a heeft alleen toegang tot zijn eigen scope (inner) en variable b heeft alleen maar toegang tot zijn eigen scope (outer)

**Voorbeeld 2**

```js
function outer() {
  let outerVar = 'buiten';

  function inner() {
    console.log(outerVar); // console logged "buiten"
  }

  inner();
}

outer();
```
De functie "inner" wordt opgeroepen in de lexicale scope van het outer function, waardoor hij dus de waarde variabelen daarvan kan oproepen. Hier is dus toegang tot de variabele van de buitenste functie. Ook wel de lexicale scope. de outer(); wordt hier opgeroepen in de global scope en zou dus in de praktijk toegang hebben tot variabelen in de global scope.

### Prestaties van closure
Als je meerdere functies in elkaar maakt kan het zo zijn dat je applicatie sloom wordt, probeer dit dan ook zo min mogelijk te doen. Als je closure niet nodig hebt gebruikt het dan ook niet.

### Mijn mening over Closures
Het is een best complex concept maar eigenlijk ook echt heel klein en makkelijk te begrijpen. Het is een combinatie van de twee want er zit veel diepgang in. Als je het door hebt snap je dat het zo is en waarom het zo werkt.

### Gebruikte bronnen:

* Closures - JavaScript | MDN. (2021, 27 april). Developer.Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

* Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Medium. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4
