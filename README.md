# Pozitiv – web stranica

Stranica za Pozitiv (fotopozitiv.net). Izgled je složen po uzoru na bplus.xyz: ogroman natpis pozitiv+ INFO WORK, naslovna fotografija preko cijelog ekrana, projekti kao fotografije preko cijele širine s velikim naslovom i godinom, crni blokovi s tekstom, uski popis godina desno. WORK otvara kategorije, INFO tekst i kontakt.

Prethodni dizajn (po uzoru na bevkperovic.com) spremljen je u `stari/index.html` i vidi se na fotopozitiv.net/stari/. Za povratak: sadržaj `stari/index.html` vrati u `index.html` (i u njemu makni `../` ispred `data/` i u funkciji `src`), ili samo zamoli Claudea.

## Kako dodati fotografije i radove

1. Otvori **app.pagescms.org** i prijavi se GitHubom.
2. Odaberi repozitorij **pozitiv**.
3. **Radovi** → otvori rad (ili *Add an entry* za novi) → kod **Fotografije** dodaj slike → **Save**.
4. Za minutu-dvije promjena je na stranici.

Savjeti:
- Prva fotografija u radu je naslovna u mreži radova.
- Fotografije se nakon uploada **same smanje za web** (najviše 2500 px po dužoj strani, JPEG kvaliteta 85). To radi `.github/workflows/objava.yml`, koji nakon svakog spremanja i objavljuje stranicu.
- **Naslovnica i info**: tekstovi, kontakt, rubrike (about, clients…) i fotografije za naslovnicu. Ako je popis fotografija za naslovnicu prazan, naslovnica sama vrti prve fotografije svih radova.

## Što je gdje

- `index.html` – izgled i ponašanje stranice
- `data/projects.json` – radovi (uređuje se kroz admin)
- `data/site.json` – naslovnica, kontakt, info rubrike (uređuje se kroz admin)
- `images/` – fotografije
- `.pages.yml` – postavke admina (Pages CMS)
- `.github/workflows/objava.yml` – smanjivanje fotografija i objava na GitHub Pages
- `.github/scripts/optimize_images.py` – skripta koja smanjuje fotografije
