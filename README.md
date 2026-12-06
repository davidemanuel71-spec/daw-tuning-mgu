# DAW Cockpit (`daw_cluster`)

Clona 1:1 a [Cockpit+](https://github.com/Hyperionism/idrive7-cockpit-plus) de Hyperionism pentru BMW iDrive 7 (MGU / KOMBI4 + HUD), cu acelasi cod, aceleasi setari si aceleasi dimensiuni, in **romana** (implicit) si **engleza**, cu nume si iconita DAW Tuning.

- Harta Waze / CarPlay **FullView pe tot ceasul** (1632x540, x 144 y 76), cadranele BMW originale deasupra, margini estompate (52 / 36 / 84 px sau 28..160 px)
- Harta mica in centru sau harta BMW originala, din aceeasi setare
- Viteza GPU (sport inclinat / lat / BMW), corectie viteza, carduri de viraj, ora sosirii, widget dreapta (muzica, calatorie, anvelope, incarcare), valori pe margini, HUD cu navigatie si distanta fata de masina din fata, studio de pozitii
- **Turn View pe tot ecranul** (tab separat in meniul principal): Auto (camera cand Waze nu arata harta), Mereu, Oprit; randul de stare spune ce lipseste (Turn View oprit, versiune prea veche, harta nu e pe FullView). Camera mare cere Turn View 0.11.0 sau mai nou

## Instalare

1. In MGU Store pastreaza sursa `Hyperionism/idrive7-cockpit-plus` (Releases): de acolo vin `cluster-render` 2.9.9, `waze-on-cluster` 2.9.5 si `cockpit-fullview` 1.1.0. Masina trebuie sa aiba internet.
2. In sursa `davidemanuel71-spec/daw-tuning-mgu` da **update** la aplicatie (versiunea 1.0.0 se numeste **DAW Cockpit**).
3. Instaleaza si **Maps on cluster**, apoi reporneste iDrive (tine apasat butonul de volum ~30 s).
4. Nu folosi in acelasi timp si Cockpit+ original.

## Teste

```sh
python3 vendor/cauliflowermossgrape-idrive7-apps/kit/tools/build.py --app-root . --stub-sdk --language ro daw_cluster
REQUIRE_DIST=1 node test/run_tests.js
node test/fullview_companion_test.js
```

## Licenta

GPL-3.0, ca Cockpit+ (vezi `LICENSE`). Construit pe Cockpit+ de Hyperionism si pe proiectele creditate in `docs/UPSTREAM_README.md`. Modificari DAW Tuning: limba romana, nume si iconita DAW, camera Turn View.
