# Hotellbokningsdatabasen

Detta repo innehåller en hotellbokningsdatabas som uppgift i SQL.
Den visar databasdesign, implementering, frågeexempel, prestandaoptimering och säkerhetsaspekter för ett hotellbokningssystem.

## Projektöversikt

Projektet modellerar ett hotellbokningssystem med:

- Gästhantering
- Bokningsposter
- Rumstyper och prisstruktur
- SQL-scheman och exempeldata
- Stored procedure för datumbaserad gästsökning
- Indexoptimering för bättre prestanda
- Exempel på användarbehörighet
- Backup- och återställningsflöde

## Innehåll i repot

- `komplett databashantering och SQL.md` – huvudfil med SQL-skript, ER-diagram, stored procedures och analys.
- `README.md` – projektöversikt.

## Funktioner

- relationsschema med primär- och främmande nycklar
- normaliserad datamodell för gäster, bokningar och rumstyper
- exempeldata för gäster, bokningar och rumstyper
- stored procedure för att hitta aktuella gäster på ett valt datum
- indexexempel för snabbare bokningsfrågor
- exempel på MySQL-användare med begränsad läsbehörighet
- backup och återställning med `mysqldump`

## Användning

1. Öppna `komplett databashantering och SQL.md`.
2. Gå igenom databasmodellen och SQL-exemplen.
3. Kör SQL-koden i en MySQL-kompatibel databas.
4. Testa stored procedure och indexoptimering.

## Föreslaget GitHub-reponamn

`hotel-booking-database`

## Noteringar

Projektet är format som en individuell uppgift och visar SQL- och databaskunskaper
för ett hotellbokningsscenario. Fokus ligger på både korrekt design och praktisk SQL-användning.

