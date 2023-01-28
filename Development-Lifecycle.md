# Analyseren

Ik ben ingedeeld bij het groepje van The Verve Agency. We zijn langs geweest bij The Verve Agency op kantoor en hebben daar een briefing gehad over The Verve Agency en wat de opdracht is. Onze opdracht is om van de cariere pagina op de website een hele interactieve pagina te maken met veel animaties en interacties. Niets is te gek. The Verve Agency heeft soms een lieve hond op kantoor die ook aan skateboarden doet, dus die kan ik bijvoorbeeld namaken met een leuke interactie. Maar alles is mogelijk. Na deze briefing heb ik een debriefing geschreven. Voordat ik echt begon met mijn ideeën uit te werken heb ik eerst zorgvuldig de bestaande website doorgenomen, zodat ik een goed beeld heb van de website. Het leuke aan deze opdracht is dat ik zoveel gekke dingen mag gaan uitwerken als ik wil, dit betekend ook dat ik er voor heb gekozen om mij met animaties niet persé aan de huisstijl te houden omdat het mij zou limiteren. Wel houd ik mij aan de huisstijl bij dingen zoals bijvoorbeeld de navigatie en paragrafen en tekst kleur.

# Ontwerpen

Ik heb een aantal schetsen gemaakt om wat ideeen op papier te zetten:

![IMG_20230113_120034 2733](https://user-images.githubusercontent.com/101579892/212305326-fb9468cf-4378-4072-9646-fdc9cd65f28c.jpg)

![IMG_20230113_120040 2732](https://user-images.githubusercontent.com/101579892/212305373-c358c78b-c1a3-4cca-8969-651f67bc0877.jpg)

![IMG_20230113_120046 2734](https://user-images.githubusercontent.com/101579892/212305438-1ee729eb-80f0-422c-a2fa-9dd400d059bd.jpg)

![IMG_20230125_164943 2891](https://user-images.githubusercontent.com/101579892/214610429-032ecf3a-ccf3-4fbf-a914-e29539985f57.jpg)

![IMG_20230125_164951 2890](https://user-images.githubusercontent.com/101579892/214610517-d9b634dd-674c-4f50-8b8a-1297c00670bb.jpg)

![IMG_20230125_164957 2889](https://user-images.githubusercontent.com/101579892/214610613-080824b7-52a0-4c9d-a0df-6410e2781bba.jpg)


Hieronder zie je de breakdown schets die ik heb gemaakt:

![IMG_20230113_120056 2735](https://user-images.githubusercontent.com/101579892/212305513-44c54b61-2f67-4944-8e25-26a52cc16133.jpg)
![IMG_20230113_120104 2737](https://user-images.githubusercontent.com/101579892/212305579-d9ff6da7-b97c-4ffe-a2f5-dc09807d0975.jpg)
![IMG_20230113_120113 2736](https://user-images.githubusercontent.com/101579892/212305627-d409b2a6-72b0-42e1-8604-253300bd1f22.jpg)


## Schetsles
Tijdens een schets les die we gehad hebben gingen we ineens ook allemaal schetsen maken van eventuele animaties. Ik had daarvoor al de meeste schetsen gemaakt van de animaties die ik wilde gaan maken dus vond het lastig om nog weer andere ideeën te gaan uitwerken omdat ik al druk bezig was met animaties uit te werken. Maar ondanks dat heb ik toch een aantal leuke ideeën bedacht waarvan ik zelfs het image carousel heb uitgewerkt op mijn website, De andere dingen heb ik niet p mijn website uitgewerkt omdat ik er gewoon te weinig tijd voor had. Bekijk hieronder mijn schetsen van die dag:

![IMG_20230128_125933 2905](https://user-images.githubusercontent.com/101579892/215265461-2ed1c0a6-2c7a-467a-bb04-9df4b698d20b.jpg)

![IMG_20230128_125913 2906](https://user-images.githubusercontent.com/101579892/215265468-7e659210-3148-4cda-8699-5d4695aec57a.jpg)




# Bouwen


### Codepen probeersels
Het leek mij een handig idee om wat leuke interactieve onderdelen voor de website eerst alvast te maken zodat ik die later in de website kan plakken. Ik heb bijvoorbeeld al de hond en het skateboard gemaakt in codepen, ook heb ik een leuk effect gemaakt met letters die ik wil gaan gebruiken voor het 'join us now' gedeelte:

[Dog on skateboard codepen](https://codepen.io/R522022/pen/bGjqvPo)

[Skateboard](https://codepen.io/R522022/pen/abjwojJ)

[Letters voor join us now](https://codepen.io/R522022/pen/dyjvgjj)

De ogen van de hond volgen de cursor, dit heb ik weten te maken met de hulp van deze codepen: [JS Eyes follow cursor](https://codepen.io/natan-sitanggang/pen/YzpZXKR?editors=1010)

### Hover zaklamp

Ik had eerst een leuk idee om bij het eerste quote gedeelte de cursor te laten achtervolgen met een soort neon slang. Dit leek mij nog iets te moeilijk om te gaan maken en had daarna een leuk idee om de cursor te laten veranderen in een zaklamp en de zwarte achtergrond een beetje te laten verlichten waardoor je de woorden die erachter staan kan lezen.

Tot nu toe ben ik al best wel tevreden wat ik heb gemaakt. Ik heb het weten te maken dankzij een heel goed en duidelijk filmpje op youtube:

[Custom cursors](https://www.youtube.com/watch?v=rfpRZ2t_BrQ)

Ik heb een zaklamp cursor als volgt toegevoegd als je over het zwarte gedeelte hovert:

```CSS
.design-history:hover{
        cursor:URL('/assets/flashlight-svgrepo-com.svg'), auto;
    }
```

Ik wilde dat de tekst onder het zwarte vlak niet te selecteren is, daarvoor heb ik de volgende property gebruikt:

```CSS
user-select: none;
```

### moving gradient background

Ik heb bedacht dat het voor de mobile-first versie misschien leuk is om ipv de zaklamp een coole moving gradient background te maken. Dit is mij gelukt door het toevoegen van een keyframe en door background-size toe te voegen en door background-position te veranderen in de CSS. Bekijk de volgende code:

```CSS
.cool-gradient{
  background: linear-gradient(to top left, var(--verve-red), orange, yellow);
  background-size: 800%;
  animation: gradient-movement 5s linear infinite;
  background-position: right bottom;
}

@keyframes gradient-movement{
  0%{
    background-position: 0% 50%;
  }
  50%{
    background-position: 90% 100%;
  }
  100%{
    background-position: 0% 50%;
  }
}
```

### Scroll-timeline

Ik had op de website van CSS tricks gelezen over hoe je een animatie kan maken die beweegt op scroll, de `@scroll-timeline`. Helaas werkt deze bij moderne browsers nog niet. Dus dit is misschien iets van de toekomst. Nu kan je zulke dingen ook maken maar heb je ook JavaScript nodig.

### IntersectionObserver

Ik wilde net zoals op de website van The Verve Agency dat de verschillende pagina onderdelen rustig het beeld in zouden verschijnen. Helaas kan dit niet met de scroll-timeline, maar wel met een IntersectionObserver. Omdat ik het niet snpte hoe ik dit moest maken heb ik een filmpje opgezocht op youtube:

[Youtube IntersectionObserver](https://www.youtube.com/watch?v=T33NN_pPeNI)

Ik heb wat ik in dit filmpje zie precies overgenomen. Wat ik goed begrijp is de CSS, maar de JavaScript vind ik nog erg lastig. Dus ik zou onderstaande code graag nog een keer uitgelegd willen krijgen.

```JS
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) =>{
    console.log(entry)
    if (entry.isIntersecting){
      entry.target.classList.add('show');
    } else {
      entry.target.classList.remove('show');
    } 
  });
});

const hiddenElements = document.querySelectorAll('.hidden');
hiddenElements.forEach((el) => observer.observe(el));
```

### Image carousel

Ik heb met behulp van een video op youtube een image carousel gemaakt.

[Youtube video image carousel](https://www.youtube.com/watch?v=9HcxHDS2w1s)

In mijn image carousel werden sommige foto's vervormd omdat ze te groot waren voor de omtrek. Dit heb ik weten te verhelpen dankzij deze video:

[Youtube video image object-fit](https://www.youtube.com/shorts/oRnHwnT5jWU)

Door `object-fit:cover;` toe te passen in mijn code is de foto nu mooi :)

```CSS
.foto3, .foto4{
    height: 280px;
    width: 300px;
    object-fit: cover;
  }
```

### Overflow design history field

Ik had soms text overflow bij het design history field van de woorden die eronder vandaan kwamen. Dit het ik weten op te lossen door de container waar de tekst inzat een duidelijke breedte en hoogte te geven, en dan `overflow: hidden;` te geven.

```CSS
.random-text{
      height:64.8vh;
      width:100vw;
      overflow:hidden;
    }
```

### animation overflow

Als mijn hondje uit beeld ging skaten werd automatisch het beeldscherm ook breder. Dit is niet wat ik wil en kwam door mijn vorige oplossing op het idee om de hond in een container te plaatsen en die container een breedte te geven en dan overflow: hidden; dit heeft geholpen :)

```CSS
.dog-container{
  width:100vw;
  height: auto;
  overflow:hidden;
}
```

### zaklamp blijft te lang aan

Dit was een hele moeilijke issue. De zaklamp bleef aan nadat je het donkere veld had verlaten. Dit moest niet. Uiteindelijk heb ik dit opgelost door de volgende code:

```CSS
.light:hover{
    opacity:0;
    }
```

```JS
designHistory.addEventListener('mouseleave', function(){
  cursor.classList.remove('light');
});
```

### Cool underline hover

De desktop website van The Verve Agency heeft bij de navigatie een hele coole underline hover. Ik heb op instagram toevallig dit codevoorbeeld gezien waardoor ik dit gemakkelijk kon namaken. Ik heb zelf de kleur aangepast en het lijntje iets dunner gemaakt.

![screenshot-code](https://user-images.githubusercontent.com/101579892/214611446-956435d7-13c9-44ea-ba81-57063e3a3cb3.jpg)


# Integreren

Bij het integreren van de website had ik eerst een probleem die ik nog nooit had gehad. Ik kreeg bij het live zetten van de website niet de website te zien, maar de readme. Dit kwam omdat ik de index.html careers.html had genoemd. Dit werkt niet omdat github eerst zoekt naar de index en als die niet erin staat krijg je dus de readme te zien. Gelukkig heb ik dit kunnen oplossen.

# Testen

### lighthouse test

Ik heb een lighthouse test gedaan en daar kwam deze score uit:
![image](https://user-images.githubusercontent.com/101579892/214345348-08b4b140-0e2f-4c61-b369-b6c9b583a899.png)

Nadat ik een `title="menu"` had toegevoed aan de button kreeg ik de volgende score uit de test:
![image](https://user-images.githubusercontent.com/101579892/214345662-1338915e-fb1a-4f9f-a922-24e4403ca615.png)

Nu zou ik nog een paar handmatige test moeten doen zoals door de website heen tabben, en luisteren naar de screenreader of dat werkt.


