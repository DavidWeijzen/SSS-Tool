# Shamir's Secret Sharing Tool

Een GUI-gebaseerde applicatie die Shamir's Secret Sharing (SSS) implementeert om gevoelige bestanden in versleutelde delen op te splitsen. Herstel uw originele bestand alleen wanneer het vereiste aantal delen wordt gecombineerd.

## Inhoudsopgave

- [Wat is Shamir's Secret Sharing?](#wat-is-shamirs-secret-sharing)
- [Hoe dit programma werkt](#hoe-dit-programma-werkt)
- [Functies](#functies)
- [Installatie](#installatie)
- [Gebruik](#gebruik)
  - [Delen aanmaken](#delen-aanmaken)
  - [Geheimen onthullen](#geheimen-onthullen)
- [Beveiliging](#beveiliging)
- [Licentie](#licentie)

## Wat is Shamir's Secret Sharing?

Shamir's Secret Sharing (SSS) is een cryptografische techniek die een geheim (in dit geval een bestand) in meerdere delen verdeelt met de volgende eigenschappen:

### Kernconcepten

- **Geheim**: De originele gevoelige gegevens die u wilt beschermen
- **Delen**: Versleutelde fragmenten van uw geheim
- **Drempel (K)**: Het minimale aantal delen dat nodig is om het geheim te reconstrueren
- **Totaal aantal delen (N)**: Het totale aantal gegenereerde delen

### Hoe het werkt

1. **Polynoomconstructie**: Een willekeurig polynoom wordt gegenereerd waarbij:
   - De constante term uw geheim is
   - De graad K-1 is (waarbij K uw drempel is)

2. **Deelgenerering**: Punten worden op dit polynoom geëvalueerd op verschillende x-coördinaten om N delen te creëren. Elk deel is wiskundig onafhankelijk—u kunt het geheim niet reconstrueren met minder dan K delen, ongeacht hoe hard u probeert.

3. **Geheimaangelezing**: Met behulp van Lagrange-interpolatie kunt u, wanneer u K of meer delen combineert, het polynoom uniek reconstrueren en het originele geheim extraheren.

### Voorbeeld

Stel dat u een geheim hebt en 5 delen wilt maken waarbij er 3 nodig zijn om het te herstellen (5-van-3 schema):

```
Origineel bestand
     ↓
Polynoom met graad 2 (K-1)
     ↓
Evalueer op 5 punten → Genereer 5 delen
     ↓
Deel 1, Deel 2, Deel 3, Deel 4, Deel 5
```

Met slechts 2 delen zijn er oneindig veel polynomen die door die punten zouden kunnen gaan. Met 3 of meer delen is er SLECHTS ÉÉN polynoom dat aan alle punten voldoet—wat perfecte reconstructie van het originele geheim mogelijk maakt.

## Hoe dit programma werkt

### Architectuur

Dit programma combineert twee technologieën:

1. **Shamir's Secret Sharing**: Splitst de versleutelingssleutel in delen
2. **Stream Cipher (SHA-256)**: Versleutelt uw bestand met een willekeurige sleutel

### Versleutelingsproces (delen aanmaken)

```
Uw bestand (elk type)
     ↓
[1] Genereer willekeurige versleutelingssleutel
     ↓
[2] Versleutel bestand met XOR en SHA-256 keystream
     ↓
[3] Pas Shamir's Secret Sharing toe op de sleutel
     ↓
[4] Verdeel sleutel in N delen
     ↓
Deel 1.json, Deel 2.json, ..., Deel N.json
```

Elk deelbestand bevat:
- De versleutelde bestandsgegevens
- Een fragment van de versleutelingssleutel
- Metagegevens (deel-ID, drempel, sessie-ID)

### Ontsleutelingsproces (geheimen onthullen)

```
K of meer deelbestanden
     ↓
[1] Extraheer deelfragmenten
     ↓
[2] Gebruik Lagrange-interpolatie om versleutelingssleutel te herstellen
     ↓
[3] Ontsleutel bestand met herstelde sleutel
     ↓
[4] Controleer bestandsintegriteit met SHA-256 hash
     ↓
Origineel bestand hersteld
```

### Beveiligingsfuncties

- **Sterke versleuteling**: 128-bit, 256-bit of 512-bit versleutelingssleutels
- **Cryptografische hashing**: SHA-256 voor bestandsintegriteitsverificatie
- **Willekeurige sleutelgenerering**: Gebruikt Python's `secrets` module voor cryptografisch veilige willekeurigheid
- **Sessie-ID's**: Voorkomt onopzettelijke menging van delen uit verschillende versleutelingssessies
- **Integriteitschecks**: Hash-verificatie zorgt ervoor dat het bestand niet beschadigd of gemanipuleerd is

## Functies

✅ **Ondersteuning voor alle bestandstypes**: Werkt met documenten, afbeeldingen, audio, video, archieven, enz.

✅ **Configureerbare drempels**: Kies elke combinatie van N (totale delen) en K (vereiste delen)

✅ **Meerdere versleutelingssterktes**: Laag (128-bit), Middel (256-bit) of Hoog (512-bit)

✅ **Draagbare deelbestanden**: JSON-gebaseerde format die gemakkelijk op te slaan en te distribueren is

✅ **Integriteitverificatie**: Ingebouwde SHA-256 hash-controle

✅ **Gebruiksvriendelijke GUI**: Intuïtieve tabblad-interface voor codering en decodering

✅ **Sessiebescherming**: Sessie-ID's voorkomen menging van delen uit verschillende geheimen

## Installatie

### Vereisten

- **Python 3.7 of hoger**
- **tkinter** (meestal al bij Python inbegrepen)

### Stap 1: Klonen of downloaden

Kloon de repository of download `SSS-Tool.py`:

```bash
git clone https://github.com/DavidWeijzen/SSS-Tool.git
cd SSS-Tool
```

Of download het bestand rechtstreeks uit de repository.

### Stap 2: Controleer Python-installatie

```bash
python --version
```

Zorg ervoor dat u Python 3.7+ hebt.

### Stap 3: Controleer tkinter

tkinter is meestal al bij Python inbegrepen. Controleer of het is geïnstalleerd:

**Op Windows:**
```bash
python -m tkinter
```

**Op macOS:**
```bash
python3 -m tkinter
```

**Op Linux (Ubuntu/Debian):**
```bash
sudo apt-get install python3-tk
```

Als een klein venster verschijnt, is tkinter correct geïnstalleerd.

### Stap 4: Voer het programma uit

**Op Windows:**
```bash
python SSS-Tool.py
```

**Op macOS/Linux:**
```bash
python3 SSS-Tool.py
```

Het GUI-venster zou automatisch moeten openen.

## Gebruik

### Delen aanmaken

1. **Open het tabblad "Create Shares"**

2. **Selecteer een bestand**:
   - Klik op de knop "Browse"
   - Kies een bestand dat u wilt beschermen (documenten, afbeeldingen, audio, enz.)

3. **Configureer instellingen**:
   - **Total Shares (N)**: Hoeveel delen u wilt maken (2-20)
   - **Required to Reveal (K)**: Minimale delen nodig om het bestand te herstellen (2-N)
   - **Encryption Strength**: 
     - Low (128-bit): Snel, geschikt voor niet-kritische gegevens
     - Medium (256-bit): Evenwichtige beveiliging (aanbevolen)
     - High (512-bit): Maximale beveiliging voor gevoelige gegevens

4. **Genereer delen**:
   - Klik op "GENERATE SHARES"
   - Selecteer een map om de deelbestanden op te slaan
   - Elk deel wordt opgeslagen als een JSON-bestand (bijv. `mijnbestand_share_1.json`)

5. **Verspreid delen**:
   - Bewaar delen op verschillende veilige locaties
   - U hebt slechts K delen nodig om het bestand te herstellen
   - Zelfs als iemand K-1 delen krijgt, kunnen zij uw bestand niet openen

### Voorbeeldscenario

Maak een 7-van-4 schema:
- Genereer 7 totale delen
- U hebt minstens 4 delen nodig om het bestand te herstellen
- U kunt maximaal 3 delen kwijtraken en het bestand nog steeds herstellen

```
Totale delen: 7
Vereiste delen: 4
```

Dit biedt zowel redundantie (u kunt 3 delen kwijtraken) als beveiliging (4 delen kunnen niet gemakkelijk gestolen worden).

### Geheimen onthullen

1. **Open het tabblad "Reveal Secret"**

2. **Laad delen**:
   - Klik op "+ Add Share File"
   - Selecteer deelbestanden (u hebt minstens K delen nodig)
   - Status toont voortgang: "Need 2 more share(s) to reveal"

3. **Controleer status**:
   - Zodra u K of meer delen hebt, wordt de status groen: "Shares collected. READY"
   - De knop "REVEAL SECRET" wordt ingeschakeld

4. **Herstel uw bestand**:
   - Klik op "REVEAL SECRET"
   - Kies waar u het herstelde bestand wilt opslaan
   - Het originele bestand wordt hersteld met automatische integriteitverificatie

5. **Wis delen**:
   - Klik op "Clear All" om alle geladen delen te verwijderen en opnieuw te beginnen

## Beveiliging

### Aanbevolen werkwijzen

1. **Gebruik hoge versleuteling voor gevoelige gegevens**: 512-bit versleuteling biedt maximale beveiliging

2. **Kies passende drempels**: 
   - 5-van-3: 5 delen, u hebt er 3 nodig (u kunt 2 delen kwijtraken)
   - 7-van-4: 7 delen, u hebt er 4 nodig (u kunt 3 delen kwijtraken)
   - 10-van-6: 10 delen, u hebt er 6 nodig (u kunt 4 delen kwijtraken)

3. **Geografische verspreiding**: Bewaar delen op verschillende fysieke locaties

4. **Veilige opslag**: Gebruik versleutelde schijven of kluizen voor deelbestanden

5. **Back-up delen**: Maak back-ups van kritieke delen

### Wat Shamir's Secret Sharing NIET beschermt tegen

- **Fysieke diefstal van alle delen**: Als iemand K of meer delen steelt, kunnen zij het bestand herstellen
- **Beschadiging van deelbestanden**: Beschadigde deelbestanden kunnen niet worden hersteld (maar redundantie helpt)
- **Cryptanalyse van SHA-256**: Als SHA-256 wordt gebroken, is versleuteling gecompromitteerd

### Wat het WEL beschermt tegen

- **Gedeeltelijke diefstal**: Het stelen van K-1 of minder delen onthult niets
- **Onopzettelijk verlies**: U kunt N-K delen kwijtraken en het bestand nog steeds herstellen
- **Sociale manipulatie**: Geen enkele persoon met één deel kan het bestand ontsleutelen
- **Sabotagedetectie**: Hash-verificatie detecteert gewijzigde bestanden

## Bestandsformat

### Deelbestandstructuur

Elk `*.share` deelbestand bevat:

```json
{
    "share_id": 1,
    "share_val_hex": "0x2a4f8c...",
    "threshold": 3,
    "session_id": "abc123de",
    "encrypted_data": "base64_encoded_encrypted_file_data",
    "encryption_strength": 32
}
```

- `share_id`: Identificeert welk deel (1 tot N)
- `share_val_hex`: De polynomevaluatie (in hexadecimaal)
- `threshold`: Vereiste delen om te onthullen
- `session_id`: Voorkomt menging van delen uit verschillende geheimen
- `encrypted_data`: Het versleutelde bestand (hetzelfde in alle delen)
- `encryption_strength`: Sleutellengte in bytes (16, 32 of 64)

## Probleemoplossing

### Fout "Could not decode"

**Oorzaak**: Verkeerde delen, beschadigde bestanden of deel mismatch

**Oplossing**:
- Zorg ervoor dat u delen laadt uit dezelfde versleutelingssessie
- Controleer dat u minstens K delen hebt
- Controleer of deelbestanden niet beschadigd zijn

### Fout "Integrity Check Failed"

**Oorzaak**: Bestand is beschadigd of gemanipuleerd tijdens ontsleuteling

**Oplossing**:
- Probeer opnieuw met verschillende delen
- Controleer of deelbestanden niet zijn gewijzigd
- Controleer hash indien beschikbaar

### tkinter niet gevonden

**Oplossing**:
- **Windows**: Herinstalleer Python met "tcl/tk and IDLE" aangevinkt
- **macOS**: `brew install python-tk@3.9` (pas versie aan)
- **Linux**: `sudo apt-get install python3-tk`

### Bestand te groot

**Opmerking over prestaties**: Hoewel het programma elk bestandsformaat ondersteunt, kunnen zeer grote bestanden (>100 MB) langer duren om te versleutelen/ontsleutelen vanwege de cryptografische bewerkingen. Begin met kleinere bestanden voor testen.

## Licentie

Dit programma is vrije software onder de **GNU General Public License v3.0** (GPLv3).

U bent vrij om:
- De software voor elk doel te gebruiken
- De code aan te passen en distribueren
- Te bestuderen hoe het werkt

Met de voorwaarde dat:
- U eventuele wijzigingen onder dezelfde licentie moet delen
- U de broncode moet verstrekken
- U de originele licentie moet opnemen

Zie het LICENSE-bestand voor volledige details.

## Auteur

**David Weijzen**

## Bijdragen

Bijdragen zijn welkom! U kunt:
- Pull requests indienen

## Disclaimer

Dit gereedschap wordt zonder enige garantie verstrekt. Gebruikers zijn verantwoordelijk voor:
- Het veilig bewaren van deelbestanden
- Het back-uppen van belangrijke delen
- Het begrijpen van de beveiligingsimplicaties
- Het verifiëren van hun specifieke gebruiksscenario

**Voor kritieke toepassingen**, raadpleeg beveiligingsprofessionals en voer uw eigen beveiligingsaudits uit.

---
