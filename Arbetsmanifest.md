1. [Vision och Mål](#vision-och-mål)
2. [Arbetsmetoder och Processer](#arbetsmetoder-och-processer)
	1. [Arbetstider](#arbetstider)
		1. [Daily Standup](#daily-standup)
	2. [Processer](#processer)
	3. [Utvecklingsverktyg](#utvecklingsverktyg)
3. [Ansvar och roller](#ansvar-och-roller)
4. [Kommunikationsplattform](#kommunikationsplattform)
5. [Trivselregler](#trivselregler)

## Vision och Mål
**Vision:** Att skapa en ledande e-handelsplattform som ger både privatpersoner och företag en smidig och säker shoppingupplevelse, oavsett enhet eller plattform.

**Mål:** Vår uppgift är att utveckla ett pålitligt och effektivt e-handelssystem som gör det enkelt för privatpersoner och företag att handla online.

## Arbetsmetoder och Processer
### Arbetstider
För arbetstider gäller 40 timmar i veckan. Arbete sker under vardagar där gruppen har möte med kund på onsdagar och fredagar.
### Arbetsmetodik
Projektet ska utföras agilt där varje dag börjar med en daily standup. Projektdokumentationen sker på engelska.
#### Daily Standup
- Start kl 09:00
- Varaktighet ca 15 minuter
- Mötet ska vara kortfattat och gruppmedlemmarna ska diskutera vad de har åstadkommit dagen innan och eventuella problem som har uppstått.
### Processer
Projektet inleds med en två veckor lång planeringsfas där projektstruktur bestäms och fokusområden identifieras. Innan programmeringsfasen inleds måndag 2024-10-04 ska gruppen ha ett längre möte. 

Under programmeringsfasen tillämpas parprogrammering - gruppen ska därför delas in i arbetspar innan varje sprint. Efter en sprint finns det möjlighet att byta programmeringspartner.

Sprintintervallen är satta till enveckorsperioder med kodgranskning innan kod ska sammanfogas.
#### Sprint reviews
- Ett längre möte hålls i slutet av varje sprint. Mötet ska ligga på max 1 timme där gruppen ska diskutera hur sprinten har gått och om något inte har hunnits med.
### Utvecklingsverktyg
- Github projects valdes som plattform för att skapa epics, user stories och tasks. 
- Vissa i gruppen ville även arbeta med Jira för att få erfarenhet.
#### Projektstruktur
Projektet ska utvecklas med mikrotjänster i åtanke. En preliminär översikt av systemet ritades upp.

<img src="https://kimmoprojectstorage.blob.core.windows.net/devlog/Pasted image 20241021150008.png" alt="mind map" />

#### Frontend
- React som frontendverktyg
- Bootstrap eller Tailwind som stylingbibliotek
- Sidan ska designas enligt en designmall.
##### Hosting för frontend
- Vercel?
#### Backend
- .NET som backendlösning
##### Hosting för backend
- Azure?
- Privat?
#### Databas
- Entity Framework Core
- SQL Server, PHPMyAdmin
- En privat databasserver
#### Testning
- ?

Kommunikation mellan de olika mikrotjänsterna ska ske med API:er.

## Ansvar och roller

Förslag lades fram om att låta olika personer variera roller veckovis. Initialt har gruppen valt dessa personer:
- [Andrés Santana](https://github.com/Nant1ng) valdes till produktägare.
- [William Gross](https://github.com/WILGROSS) valdes till ställföreträdande produktägare.
- [Kimmo Ahola](https://github.com/KimmoKAhola) valdes till scrum master.

I övrigt ska gruppen arbeta agilt där varje enskild medlem får bidra med sitt perspektiv.
## Kommunikationsplattform 

Discord används som den primära kommunikationsplattformen.

Frånvarorapportering sker i en dedikerad textkanal i discordservern. Personen som inte kan delta ska rapportera detta innan det dagliga morgonmötet.

### Trivselregler

- Kommunikation sker på svenska.
- Projektdokumentation sker på engelska.
- Samtliga medlemmar ska behandlas professionellt.
- Vid försening till möten ska man ansluta med avstängd mikrofon.
- Vid eventuella konflikter ska dessa i första hand lösas mellan inblandade parter genom direktkommunikation.
- I de fall där konflikter inte kan lösas mellan parterna kontaktas [Isabel Haataja](https://github.com/IsabelHaataja).