# KPlayer

**Gratis videospelare för iPhone och Android som spelar MKV och AVI med SMI- och SRT-undertexter, helt utan konvertering. Appen strömmar också video direkt från din NAS eller PC.**

<!-- languages -->
<p>
<a href="README.md"><img src="assets/languages/en.svg" width="66" height="20" alt="English"></a>
<a href="README.ko.md"><img src="assets/languages/ko.svg" width="66" height="20" alt="한국어"></a>
<a href="README.zh-CN.md"><img src="assets/languages/zh-CN.svg" width="66" height="20" alt="简体中文"></a>
<a href="README.zh-TW.md"><img src="assets/languages/zh-TW.svg" width="66" height="20" alt="繁體中文"></a>
<a href="README.ja.md"><img src="assets/languages/ja.svg" width="66" height="20" alt="日本語"></a>
<a href="README.de.md"><img src="assets/languages/de.svg" width="66" height="20" alt="Deutsch"></a>
<a href="README.fr.md"><img src="assets/languages/fr.svg" width="66" height="20" alt="Français"></a>
<a href="README.es.md"><img src="assets/languages/es.svg" width="66" height="20" alt="Español"></a>
<a href="README.pt-BR.md"><img src="assets/languages/pt-BR.svg" width="66" height="20" alt="Português (Brasil)"></a>
<a href="README.it.md"><img src="assets/languages/it.svg" width="66" height="20" alt="Italiano"></a>
<a href="README.nl.md"><img src="assets/languages/nl.svg" width="66" height="20" alt="Nederlands"></a>
<picture><img src="assets/languages/sv-active.svg" width="66" height="20" alt="Svenska"></picture>
<a href="README.nb.md"><img src="assets/languages/nb.svg" width="66" height="20" alt="Norsk"></a>
<a href="README.da.md"><img src="assets/languages/da.svg" width="66" height="20" alt="Dansk"></a>
</p>
<!-- /languages -->

![Platform](https://img.shields.io/badge/platform-Android%207.0%2B%20%C2%B7%20iOS%2016.4%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Google Play](https://img.shields.io/badge/Google%20Play-download-34A853)](https://play.google.com/store/apps/details?id=app.kilho.kplayer&hl=sv)
[![App Store](https://img.shields.io/badge/App%20Store-download-0D96F6)](https://apps.apple.com/se/app/id6839947869)

> Detta dokument är en översättning. Vid skillnader gäller den [koreanska versionen](README.ko.md).

![KPlayers spellista med miniatyrer, spelaren med knappar och förloppsindikator och en video med undertexter](images/kplayer-sv.webp)

## Översikt

En film som fungerar fint på datorn går ibland inte att öppna i telefonen, eller så får du bild men inget ljud, eller så är undertexterna skrivna på utomjordiska. KPlayer är en videospelare som öppnar de filerna **som de är, utan konvertering**. Den läser MKV-, AVI-, WMV- och TS-video, AC3- och DTS-ljud samt SMI-, SRT- och ASS-undertexter direkt.

Du behöver inte heller kopiera videorna till telefonen. Anslut till en **NAS, till exempel från Synology, eller en delad mapp i Windows**, bläddra bland mapparna och tryck på en video för att spela den. Undertexterna bredvid följer med.

Ställ in ljusstyrka och volym med en hand, ha videon kvar i ett litet fönster med bild i bild (PiP) medan du använder andra appar, eller lyssna bara med skärmen släckt. En video du lämnade halvvägs fortsätter där du slutade.

## Funktioner

- **23 videoformat** — från MP4, MKV, AVI, MOV, WMV, WebM och FLV till TS, M2TS, VOB och RMVB. Inga codecar att installera.
- **AC3- och DTS-ljud** — ljudet som finns i många filmfiler spelas som det är.
- **Hittar undertexterna åt dig** — SMI-, SRT-, ASS- och VTT-filer med samma namn som videon läses in tillsammans med den. Även äldre koreanska undertextfiler blir läsbara.
- **Spela direkt från NAS eller PC** — anslut via SMB (Windows-delning, NAS) eller WebDAV. Inget att ladda ner.
- **Spellista** — lägg till hela mappar, dra för att ändra ordningen, upprepa alla, upprepa en eller blanda. Listan finns kvar när du har stängt appen.
- **Återuppta** — kommer ihåg var du är i varje video.
- **Gester** — dubbeltryck för att hoppa 10 sekunder, svep i sidled för att spola, svep uppåt eller nedåt för ljusstyrka och volym, nyp för att zooma. Du kan ändra vad varje gest gör eller stänga av den.
- **Bild i bild (PiP)** — fortsätt titta medan du använder andra appar. (Android 8.0 eller senare, iPhone)
- **Spela video i bakgrunden** — ljudet fortsätter med skärmen släckt, och du kan pausa eller gå till nästa video från låsskärmen.
- **Skärmrotering** — automatisk, låst stående eller låst liggande. Ditt val gäller även nästa video.
- **Öppna från filhanteraren** — tryck på en video där, välj KPlayer, så spelas den.
- **Mörkt utseende och 22 språk**

## Ladda ner / Installera

- **Android** — [Hämta på Google Play](https://play.google.com/store/apps/details?id=app.kilho.kplayer&hl=sv)
- **iPhone** — [Hämta i App Store](https://apps.apple.com/se/app/id6839947869)

På datorn använder du [KPlayer för Windows och macOS](https://github.com/kilhonet/KPlayer). Dess sida är <https://kilho.net/kplayer>.

## Användning

### Kom igång

![1 tryck på uppspelningsknappen på startskärmen, 2 tryck på Lägg till, 3 öppna mappen med dina videor och 4 tryck på videons namn](images/start-sv.webp)

1. Öppna KPlayer och tryck på **uppspelningsknappen** i mitten (1 på bilden).
2. När den tomma spellistan visas trycker du på **Lägg till** (2).
3. Öppna mappen med dina videor (3).
4. **Tryck på en videos namn**, så läggs den till i spellistan och börjar spelas (4).

**Android** — första gången du öppnar mappskärmen frågar den om åtkomst till dina videor. Tillåt det, så visas bara de mappar som innehåller videor.

**iPhone** — på mappskärmen finns **KPlayer** (KPlayers egen mapp), **Foton** och **Lägg till en annan mapp**. Foton frågar om åtkomst första gången du trycker på det. För videor i appen Filer väljer du deras mapp en gång med **Lägg till en annan mapp**, och sedan öppnas den direkt.

Nästa gång finns spellistan kvar, så det är bara att trycka på en video.

### Spelaren

![Spelaren med siffror: 1 mapp och filnamn 2 inställningar 3 spela och pausa 4 förloppsindikator 5 föregående, paus, nästa 6 tid 7 undertexter 8 rotera skärmen 9 spellista](images/player-sv.webp)

Tryck en gång på skärmen för att visa knapparna. De försvinner av sig själva efter 2 sekunder.

| Nr | Objekt | Beskrivning |
|---|---|---|
| 1 | Titel | `Mapp > Fil [nummer/totalt]` |
| 2 | Inställningar | Öppnar inställningarna medan du tittar |
| 3 | Spela / Pausa | Växlar varje gång du trycker |
| 4 | Förloppsindikator | Tryck eller dra för att flytta. Tiden visas ovanför medan du drar |
| 5 | Föregående · Paus · Nästa | Går till föregående eller nästa video i spellistan |
| 6 | Tid | Aktuell position / total längd. I stående läge visas den ovanför förloppsindikatorn |
| 7 | Undertext | Slår på och av undertexterna. Grå betyder av |
| 8 | Rotera skärmen | Växlar i den här ordningen: **Automatisk rotering** → **Låst stående** → **Låst liggande** |
| 9 | Spellista | Öppnar spellistan medan videon fortsätter |

### Gester

![Dubbeltryck till höger för att hoppa 10 sekunder framåt, svep i sidled för att spola, svep uppåt till vänster för ljusstyrka och till höger för volym](images/gestures-sv.webp)

| Gest | Resultat |
|---|---|
| Tryck en gång | Visar eller döljer knapparna |
| Dubbeltryck till vänster eller höger | 10 sekunder bakåt eller framåt |
| Dubbeltryck i mitten | Pausar eller fortsätter spela |
| Svep i sidled | Spolar bakåt eller framåt. Från ena skärmkanten till den andra är 2 minuter |
| Svep uppåt eller nedåt till vänster | Ljusstyrka. Den ändras bara i den här appen och återgår till det normala när du lämnar den |
| Svep uppåt eller nedåt till höger | Volym |
| Sära på eller nyp ihop två fingrar | Gör bilden större eller mindre |

Ändra vad varje gest gör i **Inställningar → Touchkontroller**.

### Välja videor i mappar

![Mappskärmen med siffror: 1 mappar med videor 2 servrar 3 Lägg till server 4 aktuell plats 5 videons namn 6 kryssruta 7 Markera alla 8 Avmarkera alla](images/folders-sv.webp)

Tryck på **＋** längst ner i spellistan för att öppna skärmen. Bilden visar Android.

| Nr | Objekt | Beskrivning |
|---|---|---|
| 1 | Den här enheten | Mappar med videor. På iPhone ser du KPlayer, Foton och mapparna du har lagt till |
| 2 | Servrar | De NAS-enheter och datorer du har anslutit. **Håll nedtryckt** på en för att redigera eller ta bort den |
| 3 | Lägg till server | Ansluter en ny NAS eller PC |
| 4 | Aktuell plats | Tryck på ett tidigare namn för att gå upp till den mappen |
| 5 | Videons namn | Tryck för att lägga till videon i spellistan och spela den direkt |
| 6 | Kryssruta | Lägger till videon i spellistan eller tar bort den därifrån, utan att spela. En markerad video finns i spellistan |
| 7 | Markera alla | Lägger till alla videor i mappen och dess undermappar |
| 8 | Avmarkera alla | Tar bort samma videor från spellistan. Filerna ligger kvar där de är |

Filerna sorteras efter nummer, så `Avsnitt 2` kommer före `Avsnitt 10`.

### Titta med undertexter

![Med Spring 01.smi bredvid Spring 01.mkv och Spring 02.ko.srt bredvid Spring 02.mkv visas undertexterna tillsammans med videon](images/subtitles-sv.webp)

1. Lägg undertextfilen i **samma mapp** som videon.
2. Ge den samma namn som videon. Till `Film.mkv` fungerar både `Film.smi`, `Film.srt` och `Film.sv.srt`.
3. Lägg till videon i spellistan och spela den. Undertexterna visas av sig själva, och spellistan får märket **Undertext**.

Tryck på undertextknappen för att stänga av dem en stund. Videor på en NAS får sina undertexter på samma sätt. Om du lägger en ny undertextfil bredvid en video som redan finns i spellistan tar du bort videon från listan och lägger till den igen.

### Spellista

![Spellistan med siffror: 1 video och information 2 video som spelas 3 position 4 upprepa 5 blanda 6 lägg till 7 ta bort 8 svep åt vänster för att ta bort 9 håll och dra för att flytta](images/playlist-sv.webp)

| Nr | Objekt | Beskrivning |
|---|---|---|
| 1 | Video | Tryck för att spela. Videor i telefonen visar en scen, längd, upplösning och storlek |
| 2 | Gult namn | Videon som spelas nu, eller den du såg senast |
| 3 | Tid | Där du slutade. Tryck på videon för att fortsätta därifrån |
| 4 | Upprepning | **Ingen repetition** → **Upprepa alla** → **Upprepa en** |
| 5 | Blanda | Spelar i slumpmässig ordning |
| 6 | ＋ | Lägger till fler videor från mappar och servrar |
| 7 | − | **Ta bort den som spelas** eller **Ta bort alla** |
| 8 | Svep åt vänster | Tar bort videon från listan |
| 9 | Håll och dra | Ändrar ordningen |

Videorna tas bara bort från spellistan. Filerna ligger kvar där de är.

### Se videor från din NAS eller PC

![1 ange adress och inloggning i Lägg till server, 2 välj servern på mappskärmen, så spelas videon utan nedladdning](images/nas-sv.webp)

1. Tryck på **Lägg till server** på mappskärmen.
2. Fyll i **Adress**, **Användare** och **Lösenord** (1 på bilden). **Namn** kan lämnas tomt.
3. Tryck på **Kontrollera och spara**. När anslutningen fungerar visas den under **Servrar** på mappskärmen.
4. Tryck på servern (2), bläddra bland mapparna och tryck på en videos namn för att spela den direkt.

| Anslut till | Exempel på adress |
|---|---|
| Delad mapp i Windows | `smb://192.168.0.20/video` eller `\\192.168.0.20\video` |
| Delad mapp på NAS (Synology med flera) | `smb://192.168.0.10/video` |
| När du inte vet delningens namn | `smb://192.168.0.10` — listar delningarna |
| WebDAV | `http://192.168.0.10:5005/video` (5006 för https) |

Användare och lösenord är de du loggar in med på din NAS eller PC. Lösenordet sparas i telefonens säkra lagring. Om din iPhone frågar om åtkomst till det lokala nätverket tillåter du det.

### Öppna från filhanteraren

![1 tryck på en video i filhanteraren, 2 välj KPlayer, så spelas den direkt](images/openwith-sv.webp)

Du behöver inte öppna KPlayer först. Videon du spelar läggs till sist i spellistan.

- **Android** — tryck på en video i filhanteraren och välj **KPlayer**. Du kan också välja det via **Dela**. Tryck på ”Alltid” om du vill att videor alltid ska öppnas med KPlayer. När du går tillbaka hamnar du i filhanteraren du kom från.
- **iPhone** — tryck på en video i appen **Filer** och välj **KPlayer**.

### Titta och lyssna medan du använder andra appar

![Välj vad som händer när du lämnar appen: fortsätt titta i ett litet fönster eller lyssna med skärmen släckt](images/leave-sv.webp)

Välj i **Inställningar → När du lämnar appen**.

| Värde | Resultat |
|---|---|
| Fortsätt spela i PiP | Gå till hemskärmen medan en video spelas, så fortsätter den i ett litet fönster (standard) |
| Fortsätt spela ljudet | Ljudet fortsätter på hemskärmen eller med skärmen släckt |
| Pausa | Pausar när du lämnar appen |

I aviseringen och på låsskärmen kan du spela, pausa, gå till föregående eller nästa video och ändra positionen. Uppspelningen pausas av sig själv när du drar ur hörlurarna eller får ett samtal.

### När du vill …

**Spela en MKV-fil på iPhone**
Konvertera den inte till MP4. Tryck på videon i appen Filer och välj KPlayer, eller öppna mappen med dina videor via **Lägg till en annan mapp**.

**Få ljud i en video utan ljud på Android**
Filen har ofta AC3- eller DTS-ljud. Öppna den med KPlayer så hörs det, utan att du behöver leta upp och installera någon codec.

**Läsa SMI-undertexter som blivit obegripliga tecken**
Låt undertextfilen vara som den är. KPlayer listar själv ut teckenkodningen, så även tio år gamla koreanska undertexter går att läsa.

**Se AVI- och WMV-videor du sparade för länge sedan**
Lägg till skatterna du grävt fram från en gammal hårddisk precis som de är. Det enda nostalgiska är bildkvaliteten.

**Titta igenom MTS- eller TS-videor från en videokamera**
Öppna dem direkt i telefonen i stället för att vänta på en konvertering.

**Se en serie från avsnitt 1**
Öppna seriens mapp, tryck på **Markera alla** och tryck sedan på avsnitt 1 i spellistan. När ett avsnitt är slut börjar nästa. Löftet att bara se ett före läggdags kan börja gälla nästa vecka.

**Lägga till en serie med en mapp för varje säsong**
Tryck på **Markera alla** i den översta mappen. Videorna i undermapparna läggs också till, i mappordning.

**Fortsätta på en film du lämnade halvvägs**
Tryck på den igen i spellistan, så börjar den där du slutade. Tiden bredvid namnet visar hur långt du kom.

**Se filmer från din NAS i sängen**
Lägg till servern en gång och välj sedan videor direkt på mappskärmen. Ingen väntan medan flera gigabyte kopieras till telefonen.

**Se videor från datorn i telefonen**
Dela en mapp i Windows och anslut till `smb://PC-adress/delningsnamn`. Ingen kabel, ingen kopiering.

**Se videor på en hårddisk som sitter i routern**
Anslut till `smb://192.168.0.1/delningsnamn` och ange kontot du har ställt in i routern.

**Lyssna på en föreläsning medan du diskar**
Ställ in **När du lämnar appen** på **Fortsätt spela ljudet** och släck skärmen. Pausa och hoppa från låsskärmen.

**Lyssna på konsertvideor som musik**
Använd **Fortsätt spela ljudet** tillsammans med **Upprepa alla** och **Blanda**. Din mapp blir en konsertsal.

**Svara på meddelanden medan du tittar**
Gå till hemskärmen, så fortsätter videon i ett litet fönster där du kan pausa och hoppa. Blir svaret lite sent kan du skylla på videon.

**Slippa att en video spelar vidare på ett möte**
Ställ in **När du lämnar appen** på **Pausa**, så blir det tyst i samma stund som du går till hemskärmen.

**Få tyst på ljudet när hörlurarna åker ur på tåget**
Uppspelningen pausas genast. Personen bredvid får aldrig veta vad du gillar att titta på.

**Titta med en hand på väg till jobbet**
Dubbeltryck med tummen för att hoppa, och svep uppåt eller nedåt för ljusstyrka och volym.

**Ha volymen till vänster för att du är vänsterhänt**
I **Touchkontroller** ställer du in **Dra upp/ned till vänster** på **Volym** och höger sida på **Ljusstyrka**.

**Hålla ljusstyrka och volym oförändrade när du slumrar till**
I **Touchkontroller** ställer du in gesten på **Av**. Ändra volymen med telefonens volymknappar.

**Titta med lampan släckt**
Svep nedåt till vänster på skärmen för att göra den mörkare. När du lämnar appen återgår telefonens ljusstyrka till det normala.

**Hitta en scen nära slutet av en två timmar lång film**
Dra i förloppsindikatorn för att komma dit på en gång. Vill du spola längre med svep ställer du in **Dra i sidled** på **Spola 5 min**.

**Repetera en träningsövning eller ett gitarrgrepp**
Ställ in **Dubbeltryck** på **Hoppa 5 s** och dubbeltryck till vänster på skärmen. Perfekt för korta steg bakåt.

**Läsa liten text i en video**
Sära på två fingrar för att förstora bilden. Praktiskt för skrivtavlor och presentationer i föreläsningar.

**Bli av med de svarta fälten över och under en film**
Sära lite på två fingrar, så fyller videon skärmen.

**Hindra skärmen från att rotera när du ligger ner**
Tryck på roteringsknappen och välj **Låst liggande**. Det gäller även nästa video.

**Se videor som är filmade på höjden**
Med **Automatisk rotering** börjar stående videor i stående läge och breda videor i liggande.

**Spela samma tecknade film om och om igen för ett barn**
Slå på **Upprepa en**. Om några dagar kan föräldrarna också varje replik utantill.

**Förbereda videor för en flygresa**
Videor som ligger i telefonen spelas utan internet. Lägg dem i ordning i spellistan innan du åker.

**Slå på och av undertexter för att lära dig ett språk**
Lyssna först utan undertexter, slå sedan på dem och **dubbeltryck** för att gå tillbaka 10 sekunder och kontrollera.

**Se en video du fått i en meddelandeapp (Android)**
Välj KPlayer i videons meny **Dela**.

**Kopiera videor från en dator till din iPhone**
Anslut med USB och lägg videorna och undertexterna i KPlayers mapp för fildelning. De visas under **KPlayer** på mappskärmen.

### Vanliga frågor

#### Hur spelar jag MKV-filer på iPhone?

Hämta KPlayer i App Store, tryck på MKV-videon i appen Filer och välj KPlayer. Du behöver inte konvertera den till MP4.

#### Hur lägger jag till undertexter till en video på Android?

Lägg undertextfilen i samma mapp som videon och ge den samma namn. Öppna videon i KPlayer, så visas undertexterna av sig själva.

#### Hur fixar jag SMI-undertexter med konstiga tecken?

Låt undertextfilen vara som den är och öppna videon med KPlayer. Appen läser även koreanska undertexter som sparats i den äldre teckenkodningen.

#### Hur spelar jag en video i bakgrunden på iPhone?

Välj **Fortsätt spela ljudet** i **Inställningar → När du lämnar appen**, spela videon och släck skärmen. Styr den från Kontrollcenter och låsskärmen.

#### Hur spelar jag videor från en Synology-NAS i telefonen?

I **Mappar → Lägg till server** anger du `smb://NAS-adress/delad-mapp` och ditt NAS-konto och sparar. Tryck på en video under **Servrar** på mappskärmen, så spelas den utan nedladdning.

#### Hur hoppar jag 10 sekunder i en video?

Dubbeltryck på skärmens högra sida för att hoppa 10 sekunder framåt, eller på den vänstra för att gå 10 sekunder bakåt. Ändra till 5, 15 eller 30 sekunder i **Inställningar → Touchkontroller → Dubbeltryck**.

#### Raderas filen om jag tar bort en video från spellistan?

Nej. Den försvinner bara från spellistan, och filen ligger kvar där den är.

#### Är KPlayer gratis?

Ja. Du hämtar appen gratis på Google Play och i App Store.

## Inställningar

![Skärmarna för inställningar och touchkontroller med siffror](images/settings-sv.webp)

Öppna dem med knappen uppe till höger på startskärmen eller i spelaren.

| Nr | Objekt | Värden | Standard |
|---|---|---|---|
| 1 | Språk | System, 22 språk | System |
| 2 | Touchkontroller | 6 till 10 nedan | — |
| 3 | När du lämnar appen | Fortsätt spela i PiP, Fortsätt spela ljudet, Pausa | Fortsätt spela i PiP |
| 4 | Kontakta oss | Skicka en fråga eller ett önskemål och få svar | — |
| 5 | Licenser | Öppen källkod som används i appen | — |
| 6 | Dra i sidled | Spola 1, 2 eller 5 min, Av | 2 min |
| 7 | Dra upp/ned till vänster | Ljusstyrka, Volym, Av | Ljusstyrka |
| 8 | Dra upp/ned till höger | Ljusstyrka, Volym, Av | Volym |
| 9 | Dubbeltryck | Hoppa 5, 10, 15 eller 30 s, Av | 10 s |
| 10 | Nyp | Zooma, Av | Zooma |

## Systemkrav

- Android 7.0 eller senare (Android 8.0 eller senare för det lilla fönstret)
- iPhone: iOS 16.4 eller senare
- För videor på en NAS eller PC: ett nätverk som är anslutet till den enheten

## Uppdateringar

Nya versioner kommer via Google Play och App Store. Med automatiska uppdateringar påslagna i butiken har du alltid den senaste versionen.

## Licens

KPlayer är **freeware**. Du kan ladda ner och använda appen gratis.

Videon som visas på bilderna är [Spring](https://studio.blender.org/films/spring/) © Blender Foundation, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Länkar

- Google Play: <https://play.google.com/store/apps/details?id=app.kilho.kplayer>
- App Store: <https://apps.apple.com/app/id6839947869>
- KPlayer för PC (Windows · macOS): <https://github.com/kilhonet/KPlayer> · <https://kilho.net/kplayer>
- Webbplats: <https://kilho.net>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
