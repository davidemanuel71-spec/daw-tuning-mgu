# Changelog

## DAW Cockpit 0.9.22 · clona Cockpit+
- Aplicatie noua **DAW Cockpit** (`apps/daw_cockpit`): clona 1:1 a Cockpit+ de Hyperionism (github.com/Hyperionism/idrive7-cockpit-plus, GPL-3.0), acelasi cod si aceleasi dimensiuni: harta Waze/CarPlay FullView pe tot ceasul (1632x540 de la x 144, y 76), cu cadranele BMW originale deasupra si marginile estompate; viteza GPU, carduri de viraj, ora sosirii, widget dreapta, HUD.
- In **romana** (implicit) si **engleza** (General, Limba). Nume si iconita DAW.
- **Turn View**: cand Waze nu arata harta, camera din fata umple aceeasi fereastra FullView (setarea "Camera Turn View cand Waze nu arata harta", pornita implicit).
- Are nevoie de cluster-render 2.9.9, waze-on-cluster 2.9.5 si cockpit-fullview 1.1.0 din sursa Hyperionism/idrive7-cockpit-plus (Releases) din Store.
- Testele lui Cockpit+ ruleaza pe clona: `REQUIRE_DIST=1 node test/cockpit_tests.js` (33 trec).

## 0.28.0 · DAW Waze FULL, doar doua teme
- Au ramas doar doua teme: **Original (cu beculete + logo DAW)** si tema noua **DAW Waze FULL (tot ceasul)**. Celelalte layout-uri (Craciun Rosu, hexagon, Waze FULL SCREEN vechi, iX3, nativa, DAW Craciun, calibrat, lat, fulgi) au fost scoase.
- **DAW Waze FULL**: ca tema chinezeasca (Cockpit+ FullView), scrisa de la zero: harta Waze pe tot ceasul (1920x660, deasupra benzii de jos cu ora, autonomia si temperatura), iar cadranele DAW (viteza stanga 0-330, turatia dreapta, rama hexagonala, combustibil si ulei in colturi, viteza si treapta jos) sunt desenate peste harta, doar liniile si cifrele, cu o umbra usoara ca sa se citeasca peste strazi. Logo DAW sus la mijloc.
- Cu **Turn View** pornit si fara harta Waze, camera umple aceeasi fereastra (tot ceasul); cand apare harta, trece pe Waze.
- `shared/shaders.js` (dawview): `u_over`, modul "peste harta"; in layout `"overlay": true` pe widgetul mview.

## 0.26.0 · camera Turn View mare
- Camera din Turn View umple acum fereastra hartii din tema (pe Waze FULL SCREEN: tot ceasul), nu doar centrul mic BMW de 1088x480. DAW tine harta "hosted" in fereastra si ii spune lui Turn View (fisierul de slot pe care il citeste pentru IterioDev cluster design) cand e randul camerei: fara harta Waze camera, cu harta Waze Waze.
- Nevoie de Turn View 0.11.0 sau mai nou.

## 0.25.0 · camera Turn View in temele cu harta
- Cu **Turn View** (IterioDev, camera din fata) pornit: cat timp harta Waze nu se vede, fereastra hartii din tema (Waze FULL SCREEN, Albastru ca in poza, Craciun Rosu, hexagon) se deschide pe camera, in locul centrului BMW. Cand Waze arata harta, fereastra trece inapoi pe Waze; cand dispare harta, revine camera.
- DAW doar intreaba Turn View (socketul lui, la 5 s) daca e pornit; nu-i schimba nimic. Fara Turn View instalat, nimic nu se schimba.

## 0.24.1
- Waze FULL SCREEN: fara beculete de sarbatoare, fara caseta neagra sub viteza si fara treapta dubla (ramane doar viteza). Un layout cu "garland": false nu mai primeste beculetele.

## 0.24.0 · Waze FULL SCREEN
- Tema noua **Waze FULL SCREEN (tot ceasul)**: harta CarPlay/Waze pe tot ceasul 1920x720, ca varianta full screen din id7f. Fara harta revine ceasul BMW original; cu harta, viteza si treapta DAW jos la mijloc peste harta.

## 0.23.0 · optiunile Waze din id7f
- In tab-ul Map (si in All settings): **Harta apare pe** (ceas, HUD, ambele, nicaieri), **Directii BMW** (ascunde/arata caseta BMW cat se vede harta), **HUD marime**, **HUD stanga/dreapta**, **HUD sus/jos**, **HUD peste pop-up**.
- Aceleasi comenzi ca aplicatia lui dwz365365/id7f catre Waze on Cluster (ctl.sock pe loc, patch.sock ca sa ramana salvate). Cod scris de la zero in `shared/waze_opts.js`.
- Toate pornesc pe **Lasa cum e**: dupa update nu se schimba nimic pana nu alegi ceva. O valoare aleasa se trimite o data si se tine minte; daca Waze e ocupat sau lipseste, reincearca la 5 s.

## 0.22.0 · idee din id7f
- Tema noua **Albastru ca in poza (iX3)**: look-ul din macheta lui dwz365365/id7f (harta mare intre cadrane, rama albastra, scari viteza/turatie, bara de jos). Fereastra hartii e cea din Craciun Rosu: 1460x550, X 230-1690, Y 75-625.
- Tema noua **Harta nativa sigura (1088x480)**: modul sigur din id7f 0.1.3. Tema nu deschide fereastra de harta, deci Waze on Cluster ramane in slotul nativ BMW de 1088x480, sub cadrane, cu toate informatiile BMW vizibile; daca harta fusese mutata pe panou, o trimite inapoi.
- Doar idei si valori din id7f (GPL-3.0); niciun fisier de cod copiat, proiectul ramane MIT.

## 0.1.0
- First version: DAW Tuning cluster theme and three Christmas editions (red, ice, gold), the DAW logo at the top, the Waze map window enlarged to 1006x500.

## 0.6.0
- Teme pe ceasul BMW original (limita de viteza, moduri de condus, Distronic/maini raman ale masinii) cu logo DAW, brad, fulgi si harta Waze intre cadrane, fara sa acopere cifrele.
- DAW Original, +Waze, Brad, Fulgi, Brad si Fulg, 4 Brazi, 4 Fulgi, Brad fara harta.

## 0.14.1 / 0.14.2 · DAW FULL WAZE
- Harta 1460x550 px (X 230-1690, Y 75-625, centru X 960), margini estompate 10 px, contur hexagonal exact.
