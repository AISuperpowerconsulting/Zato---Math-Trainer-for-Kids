# Google Play Console Setup Anleitung - Mind Dojo

Diese Anleitung führt dich Schritt für Schritt durch die Konfiguration der Google Play Console für Mind Dojo, eine Lern-App für Kinder im Alter von 5-9 Jahren.

## Voraussetzungen

- Google Play Developer Account (25 USD einmalige Gebühr)
- Signiertes App Bundle (AAB-Datei) bereit für Upload
- Alle Assets vorbereitet (Screenshots, Feature Graphic, Icons)
- Privacy Policy & Terms of Service auf GitHub Pages gehostet

---

## 1. App-Listing Upload

### 1.1 Screenshots (mindestens 2, maximal 8 pro Gerätekategorie)

**Erforderliche Formate:**
- **Smartphone:** JPEG oder 24-bit PNG (kein Alpha)
- **Mindestgröße:** 320px auf der kurzen Seite
- **Maximalgröße:** 3840px auf der langen Seite
- **Empfohlen:** 1080 x 1920px (Portrait) oder 1920 x 1080px (Landscape)

**Erforderliche Screenshots:**
1. Onboarding Screen (Theme-Auswahl mit Tieren)
2. Home Screen (Foto prüfen + Üben Buttons)
3. Photo Check Screen (Kamera-Interface mit Beispiel-Aufgabe)
4. Practice Mode (Übungsaufgabe mit Fortschrittsanzeige)
5. Socratic Dialog (Chat-Interface mit Lernbegleiter)
6. Companion Evolution (Level-Up Animation)
7. Parent Dashboard (Optional, zeigt Fortschritt)

**Upload-Pfad in Play Console:**
```
Store-Präsenz → App Store-Listing → Grafische Elemente → Screenshots
```

### 1.2 Feature Graphic

**Spezifikationen:**
- **Format:** JPEG oder 24-bit PNG (kein Alpha)
- **Größe:** Exakt 1024 x 500 px
- **Inhalt:** Logo + Tagline "Dein KI-gestützter Lernbegleiter für Mathe"

**Upload-Pfad:**
```
Store-Präsenz → App Store-Listing → Grafische Elemente → Feature Graphic
```

### 1.3 App-Symbol (Icon)

**Spezifikationen:**
- **Format:** 32-bit PNG (mit Alpha)
- **Größe:** 512 x 512 px
- **Bereits vorhanden:** `android/app/src/main/res/mipmap-xxxhdpi/ic_launcher.png`

**Upload-Pfad:**
```
Store-Präsenz → App Store-Listing → Grafische Elemente → App-Symbol
```

### 1.4 Store-Listing Texte

**Kurzbeschreibung (80 Zeichen max):**
```
KI-gestützter Mathe-Lernbegleiter für Kinder (5-9) mit Foto-Check & Übungen
```

**Vollständige Beschreibung (4000 Zeichen max):**
```
Mind Dojo ist dein intelligenter Lernbegleiter für Mathematik!

Mit Mind Dojo lernen Kinder spielerisch Mathe durch:
✓ Foto-Check: Fotografiere Hausaufgaben und erhalte sofortiges Feedback
✓ Adaptive Übungen: KI erkennt Schwachstellen und erstellt passende Aufgaben
✓ Socratic Dialog: Lernbegleiter hilft bei Fehlern mit gezielten Fragen
✓ Tier-Companion: Wächst mit jedem Erfolg und motiviert zum Weiterlernen

Datenschutz First:
• Keine Registrierung erforderlich
• Alle Daten lokal gespeichert (v1)
• COPPA-konform mit Parental Consent
• Eltern-Dashboard mit PIN-Schutz

Features:
→ Grundrechenarten (Addition, Subtraktion, Multiplikation, Division)
→ Altersgerechte Aufgaben (5-9 Jahre)
→ 3 einzigartige Themes (Tiger, Drache, Kranich)
→ Fortschrittstracking für Eltern
→ Offline-Modus (keine Cloud-Abhängigkeit)

Mind Dojo nutzt modernste KI (OpenAI Vision + Anthropic Claude) für personalisiertes Lernen, während Datenschutz und Kindersicherheit höchste Priorität haben.

Jetzt kostenlos testen! Premium-Abo für unbegrenzte Nutzung verfügbar.
```

**Upload-Pfad:**
```
Store-Präsenz → App Store-Listing → Store-Listingdetails
```

---

## 2. App Category Setup

### 2.1 Kategorie

**Hauptkategorie:**
```
Bildung
```

**Unterkategorie:**
```
Mathematik
```

**Tags (maximal 5):**
- Bildung
- Mathematik
- Kinder
- Lernen
- KI

**Upload-Pfad:**
```
Store-Präsenz → App Store-Listing → Store-Listingdetails → Kategorie
```

---

## 3. Content Rating (IARC Formular)

### 3.1 IARC Fragebogen starten

**Pfad:**
```
Richtlinien → App-Inhalte → Inhaltseinstufung → Fragebogen starten
```

### 3.2 Fragebogen-Antworten

**Frage: Enthält die App Gewalt?**
```
Nein
```

**Frage: Enthält die App sexuelle Inhalte?**
```
Nein
```

**Frage: Enthält die App vulgäre Sprache?**
```
Nein
```

**Frage: Enthält die App Drogen-, Alkohol- oder Tabakbezüge?**
```
Nein
```

**Frage: Enthält die App Glücksspiel-Simulationen?**
```
Nein
```

**Frage: Enthält die App realistische Glücksspiel-Inhalte?**
```
Nein
```

**Frage: Teilt die App den Standort mit anderen Nutzern?**
```
Nein
```

**Frage: Können Nutzer miteinander kommunizieren?**
```
Nein
```

**Frage: Können Nutzer persönliche Informationen austauschen?**
```
Nein
```

**Frage: Kann die App ohne Aufsicht verwendet werden?**
```
Ja (mit Parental Controls via PIN)
```

**Erwartete Einstufung:**
```
PEGI: 3+
USK: 0
ESRB: Everyone
```

---

## 4. Target Audience & Family Policy

### 4.1 Zielgruppe

**Pfad:**
```
Richtlinien → App-Inhalte → Zielgruppe und Inhalte → Zielgruppe
```

**Altersgruppen auswählen:**
- ☑ 5 Jahre und jünger
- ☑ 6-8 Jahre
- ☑ 9-12 Jahre (optional, da App auf 5-9 ausgelegt ist)

### 4.2 Family Policy Opt-In

**Pfad:**
```
Richtlinien → App-Inhalte → Zielgruppe und Inhalte → Designed for Families
```

**Opt-In:**
```
Ja, diese App richtet sich an Familien
```

**Familie-Kategorie:**
```
Bildung > Mathematik
```

**Charaktere/Maskottchen:**
```
Ja - Tier-Companions (Tiger, Drache, Kranich)
```

**COPPA-Konformität bestätigen:**
```
☑ Ich bestätige, dass diese App die COPPA-Richtlinien einhält
☑ Parental Consent ist implementiert (Onboarding Flow)
☑ Keine Datenerhebung von Kindern ohne elterliche Zustimmung
```

---

## 5. Privacy & Security (Data Safety Form)

### 5.1 Data Safety Formular

**Pfad:**
```
Richtlinien → App-Inhalte → Datenschutz und Sicherheit → Datensicherheit
```

### 5.2 Datenerhebung

**Sammelt oder teilt die App Nutzerdaten?**
```
Ja
```

**Welche Daten werden erfasst?**

#### Persönliche Informationen
- ☑ **Fotos (von Hausaufgaben)**
  - Zweck: App-Funktionalität (Hausaufgaben-Check)
  - Optional: Nein (Core-Feature)
  - Wird geteilt mit: OpenAI (Vision API)
  - Verschlüsselt: Ja (HTTPS)
  - Kann gelöscht werden: Ja (sofort nach Analyse)

- ☑ **Spracheingaben**
  - Zweck: App-Funktionalität (Socratic Dialog)
  - Optional: Ja (Feature kann deaktiviert werden)
  - Wird geteilt mit: Anthropic (Claude API)
  - Verschlüsselt: Ja (HTTPS)
  - Kann gelöscht werden: Ja (lokal verarbeitet)

#### App-Aktivität
- ☑ **App-Interaktionen (Übungsfortschritt)**
  - Zweck: Analytics, Personalisierung
  - Optional: Nein
  - Wird geteilt mit: Niemand (lokal gespeichert)
  - Verschlüsselt: Nein (lokal)
  - Kann gelöscht werden: Ja (Einstellungen)

#### Geräteinformationen
- ☐ Keine

### 5.3 Datenweitergabe an Dritte

**Werden Daten mit Dritten geteilt?**
```
Ja
```

**Drittanbieter:**

1. **OpenAI (Vision API)**
   - Datentyp: Fotos von Hausaufgaben
   - Zweck: Aufgabenerkennung
   - Aufbewahrung: Sofortige Löschung nach Analyse
   - Link: https://openai.com/privacy

2. **Anthropic (Claude API)**
   - Datentyp: Text aus Spracheingaben
   - Zweck: Conversational AI (Socratic Dialog)
   - Aufbewahrung: Session-basiert, keine langfristige Speicherung
   - Link: https://www.anthropic.com/privacy

### 5.4 Privacy Policy Link

**URL:**
```
https://[IHR-GITHUB-USERNAME].github.io/mind-dojo-legal/privacy-policy-de.html
```

**Hinweis:** Ersetze mit tatsächlicher GitHub Pages URL nach Task #1 Abschluss.

---

## 6. App Access

### 6.1 Zugriffsbeschränkungen

**Pfad:**
```
Richtlinien → App-Inhalte → App-Zugriff
```

**Erfordert die App Anmeldedaten?**
```
Ja (Parent PIN für Elternbereich)
```

**Beschreibung:**
```
Der Elternbereich erfordert einen 4-stelligen PIN, der beim ersten Start erstellt wird.
Kinder können die App ohne Login nutzen. Der PIN schützt sensible Einstellungen und
Fortschrittsdaten vor unbeabsichtigten Änderungen.
```

**Test-Zugangsdaten für Review-Team:**
```
Hinweis: Der PIN wird während des Onboardings erstellt.
Empfohlener Test-PIN für Reviewer: 1234
(Kann im Onboarding beliebig gesetzt werden)
```

---

## 7. Release Track Empfehlung

### 7.1 Geschlossener Alpha/Beta-Test (Empfohlen für v1)

**Pfad:**
```
Testen → Geschlossene Tests → Alpha/Beta erstellen
```

**Vorteile:**
- Sammle frühes Feedback von ausgewählten Nutzern
- Teste Payment-Flow mit echten Nutzern
- Finde Bugs vor öffentlichem Launch
- Google Play-Review ist schneller

**Test-Gruppe:**
- 10-50 Eltern aus deinem Netzwerk
- E-Mail-Adressen sammeln
- Feedback über Google Forms oder Typeform

### 7.2 Produktions-Release (Nach erfolgreichem Beta)

**Pfad:**
```
Produktion → Neue Version erstellen
```

**Stufenweise Einführung (Empfohlen):**
```
Phase 1: 10% der Nutzer (Tag 1-3)
Phase 2: 25% der Nutzer (Tag 4-7)
Phase 3: 50% der Nutzer (Tag 8-14)
Phase 4: 100% der Nutzer (Tag 15+)
```

**Vorteil:** Schnelles Rollback bei kritischen Bugs möglich.

---

## 8. App Bundle Upload Commands

### 8.1 Release-Build erstellen

```bash
# 1. Abhängigkeiten aktualisieren
flutter pub get

# 2. Code generieren (freezed, riverpod, etc.)
flutter pub run build_runner build --delete-conflicting-outputs

# 3. Release-Build erstellen (App Bundle)
flutter build appbundle --release

# Output: build/app/outputs/bundle/release/app-release.aab
```

### 8.2 Build signieren (wenn noch nicht konfiguriert)

Erstelle `android/key.properties`:
```properties
storePassword=DEIN_STORE_PASSWORD
keyPassword=DEIN_KEY_PASSWORD
keyAlias=upload
storeFile=C:/path/to/upload-keystore.jks
```

Füge zu `android/app/build.gradle` hinzu:
```gradle
def keystoreProperties = new Properties()
def keystorePropertiesFile = rootProject.file('key.properties')
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
}

android {
    signingConfigs {
        release {
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
            storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
            storePassword keystoreProperties['storePassword']
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}
```

### 8.3 AAB-Datei hochladen

**Pfad:**
```
Testen/Produktion → [Release auswählen] → App Bundles → Hochladen
```

**Drag & Drop:**
```
build/app/outputs/bundle/release/app-release.aab
```

**Version Code & Name:**
- Version Code: 1 (auto-incrementiert bei jedem Build)
- Version Name: 1.0.0 (semantic versioning)

---

## 9. Versionshinweise (Release Notes)

### 9.1 Empfohlene Release Notes (Deutsch)

```
v1.0.0 - Erste Version

🎉 Mind Dojo ist da!

Neu in dieser Version:
✓ Foto-Check für Mathematik-Hausaufgaben
✓ Adaptive Übungen mit KI-gestützter Lückenanalyse
✓ Socratic Dialog: Lernbegleiter hilft bei Fehlern
✓ Tier-Companion mit 5 Evolutions-Stufen
✓ Eltern-Dashboard mit Fortschritts-Tracking
✓ 3 einzigartige Themes (Tiger, Drache, Kranich)

Datenschutz & Sicherheit:
• COPPA-konform mit Parental Consent
• Offline-First: Alle Daten lokal gespeichert
• Eltern-PIN schützt sensible Bereiche

Feedback? Schreib uns: support@minddojo.app
```

### 9.2 Release Notes (Englisch)

```
v1.0.0 - Initial Release

🎉 Mind Dojo is here!

New in this version:
✓ Photo Check for math homework
✓ Adaptive exercises with AI-powered gap analysis
✓ Socratic Dialog: Learning companion helps with mistakes
✓ Animal companion with 5 evolution stages
✓ Parent dashboard with progress tracking
✓ 3 unique themes (Tiger, Dragon, Crane)

Privacy & Security:
• COPPA-compliant with parental consent
• Offline-first: All data stored locally
• Parent PIN protects sensitive areas

Feedback? Write to us: support@minddojo.app
```

---

## 10. Pre-Launch Checklist

Vor dem finalen Submit prüfe diese Punkte:

### App-Qualität
- [ ] App läuft fehlerfrei auf Android 7.0+ (API 24+)
- [ ] Keine Crashes beim Onboarding
- [ ] Photo Check funktioniert mit echten Hausaufgaben
- [ ] Practice Mode generiert korrekte Aufgaben
- [ ] Socratic Dialog gibt sinnvolle Antworten
- [ ] Parent PIN lässt sich setzen und funktioniert
- [ ] Subscription-Flow (IAP) ist vollständig getestet

### Richtlinien-Konformität
- [ ] COPPA Consent Dialog wird VOR API-Calls gezeigt
- [ ] Privacy Policy ist online und verlinkt
- [ ] Terms of Service sind online und verlinkt
- [ ] Data Safety Form vollständig ausgefüllt
- [ ] Content Rating (IARC) abgeschlossen
- [ ] Keine verbotenen Inhalte (Gewalt, Sex, etc.)

### Store-Listing
- [ ] Mindestens 5 Screenshots hochgeladen
- [ ] Feature Graphic (1024x500) hochgeladen
- [ ] App-Symbol (512x512) hochgeladen
- [ ] Kurzbeschreibung unter 80 Zeichen
- [ ] Vollständige Beschreibung aussagekräftig
- [ ] Release Notes in DE + EN vorhanden

### Technisch
- [ ] AAB-Datei ist signiert und hochgeladen
- [ ] Version Code = 1, Version Name = 1.0.0
- [ ] ProGuard/R8 ist konfiguriert (siehe Task #6)
- [ ] Alle Permissions sind in AndroidManifest.xml deklariert
- [ ] API Keys sind in `.env` gespeichert (nicht in Git!)

---

## 11. Support-Kontakt & Impressum

**Entwickler-Name:**
```
[Dein Name oder Firma]
```

**Support-E-Mail:**
```
support@minddojo.app
```

**Website:**
```
https://[deine-domain].de
```

**Datenschutzbeauftragter (falls erforderlich):**
```
privacy@minddojo.app
```

---

## 12. Häufige Ablehnungsgründe vermeiden

### Google Play Policy Violations

1. **Fehlende Privacy Policy**
   ❌ Problem: Link zur Privacy Policy führt ins Leere
   ✅ Lösung: GitHub Pages muss VOR Submit online sein

2. **Unvollständige Data Safety Form**
   ❌ Problem: Nicht alle genutzten Permissions deklariert
   ✅ Lösung: Camera Permission + Internet Permission explizit erwähnen

3. **Fehlende COPPA-Compliance**
   ❌ Problem: Keine Parental Consent bei Kinder-Apps
   ✅ Lösung: Consent Dialogs sind implementiert (Task #11)

4. **Unklare In-App-Käufe**
   ❌ Problem: IAP nicht transparent beschrieben
   ✅ Lösung: Paywall-Screen zeigt klare Preise + Bedingungen

5. **Fehlende Offline-Funktionalität**
   ❌ Problem: App funktioniert nicht ohne Internet
   ✅ Lösung: Offline-Modus ist möglich (lokale Datenbank)

---

## 13. Nach der Veröffentlichung

### 13.1 Monitoring (erste 7 Tage)

- **Crash-Rate:** < 1% (Play Console → Vitals)
- **ANR-Rate:** < 0.5%
- **Bewertungen:** Täglich auf 1-2 Sterne reagieren
- **Downloads:** Track Conversion-Rate (Listing → Install)

### 13.2 A/B-Testing (Optional)

**Store Listing Experiments:**
- Test verschiedene Screenshots
- Test verschiedene Feature Graphics
- Test verschiedene Beschreibungen

**Pfad:**
```
Store-Präsenz → Store-Listing-Experimente → Experiment erstellen
```

### 13.3 Update-Strategie

**Minor Updates (Bugfixes):**
```
Version: 1.0.1, 1.0.2, ...
Frequenz: Bei kritischen Bugs sofort
```

**Major Updates (neue Features):**
```
Version: 1.1.0, 1.2.0, ...
Frequenz: Alle 4-6 Wochen
Changelog: Detailliert beschreiben
```

---

## 14. Kontakt bei Problemen

**Google Play Support:**
- https://support.google.com/googleplay/android-developer/

**Community:**
- Reddit: r/androiddev
- Stack Overflow: [google-play] tag

**Häufige Fragen:**
- https://support.google.com/googleplay/android-developer/answer/9859455

---

## Nächste Schritte

Nach Abschluss dieser Anleitung:

1. ✅ Task #1: Privacy Policy & ToS auf GitHub Pages hosten
2. ✅ Task #4: Parental Consent Onboarding (bereits implementiert)
3. ✅ Task #5: Camera Permission (bereits in AndroidManifest.xml)
4. ✅ Task #6: ProGuard/R8 konfigurieren
5. ✅ Task #7: Screenshots erstellen (mind. 5)
6. ✅ Task #8: Feature Graphic erstellen
7. ⏳ Task #11: AI Feature Disclosure Dialogs (DONE)
8. 🚀 Submit zur Play Console!

Viel Erfolg beim Launch! 🎉
