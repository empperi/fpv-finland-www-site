[:article-lead
  date="2026-12-20"
  header="Simulaattorikisakausi alkaa uudella järjestelmällä"]

FPV Finlandin Velocidrone-simulaattorikisakausi käynnistyy tiistaina 22.12.2026 klo 20:30 järjestettävillä joulukisoilla. Kauden aikana kisoja järjestetään useampia, ja koko kauden voittaja julistetaan maaliskuun lopussa.

### Uusi kisajärjestelmä ja reaaliaikainen seuranta
Tällä kaudella simulaattorikisoja pyritään järjestämään hieman eri tavalla kuin aiemmin. Aiemmin suurin työ on ollut ratojen suunnittelu ja tekeminen, koska aika-ajojen tulosten kerääminen on vaatinut tyhjiä tulostauluja.

Jatkossa kisojen pyörittämiseen ja aika-ajojen tulosten koordinointiin käytetään tarkoitukseen tehtyä kevyttä ja nopeaa ohjelmistoa. Kisojen etenemistä voi seurata reaaliajassa osoitteessa [simcup.fpvfinland.fi](https://simcup.fpvfinland.fi) – tilanne päivittyy suoraan aina, kun pilotti lentää mistä tahansa portista läpi. Järjestelmää ei ole vielä kokeiltu varsinaisessa kisatilanteessa, joten ensimmäisissä kisoissa nähdään, miten se toimii käytännössä. Ohjelmistoon voi tutustua myös [GitHubissa](https://github.com/empperi/velocidrone-sim-cup).

### Kisailtojen rakenne
Uusi järjestelmä tuo kisailtoihin selkeän kolmivaiheisen rakenteen, joka on lähempänä oikeiden kisojen toteutusta:

1. **Harjoitukset (klo 20:30):** Rata julkaistaan klo 20:30, minkä jälkeen on puoli tuntia aikaa harjoitella rataa vapaasti yksinpelinä ilman tuloslistalle kirjattavia aikoja. Harjoitusaikaa voidaan säätää tulevissa kisoissa tarpeen mukaan.
2. **Aika-ajot (klo 21:00):** Kaikki siirtyvät moninpelipalvelimelle `fpvfinland`. Aika-ajoja lennetään 4–8 pilotin ryhmissä arviolta 2–6 lähtöä per pilotti osallistujamäärästä riippuen.
3. **Kisat (klo 21:30):** Pilotit jaetaan aika-ajojen perusteella finaalilohkoihin. Lähtökohtaisesti ajetaan 3–5 lähtöä per lohko ja 4 pilottia kerrallaan, tai runsaalla osallistujamäärällä 6 pilottia per lähtö. Ensimmäisen kisan arvioidaan päättyvän todennäköisesti viimeistään klo 23.

### Säännöt ja osallistuminen
- Kaikki lennot tehdään **TBS Spec** -dronella (oranssi drone), eikä muilla droneilla saa lentää. Asetukset ja ratet tulee säätää kuntoon ennen kisoja.
- Osallistujien tulee liittyä FPV Finlandin Discord-palvelimelle (pyydä liittymislinkkiä FPV Finlandin Slackissa) ja käyttää `race`-puhekanavaa kisojen koordinoinnin vuoksi.
- Kisoista lähetetään live-striimi YouTubessa.

### Moninpelin toimivuus ja apu alkuun pääsyssä
Tavoitteena on, että kaikki pilotit voivat olla samalla palvelimella koko kisan ajan, jolloin lähtöjä voi seurata spectator-tilassa ja kisojen ohjaaminen on sujuvampaa. Jos aika-ajojen aikana havaitaan merkittävää lagia, siirrytään toimintamalliin, jossa palvelimella ovat vain vuorossa olevat pilotit (aika-ajoissa 3 lähtöä samoilla piloteilla ennen vaihtoa ja kisoissa vain finaalilohkon pilotit).

Apua custom-karttojen lataamiseen (silloin kun sellainen on käytössä) kannattaa kysyä hyvissä ajoin ennen kisoja. Jos moninpeliin liittyminen kaipaa opastusta, paikalle kannattaa saapua ajoissa Discordin puhekanavalle.
