# Pörssisähkön hinta ja hinnan osat -kaavio

Kaavio näyttää tämän ja huomisen päivän varttihinnat pinottuina pylväinä:
siirto, sähkövero, ostohinta + marginaali ja ALV. Pylvään korkeus on se, mitä
oikeasti maksat kilowattitunnista. Pylvästä napauttamalla näet vartin hinnan osat.

Tämä ei riipu kodin laitteista: hinnat tulevat Nord Poolista, ja omat maksusi
syötät itse. Siksi paketti toimii lähes sellaisenaan kenellä tahansa Suomessa.

## Tiedostot

| Tiedosto | Mitä se tekee |
|---|---|
| `porssisahko_kaavio.yaml` | Package: neljä apuria omille hinnoille ja anturi `sensor.porssisahko_hinnat` |
| `porssisahko_kortti.yaml` | Kojelaudan kortti (ApexCharts Card) |

## Käyttöönotto

1. **Nord Pool -integraatio:** Asetukset → Laitteet ja palvelut → Lisää integraatio → Nord Pool, alue FI.
2. **Packages käyttöön**, jos ei vielä ole. Lisää `configuration.yaml`-tiedostoon:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. **Kopioi** `porssisahko_kaavio.yaml` kansioon `/config/packages/`.
4. **Vaihda Nord Poolin tunnus** (`VAIHDA_TAHAN`, kolme kohtaa): Kehitystyökalut → Toiminnot →
   "Nord Pool: Get prices for date" → valitse oma Nord Pool → vaihda YAML-tilaan → kopioi `config_entry`.
5. **Käynnistä Home Assistant uudelleen.**
6. **Syötä omat hintasi** apureihin: siirto, sähkövero + huoltovarmuusmaksu ja myyntimarginaali
   (c/kWh ilman ALV:ia, sähkölaskusta tai sopimuksesta) sekä ALV-prosentti.
7. **ApexCharts Card** HACSista (Frontend → apexcharts-card).
8. **Kortti:** kojelauta → Muokkaa → Lisää kortti → Manuaalinen → liitä `porssisahko_kortti.yaml`.

## Omat anturit eri nimillä?

Anna tiedosto omalle tekoälyllesi (esim. Claude) ja pyydä sitä vaihtamaan omat entiteettisi
ja asetuksesi. Kerro samalla, mitä integraatioita sinulla on. Se toimii yllättävän hyvin.

Video: (täydennä linkki) · KypäräLabra YouTubessa
