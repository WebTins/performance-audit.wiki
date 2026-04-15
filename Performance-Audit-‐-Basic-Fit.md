# Basic fit

### Lighthouse test score

**Mobiel**

<img width="611" height="511" alt="image" src="https://github.com/user-attachments/assets/709ecc54-1619-4bb2-9fc0-0ba196474c65" />

**Desktop**

<img width="704" height="571" alt="image" src="https://github.com/user-attachments/assets/a58943d7-9339-4e38-8edb-c792f7be8601" />

---

## Mobile

### Diagnostics

- $\color{#FF0000}{Verkort-de-JavaScript-uitvoeringstijd - 2,2 s}$
> Lighthouse geeft aan dat er te lang over wordt gedaan van het compileren en uitvoeren van JS. Het leveren van kleinere JS-payloads kan hierbij verbeteren.

[Bron](https://developer.chrome.com/docs/lighthouse/performance/bootup-time?utm_source=lighthouse&utm_medium=devtools&hl=nl) om dit te kunnen verhelpen.

---

- $\color{#FF0000}{Primaire-threadbewerkingen-minimaliseren - 4,0 s}$
> Tijd verminderen van het compileren en uitvoeren van JS

[Bron](https://developer.chrome.com/docs/lighthouse/performance/mainthread-work-breakdown?utm_source=lighthouse&utm_medium=devtools&hl=nl) om dit te kunenn verhelpen

---

- $\color{#FF0000}{Beperk-niet-gebruikt-JavaScript - Geschatte-besparingen-van-564 KiB}$
> Lighthouse geeft aan dat niet gebruikte JavaScript beter niet gebruikt kunnen worden, en ook dat het laden van script uitgesteld kunnen worden totdat ze nodig zijn om minder bytes in gebruikt te laten nemen.

[Bron](https://developer.chrome.com/docs/lighthouse/performance/unused-javascript?utm_source=lighthouse&utm_medium=devtools&hl=nl) om dit te kunnen verhelpen.

---

- $\color{#FF0000}{Beperk-niet-gebruikte-css-Geschatte-besparingen-van-60-KiB}$
> Beperk de regels uit de stylesheet die niet gebruikt worden en stel css uit die niet gebruikt wordt zodat er minder bytes verbruikt worden door netwerkactiviteit.

[Bron](https://developer.chrome.com/docs/lighthouse/performance/unused-css-rules?utm_source=lighthouse&utm_medium=devtools&hl=nl) om dit te kunnen verhelpen.

---

- $\color{#FF0000}{Pagina-heeft-herstel-van-Back-Forward-Cache-voorkomen-1-oorzaak-van-fout}$
> De navigaties worden uitgevoerd als je teruggaat van een pagina of vooruit gaat. Door middel van een Back-Forward cache (bfcache) kan dit gaan versnellen.

[Bron](https://developer.chrome.com/docs/lighthouse/performance/bf-cache?utm_source=lighthouse&utm_medium=devtools&hl=nl) om dit te kunnen verhelpen.

---

- $\color{#FF0000}{Afbeeldingselementen-hebben-geen-expliciete-width-en-height}$
> Er zijn geen expliciete breedtes en hoogtes aangegeven voor de afbeeldingen waardoor er opmaakverschuivingen ontstaan.

[Bron](https://web.dev/articles/optimize-cls?utm_source=lighthouse&utm_medium=devtools#images_without_dimensions) om dit te kunnen verhelpen.

---

- $\color{#FF0000}{Vermijd-enorme-netwerkpayloads-Totale-grootte-was-3.742-KiB}$
> Netwerk payloads verminderen zodat gebruikers minder hoeven te betalen en wachten.

[Bron](https://developer.chrome.com/docs/lighthouse/performance/total-byte-weight?utm_source=lighthouse&utm_medium=devtools&hl=nl) om dit te kunnen verhelpen.

---

### Passed Audits

- $\color{#00FF00}{Vertraging-van-documentverzoek}$
> We website vermijdt omleidingen waardoor de gebruiker sneller op de website komt.
> Server reageert snel (67 ms waargenomen)
> Past tekstcompressie toe

---

- $\color{#00FF00}{DOM-grootte-optimaliseren}$

---

- $\color{#00FF00}{Gedupliceerd-JavaScript}$

- $\color{#00FF00}{Lettertypeweergave}$

- $\color{#00FF00}{Gedwongen-dynamische-aanpassing}$

- $\color{#00FF00}{Moderne HTTP}$

- $\color{#00FF00}{Kijkvenster optimaliseren voor mobiel}$

- $\color{#00FF00}{Verklein de css}$

- $\color{#00FF00}{Verklein JavaScript}$

---

## Desktop

### Diagnostics

- $\color{#FF0000}{Reduce-unused-JavaScript-Est-savings-of-476-KiB}$
> Verminder ongebruikte JavaScript en stel het laden van scripts uit totdat ze nodig zijn om het aantal bytes te verlagen dat door netwerkactiviteit wordt verbruikt.

[Bron](https://developer.chrome.com/docs/lighthouse/performance/unused-javascript?utm_source=lighthouse&utm_medium=devtools&hl=nl) om dit te kunnen verhelpen.

---

- $\color{#FF0000}{RPage-prevented-back/forward-cache-restoration-1-failure-reason}$
> Navigaties gebeuren wanneer je teruggaat naar de vorige pagina of weer vooruit. De back/forward cache (bfcache) kan deze retournavigaties versnellen.

[Bron](https://developer.chrome.com/docs/lighthouse/performance/bf-cache?utm_source=lighthouse&utm_medium=devtools&hl=nl) om dit te kunnen verhelpen.

---

- $\color{#FF0000}{Afbeeldingselementen-hebben-geen-expliciete-width-en-height}$
> Er zijn geen expliciete breedtes en hoogtes aangegeven voor de afbeeldingen waardoor er opmaakverschuivingen ontstaan.

[Bron](https://web.dev/articles/optimize-cls?utm_source=lighthouse&utm_medium=devtools#images_without_dimensions) om dit te kunnen verhelpen.

---

- $\color{#FF0000}{Beperk-niet-gebruikte-css-Geschatte-besparingen-van-60-KiB}$
> Beperk de regels uit de stylesheet die niet gebruikt worden en stel css uit die niet gebruikt wordt zodat er minder bytes verbruikt worden door netwerkactiviteit.

[Bron](https://developer.chrome.com/docs/lighthouse/performance/unused-css-rules?utm_source=lighthouse&utm_medium=devtools&hl=nl) om dit te kunnen verhelpen.

---

- $\color{#FF0000}{Vermijd-enorme-netwerkpayloads-Totale-grootte-was-3.742-KiB}$
> Netwerk payloads verminderen zodat gebruikers minder hoeven te betalen en wachten.

[Bron](https://developer.chrome.com/docs/lighthouse/performance/total-byte-weight?utm_source=lighthouse&utm_medium=devtools&hl=nl) om dit te kunnen verhelpen.

---

### Passed Audits

- $\color{#00FF00}{Vertraging van documentverzoek}$
- $\color{#00FF00}{Vertraging-van-documentverzoek}$  
- $\color{#00FF00}{DOM-grootte-optimaliseren}$  
- $\color{#00FF00}{Gedupliceerd-JavaScript}$  
- $\color{#00FF00}{Lettertypeweergave}$  
- $\color{#00FF00}{Gedwongen-dynamische-aanpassing}$  

- $\color{#00FF00}{Moderne-HTTP}$  
- $\color{#00FF00}{Kijkvenster-optimaliseren-voor-mobiel}$  
- $\color{#00FF00}{Verklein-de-css}$  
- $\color{#00FF00}{Verklein-JavaScript}$  
- $\color{#00FF00}{JavaScript-uitvoeringstijd-0,3-s}$  
- $\color{#00FF00}{Primaire-threadbewerkingen-minimaliseren-1,1-s}$  

Er zijn wel wat verschillen tussen mobiel en desktop, bij desktop zijn er meer passed audits en heeft het ook een hogere score gekregen voor performance.

---

## PageSpeed Insights

### Mobiel

<img width="496" height="359" alt="image" src="https://github.com/user-attachments/assets/4e0c7c8e-92ef-46f7-91a5-264150631eea" />

<img width="455" height="402" alt="image" src="https://github.com/user-attachments/assets/9c4dca88-eec5-4e7a-9b8b-3dd9a76c7888" />

### Desktop

<img width="488" height="360" alt="image" src="https://github.com/user-attachments/assets/dd984ee3-3764-40df-947e-635a07650c13" />

<img width="457" height="375" alt="image" src="https://github.com/user-attachments/assets/b57fe7a0-9c84-46c9-9c7a-cafd9334a8e1" />

> Er zijn grote verschillen tussen Mobiel en Desktop. Uit de resultaten is het gebleken dat Desktop veel betere performance heeft dan Mobiel.

## Webpage Test

https://github.com/user-attachments/assets/85dd7ac7-7819-46f0-b229-7345db3f8c46

- Het is mij opgevallen dat afbeeldingen de meeste tijd kost met het inladen.
- Sommige fonts hebben wat extra meer tijd nodig om te laden.
- JavaScript heeft ook soms wat tijd nodig om te laden



