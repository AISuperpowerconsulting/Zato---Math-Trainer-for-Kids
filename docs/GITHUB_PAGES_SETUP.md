# GitHub Pages Setup für Mind Dojo Legal Docs

Diese Anleitung beschreibt, wie du ein GitHub Pages Repository für die Legal Documents (Privacy Policy, Terms of Service) erstellst.

## Warum GitHub Pages?

- **Kostenlos** und zuverlässig
- **HTTPS** by default (Play Store Anforderung)
- **Versionskontrolle** für alle Legal Doc Updates
- **Einfache Updates** via Git Push

## Schritt 1: GitHub Repository erstellen

1. Gehe zu [GitHub](https://github.com) und melde dich an
2. Klicke auf **"New Repository"**
3. Repository-Einstellungen:
   - **Repository Name:** `minddojo-legal`
   - **Description:** "Legal documents for Mind Dojo app (Privacy Policy, Terms of Service)"
   - **Visibility:** Public (erforderlich für GitHub Pages Free)
   - **Initialize:** Haken bei "Add a README file"
4. Klicke **"Create repository"**

## Schritt 2: GitHub Pages aktivieren

1. Gehe zu **Settings** (Zahnrad-Icon) im Repository
2. Scrolle zu **"Pages"** im linken Menü
3. Source-Einstellungen:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/ (root)`
4. Klicke **"Save"**
5. Warte 1-2 Minuten, bis "Your site is live at..." erscheint

## Schritt 3: Legal Docs hochladen

### Option A: Via GitHub Web Interface (einfach)

1. Gehe zum Repository auf GitHub
2. Klicke **"Add file" → "Upload files"**
3. Ziehe folgende Dateien aus `legal_docs/` in den Upload-Bereich:
   ```
   index.html
   privacy_policy_de.html
   privacy_policy_en.html
   terms_de.html
   terms_en.html
   ```
4. Commit Message: `Add legal documents`
5. Klicke **"Commit changes"**

### Option B: Via Git CLI (fortgeschritten)

```bash
# Repository klonen
git clone https://github.com/DEIN_USERNAME/minddojo-legal.git
cd minddojo-legal

# Legal Docs kopieren
cp path/to/AAA_ZATO/legal_docs/*.html .

# Committen und pushen
git add *.html
git commit -m "Add legal documents"
git push origin main
```

## Schritt 4: URLs testen

Nach ca. 2-3 Minuten sollten folgende URLs erreichbar sein:

- **Landing Page:** `https://DEIN_USERNAME.github.io/minddojo-legal/`
- **Privacy Policy (DE):** `https://DEIN_USERNAME.github.io/minddojo-legal/privacy_policy_de.html`
- **Privacy Policy (EN):** `https://DEIN_USERNAME.github.io/minddojo-legal/privacy_policy_en.html`
- **Terms of Service (DE):** `https://DEIN_USERNAME.github.io/minddojo-legal/terms_de.html`
- **Terms of Service (EN):** `https://DEIN_USERNAME.github.io/minddojo-legal/terms_en.html`

**Test-Checkliste:**
- [ ] Alle 5 HTML-Seiten laden ohne Fehler
- [ ] HTTPS funktioniert (Schloss-Symbol im Browser)
- [ ] Deutscher Text ist korrekt kodiert (keine Umlaute-Fehler)
- [ ] Alle internen Links funktionieren
- [ ] Mobile Ansicht sieht gut aus

## Schritt 5: Integration in die App

### URLs in Flutter-Code aktualisieren

**Datei:** `lib/core/constants/app_constants.dart`

```dart
class LegalUrls {
  static const String privacyPolicyDE =
    'https://DEIN_USERNAME.github.io/minddojo-legal/privacy_policy_de.html';

  static const String privacyPolicyEN =
    'https://DEIN_USERNAME.github.io/minddojo-legal/privacy_policy_en.html';

  static const String termsDE =
    'https://DEIN_USERNAME.github.io/minddojo-legal/terms_de.html';

  static const String termsEN =
    'https://DEIN_USERNAME.github.io/minddojo-legal/terms_en.html';
}
```

**WICHTIG:** Ersetze `DEIN_USERNAME` mit deinem GitHub-Benutzernamen!

### Wo werden diese URLs verwendet?

1. **Parental Consent Screen** (`lib/features/onboarding/presentation/consent_screen.dart`)
   - "Datenschutzerklärung lesen" Button
   - "AGB lesen" Button

2. **Settings Screen** (`lib/features/settings/presentation/settings_screen.dart`)
   - Legal Section mit Links

3. **Play Store Listing**
   - Privacy Policy URL im Play Console

## Schritt 6: Play Console Eintragen

1. Gehe zu [Google Play Console](https://play.google.com/console)
2. Wähle deine App
3. **Store Presence → Store Listing**
4. Scrolle zu **"Privacy Policy"**
5. Trage ein: `https://DEIN_USERNAME.github.io/minddojo-legal/privacy_policy_de.html`

## Updates veröffentlichen

Wenn du die Privacy Policy oder Terms änderst:

1. Bearbeite die HTML-Dateien lokal in `legal_docs/`
2. Lade sie auf GitHub hoch (wie in Schritt 3)
3. Die Änderungen sind **sofort live** (kein Build nötig!)
4. **WICHTIG:** Versionsnummer in den HTML-Dateien erhöhen

## Troubleshooting

### "404 Not Found" Fehler
- Warte 5 Minuten nach dem Push
- Prüfe GitHub Actions Tab auf Fehler
- Stelle sicher, dass GitHub Pages aktiviert ist

### "ERR_CERT_AUTHORITY_INVALID"
- Warte bis zu 24h, bis HTTPS-Zertifikat erstellt wird
- Sollte normalerweise nach 5-10 Minuten funktionieren

### Umlaute werden falsch angezeigt
- Prüfe dass HTML-Dateien UTF-8 kodiert sind
- Meta-Tag `<meta charset="UTF-8">` muss vorhanden sein

## Checkliste für App-Integration

- [ ] GitHub Pages Repository erstellt
- [ ] Alle 5 HTML-Dateien hochgeladen
- [ ] URLs getestet und funktionieren
- [ ] URLs in `app_constants.dart` eingetragen
- [ ] Privacy Policy URL in Play Console eingetragen
- [ ] Links im Consent Screen testen
- [ ] Links im Settings Screen testen
- [ ] Mobile Ansicht auf echtem Gerät testen

## Nächste Schritte

Nach erfolgreichem Setup:
1. Teste die Links in der App
2. Trage Privacy Policy URL in Play Console ein
3. Dokumentiere die GitHub Pages URL im Team
4. Setze Repository-Notifikationen für Issues/PRs

---

**Erstellt:** 2026-02-07
**Letzte Aktualisierung:** 2026-02-07
