# Xsens DOT sensoren

In dit project hebben wij de Xsens DOT sensoren aangewezen gekregen om mee te werken, het doel van dit project is dan ook onze eigen omgeving maken waarin we met deze sensoren kunnen communiceren. De communicatie van de Xsens DOT sensoren gaat via bluetooth, de bluetooth specificatie hiervan is in de bijlagen te vinden. Hier kan je ook meteen meer lezen over de sensoren in de bijbehorende user manual of in het curicculum. De bluetooth communicatie wordt voor ons uit handen genomen door de Web Bluetooth API die te vinden is in chromium. Wij werken met chromium en dus een web app omdat dit de goedkoopste en snelste manier is om zo gebruiksvriendelijk mogelijk een app voor alle mogelijke platformen te bouwen.

## Bestaande Xsens software

Xsens heeft zelf al een aantal tools ontwikkeld, deze tools zijn echter niet al te gebruiksvriendelijk en dienen vooral om ruwe data te exporteren.

### Xsens DOT app

De Xsens DOT app is een mobile applicatie die zowel op IOS als op Android te downloaden is. In deze app kan je meerdere sensoren verbinden, synchroniseren en data opnemen in alle verschillende formaten die de sensor biedt. De data wordt opgeslagen in een CSV-bestand met als doel dat de gebruiker dit in een ander programma weer kan gebruiken om het te visualiseren.  

### Xsens DOT server

De xsens dot server biedt dezelfde mogelijkheden als de app maar dan op Windows, MacOS en Ubuntu. Het enige wat het niet heeft is dat je de data in real time kan zien, dit kan op de DOT app wel. Voor installatie instructies is de github een goede bron de [github repository](https://github.com/xsens/xsens_dot_server) van de xsens server.

### Xsens DOT data exporter

De Xsens DOT data exporter lijkt qua uiterlijk erg veel op de Xsens DOT server, echter is de enige functionaliteit van deze exporter de opgenomen data die op de sensor zelf staat te exporteren. De data exporter is [hier](https://www.xsens.com/cs/c/?cta_guid=6161288a-808d-4962-a052-fdc70ceeb167&signature=AAH58kEYaW3PtOUjPd8fVX_5pI5hnq2B7g&pageId=21656698828&placement_guid=772e9717-e2ae-4e1d-9293-97242608581b&click=a6272875-faf3-45b3-ad30-a0b2b241d97d&hsutk=&canon=https%3A%2F%2Fwww.xsens.com%2Fdeveloper&portal_id=3446270&redirect_url=APefjpFpp1M7GmXQhCW6PEMW1vxst7Vc8zRTvBvRoSOC2mGpP1Jsh6Er3NwqtRvdC8sfRk6dtpqcebnZaHXDabnugocLMFCZnOvyzI5dR9m34tX3MS3migZhbRIryGsQ2Bnim_1CciMM2ms7mn6tCEemFbikXtBNqUnouZMpR6qwDFFnPDx8Ya99NpRECanlaQCBOe63855n67jcntoWuEQADwmrdHK9KA) beschikbaar voor windows en [hier](https://www.xsens.com/cs/c/?cta_guid=7b2515a6-984b-4316-b76f-6859a2c60d97&signature=AAH58kHKgnHhEWBsg5yGaDNpiX01DDKEFw&pageId=21656698828&placement_guid=1eb13ab4-30e2-4a01-9050-e6bf2a9a72d4&click=0c05d60d-939c-4367-94c0-67c204bffc4c&hsutk=&canon=https%3A%2F%2Fwww.xsens.com%2Fdeveloper&portal_id=3446270&redirect_url=APefjpHdwJno6klbV8I2y9KH1XcXdNG96Lo5Cf8hmw4Ti6gZqTsKyVwuxW_lgNeX_R597Zl4dL4WpUxYXxzJKa381KQrcjqOBnGYt8vzyKZkng9CYLuYh_3zltJQ_OTg9WV17jfywfj0TzPbjX8bt_6Ce55Jk5LY6f1AlYldOUQC_1p2jfJ2V0KvMdDpGP36D8PXD8k7SpIlxGiX5SzszG4eht2uGdjPVA) voor MacOS. [Deze pagina](https://www.xsens.com/developer) heeft downloads voor alle besproken tools.

## Known bugs en beperkingen

Windows 11 kan niet verbinden met Bluetooth devices via de Web Bluetooth API. Dit is een bug in chromium, de progress van deze bug wordt [hier](https://bugs.chromium.org/p/chromium/issues/detail?id=1285296) bijgehouden.

Gimbal Lock is een bekend probleem bij gyroscopen. In essentie is gimbal lock het verliezen van een of meerdere assen of “gimbals”, [hier](https://sundaram.wordpress.com/2013/03/08/mathematical-reason-behind-gimbal-lock-in-euler-angles/) is daar in meer detail over te lezen. We zien dit ook terug in ons project wanneer we werken met Euler angles, de Y as gaat dan niet verder dan 90 graden waar we eigenlijk wel verwachten dat hij doorgaat tot 180 graden. Xsens legt [hier ](https://base.xsens.com/s/question/0D509000016hfRyCAI/euler-yaxis-issue-over-90-degrees?language=en_US)uit hoe dat komt.

Linux heeft een specifieke bluetooth driver nodig (BlueZ) om te kunnen werken met de Web Bluetooth API. [Deze bron](https://acassis.wordpress.com/2016/06/28/how-to-get-chrome-web-bluetooth-working-on-linux/) legt uit hoe je dit werkend krijgt. Echter is dit ons tot dusverre niet gelukt.

Opera en Brave browsers hebben de Web Bluetooth API globaal uitgezet, op Chrome en Edge werkt deze wel.

De ID’s van de notificaties syncStatus en exportFlashInfo zijn beide 0x51, echter is het nodig om ze beide in dezelfde enum te hebben staan omdat de notification_handler class hierop gebouwd is. Aangezien syncStatus eerst komt in de enum zal je hier een callback functie aan moeten hangen voor exportFlashInfo.

Het automatisch synchroniseren van de sensoren is tot nu toe niet mogelijk, er is namelijk toegang nodig tot het Mac-adres van de sensoren. Helaas biedt web bluetooth deze mogelijkheid niet. Belangrijk om te weten is dat de MAC-adressen die te zien zijn wanneer je een device wilt verbinden niet echt zijn, deze zijn kunstmatig gegenereerd om ze uit elkaar te kunnen houden. Er is [een issue aangemaakt](https://github.com/WebBluetoothCG/web-bluetooth/issues/583) op de web bluetooth github, hieruit is geconstateerd dat volgens het World Wide Web Consortium of W3C (de organisatie achter alle standaarden van het web) het niet toegestaan is om een unieke gebruiker te identificeren op basis van web fingerprinting, je kan [hier](https://www.w3.org/TR/fingerprinting-guidance/#what-is-fingerprinting) meer lezen over web fingerprinting.

## Onze bluetooth library

### Structuur

We hebben 4 centrale bestanden waarin de belangrijkste functionaliteiten en informatie te vinden is. Deze 4 bestanden zijn:

**[bluetooth.js](https://github.com/hu-project334/project334/blob/main/src/libraries/bluetooth.js)**

In dit bestand is de centrale XsensDot class te vinden. Deze class bevat alle functionaliteiten van de sensor en alle communicatie met WebBluetooth.

**[bluetooth_enums.js](https://github.com/hu-project334/project334/blob/main/src/libraries/bluetooth_enums.js)**

In dit bestand zijn alle hexadecimale waardes gedefinieerd in enums zodat de code makkelijk te lezen is.

**[notification_handler](https://github.com/hu-project334/project334/blob/main/src/libraries/notification_handler.js)**

De notification_handler class zorgt ervoor dat je verschillende call back functies kan hangen aan verschillende enum types. Tot op heden is dit wel gelimiteerd tot enum types uit notificationEnum

**[payload_handlers](https://github.com/hu-project334/project334/blob/main/src/libraries/payload_handlers.js)**

In het payload_handlers.js bestand is alle wiskunde en parsing van de sensor data te vinden. Tot op heden is er maar een handler voor de orientationQuaternion payload.

### TODOs

- De mogelijkheid dat je de macadres van de sensor mee kan geven aan het object




## Bijlagen

[Xsens DOT BLE Services Specifications.pdf](https://github.com/hu-project334/project334/files/8707636/Xsens.DOT.BLE.Services.Specifications.pdf)

[Xsens DOT Educational curriculum.pdf](https://github.com/hu-project334/project334/files/8707637/Xsens.DOT.Educational.curriculum.pdf)

[Xsens DOT User Manual.pdf](https://github.com/hu-project334/project334/files/8707638/Xsens.DOT.User.Manual.pdf)
