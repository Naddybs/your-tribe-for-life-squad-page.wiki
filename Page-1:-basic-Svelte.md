# Sveltekit
### 3 september


***


## Wat is svelte & hoe werkt het?
Svelte is een framework voor het bouwen van webapplicaties. Het is een manier om webapplicaties te bouwen die gericht is op het schrijven van minder en efficientere code. Wat svelte speciaal maakt is dat het niet werkt zoals andere frameworks zoals react. In plaats van tijdens het draaien van je applicatie extra code toe te voegen, compileert svelte je code naar zuivere minimale code, er draait dus minder code in de browser wat je applicatie sneller maakt.

## Componenten in svelte
In Svelte bouw je je applicatie op door gebruik te maken van componenten. Dit zijn zelfstandige stukken code die een deel van je website beheersen. Elk component bevat zijn eigen HTML, CSS en JavaScript.
- Je kunt componenten meerdere keren in je applicatie gebruiken.
- De stijlen en logica binnen een component, zijn alleen van toepassing binnen dat component.
- Componenten kunnen gegevens ontvangen (props) en daarop reageren.


***
## Svelte tutorials: Your first component

voorbeeld:

```Svelte
<script>
  let name = 'Nadira';
</script>

<h1>Hello {name}!</h1>
```

Wat gebeurt hier?
- script: ik maak een variabele name aan met de waarde Nadira. ( in een variabele sla je informatie op)
- HTML: Ik gebruik in de HTML {name} om de inhoud van die variabele op de pagina te laten zien. het toont dus de tekst Nadira.


***

## Svelte tutorials: Dynamic attributes

voorbeeld:

```Svelte
<script>
  let imageUrl = 'https://example.com/image.png';
  let altText = 'A cool image';
</script>

<img src={imageUrl} alt={altText} />
```
- Script: Ik definieer twee variabelen: imageUrl die het pad naar een afbeelding bevat, en altText die de alternatieve tekst bevat als de afbeelding niet kan worden geladen.
- HTML: Ik gebruik {imageUrl} en {altText} om de src en alt attributen van het <img> element dynamisch in te stellen.

***
## Svelte tutorials: Styling

```Svelte
<script>
  let color = 'blue';
</script>

<style>
  h1 {
    color: {color};
    font-family: Arial, sans-serif;
  }
</style>

<h1>Hello, styled world!</h1>
```
- Script: Ik definieer een variabele color die de waarde 'blue' heeft.
- Style: In de CSS binnen mijn component gebruik ik {color} om de kleur van de h1-tag in te stellen. Dit betekent dat de tekst in de h1 tag blauw zal zijn.
- HTML: De h1- ag toont de tekst "Hello, styled world!" in blauwe kleur.

***

# Nested components

### Wat zijn nested components?
In Svelte kun je een component maken die je binnen een andere component gebruikt. Dit helpt je om code overzchtelijk te houden door verschillende delen op te splitsen. Het betekent gewoon dat je één onderdeel(component) binnen een ander onderdeel plaatst.

### Stap 1: een component maken
Eerst maak je een component die een boodschap toont, Bijvoorbeeld Child.svelte

```Svelte
<script>
export let name;
</script>

<p> hello, {name}!</p>
```
- In de script tag gebruik ik export let name. Dit betekent dat ik de variabele name kan doorgeven vanuit een ander component.
- Binnen de p gebruik ik {name} om de waarde van name op het scherm te laten zien. Dit zal dan de naam tonen die je doorgeeft.

### Stap 2: Deze component gebruiken in een ander component
Nu wil ik de child.svelte component gebruiken in een ander component, bijvoorbeeld Parent.svelte.

```Svelte
<script>
import Child from './Child.svelte';
let personName = 'Nadira';
</script>

<Child name={personName} />
```
- Ik importeer hier de Child.svelte component in de Parent.svelte component met import Child from './Child.svelte'.
- Ik maak een variabele personName en stel deze in op Nadira.
- Ik gebruik vervolgens de child component in de HTML van Parent.svelte en geef de personName variabele door aan de name prop van Child. Dit betekent dat Nadira wordt weergegeven in de Child component.

Als je dit uitvoert zal de pagna `Hello, Nadira!` tonen

### Waarom is dit handig?
1. `Herbruikbaarheid:` je kunt de child component overal in je app gebruiken waar je een begroeting wil laten zien
2. `Structuur:` Door componenten van je app op te splitsen blijft je code overzichtelijk
3. `Makkelijk aanpassen:` Als je iets wil veranderen in de begroeting, kun je gewoon de Child.svelte component aanpassen in plaats van overal in de code iets te wijzigen.


***
# HTML tags

Svelte gebruikt HTML tags op dezelfde manier als normale HTML, maar met extra mogelijkheden om het interactief en dynamisch te maken. Je kan namelijk HTML tags koppelen aan variabelen en functies. Dit betekent dat je de inhoud kunt laten veranderen op basis van de gegevens in je component.

```Svelte
<script>
  let name = 'Nadira';
</script>

<h1>Hello, {name}!</h1>
```

- In de script tag definieer ik een variabele name en geef ik deze de waarde 'Nadira'.
In de h1 tag gebruiken ik {name} om de waarde van de variabele op de pagina te tonen. Dus op de pagina verschijnt "Hello, Nadira!".

### HTML met interactie
Nu ga ik een knop toevoegen die de tekst verandert wanneer je erop klikt. Dit laat zien hoe je HTML in svelte interactief kunt maken.

```Svelte
<script>
let name = 'Nadira';

function changeName() {
name = 'sammy';
}
</script>

<h1> Hello, {name}!</h1>
<button on:click={changeName}> Change name</button>
```
- Ik heb een functie changeName() gemaakt die de waarde van de variabele name verandert naar sammy wanneer de knop wordt ingedrukt.
- De knop heeft een on:click event dat de changeName functie aanroept wanneer je erop klikt.
- Hierdoor verandert de tekst op depagina van Hello, Nadira! naar Hello, sammy! wanneer je op de knop klikt.



