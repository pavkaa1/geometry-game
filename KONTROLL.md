# CI kontrollimine

| Katse | Oodatav tulemus | Tegelik tulemus | Selgitus |
|-------|-----------------|-----------------|----------|
| [Korrektne programm](https://github.com/pavkaa1/geometry-game/actions/runs/49541742225) | Mõlemad kontrollid õnnestuvad. | CI õnnestus. Väljund oli `Geometry Game is running!` | Programm käivitus ja lõpetas töö veata. |
| [Süntaksiviga](https://github.com/pavkaa1/geometry-game/actions/runs/49541977522) | Süntaksikontroll ebaõnnestub. | `Check Python syntax` teatas esimesel real veast `SyntaxError: expected ':'`. Samm `Run application` jäi vahele. | Funktsiooni definitsiooni lõpust puudus koolon, mistõttu Python ei saanud faili kompileerida. |
| [Käitusaegne viga](https://github.com/pavkaa1/geometry-game/actions/runs/49542053782) | Süntaksikontroll õnnestub, käivitamine ebaõnnestub. | `Check Python syntax` õnnestus. Samm `Run application` lõppes veaga `ZeroDivisionError: division by zero`. | Avaldis `10 / 0` on süntaktiliselt korrektne. Viga tekib alles jagamistehte sooritamisel. |
| [Loogikaviga](https://github.com/pavkaa1/geometry-game/actions/runs/49542149633) | Õige pindala on 20, kuid CI võib vale tulemuse läbi lasta. | CI õnnestus. Väljund oli `Rectangle area: 9`. | Programm liitis küljepikkused (4 + 5), kuigi pindala leidmiseks tuleb need korrutada (4 × 5). CI ei võrrelnud väljundit õige vastusega. |

## Järeldused

1. **Milliseid vigu suudab meie CI tuvastada?** Kompileerimine leiab süntaksivead. Käivitamine paljastab vead, mille tõttu programm lõpetab töö veakoodiga.
2. **Milliseid vigu meie CI veel ei tuvasta?** Märkamata võivad jääda valed arvutustulemused ja vead koodis, mida käivitamisel ei läbita.
3. **Miks on vaja üksusteste?** Üksustest võrdleb meetodi tulemust oodatud väärtusega. Näiteks peab külgedega 4 ja 5 ristküliku pindala olema 20. Kui meetod tagastab 9, siis test ebaõnnestub.
