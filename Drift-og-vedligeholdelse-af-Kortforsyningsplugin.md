# Kortforsyningsplugin'et
Information om drift og vedligehold af kortforsyningspluginet er beskrevet i denne wiki-page.

## Ændring af kategorier og lag i plugin
Dette styres af qlr-fil, der ligger på Kortforsyningens server.

Inden man offentliggør qlr-filen, er det væsentligt at man udskifter password og brugernavn. Åbnes qlr-filen i en teksteditor, skal der i datasource elementerne udskiftes kodeord og brugernavn til udskiftnings variablene `{{kf_username}}` og `{{kf_password}}`

For en qlr-fil med brugernavn `Brugernavn` og kodeord `kodeord` vil strengen se således ud:

```sh
<datasource>SmoothPixmapTransform=1&contextualWMSLegend=0&crs=EPSG:25832&dpiMode=7&featureCount=10&format=image/jpeg&layers=dtk_skaermkort_daempet&styles=&url=http://services.kortforsyningen.dk/?servicename=topo_skaermkort&client=QGIS&version=1.1.1&login=Brugernavn&password=kodeord</datasource>
```

Efter erstatning, ser den ud som:

```sh
<datasource>SmoothPixmapTransform=1&contextualWMSLegend=0&crs=EPSG:25832&dpiMode=7&featureCount=10&format=image/jpeg&layers=dtk_skaermkort_daempet&styles=&url=http://services.kortforsyningen.dk/?servicename=topo_skaermkort&client=QGIS&version=1.1.1&login={{kf_username}}&password={{kf_password}}</datasource>
```

I QGIS hentes qlr-filen i det tilfælde den lokale version er ældre end 12 timer.


## Ændring af html'en med beskrivelse af plugin 
Beskrivelsen i 'About the plugin'-dialogboksen er defineret i HTML-koden der ligger i ..\GitHub\qgis-kf-knappen\Kortforsyningen\kf\about.html. Ønskes beskrivelsen ændret, så laves ændringerne i denne html-fil. Der her tale om simpel HTML. Det er ikke muligt at bruge eksterne stylesheets mm. HTML filen downloades hvis den lokale version er ældre end 12 timer.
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