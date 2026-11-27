# Az `elonezet` ág – Ágnesnek szóló előnézet (GitHub Pages)

Ez az ág **csak kirakat**: azt tartalmazza, amit Ágnesnek jóváhagyásra megmutatunk. A GitHub Pages ezt az ágat teszi közzé:

**https://gangapurna.github.io/apszichologusom/**

## Szabályok

- **Egyirányú:** a munkaágakból (`feature/…`, `content/…`, illetve a munkakönyvtár `latvanyterv\` mappájából) kerül tartalom ide, de **innen soha semmi nem kerül a `main`-be**. Ezt az ágat nem olvasztjuk be sehová.
- Csak helyőrzők, illetve Ágnes által már jóváhagyott adatok kerülhetnek ide: a link nyilvános, aki ismeri, megnyithatja. Minden oldal `noindex, nofollow` jelzést ad a keresőknek.
- Mérőszkript, képernyőkép, napló, Tudástár nem kerül ide.
- A commitot és a pusht Gábor végzi, mint minden más ágon.

## Jelenlegi tartalom (2026-11-27)

Az 1. látványterv (`latvanyterv\latvanyterv-01-alap`), bájtra azonos másolatban: `index.html`, `style.css`, `fonts\` (EB Garamond, SIL OFL 1.1 licenccel). A színváltozat a lap tetején lévő A / B / C gombbal, vagy a cím végére írt `?v=a`, `?v=b`, `?v=c` résszel váltható. A `.nojekyll` fájl miatt a GitHub a fájlokat átalakítás nélkül adja ki.

## Bekapcsolás (egyszer, Gábor)

GitHub → a repó **Settings** → **Pages** → Build and deployment → Source: **Deploy from a branch** → Branch: **`elonezet`**, mappa: **`/ (root)`** → **Save**. Az első közzététel 1–2 percig tart; a frissítések után is érdemes 1–2 percet várni, és szükség esetén Ctrl+F5-tel újratölteni.

## Frissítés

- Új látványterv: a munkakönyvtárból bemásolni a fájlokat erre az ágra, majd commit és push.
- Később a valódi oldal: a `feature/…` ágat ide olvasztani (`git switch elonezet`, `git merge feature/…`), majd push. Ágnes jóváhagyása után a `feature/…` ág (nem ez az ág) megy a `main`-be.

## Kikapcsolás

Ha már nincs rá szükség (például az éles oldal elkészült): Settings → Pages → **Unpublish site**, vagy a Source átállítása **None**-ra. A `main`-t és az éles oldalt ez nem érinti. Az ág törlése külön döntés.
