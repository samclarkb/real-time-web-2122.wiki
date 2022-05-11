## Week 1
Na de introductie presentatie van Justus ben ik eerst onderzoek gaan doen naar Sockets. Sockets is nieuw voor mij en wanneer iets nieuw is, vind ik het fijn om er zelf altijd nog wat extra informatie over op te zoeken.

### Chat room (Sockets io)

Socket.io (websockets) komen goed van pas wanneer je een real time app wil maken. In sommige gevallen wil je dat er data wordt ingeladen zonder dat de gebruiker de pagina herlaadt. Denk bijvoorbeeld aan whatsapp en Facetime. Socket.io kan ervoor zorgen dat client een 101 (switching protocols, TCP/IP) verbinding maakt met de server. Deze verbinding zorgt ervoor dat er data met erg weinige vertraging verstuurd kan worden. 

Nu ik het concept van Sockets voor mezelf helder heb, kan ik gaan beginnen met het maken van mijn eerste chat room. Ik zal al mijn bevindingen hieronder noteren.

Socket.io is een NPM package, dus het eerste wat je moet doen is het downloaden. Dit heb ik gedaan via de command line door 'npm i socket.io' uit te voeren. Om vervolgens connectie te maken met socket.io zeg je door middel van require("soclet.io") tegen Javascript dat je socket.io wilt gebruiken. Je moet ook communiceren op welke port socket.io moet draaien, dit doe je door er een functie van te maken. Binnen de parameters geef je het nummer van de port mee. Vervolgens maak ik hier een variable van, zodat ik hem kan gebruiken wanneer bepaalde gebeurtenissen zich voordoen. In het onderstaande voorbeeld zie je io.on("connection"). .on luistert naar een bepaalde gebeurtenis en in dit geval is dat 'connection'. Dus wanneer de client een connectie maakt met de server wordt er in dit geval connected naar de console gelogd.

``` js
const io = require("socket.io")(3000)

io.on("connection", socket => { // "connection" this function wil be executed whenever the client makes an connection with the server
console.log("connected")
})
```

Nu de connectie is gemaakt en we toegang hebben tot het socket object kunnen we events toevoegen. Ik wil ervoor zorgen dat gebruiker berichten naar elkaar kunnen versturen. In het onderstaande voorbeeld maak ik een event aan genaamd 'chat-message' met de parameter 'msg'. met io.emit zorg ik ervoor dat de data naar iedere gebruiker wordt verstuurd. 'msg' is nu nog niks, maar dit geef ik zometeen in de client betekenis.

``` js
io.on("connection", socket => { // "connection" this function wil be executed whenever the client makes an connection with the server
console.log("connected")

//chat-message refers to a custom event and msg refers to the actual data
socket.on('chat-message', msg => { 
		io.emit('chat-message', msg)
	})
})
```

Het server side stuk voor de basic chat room is nu klaar, ik ga nu over op de client. In ieder EJS component waarin ik Socket.io gebruik, include ik de head.ejs component. In de head.ejs maak ik verbinding met socket.io door naar socket.io te verwijzen in de script tag. Als je hier niet naar refereert zal Socket.io niet werken op de client. In dezelfde head component maak ik ook connectie met de client javascript file.

``` js
<script src="/socket.io/socket.io.js" defer></script> // Using the socket.io library 
<script type="module" src="scripts/script.js" defer></script> // refers to the client side javascript file 
```
First things first, ervoor zorgen dat ik globaal toegang heb tot de socket.io object binnen de client side Javascript file.

``` js
const socket = io()
```

De onderstaande code bevindt zich in script.js (client). We beginnen met socket te laten luisteren naar het 'chat-message' event die we hebben gemitted vanuit de server naar de client.

``` js
// listening to the emitted event from the client
socket.on('chat-message', msg => {
	const item = document.createElement('li') // create list items
	item.textContent = `${msg.msg}` // putting the message (data) into the just created list item
	messages.appendChild(item)
})

// chatForm refers to the form were the user typing and submitting his messages
chatForm.addEventListener('submit', event => {
		event.preventDefault() // prevents the page from reloading
                // if there is at least one character inside the input field
		if (input.value) { 
			socket.emit('chat-message', {
				msg: input.value, // refers to what the user has typed in the input field
			})
			input.value = '' // clears out the input field when someone submitted an message
		}
	})
``` 

Nu ik de basic chat app werkende heb is het tijd om deze uit te breiden. Iets wat ik graag wil toevoegen is dat de gebruiker weet van wie een bepaald bericht komt. Daarvoor moet ik iedere gebruiker een username laten invullen, zodat ik deze vervolgens kan meegeven met een bericht. 



## Week 2
### concept
Na vorige week kennis gemaakt te hebben met Socket.io, is het deze week tijd voor het beginnen aan de eindopdracht. Voordat ik enig stukje code kan schrijven is het natuurlijk essentieel dat ik een helder concept heb uitgedacht. Voor het verzinnen van het concept heb ik heb ik eerst drie concepten bedacht, om daar vervolgens eentje uit te kiezen. Het was de bedoeling dat je rondom een bepaalde api meerdere soorten concepten verzon.

1. Wie ben ik?:

Het eerste concept wat ik verzonnen heb is gebaseerd op het spel wie ben ik. Het idee is dat gebruikers een room aan kunnen maken van max 2 personen en dan tegen elkaar wie ben ik kunnen spelen. De twee spelers krijgen beide een 'spelbord' met daarop een stuk of 20 gezichten (+ naam). Daarna is het de beurt aan de eerste speler om een vraag te stellen over het desbetreffende kaartje. Iedere vraag moet beantwoord worden met ja of nee, dus er kunnen geen open vragen worden gesteld. Een vraag die bijvoorbeeld kan is: is het een vrouw? Stel dat klopt, dan kan jij alle gezichten van de mannen dichtklappen en dan ben je weer een stap dichterbij de winst. Daarna mag de andere speler een vraag stellen.

<img src='https://github.com/samclarkb/real-time-web-2122/blob/main/images/idee1.png' width='300px'/>

2. Wie is het?

Bij dit concept krijgen de gebruikers de omtrek van een personage te zien. Daarbij krijgen ze de keuze uit vier verschillende antwoorden en het is aan de gebruikers om het juiste antwoord te herkennen. Dit spel kan met meer dan twee personen gespeeld worden. De persoon die het als eerste goed heeft, wint de betreffende ronde en krijgt 1 punt.

<img src='https://github.com/samclarkb/real-time-web-2122/blob/main/images/idee2.png' width='300px'/>


3. Letter shuffle

Het volgende concept is afgeleid van het 19 letterwoord van Lingo. Met dit spel zitten er ook weer verschillende gebruikers in een room, dit kunnen er meer dan twee zijn. Alle gebruikers krijgen allemaal hetzelfde door elkaar geschudde woord te zien. Het is aan de gebruiker om te achterhalen welk woord er bedoeld wordt. Degene die het woord als eerste goed raadt, heeft deze ronde gewonnen.

<img src='https://github.com/samclarkb/real-time-web-2122/blob/main/images/idee3.png' width='300px'/>

### API

Uiteindelijk heb ik gekozen voor 'Wie ben ik?'. Ik heb voor dit concept gekozen, omdat dit vroeger altijd mijn lievelingspelletje was en het, naar mijn mening, uitdagend genoeg is. Voor het spel wie ben ik heb ik een API nodig waar ik alle characters vandaan kan halen. Ik heb het web eerst afgezocht naar een wie ben ik API, alleen heb ik die jammer genoeg niet gevonden. Toen ben ik gaan kijken naar een alternatief en toen stuitte ik al gauw op de anime serie Naruto. Deze serie bevat veel personages met herkenbare karakteristieken.

API link: https://naruto-api.herokuapp.com/api/v1/characters

Het fetchen via de server ging vrij gemakkelijk. Ik heb de data alleen wel eerst een beetje moeten opschonen. De characters die een voor en een achternaam hebben waren voorzien van een underscore. Dit vond ik er niet mooi uitzien, dus heb ik met behulp van replace de underscore vervangen door een spatie. Deze functie heb ik vervolgens aangeroepen in de fetch, zodat ik de schone data render.


``` js
app.get('/chat', (req, res) => {
	const nickname = req.query.nickname // refers to the input field where the user sets his nickname
	fetch(`https://naruto-api.herokuapp.com/api/v1/characters`) // external API
		.then(res => res.json())
		.then(data => {
			res.render('chat', {
				nickname, // renders the the nickname of the user, so we can display the username in the chatroom
				data: filteredNames(data).slice(24, 38), // fetching 14 characters, starting with character 24 and endning with the 38th
			})
		})
})

const filteredNames = data => {
	const filterNames = data.map(item => {
		return {
			...item, // Spreading the array of characters to arguments, so I can apply .replace() to the array			name: item.name.replace('_', ' '), // Cleaning the names of the characters, removing underscore
		}
	})
	return filterNames
}
```

### Display Username 
Om duidelijk te maken met wie een gebruiker aan het chatten is, wil ik bij ieder bericht de afzender van het bericht weergeven. Ten eerste zet ik de ingevoerde username in een globale variable, zodat ik deze op een later moment kan gebruiken.

``` js
const username = new URLSearchParams(window.location.search).get('nickname')
```

Voorheen verzond ik alleen de data binnen het input veld (message/bericht) naar de client. Maar nu voeg ik daar de username aan toe. Dus wanneer de gebruiker nu een bericht verstuurd wordt het bericht en de username naar de client verzonden. De if statement kijkt of er iets van een character binnen het input veld staat.

```js
// Checks if there is some data within the input field
if (input.value) {
	socket.emit('chat-message', {
		msg: input.value, // refers to what the user has typed in the input field
		nickname: username, // refers to the user who send the message
	})
	input.value = '' // clears out the input field when someone submitted an message
}
```

Als laatste voeg de onderstaande regel code toe. Dit zorgt ervoor dat naast het ingevoerde bericht, ook de nickname van de afzender wordt weergegeven. ${msg.nickname} refereert naar de nickname van de afzender.

```js
item.textContent = `${msg.nickname}: ${msg.msg}` // displays the message and the nickname in the just created list item
```



### Data model
Data modeling is iets compleets nieuws voor mij en na de uitleg had ik nog steeds niet echt een goed beeld van het nou precies inhoud. Wegens deze reden heb ik me nog extra verdiept in het onderwerp. Het artikel wat op Github staat dat gaat over data modeling, heeft mij hierbij goed geholpen. Een data model zorgt ervoor dat alle data die je gebruikt in kaart wordt gebracht. Het is een overzicht van de data en wat de relaties zijn tussen de verschillende data types. Hieronder zie je mijn voorlopige data model, de kans is groot dat dit in de aankomende week nog wordt aangepast.

<img src='https://github.com/samclarkb/real-time-web-2122/blob/main/images/dataModel0.9.png' width='500px'/>


## Vakantie week

Het is me vorige week gelukt om 'is typing..' te broadcasten. Helaas klopt dit stukje code nog niet helemaal. Wanneer een gebruiker ooit iets heeft ingevuld in het input veld blijft 'is typing..' er voor altijd staan. Ook wanneer het input veld leeg is. De onderstaande code leek voor mij logisch alleen doet het helaas niks.

``` js
socket.on('stop-typing', function () {
		if (input == '') {
			return
		}
		feedback.innerHTML = ''
	})

```

## Week 3
Dit is de week waarin ik het eindproduct moet opleveren. Ik heb voor mezelf een lijstje gemaakt met dingen die ik deze week wil doen:
- is typing.. broadcast verwijderen wanneer de het input veld leeg is 
- Data model kloppend maken 
- De gebruiker één random character toewijzen
- De gebruikers een room laten maken en kunnen joinen
- De gebruiker laten weten wanneer hij het juiste character heeft geraden (als ik genoeg tijd heb)

Voor en tijdens de vakantie stuitte ik op het probleem dat _username is typing.._ niet werd verwijderd wanneer de gebruiker stopte met typen. Na lang zoeken heb ik Daan (student assistent) om hulp gevraagd en die wist het probleem gelijk te vinden. Ik was vergeten om het _stop typing_ event te emitten naar de client, erg dom dus.

```js
socket.on('stop-typing', data => {
	io.emit('stop-typing', data)
})
```

### Random character
Ik ben de week begonnen met het toe te wijzen van één random character aan de gebruiker. Ik ben begonnen met het schrijven van een functie die een random object uit de array haalt. De onderstaande code laat zien hoe ik dat heb gedaan.

``` js
const randomizer = data => {
	return data[Math.floor(Math.random() * data.length)] // takes one random object out of the array
}
```
Vervolgens render ik de onderstaande data in de fetch. Randomizer is de functie die ik hierboven heb aangemaakt en met (data.slice(24, 38)) zeg ik dat hij het willekeurige object binnen de range van 24 tot 38 moet halen.

``` js
randomCharacter: randomizer(data.slice(24, 38)), // applying the randomCharacter function to the characters 24 till 38
```
Nu heb ik binnen mijn ejs component toegang tot het willekeurige object. Iedere keer dat de gebruiker opnieuw connectie maakt met de server, wordt er een nieuw willekeurig character toegewezen.

``` js 
<h4><%= randomCharacter.name %></h4>
<div id="givenCharacter" style="background-image: url(<%=randomCharacter.images[0] %>)"></div>
```

### Username is connected 
Ik laat nu aan de gebruiker weten wanneer er een user connectie maakt of wanneer er een gebruiker de connectie met de server verbreekt. Ik wil deze functie optimaliseren naar een functie waar de gebruiker ziet wie er connectie maakt en wie er de connectie verbreekt. Het is me uiteindelijk alleen gelukt om te laten zien welke user er een connectie heeft gemaakt.

Hier emit ik de username naar de server binnen het _user-connected_ event 

```js
socket.emit('user-connected', username)
```
server side:

```js
socket.on('user-connected', username => {
	io.emit('user-connected', username)
}) 
```
Vervolgens heb ik een functie in de client geschreven die luistert naar de _user-connected_ event en toegang heeft tot de, vanuit de server meegegeven, username. De code comments beschrijven per regel wat de functie doet.

``` js 
socket.on('user-connected', username => {
	const item = document.createElement('li') // creates an list item
	messages.appendChild(item) // appends the new list item to the unordered list
	item.textContent = username + ' is connected' // Displays who is connected
})
```

### Chatroom scroll
Deze week stuitte ik weer op een ander probleem. Wanneer er meer berichten in het frame staan dan dat er in het scherm past, liepen de berichten door naar beneden. Dit is natuurlijk niet wenselijk. Ik wilde precies hetzelfde hebben als wat er gebeurd bij whatsapp. Daar zie je de meest recente berichten en worden de berichten niet meer op het scherm passen naar boven gedrukt.

Dit heb ik toegevoegd aan de events waar er iets wordt getoond in de chatroom, zodat er wordt gescrold naar de meest recente berichten.

```js
messages.scrollTop = messages.scrollHeight // scrolls to the bottom of the ul, so the most recent message are shown
```
En ik heb een overflow-y scroll op the UL (list met alle messages) toegepast.

``` css
#messages {
height: 90vh;
overflow-y: scroll;
}
```

### Correct answer
In eerste instantie wilde ik rooms toevoegen, maar door gebrek aan tijd heb ik ervoor gekozen om dit niet doen. In plaats van rooms ga ik proberen om een functie te schrijven die de gebruiker laat weten wanneer hij/zij het correcte antwoord heeft ingevoerd. Het is me uiteindelijk gelukt, maar ik heb hier wel het meeste moeite mee gehad. 

Ik ben begonnen met het omzetten van het fetch request. De fetch request gebeurde eerst binnen de chat route en het nadeel hiervan was, is dat ik de opgehaalde data nergens anders kon gebruiken. Ik heb de fetch request nu in een globale variable gezet, zodat ik de data overal kan gebruiken. Ik heb de data buiten de app.get nodig om te kijken om een gebruiker het correcte antwoord heeft ingevuld.

```js
app.get('/', (req, res) => {
	fetchData() // Declaring the fetch function on the home page
	res.render('home')
})
```
De onderstaande functie zet twee losse strings in een array. De functie voegt namelijk de username en de aangewezen character in een array. Wanneer ik deze functie aanroep op het moment wanneer er een nieuwe gebruiker wordt gemaakt, kan ik door middel van een console log zien welke character een gebruiker toegewezen heeft gekregen.

```js
const correctAnswer = (character, nickname) => {
	// pushes the name of the character and the nickname into the empty array
	characterAndNicknameArray.push({
		character: character.name,
		name: nickname,
	})
}
```
De if statement checkt of randomCharacter wordt uitgevoerd. Mocht dit het geval zijn dan wordt de functie correctAnswer uitgevoerd met de twee parameters als data. randomCharacter en nickname worden in dit geval dus toegevoegd aan de lege array. Dus iedere keer wanneer er zich een nieuwe gebruiker voordoet, wordt de character en de username van die gebruiker  in de characterAndNicknameArray array gestopt.

```js
socket.on('new-user', user => {
	nickname = user.username // getting the username of the Client
	if (randomCharacter) {
		correctAnswer(randomCharacter, nickname)
	}
	console.log(characterAndNicknameArray) // logging the username + the character of an specific user
})
```

Ik heb wat code toegevoegd aan de chat-message socket event, omdat ik wil dat de applicatie feedback stuurt op basis van de inhoud van het bericht van de gebruiker. De if statement kijkt of de value van character uit de characterAndNicknameArray array, gelijk staat aan wat de gebruiker heeft ingevoerd in het input veld. Als dit het geval is, wordt er _Computer: Correct!_ weergegeven in de messages ul.

``` js
// search within the array variable if character.name is equal to the message. If so, correct will be displayed in the chat room.
// character refers to character.name within the characterAndNicknameArray array
if (array.find(item => {
	return item.character === msg.msg // Checks if the user filled in the correct character as answer
})) 
{io.emit('chat-message', { nickname: 'Computer', msg: 'Correct!' }) // Displays Computer: correct! when a user guesses the right answer
}
```

Hier zie je dat wanneer een gebruiker de juiste naam invoert, er _Correct!_ wordt weergegeven.

<img src='https://github.com/samclarkb/real-time-web-2122/blob/main/images/correctAnswer.png' width='500px'/>
