
# Beskrivelse af koden til Kortforsyningsplugin'et
Selve koden til plugin ligger i mappen ..\GitHub\qgis-kf-knappen\Kortforsyningen\
Denne mappe består af en række undermapper og filer.
De vigtige mapper og filer for vedligeholdelse af Kortforsyningspluginet er beskrevet i denne wiki-side.

## Oversættelse fra engelsk til dansk
Koden til pluginet er skrevet på engelsk, men har brugeren danskversion så vil de engelske tekster i dialogboksene blive oversat til dansk ud fra oversættelserne specificeret i ..\GitHub\qgis-kf-knappen\Kortforsyningen\i18n\da.ts
Ønskes oversættelserne ændret, så er det i denne fil at ændringer laves. For at disse ændringer slår igennem, skal pluginet compileres.

## Beskrivelse af pluginet i 'About the plugin'-dialogboks
Beskrivelsen i denne dialogboks er defineret HTML-koden i ..\GitHub\qgis-kf-knappen\Kortforsyningen\kf\about.html
Ønskes beskrivelsen ændret, så laves ændringerne i denne html. Her kan websiden til SDFE.dk og Septima.dk rettes.

## Ændring af dialogboksen 'About the plugin' interface
Denne ændres med Qt designer ved at åbne filen aboutKortforsyningen.ui

## Ændring af dialogbokse 'Settings' interface
Denne ændres med Qt designer ved at åbne filen kf_settings.ui

## Ændring af placering af konfigurationsfil med temaer (themes.json)
Hvis json-filen 'themes.json' flyttes til en anden placering på serveren, så skal stien i CONFIG_FILE_URL (..\GitHub\qgis-kf-knappen\Kortforsyningen\kortforsyningen.py) rettes til den nye placering

## Ændring af placering af html'en med beskrivelse af plugin (about.html)
Hvis html-filen 'about.html' flyttes til en anden placering på serveren, så skal stien i ABOUT_FILE_URL (..\GitHub\qgis-kf-knappen\Kortforsyningen\kortforsyningen.py) rettes til den nye placering

## Ændring af metabeskrivelse af plugin i QGIS Plugin repository
Hvis placering af koden på Github ændres så skal stien til den nye placering af GitHub-repository indsættes i 'homepage, tracker, repository' i ..\GitHub\qgis-kf-knappen\Kortforsyningen\metadata.txt. Det er også i denne fil under Changelog at ændringer i nye versioner af pluginet skal beskrives.

## Ændring af koden
Klassen 'Kortforsyning' (som findes i ..\GitHub\qgis-kf-knappen\Kortforsyningen\kortforsyningen.py) initieres i __init__.py. Klassen 'Kortforsyning' indlæser fanebladet 'Kortforsyning' i QGIS og læser hvilke temaer og lag som der kan indlæses. Desuden importeres funktioner fra kortforsyningen_settings.py til bl.a. at læse brugernavn og kodeord til kortforsyningen, samt funktioner fra kortforsyningen_about.py til at initalisere denne denne dialog. Hvis der skal laves ændringer i koden til pluginet, så vil det primært være i kortforsyningen.py, kortforsyningen_settings.py og kortforsyningen_about.py at ændringerne skal laves.




