# Refactoring
Refactoren betekent code aanpassen qua uiterlijk, maar niet qua werking. Je verandert de code zodat het makkelijker leesbaar wordt, waardoor andere mensen en jij zelf sneller problemen of andere dingen terug kunt vinden in de code. Het idee is dat het veel beter is om nu je code te versterken in plaats van dat het allemaal breekt later. Je wilt het dus extra goed werkend maken zodat je in de toekomst errors kan voorkomen. Code Refactoring is niet het oplossen van errors en bugs, maar juist alleen het verbeteren van de leesbaarheid en duidelijkheid.

### Refactoren in mijn applicatie
Ik heb zelf nog niet veel gerefactored maar ben wel van plan dit te gaan doen. Voor zover ik heb gezien heb ik in het proces van schrijven wel al soms manieren gevonden om stukjes korter of beter te maken. Ik kijk vaak voor lange tijd naar een ding en besef me dan pas later dat ik het veel beter anders, makkelijker had kunnen schrijven. Dit doe ik dan ook. Zoals in een if statement in plaats van twee if's te gebruiken, 1 if te gebruiken die gerbruik maakt van &&.

Good practice (after refactor)
```js
// function that checks what user is available from users and isnt included in likedList nor dislikedList
let availableUser = () => {
  for (let i = 0; i < users.length; i++) {
    if (
      !likedList.includes(users[i]) && !dislikedList.includes(users[i])
    ) {
      return users[i]
    }
  }
  return null;
}
```

### Gebruikte bronnen
* Best practices for code refactoring (27 september 2018) Geraadpleegd op 15 mei 2021, van https://www.altexsoft.com/blog/engineering/code-refactoring-best-practices-when-and-when-not-to-do-it/