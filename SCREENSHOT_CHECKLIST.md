# Screenshot checklist — CI/CD beadandó

A demó repó (`pages-demo`) feltöltése és beüzemelése után az alábbi 7 képet kell készítened. A javasolt fájlnevek (01_…, 02_…, stb.) sorrendben rakják őket a `DVXH78_Dokumentacio/screenshots/` mappába, így a dokumentumba beillesztés is sorrendben megy.

---

## Előkészületek

1. **GitHub:** Settings → Appearance → **Light theme** (a nyomtatott / PDF-bemutatáshoz olvashatóbb).
2. **Böngésző:** zárd be a fejlesztői eszközöket, rejtsd el a könyvjelzősávot (`Ctrl+Shift+B`-vel ki-be kapcsolható), és állítsd a zoomot kb. **110–125%-ra** (`Ctrl++`), hogy a feliratok jól olvashatók legyenek.
3. **Screenshot eszköz:** Windowson `Win+Shift+S`, Linuxon `gnome-screenshot -a` vagy Flameshot.

---

## A 7 screenshot

### 01_repo_structure.png — A repó tartalma

**Hol:** `https://github.com/<felhasználó>/pages-demo` (a Code fülön, ami az alapértelmezett nézet).
**Mit mutasson:** A repó gyökerét, ahol látható a `.github` mappa, a `docs` mappa, és a `README.md`. Az ág-választóban szerepeljen a **main**.
**Vágás:** A felső navigációtól (repo név, branch-választó) a fájllistáig. Felesleges fülek (Insights, Settings) nem kellenek.

### 02_workflow_yaml.png — A workflow-fájl tartalma

**Hol:** Kattints be a `.github/workflows/deploy.yml` fájlra a Code fülön.
**Mit mutasson:** A YAML kódot, lehetőleg az egészet. Felül látszódjon az elérési út (`pages-demo / .github / workflows / deploy.yml`).
**Tipp:** Ha nem fér el egy képen, készíts egy második screenshotot is `02b_workflow_yaml.png` néven, és vesd alá az elsőnek.

### 03_pages_settings.png — Settings → Pages beállítás

**Hol:** A repón belül → **Settings** fül → bal oldali menüben **Pages**.
**Mit mutasson:** A *Build and deployment* szekciót, ahol a **Source: GitHub Actions** értéken áll. Legfelül szerepeljen a *„Your site is live at https://…"* sor — ez bizonyítja, hogy működik.
**Vágás:** A *Pages* címsortól a *Source* legördülő alatt, kb. a *Custom domain* szekcióig.

### 04_actions_list.png — Az Actions fül futás-listája

**Hol:** A repó **Actions** fülén.
**Mit mutasson:** Legalább egy zöld pipás (sikeres) futtatást, a workflow nevével (*Deploy static site to GitHub Pages*), a commit üzenettel, valamint a futtatás időbélyegével.
**Vágás:** A fül tetejétől a lista 1–3 elemét tartalmazó tartományig.

### 05_workflow_run_detail.png — Egy konkrét futás részletei

**Hol:** Az Actions listából kattints rá az utolsó sikeres futtatásra.
**Mit mutasson:** A **build** és **deploy** job vizuális reprezentációját — két egymás után kapcsolt zöld doboz, a `deploy`-on az URL látszik. A jobb fenti sarokban legyen a sikeres státusz ikon.
**Vágás:** A futtatás címsorától (a commit-üzenettel) a job-grafikonig.

### 06_deploy_logs.png — A deploy job naplója

**Hol:** Az előző nézetből kattints rá a **deploy** dobozra.
**Mit mutasson:** A *Deploy to GitHub Pages* lépés kibontott logját. Legalább a *„✓ Deployment succeeded"* sornak és a publikált URL-nek (`https://<felhasználó>.github.io/pages-demo/`) látszania kell.
**Tipp:** Ha az URL-t alapból nem látod, görgess kicsit lejjebb a logban — vagy bontsd ki a *„Report deployment status"* lépést.

### 07_live_page.png — A publikált weboldal

**Hol:** `https://<felhasználó>.github.io/pages-demo/` — egy új böngészőfülön nyisd meg.
**Mit mutasson:** A böngésző címsorát az URL-lel **együtt**, és alatta a publikált oldalt. Ez a kép igazolja, hogy a deploy ténylegesen ki is jutott a webre.
**Vágás:** A böngésző címsorától (ne csak az oldal tartalmát) a footer aljáig.

---

## Beillesztés a Word-doksiba

A `beadando.docx` II. fejezetében a *„Működő példa"* alfejezet után érdemes egy új szakaszt nyitni *„Bemutatás screenshotokkal"* címmel, és minden képhez **1–2 mondatos képaláírást** írni — például:

> **1. ábra.** A `pages-demo` repository fastruktúrája. A `.github/workflows/deploy.yml` a CI/CD workflow-t, a `docs/` mappa a publikálandó statikus tartalmat tartalmazza.

A képek beillesztése Wordben: *Insert → Pictures → This Device*, majd a kép jobb klikkre → *Wrap Text → In Line with Text* (így a sortörés normálisan működik).

---

## Ha valami nem indul el

- **„Pages site failed and is not deployed"** — Settings → Pages → Source értéke biztos *GitHub Actions* legyen, ne *Deploy from a branch*.
- **A workflow nem indul el** — Actions fül → ha le van tiltva, *Enable Actions on this repository*.
- **`permission denied` a deploy-pages lépésnél** — a `deploy.yml`-ben a `permissions:` blokk megvan? A `pages: write` és az `id-token: write` mindkettő kell.
