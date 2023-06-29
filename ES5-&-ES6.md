ES5 is een oudere versie van JavaScript met basisfunctionaliteiten die al lange tijd gebruikt wordt. Het wordt nog steeds veel gebruikt en begrijpen ervan is belangrijk om bestaande code te onderhouden en oudere projecten te begrijpen.

ES6, ook wel bekend als ES2015, is een nieuwere versie van JavaScript die in 2015 werd geïntroduceerd. Het bracht veel verbeteringen en nieuwe functies met zich mee om het gemakkelijker te maken om JavaScript te schrijven en te begrijpen.

ES6 voegde bijvoorbeeld nieuwe manieren toe om variabelen te declareren, functies op een kortere manier te schrijven, klassen te gebruiken voor objectgerichte programmering, modules om code op te splitsen en te hergebruiken, en meer.

Het is belangrijk om ES5 en ES6 te begrijpen, omdat ze je helpen om betere JavaScript-code te schrijven. ES6 maakt het gemakkelijker om leesbare en onderhoudbare code te schrijven, terwijl ES5 belangrijk is omdat veel bestaande code nog steeds op die versie gebaseerd is.

## Variabelen declareren
ES5:
`var name = 'John';`
`var age = 30;`

ES6:
`let name = 'John';`
`const age = 30;`

In ES6 introduceren de let en const sleutelwoorden. let wordt gebruikt voor variabelen waarvan de waarde kan veranderen, terwijl const wordt gebruikt voor variabelen waarvan de waarde niet kan veranderen.

## Functies schrijven
ES5:
`function add(a, b) {`
  `return a + b;`
`}`

ES6:
`const add = (a, b) => a + b;`

In ES6 wordt => gebruikt om functies op een kortere en meer expressieve manier te schrijven.

## Objecten maken
ES5:
`var person = {`
  `name: 'John',`
  `age: 30,`
  `greet: function() {`
    `console.log('Hello!');`
  `}`
`};`

ES6:
`const person = {`
  `name: 'John',`
  `age: 30,`
  `greet() {`
    `console.log('Hello!');`
  `}`
`};`

In ES6 kan de functie in een object worden geschreven zonder het function-sleutelwoord.

# Mijn code

## Arrow Functions
ES5:
`fetch("https://api.openweathermap.org/data/2.5/weather?lat=44.34&lon=10.99&appid=bd5e378503939ddaee76f12ad7a97608")`
  `.then(function(res) {`
    `return res.json();`
  `})`
  `.then(function(json) {`
  `});`

ES6:
`fetch("https://api.openweathermap.org/data/2.5/weather?lat=44.34&lon=10.99&appid=bd5e378503939ddaee76f12ad7a97608")`
  `.then((res) => res.json())`
  `.then((json) => {`
  `});`

## Constanten met const
ES5:
`var weatherIconDiv = document.getElementById("weatherIcon");`
`var weatherElement = document.getElementById("weather");`

ES6:
`const weatherIconDiv = document.getElementById("weatherIcon");`
`const weatherElement = document.getElementById("weather");`

## Object Destructuring
ES5:
`weatherElement.innerText = json.weather[0].main;`

ES6:
`const { main } = json.weather[0];`
`weatherElement.innerText = main;`

## Array Spread Operator
ES5:
`const filteredImages = images.filter(function(image) {`
  `return getSelectedHashtags().some(function(hashtag) {`
    `return image.hashtags.includes(hashtag);`
  `});`
`});`

ES6:
`const filteredImages = images.filter((image) => {`
  `return getSelectedHashtags().some((hashtag) => image.hashtags.includes(hashtag));`
`});`

## Sources
* GeeksforGeeks. (2020). Difference between ES5 and ES6. GeeksforGeeks. https://www.geeksforgeeks.org/difference-between-es5-and-es6/
* Negi, M. S. (2019, 28 januari). ES5 vs ES6 ( With example code ) - recraftrelic - Medium. Medium. https://medium.com/recraftrelic/es5-vs-es6-with-example-code-9901fa0136fc
* ES5 vs ES6 - javatpoint. (z.d.). www.javatpoint.com. https://www.javatpoint.com/es5-vs-es6