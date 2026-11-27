# IVXV avaliku lähtekoodi sõltumatu ülevaade

**Kuupäev:** 2026-11-27  
**Üle vaadatud lähtekoodi seis:** haru `published`, commit `2785872f84dffb56bbecc41b096a7ee0f2876e64` (`KOV2025:`).  
**Meetod:** avalikult kättesaadava lähtekoodi staatiline ülevaatus. Kolmandate osapoolte auditiraporteid tõendusmaterjalina ei kasutatud. Teste ega järke ei käivitatud.

## Ulatus

Üle vaadati `IntegrityTool` valitud kontrolliteed ja häälte töötlemine `BallotBox`-is: algse häälekogumi võrdlemine logidega, korduvad šifrotekstid, räside koondsummad ning korduvate ja tühistatud häälte eemaldamine enne anonüümimist. See on piiratud ulatusega ülevaatus, mitte IVXV täielik audit. Samuti ei tõenda see, et üle vaadatud lähtekoodi seisu kasutati tegelikus valimiskeskkonnas.

## Tulemused

### 1. Korduvate identsete šifrotekstide arv säilib

**Staatus:** üle vaadatud stsenaariumi puhul puudust ei tuvastatud.

`IntegrityTool` salvestab vastuvõetud räsid `TreeBag`-i ning eemaldab võrdlemisel ühe esinemise korraga. Seega peavad mõlemal pool olevad kaks identset šifroteksti vastama kahele esinemisele; ühe puudumisel jääb vaste leidmata ja võrdlus ebaõnnestub. Kordused annavad hoiatuse, kuid neid ei käsitleta iseenesest veana. `BallotBox.anonymize()` lisab hääled loenditesse, mis säilitavad korduvad väärtused.

- [`IntegrityTool.java`, mitmikogumi võrdlus](auditor/src/main/java/ee/ivxv/audit/tools/IntegrityTool.java)
- [`BallotBox.java`, häälte töötlemine ja anonüümimine](common/java/src/main/java/ee/ivxv/common/model/BallotBox.java)

### 2. Mõnes töötlemisjärgses võrdluses kasutatakse SHA-256 räside summasid

**Staatus:** tagatise piirang; praktilist rünnet ei tuvastatud.

Mõnes töötlemisjärgses võrdluses liidetakse SHA-256 räside arvväärtused, selle asemel et võrrelda täpseid mitmikogumeid. Tavaline hääle kadumine, lisandumine või muutmine muudab summat. Koondsummade võrdsus üksi ei tõenda siiski algsete kogumite võrdsust: teoreetiliselt võivad erinevad kogumid anda sama summa. Üle vaadatud kood ei näidanud, et selline stsenaarium oleks kasutatavate andmete korral praktiliselt teostatav.

- [`IntegrityTool.java`, logide ja anonüümse häälekasti summade võrdlus](auditor/src/main/java/ee/ivxv/audit/tools/IntegrityTool.java)

### 3. Protsessi lõpetamiskood ei näita krüptograafilise kontrolli tulemust

**Staatus:** automaatika jaoks kinnitatud liidese piirang; autorite kavatsus ei ole sõnaselgelt dokumenteeritud.

Kui võrdlus ebaõnnestub, kuvab `IntegrityTool` negatiivse tulemuse, kuid tagastab `true`; `Audit.main` lõpetab protsessi koodiga 1 ainult siis, kui `AppRunner.run()` tagastab `false`. Seega tähendab edukas protsessi lõpp, et tööriist lõpetas tavapäraselt, mitte seda, et kõik kontrollid läbisid. Ainult lõpetamiskoodi kontrolliv skript võib ebaõnnestunud kontrolli edukaks lugeda. `DecryptTool` kasutab samasugust lahutust käivituse staatuse ja kontrolli tulemuse vahel.

- [`IntegrityTool.java`, ebaõnnestunud kontrollid ja tagastusväärtused](auditor/src/main/java/ee/ivxv/audit/tools/IntegrityTool.java)
- [`Audit.java`, käivituse staatuse teisendamine protsessi lõpetamiskoodiks](auditor/src/main/java/ee/ivxv/audit/Audit.java)
- [`AppRunner.java`, tööriista staatuse tagastamine](common/java/src/main/java/ee/ivxv/common/cli/AppRunner.java)

## Piirangud

Ülevaatus ei hõlmanud valimiste käigus kasutatavat konfiguratsiooni ega taristut, töövõtmeid, selles lähtekoodi seisus puuduvaid komponente, tootmises kasutatud sõltuvuste täpseid versioone, taastehitatavaid järke ega seda, kas avaldatud lähtekoodi seis vastab kasutusele võetud binaarfailidele. Kinnitatud haavatavuse puudumine vaadeldud kooditeedes ei tähenda, et kogu süsteem on turvaline.
