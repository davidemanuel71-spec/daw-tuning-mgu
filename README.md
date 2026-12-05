# DAW Tuning Cluster

Teme pentru ceasul (clusterul) BMW iDrive 7 (MGU), instalate prin MGU Store.

- **Original (cu beculete + logo DAW)**: ceasul BMW original, cu logo-ul DAW si beculetele de sarbatoare
- **DAW Waze FULL (tot ceasul)**: harta Waze pe tot ceasul, cu cadranele DAW desenate peste ea (ca tema chinezeasca FullView); fara Waze, camera Turn View pe tot ceasul
- Viteza stanga, turatia dreapta, ca la M view

Pornit de la [bimmer-lab/apps](https://github.com/bimmer-lab/apps) (MIT). Nu are legatura cu BMW AG. Foloseste-l parcat sau pe cont propriu, cu avertismentele masinii vizibile.

## DAW Cockpit (clona Cockpit+)

Aplicatia **DAW Cockpit** din `apps/daw_cockpit` e clona 1:1 a lui [Cockpit+](https://github.com/Hyperionism/idrive7-cockpit-plus) (GPL-3.0, licenta e in folderul aplicatiei), in romana si engleza, cu logo DAW si camera Turn View in locul hartii cand Waze nu arata nimic.

Instalare: in Store pastreaza sursa `Hyperionism/idrive7-cockpit-plus` (Releases), de acolo vin cluster-render 2.9.9, waze-on-cluster 2.9.5 si cockpit-fullview. Instaleaza **DAW Cockpit** din sursa asta si **Maps on cluster**, apoi reporneste iDrive (tine apasat butonul de volum ~30 s). Nu folosi DAW Cockpit si Cockpit+ (sau DAW Tuning Cluster) in acelasi timp.

## Instalare

1. Ai deja MGU Store si `cluster-render` pe unitate (`cluster-render` vine din sursa `robertnisipeanu/idrive-apps`).
2. In Store: **Settings, Add source** si scrie `NUMELE_TAU/daw-tuning-mgu` (pune numele tau de GitHub).
3. Instaleaza **DAW Tuning Cluster**.
4. Deschide-o din meniul de aplicatii, alege tema, iar la **Map** porneste harta Waze in tema (Waze on Cluster trebuie sa ruleze).
5. Setarile implicite sunt km/h si ceas de 24 de ore. Seteaza fusul orar o data (unitatea tine ceasul in UTC).

## Dezvoltare

Vezi `docs/DEVELOPING.md`. Test local: `node bench/server.js daw_cluster` si deschide `http://localhost:8078`.
Layout-urile sunt in `apps/daw_cluster/hud/layouts/`. Logo-ul se refoloseste cu `tools/make_logo.py`.

Netestat inca pe masina. Ajusteaza pozitiile din layout-uri daca ceva se suprapune cu cutia de viteze BMW sau cu telltale-urile.
