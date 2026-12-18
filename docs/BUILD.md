# Build exe (Windows)

Předpoklady: Python 3, `pip install pyinstaller pyside6`.

Postavit onedir build do dočasné složky mimo `dist/` (viz upozornění níž):

```powershell
pyinstaller calibre-meta-edit.spec --noconfirm --distpath $env:TEMP/cme-build/dist --workpath $env:TEMP/cme-build/build
```

Výsledek: `$env:TEMP/cme-build/dist/CalibreMetaEdit/` (složka s `CalibreMetaEdit.exe`
a `_internal/`, nic dalšího).

Zabalit **z té čisté složky**, ne z `dist/CalibreMetaEdit/`:

```powershell
Compress-Archive -Path $env:TEMP/cme-build/dist/CalibreMetaEdit/* -DestinationPath CalibreMetaEdit-0.4.11-win64.zip -Force
```

Upozornění: když appku spouštíš z `dist/CalibreMetaEdit/`, vzniknou tam vedle exe
tvoje data (`.env` s API klíčem, `settings.json`, `matches.db`, `backups/`,
`apply-results/`). Zip z toho adresáře by je zabalil a sdílel. Stejně tak
`pyinstaller ... --noconfirm` rovnou do `dist/` by je smazal. Proto build jde
mimo `dist/`. Do `dist/` pro vlastní používání přenes jen `CalibreMetaEdit.exe`
a `_internal/`.

Nahrát na GitHub Releases jako draft (koncept, nic není veřejné, dokud release na
GitHubu ručně nepublikuješ):

```powershell
gh release create v0.4.11 CalibreMetaEdit-0.4.11-win64.zip --draft --title "Calibre Meta Edit 0.4.11" --notes "Portable Windows build. Viz docs/INSTALL.md."
```

## Poznámky

- `calibredb` (Calibre) se do exe nebalí; cílový počítač ho musí mít nainstalovaný.
- Cloud API klíč se nebalí; uživatel si dá `.env` vedle exe (viz docs/INSTALL.md).
- Zapisovatelná data (settings.json, backups/, matches, .env) appka drží **vedle
  exe** (frozen-path `app_data_dir`), ne uvnitř balíku.
- Bez code signingu → Windows SmartScreen ukáže varování; popsáno v docs/INSTALL.md.
