# Digital design

## Översikt
I det här momentet lär du dig **grunderna i digital design (UX/UI)** – layout, färg, typografi och spacing – och bygger sedan en egen design i Figma.

Målet är inte kodning, utan att du lär dig tänka som en designer, förstår *varför* en design fungerar, och kan **motivera dina val**.

---

## Vad du ska kunna efter momentet
- Förstå skillnaden mellan UX och UI
- Förstå och använda grunderna i design (grid, färg, typografi, spacing)
- Använda Figma på grundnivå
- Bygga upp en design manuellt i Figma
- Motivera dina designval med designbegreppen

---

## Viktiga begrepp
- UX (User Experience) – hur det känns att använda
- UI (User Interface) – hur det ser ut
- Visuell hierarki – vad man ser först
- Kontrast
- Grid och kolumner
- Marginaler och padding (spacing)
- Färgsättning
- Typografi och fontstorlekar
- Responsiv design (grundläggande)

---

## Grunderna i design – läs och förstå det här

> **Det här är teorin du måste förstå.** Läs igenom den noga innan du börjar bygga – du ska kunna använda begreppen och förklara dina val med dem. Det räcker inte att en design "ser fin ut", du ska kunna säga *varför* den fungerar.

### 12-kolumnsgrid (layout)
De flesta hemsidor byggs på ett **rutnät (grid)** som delar in sidan i kolumner. Standarden på webben är **12 kolumner**, eftersom 12 är lätt att dela jämnt (12 = 2, 3, 4 eller 6 lika delar).

- Innehåll placeras i kolumnerna så att allt hamnar i linje och ser ordnat ut.
- Ett element kan spänna över flera kolumner – t.ex. en bild över 6 kolumner (halva bredden) och text över de andra 6.
- Mellan kolumnerna finns ett mellanrum som kallas **gutter** (oftast 16–24 px).
- I Figma kan du slå på ett "Layout grid" på en frame och ställa in 12 kolumner – då blir det enkelt att hålla designen rak.

**Tumregel:** Placera saker längs kolumnernas linjer, inte på måfå. Det är det som får en design att se "proffsig" ut.

### Marginaler och padding (spacing)
- **Marginal** = avstånd *utanför* ett element (mellanrum mellan element).
- **Padding** = avstånd *inuti* ett element (mellan kanten och innehållet, t.ex. luften runt texten i en knapp).
- Använd ett **konsekvent avståndssystem**, ofta baserat på 8 (8, 16, 24, 32, 48, 64 px). Det kallas "8-point grid" och gör designen jämn och harmonisk.
- **Whitespace** (tomrum/luft) är inte slöseri – det gör designen lättare att läsa och får det viktiga att sticka ut.

**Tumregel:** Hellre för mycket luft än för lite. Trångt = rörigt.

### Färgsättning
- Välj en **färgpalett** med några få färger istället för många.
  - **Primärfärg** – huvudfärgen / varumärkesfärgen.
  - **Sekundärfärg** – kompletterar primärfärgen.
  - **Accentfärg** – används sparsamt för att dra blicken (t.ex. på knappar/CTA).
  - **Neutrala färger** – grå/svart/vit toner till text och bakgrunder.
- En vanlig modell är **60-30-10**: 60 % neutral/bakgrund, 30 % primärfärg, 10 % accent.
- **Kontrast** är viktigt för läsbarhet – mörk text på ljus bakgrund (eller tvärtom). Tänk även på tillgänglighet (folk med nedsatt syn).
- Färg skapar **känsla**: blått = lugn/seriöst, rött = energi/passion, grönt = natur/hälsa, pastell = mjukt/vänligt, svart = exklusivt/tufft. Färgvalet ska passa målgruppen.
- Verktyg: Coolors.co, Adobe Color, Figmas färgväljare.

### Typografi och fontstorlekar
- Använd **1–2 typsnitt** i en design. Fler blir rörigt. Ofta ett typsnitt för rubriker och ett för brödtext (eller samma i olika vikter).
- **Typografisk hierarki** – olika storlekar visar vad som är viktigast:
  - **H1 (huvudrubrik):** ca 32–48 px
  - **H2 (underrubrik):** ca 24–32 px
  - **H3:** ca 18–24 px
  - **Brödtext:** ca 16 px (minst, för läsbarhet)
  - **Liten text / bildtext:** ca 12–14 px
- **Line-height (radavstånd):** ca 1,4–1,6 gånger textstorleken för brödtext, så att texten andas.
- **Radlängd:** ca 50–75 tecken per rad är lättast att läsa.
- Använd **fontvikt** (bold/regular/light) för att skapa hierarki, inte bara storlek.
- Serif (t.ex. Georgia) känns klassiskt/elegant, sans-serif (t.ex. Inter, Roboto) känns modernt/rent. Välj efter känsla och målgrupp.
- Gratis typsnitt: Google Fonts.

### Justering och konsekvens (alignment)
- Saker som hör ihop ska ligga i linje – vänsterställ text och element mot samma kant.
- Var **konsekvent**: samma knappstil, samma avstånd, samma färger genom hela designen. Återanvänd istället för att hitta på nytt varje gång.
- I Figma kan du spara färger och textstilar som **styles** och bygga **components** (t.ex. en knapp) som återanvänds.

### Knappar och CTA (call to action)
- En **CTA** är den viktigaste knappen på sidan (t.ex. "Boka bord", "Se menyn", "Beställ").
- Den ska sticka ut med accentfärg, bra kontrast och tydlig text.
- Ha bara **en tydlig huvudknapp** per sektion – för många "viktiga" knappar konkurrerar med varandra.

### Bilder och innehåll
- Använd skarpa bilder av bra kvalitet som passar känslan/målgruppen.
- Beskär bilder så de ligger i linje med griden.
- Gratis bilder: Unsplash, Pexels.

### Responsiv design (grundläggande)
- En hemsida visas på olika skärmstorlekar (mobil, surfplatta, dator).
- Webben designas ofta **mobil först** och byggs sedan ut för större skärmar.
- På liten skärm staplas innehåll på höjden (en kolumn); på stor skärm bredvid varandra (flera kolumner).

### Visuell hierarki (sammanfattning)
Allt ovan jobbar mot samma mål: att **styra blicken**. Det viktigaste ska vara störst, ha mest kontrast och mest luft runt sig. Besökaren ska direkt förstå *vad de ska titta på först*.

---

## Så jobbar du i det här momentet

### 1. Lär dig Figma med Udemy-kursen
Följ den här kursen för att lära dig verktyget Figma och hur man designar en hemsida:

**Learn how to design a website in Figma**
https://www.udemy.com/course/learn-how-to-design-a-website-in-figma

Titta på lektionerna och gör momenten i din egen Figma samtidigt – du lär dig mest genom att göra.

### 2. Hitta eller generera en design
Leta upp en webbdesign du gillar (t.ex. på Dribbble, Behance eller via Google), **eller** generera ett designförslag med AI. Den blir din förlaga/inspiration.

### 3. Bygg om designen manuellt i Figma
Återskapa designen själv i Figma – placera frames, grid, text, färger och bilder **för hand**. Att klistra in en färdig bild räcker inte; poängen är att förstå *hur* designen är uppbyggd och kunna använda begreppen ovan.

### Får man använda AI?
**Ja.** Det är okej att generera ett designförslag med AI (för idéer, färgpaletter eller en första skiss) – **så länge du kan motivera valen**. Den slutliga designen ska ändå **byggas manuellt i Figma**: du ska återskapa designen själv, placera frames, text, färger och bilder för hand. Att kopiera in en färdig bild räcker inte.

### Du ska kunna motivera dina val
Med hjälp av teorin ovan:
- Varför just den här färgpaletten?
- Varför de här typsnitten och storlekarna?
- Hur använder du grid, marginaler och padding?
- Hur skapar du visuell hierarki (vad ser besökaren först)?

---

## Grundläggande designprinciper (snabb checklista)
- Håll det enkelt
- Tydlig hierarki (det viktigaste ska synas först)
- Konsekvent design (samma stilar genom hela)
- Stora och tydliga klickytor
- Undvik för mycket text
- Ge designen luft (whitespace)

---

## Verktyg
- **Figma** (gratis, webbaserat) – där du bygger designen
- **Coolors / Adobe Color** – färgpaletter
- **Google Fonts** – gratis typsnitt
- **Unsplash / Pexels** – gratis bilder

---

## Resurser
- Udemy: Learn how to design a website in Figma: https://www.udemy.com/course/learn-how-to-design-a-website-in-figma
- Figma Learn (officiella guider)
- YouTube: Figma tutorials för nybörjare
- Dribbble (inspiration): https://dribbble.com
- Behance (inspiration): https://www.behance.net

---

## Checklista innan du lämnar in
- [ ] Designen är byggd manuellt i Figma (inte bara en inklistrad bild)
- [ ] Du använder ett grid och saker ligger i linje
- [ ] Färgpaletten är genomtänkt och har bra kontrast
- [ ] Typografin har tydlig hierarki (rubriker vs brödtext)
- [ ] Spacing/padding är konsekvent
- [ ] Du kan motivera dina designval med begreppen ovan
