## Week 1
Na de introductie presentatie van Justus ben ik eerst onderzoek gaan doen naar Sockets. Sockets is nieuw voor mij en wanneer iets nieuw is, vind ik het fijn om er zelf altijd nog wat extra informatie over op te zoeken.

Socket.io (websockets) komen goed van pas wanneer je een real time app wil maken. In sommige gevallen wil je dat er data wordt ingeladen zonder dat de gebruiker de pagina herlaadt. Denk bijvoorbeeld aan whatsapp en Facetime. Socket.io kan ervoor zorgen dat client een 101 (switching protocols, TCP/IP) verbinding maakt met de server. Deze verbinding zorgt ervoor dat er data met erg weinige vertraging verstuurd kan worden. 

https://socket.io/get-started/chat

## Week 2
### concept
Na vorige week kennis gemaakt te hebben met Socket.io, is het deze week tijd voor het beginnen aan de eindopdracht. Voordat ik enig stukje code kan schrijven is het natuurlijk essentieel dat ik een helder concept heb uitgedacht. Voor het verzinnen van het concept heb ik heb ik eerst drie concepten bedacht, om daar vervolgens eentje uit te kiezen. Het was de bedoeling dat je rondom een bepaalde api meerdere soorten concepten verzon.

1. Wie ben ik?:

Het eerste concept wat ik verzonnen heb is gebaseerd op het spel wie ben ik.

<img src='https://github.com/samclarkb/real-time-web-2122/blob/main/images/idee1.png' width='300px'/>

2. Wie is het?

<img src='https://github.com/samclarkb/real-time-web-2122/blob/main/images/idee2.png' width='300px'/>


3. Letter shuffle

<img src='https://github.com/samclarkb/real-time-web-2122/blob/main/images/idee3.png' width='300px'/>

### API

Uiteindelijk heb ik gekozen voor 'Wie ben ik?'. Ik heb voor dit concept gekozen, omdat dit vroeger altijd mijn lievelingspelletje was en het, naar mijn mening, uitdagend genoeg is. Voor het spel wie ben ik heb ik een API nodig waar ik alle characters vandaan kan halen. Ik heb het web eerst afgezocht naar een wie ben ik API, alleen heb ik die jammer genoeg niet gevonden. Toen ben ik gaan kijken naar een alternatief en toen stuitte ik al gauw op de anime serie Naruto. Deze serie bevat veel personages met herkenbare karakteristieken.

API link: https://naruto-api.herokuapp.com/api/v1/characters

data ophalen en filteren

broadcasting 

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

