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

## Svelte tutorials: Nested components

Kleinere herbruikbare componenten maken, en deze in andere componenten gebruiken.





