# UFC Beheer — werkafspraken voor Claude

Beheer-app ("backend") voor de floorball-apps van UFC Utrecht. Live op
https://ufcutrecht.github.io/floorball-beheer/ (GitHub Pages, branch `main`, map root).
Alleen voor Remco (GitHub `remcovoort`): zet wijzigingen direct op `main`, zonder branch of pull request.

De oefeningen zelf staan niet hier maar in `ufcutrecht/floorball-training` (zie de CLAUDE.md daar).

## Opbouw

| Pad | Wat |
| --- | --- |
| `index.html` | Startpagina: inloggen, tegels naar de onderdelen, snelle links (scores, apps, reviewlijsten). |
| `filmen/` | "Oefening filmen": filmpjes per opname (rustige ronde verplicht en beginnend met 3 seconden stilstaan op de startplek; op tempo en varianten optioneel; oude label "Lege opstelling" telt als rustige ronde) en een beschrijving per oefening, opgeslagen in Supabase (tabel `film_oefeningen`, besloten opslagbak `filmpjes`). "Opnemen" gebruikt een eigen camera in de pagina (getUserMedia + MediaRecorder, 1920×1080, 6 Mbit/s, max. 60 s en stopt bij 46 MB; Remco filmt meestal tot 30 s per opname), omdat de iPhone filmpjes die via een bestandskiezer binnenkomen verkleint tot 480×360. "Uit bibliotheek" blijft als reserve: tot 50 MB (de grens van de opslagbak) gaat een filmpje ongewijzigd mee; alleen grotere worden in de browser verkleind (afspelen en opnieuw opnemen). Hapert het afspelen, dan pauzeert de opname; is de opname toch duidelijk langer dan het origineel, dan volgt een foutmelding in plaats van een upload. Uploaden loopt via een rij (één tegelijk), zodat je intussen verder filmt, ook bij een andere oefening; het scherm blijft aan tijdens het uploaden. Camera-opnames staan in IndexedDB (`ufc-beheer-filmen`) tot de upload gelukt is; een mislukte upload blijft staan met "Opnieuw proberen", "Bewaar op telefoon" en "Weggooien", en wordt vanzelf opnieuw geprobeerd als de verbinding terugkomt of de pagina opnieuw opent. Bij een ingestuurde oefening waarvan de 7-dagenlinks binnen 2 dagen verlopen staat een waarschuwing. Bij de rustige ronde en "op tempo" vervangt een nieuw filmpje het vorige (het oude bestand wordt pas gewist als de oefening met het nieuwe is opgeslagen); varianten stapelen. Verwerkte oefeningen hebben in de lijst een knop "Verwijderen" (twee keer tikken) die de rij en de filmpjes wist. |
| `shared/auth.js` | Inloggen bij Supabase (e-mail en wachtwoord), `FBAuth.api(...)` voor verzoeken met de sessie. Vernieuwen van de sessie gaat via een Web Lock en neemt de sessie van een ander tabblad over, zodat twee open tabbladen elkaar niet uitloggen; uitloggen geldt alleen voor dit apparaat. Een element met `data-login` krijgt vanzelf het inlogvak. |
| `shared/config.js` | Supabase-adres en publishable key, dezelfde als in floorball-training (mag openbaar). |
| `shared/style.css` | Opmaak, in de kleuren van ufcutrecht.nl (grijze achtergrond, donkere kopbalk met blauwe streep, blauwe links, witte blokken); licht en donker via de variabelen in `:root`. |
| `supabase/filmen.sql` | Database-opzet voor het filmen, met de stappen die je daarna in Supabase doet. |
| `supabase/functions/filmpjes-opruimen/` | Edge Function die de filmpjes van verwerkte oefeningen wist (zie "Filmpjes opruimen"). Na een wijziging opnieuw uitrollen via de Supabase-connector. |
| `sw.js` | Offline-app. Cachenaam begint met `ufc-beheer-`, want de andere apps op hetzelfde domein ruimen `floorball-…` caches op. Hoog `CACHE` op bij elke wijziging aan html, js of css, en zet hetzelfde nummer achter `?v=` bij `shared/style.css` en `shared/auth.js` in de html-pagina's, zodat de iPhone geen oude opmaak blijft gebruiken. |
| `icons/` | UFC-logo met "BEHEER" eronder. |

## Een gefilmde oefening verwerken

Remco tikt in de app op "Insturen" en zegt in de chat "verwerk de nieuwe oefeningen".
Lees ze via de Supabase-connector (project `agkhomwkcbvbdczqzzey`):

```sql
select id, data, updated_at from public.film_oefeningen where status = 'ingestuurd' order by updated_at;
```

`data` bevat de velden van de beschrijving (`app` = leeftijdsgroepen, kommagescheiden: O10, O12, O14,
O18, Gymles groep 3–6, Gymles groep 7–8), `videos` (pad, label, seconden) en `links`: per pad een
downloadlink die tot `linksTot` geldig is. Download de filmpjes met `curl`, haal er beelden uit met
`ffmpeg` (bijvoorbeeld één beeld per 2 seconden) en maak de oefening in floorball-training, met
tekening, reviewlijst en thema's volgens de CLAUDE.md daar. Is een link verlopen, vraag Remco dan
op "Opnieuw insturen" te tikken.

Zet de oefening daarna op verwerkt:
`update public.film_oefeningen set status = 'verwerkt', updated_at = now() where id = '<id>';`



## Filmpjes opruimen

Alleen als Remco daar apart om vraagt ("verwijder de filmpjes van de verwerkte oefeningen"), nooit
vanzelf na het verwerken. Roep de Edge Function `filmpjes-opruimen` aan (bron in
`supabase/functions/filmpjes-opruimen/`, uitgerold via de Supabase-connector):

```
curl -X POST https://agkhomwkcbvbdczqzzey.supabase.co/functions/v1/filmpjes-opruimen \
  -H "Content-Type: application/json" -H "apikey: <publishable key uit shared/config.js>" -d '{}'
```

Met `-d '{"id":"<oefening-id>"}'` voor één oefening. De functie wist alleen filmpjes van oefeningen
met status `verwerkt`, laat de beschrijving staan en zet in `data.filmpjesGewist` wat er gewist is.
Meld Remco daarna hoeveel oefeningen, filmpjes en MB (`bytes`) er zijn opgeruimd.

Vraagt Remco om de verwerkte oefeningen helemaal te verwijderen ("verwijder de verwerkte
oefeningen"), ruim dan eerst de filmpjes op zoals hierboven en verwijder daarna de rijen:
`delete from public.film_oefeningen where status = 'verwerkt' returning id, data->>'naam';`
Doe dit alleen op zijn verzoek en noem welke oefeningen er weg zijn. De oefeningen zelf staan dan
nog gewoon in floorball-training.

## Testen

Open de gewijzigde pagina's met `python3 -m http.server` en Playwright op ≈400 px en desktop,
controleer dat er geen javascriptfouten zijn en niets breder is dan het scherm, en blokkeer alle
verzoeken naar Supabase (`page.route("**/*.supabase.co/**", lambda r: r.abort())`).

## Niet doen

- Geen sleutels of wachtwoorden in de code behalve de publishable key in `config.js`.
- Geen service-role key in de app of in de repository. De app loopt via de ingelogde gebruiker; alleen de Edge Function gebruikt de service-role key, die Supabase daar zelf aanlevert.
