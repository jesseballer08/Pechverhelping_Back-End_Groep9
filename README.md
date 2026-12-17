# Pechverhelping

Een online pechverhelpingsdienst in PHP en MySQL (eindproject Back-end Development, Thomas More, groep 9).
Een klant registreert zich met zijn voertuig, wordt lid en roept hulp in bij panne. Een dépanneur kiest de
dichtstbijzijnde oproep en sluit het dossier af. De admin ziet klanten, dépanneurs en de winst.

**Online versie:** _(volgt, zie issue #5)_

## Team

| Naam | GitHub |
|---|---|
| Denzel | denzel7292 |
| Jesse | jesseballer08 |
| Vanessa | Isaness |
| Zaynaba | zaynaba10 |

## Zo werken we

Taken worden niet vooraf verdeeld. Alle taken staan als issues klaar, genummerd in de volgorde waarin ze
gebouwd moeten worden. Wie tijd heeft, neemt de volgende vrije taak.

1. **Taak nemen.** Kies de open issue met het laagste nummer waarvan alles onder "Wacht op" al gesloten is.
   Assign jezelf, zet de kaart op het projectbord op *In progress* en meld het in de groepschat.
2. **Issue aanvullen.** Vul zelf *OOP-concepten*, *Mijn eerste prompt* en *Wat weet ik nog niet?* in,
   voor je begint te coderen.
3. **Branch maken** vanaf een verse `main`:
   ```
   git switch main
   git pull
   git switch -c jouwnaam/issueN
   ```
4. **Werken met de AI.** Begin je prompt met het issuenummer. De AI volgt de regels in `AGENTS.md`.
5. **Conventional commits:** `feat:`, `fix:`, `docs:`, `style:`, `refactor:`, `chore:`, ...
   Elke commit bevat `Refs #N`. De laatste commit bevat `Fixes #N` en je eigen reflectie
   (Geleerd, AI hielp, Bijgestuurd, Volgende keer).
6. **Pull request naar `main`.** Beschrijf wat je deed, hoe je testte, en zet `Fixes #N` erin.
   Een teamlid dat tijd heeft, reviewt; nooit de auteur zelf.
7. **Na de merge:** test de online versie, haal `main` binnen en verwijder je branch.

Afspraken:

- Eén taak tegelijk. Wacht je op een review, dan mag je een tweede nemen.
- Iedereen neemt precies één taak met label `ajax`.
- Een taak van iemand anders overnemen kan alleen na overleg.
- Nooit rechtstreeks op `main` pushen. Nooit wachtwoorden of `config/config.ini` committen.

Gebaseerd op het stappenplan van de docent: [Van issue naar pull request](https://claude.ai/artifact/QSuPHjZCkgc7GigccTq1FU).

## Installatie (lokaal)

1. Clone de repo in je `htdocs`-map van MAMP of XAMPP.
2. Maak de databank aan: plak `database/schema.sql` in phpMyAdmin (tab SQL).
3. Importeer daarna de testdata: `database/seed.sql`.
4. Kopieer `config/config.example.ini` naar `config/config.ini` en vul je eigen gegevens in.
5. Surf naar `http://localhost:8888/Pechverhelping_Back-End_Groep9` (MAMP)
   of `http://localhost/Pechverhelping_Back-End_Groep9` (XAMPP).

Online (Railway) staat er geen `config.ini`: daar komen de databankgegevens uit omgevingsvariabelen.

## Testaccounts

_(volgt, zie issue #1)_

## Mappen

```
bootstrap.php  start de sessie en laadt de klassen automatisch (namespace App)
classes/       PHP-klassen: Db, User, Vehicle, Membership, Payment, Call, Auth, Report
partials/      header en footer die elke pagina gebruikt
ajax/          PHP-bestanden die JSON teruggeven voor de AJAX-features
js/            JavaScript (fetch)
css/           opmaak
config/        config.example.ini (config.ini staat in .gitignore)
database/      schema.sql en seed.sql (testdata)
```

Elke query staat in een klasse en gebruikt een prepared statement. Pagina's en JavaScript bevatten geen SQL.

## Gemaakte keuzes

| Onderwerp | Keuze |
|---|---|
| Inloggen | Klant: nummerplaat + wachtwoord. Dépanneur en admin: e-mail + wachtwoord. |
| Registreren | Een klant registreert zich met zijn eerste voertuig. |
| Lidmaatschap | Per voertuig, één jaar vanaf inschrijving, €200 excl. btw, te betalen binnen 30 dagen. |
| Niet betaald binnen 30 dagen | Lidmaatschap wordt geannuleerd, klant kan opnieuw inschrijven. |
| Betalen | Gesimuleerd met één knop, geen echte betaling. |
| Limiet van 3 oproepen | Per lidmaatschapsjaar; geannuleerde oproepen tellen niet mee. Vanaf de 4e kost een oproep €80 excl. btw, ter plaatse te betalen; de klant bevestigt dat vooraf. |
| Panne zonder geldig lidmaatschap | Oproep mag, als betalende oproep van €80 ter plaatse, met waarschuwing. |
| Statussen van een oproep | `open` → `onderweg` → `gesloten` (of `geannuleerd`). |
| Dépanneur | Kiest zelf een oproep, dichtstbijzijnde eerst (locatie via GPS van de browser). Maximaal één oproep tegelijk onderweg. |
| Afsluiten | Dépanneur kiest de categorie; het verslag is optioneel. |
| Dépanneur-accounts | Enkel de admin maakt ze aan. De eerste admin staat in de testdata. |
| Winst | Inkomsten (lidmaatschappen + extra oproepen) min €100 per afgehandelde oproep, excl. en incl. 21% btw, per maand of jaar. |
