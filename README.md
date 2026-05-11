# pages-demo

CI/CD beadandó bemutató repository. Ez egy minimális statikus weboldal, amelyet GitHub Actions workflow telepít GitHub Pages-re minden `main` ágra történő push után.

## Mit tartalmaz?

- `docs/` — statikus weboldal (HTML + CSS), ezt publikálja a workflow
- `.github/workflows/deploy.yml` — a Pages deploy workflow

## Beüzemelés

1. Push-old fel ezt a repositoryt a saját GitHub-fiókodba.
2. **Settings → Pages** menüben a *Source* értékét állítsd **GitHub Actions**-re.
3. Push a `main` ágra — a workflow automatikusan elindul.
4. Az élő oldal a `https://<felhasználó>.github.io/pages-demo/` URL-en lesz elérhető.

Részletes magyarázat a beadandó `beadando.docx` II. fejezetében.
