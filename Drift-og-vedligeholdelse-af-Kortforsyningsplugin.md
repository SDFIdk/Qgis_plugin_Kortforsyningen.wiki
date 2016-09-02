# Kortforsyningsplugin'et
Information om drift og vedligehold af kortforsyningspluginet er beskrevet i denne wiki-page.

## Ændring af kategorier og WMS-lag i plugin
En kategori er en QGIS projektfil, som kan indeholde et vilkårligt antal lag.
JSON strukturen er som set nedenfor. `url` er der hvor pluginet henter QGIS
projekt filen, og `name` definerer navnet på kategorien i knappen.

```json
{
	"version": 2,
	"categories": [
		{"url": "http://apps2.kortforsyningen.dk/qgis_knap_config/Kortforsyningen/Baggrundskort.qgs", "name": "Baggrundskort"},
		{"url": "http://apps2.kortforsyningen.dk/qgis_knap_config/Kortforsyningen/Geografiske_graenser.qgs", "name": "Geografiske Grænser"},
		{"url": "http://apps2.kortforsyningen.dk/qgis_knap_config/Kortforsyningen/Historiske_baggrundskort.qgs", "name": "Historiske Baggrundskort"},
		{"url": "http://apps2.kortforsyningen.dk/qgis_knap_config/Kortforsyningen/Hoejdedata_DHM2007.qgs", "name": "Højdedata DHM2007"},
		{"url": "http://apps2.kortforsyningen.dk/qgis_knap_config/Kortforsyningen/Hoejdedata_DHM.qgs", "name": "Højdedata DHM"},
		{"url": "http://apps2.kortforsyningen.dk/qgis_knap_config/Kortforsyningen/Matrikelkort.qgs", "name": "Matrikelkort"},
		{"url": "http://apps2.kortforsyningen.dk/qgis_knap_config/Kortforsyningen/Nyeste_Flyfotos.qgs", "name": "Nyeste Flyfoto"},
		{"url": "http://apps2.kortforsyningen.dk/qgis_knap_config/Kortforsyningen/Forvaltning.qgs", "name": "Forvaltnings tjenester"},
		{"url": "http://apps2.kortforsyningen.dk/qgis_knap_config/Kortforsyningen/Stednavne.qgs", "name": "Danske Stednavne"}
		
		
	]
```

Her eksemplificeret med *Baggrundskort*, hvor *Baggrundskort.qgs* indeholder et antal lag. Disse præsenteres i knappen med de i QGIS angivne navne.

Inden man offentliggører sin QGIS projekt fil, er det væsentligt at man udskifter password og brugernavn i filen. Åbnes QGIS projektet i en tekst editor, skal der i datasource elementerne udskiftes kodeord og brugernavn til udskiftnings variablene `{{kf_username}}` og `{{kf_password}}`

For et QGIS projekt med brugernavn `Brugernavn` og kodeord `kodeord` vil strengen se således ud:

```sh
<datasource>SmoothPixmapTransform=1&amp;contextualWMSLegend=0&amp;crs=EPSG:25832&amp;dpiMode=7&amp;featureCount=10&amp;format=image/jpeg&amp;layers=dtk_skaermkort_daempet&amp;styles=&amp;url=http://services.kortforsyningen.dk/?servicename%3Dtopo_skaermkort%26client%3DQGIS%26version%3D1.1.1%26login%3DBrugernavn%26password%3Dkodeord</datasource>
```

Efter erstatning, ser den ud som:

```sh
<datasource>SmoothPixmapTransform=1&amp;contextualWMSLegend=0&amp;crs=EPSG:25832&amp;dpiMode=7&amp;featureCount=10&amp;format=image/jpeg&amp;layers=dtk_skaermkort_daempet&amp;styles=&amp;url=http://kortforsyningen.kms.dk/?servicename%3Dtopo_skaermkort%26client%3DQGIS%26version%3D1.1.1%26login%3D{{kf_username}}%26password%3D{{kf_password}}</datasource>
```

I QGIS hentes kategori filerne i det tilfælde de lokale versioner er ældre end 12 timer.

Hvis json-filen 'themes.json' flyttes til en anden placering på serveren, så skal stien i CONFIG_FILE_URL (..\GitHub\qgis-kf-knappen\Kortforsyningen\kortforsyningen.py) rettes til den nye placering

## Ændring af html'en med beskrivelse af plugin 
Beskrivelsen i 'About the plugin'-dialogboksen er defineret i HTML-koden der ligger i ..\GitHub\qgis-kf-knappen\Kortforsyningen\kf\about.html. Ønskes beskrivelsen ændret, så laves ændringerne i denne html-fil. Her kan linket til SDFE.dk og Septima.dk rettes. Der her tale om simpel HTML, det er derfor ikke muligt at bruge eksterne stylesheets mm. HTML filen downloades ligeledes kun hvis den lokale version er ældre end 12 timer.
Hvis html-filen 'about.html' flyttes til en anden placering, så skal stien i ABOUT_FILE_URL (..\GitHub\qgis-kf-knappen\Kortforsyningen\kortforsyningen.py) rettes til den nye placering.

## Oversættelse fra engelsk til dansk
Teksterne til pluginet er skrevet på engelsk, men har brugeren en danskversion, så vil de engelske tekster i dialogboksene blive oversat til dansk ud fra oversættelserne specificeret i ..\GitHub\qgis-kf-knappen\Kortforsyningen\i18n\da.ts
Ønskes oversættelserne ændret, så er det i denne fil at ændringer laves. For at disse ændringer slår igennem, skal pluginet compileres.

## Ændring af dialogboksen 'About the plugin's interface
Denne ændres med Qt designer ved at åbne filen aboutKortforsyningen.ui

## Ændring af dialogbokse 'Settings' interface
Denne ændres med Qt designer ved at åbne filen kf_settings.ui

## Ændring af metabeskrivelse af plugin i QGIS Plugin repository
Hvis placering af koden på Github ændres så skal stien til den nye placering af GitHub-repository indsættes i 'homepage, tracker, repository' i ..\GitHub\qgis-kf-knappen\Kortforsyningen\metadata.txt. Det er også i denne fil under Changelog at ændringer i nye versioner af pluginet skal beskrives.

## Generelt om ændring af koden
Klassen 'Kortforsyning' (som findes i ..\GitHub\qgis-kf-knappen\Kortforsyningen\kortforsyningen.py) initieres i __init__.py. Klassen 'Kortforsyning' indlæser fanebladet 'Kortforsyning' i QGIS og læser hvilke temaer og lag som der kan indlæses. Desuden importeres funktioner fra kortforsyningen_settings.py til bl.a. at læse brugernavn og kodeord til kortforsyningen, samt funktioner fra kortforsyningen_about.py til at initalisere denne denne dialog. Hvis der skal laves ændringer i koden til pluginet, så vil det primært være i kortforsyningen.py, kortforsyningen_settings.py og kortforsyningen_about.py at ændringerne skal laves.