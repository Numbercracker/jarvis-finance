# Jarvis Finance

Öffentliche, statische Projektinformation. Der Python-Client, Schlüssel und Finanzdaten gehören außerhalb dieses Repositorys. Die Funktionsübersicht beschreibt Planungen. Die öffentliche Kontaktadresse in beiden Rechtstexten gemeinsam aktualisieren. Die Texte sind Entwürfe ohne rechtliche Prüfung.

## Aktualisieren

1. Im lokalen Repository mit `git switch main` und `git pull --ff-only` beginnen, sobald der Remote eingerichtet ist. HTML direkt in UTF-8 bearbeiten. Navigation und Footer auf allen vier Seiten abgleichen, bei inhaltlichen Änderungen das Datum aktualisieren. Gemeinsame Gestaltung in assets/style.css ändern.
2. index.html lokal in Edge öffnen. Alle Navigations- und Fußzeilenlinks sowie externe Datenschutzhinweise prüfen. Im Gerätemodus (F12, Strg+Umschalt+M) 320, 390 und 1440 Pixel testen. callback.html nur mit synthetischen Testparametern testen. Nach dem Laden sollen Suchteil und Fragment verschwinden. HTML und CSS vor Freigabe lokal validieren.
3. `git status --short` prüfen. Nur einzeln geprüfte Dateien mit `git add -- DATEINAME` aufnehmen. Vor **jedem** Commit `git diff --cached --check`, `git diff --cached --name-only` und `git diff --cached` prüfen. Keine privaten Adressen in Commit-Metadaten verwenden. Bei Schlüsseln, Bankdaten, Zugangsdaten, Sitzungsdaten oder echten Rücksprunglinks abbrechen und betroffene Dateien aus dem Index nehmen. Auch ignorierte Dateien niemals erzwingen.
4. `git commit -m "Update project information"` und `git push origin main`. Für die Ersteinrichtung ein leeres öffentliches Repository jarvis-finance im bestätigten Konto anlegen, origin verbinden und zuerst mit `git push -u origin main` übertragen.
5. Unter Settings → Pages → Build and deployment → Source die Option Deploy from a branch wählen. Branch main und Ordner / (root) speichern. Enforce HTTPS aktivieren. Unter Actions den Lauf pages build and deployment prüfen. Alle nicht ausgeschlossenen Dateien im Hauptverzeichnis können öffentlich werden. Der gesamte Git-Verlauf ist öffentlich.
6. Über Settings → Pages → Visit site die tatsächliche Basisadresse ermitteln. Die Startseite und die relativen Pfade privacy.html, terms.html und callback.html im privaten Browserfenster auf HTTPS, Status 200, Inhalt und Links prüfen. Bei Fehlern Actions-Protokoll kontrollieren. Für eine Rücknahme den betreffenden Commit mit `git revert --no-commit HASH` rückgängig machen, erneut prüfen und wie oben veröffentlichen.

## Enable Banking

Im [Control Panel](https://enablebanking.com/docs/api/control-panel/) nur nach gesonderter Freigabe konfigurieren.

- Name Jarvis Finance, Umgebung Production. Für eigene verknüpfte Konten Restricted Mode für interne Tests. Dauerhafte private Nutzung, Gebühren und Verfügbarkeit des konkreten österreichischen Instituts vorher mit dem Anbieter klären.
- Beschreibung für den Einwilligungsdialog auf Englisch verwenden. „Personal, non-commercial financial management for the developer’s own accounts. Read-only balance monitoring, transaction analysis and budgeting. No payments or third-party access.“
- Nur Kontoinformationen (AIS) verwenden. Keine Zahlungsdienste. Öffentlichen Schlüssel hinterlegen oder das angebotene Schlüsselpaar im Browser erzeugen. Privaten Schlüssel ausschließlich geschützt außerhalb des Git-Verzeichnisses aufbewahren.
- Bestätigte Data Protection Email sowie live geprüfte HTTPS-Adressen von privacy.html und terms.html eintragen. Rücksprungadresse separat zulassen.

### Autorisierungsrückkehr

callback.html ist nur eine Demo. Bei einer echten Weiterleitung erhielte GitHub die Query bereits vor Ausführung des Skripts. Die Seite validiert keinen state und erstellt keine Sitzung.

Für den lokalen Python-Client zuerst im Sandbox-Modus prüfen, ob der Anbieter eine Loopback-Adresse wie `https://localhost:8765/callback` akzeptiert. Diese Adresse ist ein unbestätigter Testkandidat. Voraussetzung ist ein vom Browser akzeptiertes TLS-Zertifikat für localhost. Bei Zertifikatswarnungen abbrechen. Production-Freigabe separat klären. Bei Ablehnung keine echten Codes über Pages leiten. Stattdessen einen vom Anbieter akzeptierten privaten HTTPS-Endpunkt mit vertrauenswürdigem Zertifikat verwenden.

Browser und Listener auf demselben Gerät betreiben. Listener nur am Loopback-Interface starten, Host und Pfad prüfen, Zugriffsprotokolle deaktivieren. Exakt registrierte redirect_url und zufälligen einmaligen state bei POST /auth senden. Bei Fehler, Timeout oder abweichendem state abbrechen. Code einmalig im lokalen Client über POST /sessions einlösen. Ohne Query auf eine neutrale lokale Seite umleiten, Cache deaktivieren und Listener beenden. Erst nach geprüfter API-Antwort einen Erfolg melden.

[API-Referenz](https://enablebanking.com/docs/api/reference/) · [FAQ und Preise](https://enablebanking.com/docs/faq/) · [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
