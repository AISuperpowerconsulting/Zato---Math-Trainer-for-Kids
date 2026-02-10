# ZATO Legal Documents

Dieser Ordner enthält alle rechtlichen Dokumente für die Play Store Veröffentlichung von ZATO (Mind Dojo).

## 📁 Dateien

- `index.html` - Übersichtsseite mit Links zu allen Dokumenten
- `privacy_policy_de.html` - Datenschutzerklärung (Deutsch) - **COPPA/GDPR konform**
- `privacy_policy_en.html` - Privacy Policy (English) - **COPPA/GDPR compliant**
- `terms_de.html` - Nutzungsbedingungen (Deutsch)
- `terms_en.html` - Terms of Service (English)

## 🚀 Hosting-Optionen

### Option 1: GitHub Pages (EMPFOHLEN - KOSTENLOS)

1. **Erstelle ein GitHub Repository:**
   ```bash
   # Lokal
   cd legal_docs
   git init
   git add .
   git commit -m "Initial commit: ZATO legal documents"

   # Erstelle Repository auf github.com/new
   # Name: minddojo-legal (public)

   # Push
   git remote add origin https://github.com/<username>/minddojo-legal.git
   git branch -M main
   git push -u origin main
   ```

2. **Enable GitHub Pages:**
   - Gehe zu Repository Settings → Pages
   - Source: `main` branch
   - Speichern

3. **Deine URLs werden sein:**
   - `https://<username>.github.io/minddojo-legal/`
   - `https://<username>.github.io/minddojo-legal/privacy_policy_de.html`
   - `https://<username>.github.io/minddojo-legal/terms_de.html`

4. **Diese URLs in der App verwenden:**
   - In `lib/features/onboarding/screens/parental_consent_step.dart`
   - In den Consent Dialogs

### Option 2: Netlify (KOSTENLOS)

1. Gehe zu https://app.netlify.com/drop
2. Ziehe den `legal_docs/` Ordner per Drag & Drop
3. Erhalte sofort eine URL: `https://<random-name>.netlify.app`
4. Optional: Custom Domain verknüpfen

### Option 3: Eigener Webspace

Falls du bereits eine Domain hast (z.B. `aiconsult.de`):
1. Lade alle HTML-Dateien in einen Unterordner hoch: `aiconsult.de/minddojo/`
2. URLs wären dann: `https://aiconsult.de/minddojo/privacy_policy_de.html`

## ✅ Nach dem Hosting

1. **URLs in der App aktualisieren:**
   - `lib/features/onboarding/screens/parental_consent_step.dart`
   - Ersetze Platzhalter mit echten URLs

2. **Play Console aktualisieren:**
   - Privacy Policy URL: `https://your-domain.com/privacy_policy_de.html`
   - Terms of Service URL: `https://your-domain.com/terms_de.html`

3. **Teste alle Links:**
   - Öffne jede URL im Browser
   - Verifiziere, dass alle internen Links funktionieren
   - Teste auf Mobile (responsive Design ist bereits implementiert)

## 📋 Checkliste

- [ ] Repository erstellt / Hosting gewählt
- [ ] HTML-Dateien hochgeladen
- [ ] URLs funktionieren (alle 5 Dateien erreichbar)
- [ ] URLs in der App aktualisiert
- [ ] URLs in Play Console eingetragen
- [ ] Mobile-Ansicht getestet

## ⚠️ WICHTIG

**Diese Dokumente MÜSSEN öffentlich erreichbar sein BEVOR du die App im Play Store einreichst!**

Google Play Store prüft:
- ✅ Privacy Policy URL ist erreichbar (200 OK)
- ✅ Inhalt ist auf Deutsch/Englisch verfügbar
- ✅ COPPA-konform (elterliche Zustimmung, Datenverarbeitung transparent)
- ✅ Links funktionieren

## 🔄 Updates

Bei Änderungen an den Dokumenten:
1. Aktualisiere das "Letzte Aktualisierung"-Datum
2. Lade die neue Version hoch
3. Informiere Nutzer über die App (wenn wesentliche Änderungen)

## 📧 Kontakt

Falls du Hilfe beim Hosting brauchst oder Fragen zu den Dokumenten hast, kontaktiere mich!

---

**Erstellt am:** 7. Februar 2026
**COPPA & GDPR konform**
**Sprachen:** Deutsch, English
