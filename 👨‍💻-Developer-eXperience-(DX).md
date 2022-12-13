# React vs Svelte
## Verschillen
React maakt gebruik van een `virtual DOM` om de code tijdens de runtime te interpreteren.

Svelte is slechts een `compiler` die applicaties vertaald naar JavaScript code. wanneer je website in de DOM draait, wordt er geen framework code in je browser geïnjecteerd. Svelte is een stuk makkelijker om te leren omdat het grootste deel van Svelte gewoon JavaScript, HTML en CSS is. 

# Moeilijkheid om te gebruiken.
Ookal wordt React op een grote schaal gebruikt, kan het leren van React lastig zijn. Bijvoorbeeld moet je`JSX` en `CSS-in-JS` leren om de meest simpele website te bouwen. 


# Voordelen van React
* React heeft een super grote community met developers. Veel bedrijven werken ook met dit framework.
* React maakt gebruik van de virtuele DOM. Deze functie is verantwoordelijk voor een verbeterde prestatie. 


# Developer eXperience
Ook al betekend minder code niet altijd beter. Echter kost het schrijven van functionele code minder tijd in Svelte dan in React. Hier onder zie je 2 voorbeelden. [bron](https://blog.logrocket.com/should-you-switch-react-svelte/)

### In `Svelte`
```svelte
<script>
  let a = 1;
  let b = 2;
</script>

<input type="number" bind:value={a}>
<input type="number" bind:value={b}>

<p>{a} + {b} = {a + b}</p>
```

### In `React`
```jsx
import React, { useState } from 'react';

export default () => {
  const [a, setA] = useState(1);
  const [b, setB] = useState(2);

  function handleChangeA(event) {
    setA(+event.target.value);
  }
  function handleChangeB(event) {
    setB(+event.target.value);
  }

  return (
    <div>
      <input type="number" value={a} onChange={handleChangeA}/>
      <input type="number" value={b} onChange={handleChangeB}/>
      <p>{a} + {b} = {a + b}</p>
    </div>
  );
};
```
Deze applicaties doen precies het zelfde, maar `Svelte` heeft maar 9 lines nodig en `React` heeft er maar liefst 21 lines nodig. Dit is een groot verschil.

# Conclusie
Omdat React zo populair is, kun je veel op het web vinden. De developer experince is niet beter dan Svelte. Totdat je een foutmelding hebt. De grote van je bundel is ook groter bij react. En daarom vind ik Svelte beter dan react.

