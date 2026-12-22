# Vereins-Organigramm (Supabase + GitHub Pages)

Alle können die Seite ohne Anmeldung lesen. Nur Admin-Konten (von dir angelegt) können ändern. Änderungen sind sofort für alle sichtbar.

## 1. Supabase (kostenlos)
1. supabase.com → "Start your project", registrieren.
2. "New project": Name, Datenbank-Passwort (notieren), Region **Frankfurt (eu-central-1)**, Plan Free.
3. **SQL Editor** → New query → Inhalt von `setup.sql` einfügen → Run. Danach neue Query mit `seed.sql` (übernimmt die bisherigen Daten) → Run.
4. **Authentication → Users → Add user → Create new user**: E-Mail + Passwort, "Auto Confirm User" anhaken. Für dich und die 2 Admins.
5. **Authentication → Sign In / Providers**: "Allow new users to sign up" **ausschalten** und speichern (sonst kann sich jeder ein Konto anlegen und schreiben).
6. **Settings → API Keys**: den **Publishable key** (beginnt mit `sb_publishable_`) kopieren; falls keiner da ist, "Create new API Keys" klicken. Die **Project URL** steht unter Settings → **Data API** (oder oben im Projekt unter "Connect"). Alternativ: Settings → General → "Reference ID", dann lautet die URL `https://<Reference-ID>.supabase.co`. Den `secret`-/`service_role`-Schlüssel niemals verwenden.

## 2. config.js
`config.js` im Editor öffnen, URL und Schlüssel zwischen die Anführungszeichen einfügen, speichern.

## 3. GitHub Pages
1. github.com → neues Repository. Bei kostenlosen Konten ist es öffentlich.
2. "Add file → Upload files": `index.html`, `config.js`, `manifest.webmanifest`, `icon.svg`, `README.md` hochladen → Commit. (`setup.sql` und `seed.sql` enthalten Namen, besser nicht hochladen.)
3. Settings → Pages → Deploy from a branch → `main` / `/ (root)` → Save. Nach ca. 1 Minute: `https://<benutzername>.github.io/<repository>/`.

## 4. Wach halten (empfohlen)
Das Free-Projekt pausiert nach ca. 7 Tagen ohne Aktivität. Besuche der Seite zählen, für Ruhephasen:
1. Repository → Settings → Secrets and variables → Actions → "New repository secret": `SUPABASE_URL` (Project URL) und `SUPABASE_KEY` (öffentlicher Schlüssel).
2. "Add file → Create new file", Dateiname `.github/workflows/keepalive.yml`, Inhalt aus `keepalive-workflow.yml` einfügen → Commit.
Falls dennoch pausiert: Supabase Dashboard → Projekt → "Resume project" (Daten bleiben erhalten).

## Test
Seite öffnen → "Admin-Anmeldung" → etwas ändern → auf einem zweiten Gerät ansehen.
