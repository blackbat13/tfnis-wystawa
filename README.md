# tfnis-wystawa

Strona internetowa prezentująca projekty informatyczne przygotowywane w ramach
Toruńskiego Festiwalu Nauki i Sztuki. Zawiera opisy projektów z dziedziny
informatyki i elektroniki oraz pomysły na przyszłe wystawy.

Strona: [tfnis-wystawa.cs-htiew.pl](https://tfnis-wystawa.cs-htiew.pl/)

## Uruchomienie strony lokalnie

Strona korzysta z języka Python, MkDocs i motywu Material for MkDocs.

1. Zainstaluj wymagania:

```powershell
python -m pip install properdocs mkdocs-material
```

2. Uruchom lokalny serwer:

```powershell
python -m properdocs serve --config-file properdocs.yml
```

3. Otwórz w przeglądarce adres wyświetlony przez ProperDocs, zwykle:

```text
http://127.0.0.1:8000/
```

Serwer automatycznie odświeża stronę po zapisaniu zmian w plikach Markdown.
