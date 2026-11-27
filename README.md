# Mészáros Ágnes pszichológus honlapja – fejlesztési útmutató

Egyoldalas, magyar nyelvű, statikus HTML/CSS bemutatkozó oldal. Keretrendszer, build-lépés, űrlap és időpontfoglaló nincs; a kapcsolatfelvétel e-mailben történik.

- A munka szabályai: [AGENTS.md](AGENTS.md).
- A projekt állapota, döntései és naplói: `..\dokumentumok\Tudástár\00-KEZDO-OLVASD-EL.md` (a repón kívül).
- Rendezett összefoglaló a Notionben: [Mészáros Ágnes honlap – Tudástár](https://app.notion.com/p/42585a35288f8179ad25e46865bbca94).
- Éles cím, tárhely: **még nincs eldöntve** (lásd a Tudástár nyitott kérdéseit).

## Tervezett szerkezet

Az első változat a látványterv jóváhagyása után, külön mellékágon kerül a repóba.

| Útvonal | Tartalom |
| --- | --- |
| `index.html` | Az egyetlen tartalmi oldal (Rólam, Témák és módszerek, Első alkalom, Tudnivalók, Kapcsolat) |
| `404.html` | Hibaoldal |
| `assets/css/style.css` | Egyetlen stíluslap; a színek és betűk a fájl elején, változókban |
| `assets/fonts/` | Helyben tárolt betűk (woff2) és a licencük |
| `assets/img/` | Ágnes fotója (WebP, több méretben) és a megosztási kép |
| `robots.txt`, `sitemap.xml` | Keresőknek (az éles cím ismeretében) |
| `.htaccess` | HTTPS-átirányítás, biztonsági fejlécek, gyorsítótár (ha a tárhely Apache/LiteSpeed) |
| `docs/` | Fejlesztési dokumentáció; nem kerül fel a tárhelyre |
| `tools/` | Helyi ellenőrző szkriptek; nem kerülnek fel a tárhelyre |

## Szokásos fejlesztési kör

1. `git status --short --branch` – tiszta `main`-ről indíts új mellékágat (`feature/…`, `fix/…`, `content/…`).
2. Látható változáshoz előbb látványterv a munkakönyvtár `latvanyterv\` mappájában, majd Gábor „mehet”-je.
3. A változás után ellenőrzés: 360/390/768/1024/1280/1440 px, vízszintes túlcsordulás nélkül; kontraszt, fókusz, billentyűzet.
4. Napló a Tudástárba; a commitot, a merge-et, a pusht és a feltöltést Gábor végzi.

## Helyi előnézet

A VS Code Live Server (jobb klikk az `index.html`-en → „Open with Live Server”) elég, mert az oldal tisztán statikus.
