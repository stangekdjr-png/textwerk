TextWerk Version 1.3

Änderungen:
- Export über die iOS-Teilen-Funktion. Im Teilen-Menü „In Dateien sichern“ wählen und als Ziel iPhone > TextWerk > 02_ Textdateien auswählen.
- Import erkennt eine bereits vorhandene lokale TextWerk-Datei gleichen Namens und verknüpft sie zur Aktualisierung.
- Beim Speichern eines neuen Entwurfs wird bei gleichem Namen gefragt, ob die lokale TextWerk-Datei aktualisiert werden soll.
- Zeilenumbrüche, Tabulatoren und horizontales Scrollen bleiben wie in Version 1.2 erhalten.

Installation auf GitHub Pages:
1. Im Repository stangekdjr-png/textwerk die Datei index.html öffnen.
2. Durch diese index.html aus dem Paket ersetzen und committen.
3. manifest.webmanifest und sw.js aus dem bestehenden Repository unverändert lassen.
4. Auf dem iPhone TextWerk neu laden. Falls die alte Version erscheint: Safari/PWA vollständig schließen und erneut öffnen; ggf. Service-Worker-Cache löschen oder Versionsnummer des Caches erhöhen.

Wichtige iOS-Einschränkung:
Die Web-App kann keinen Ordner in „Dateien“ dauerhaft als stilles Schreibziel festlegen und keine externe Datei ohne erneute Auswahl überschreiben. Beim Export muss daher „In Dateien sichern“ gewählt und der Zielordner bestätigt werden. Der Duplikatschutz gilt für die lokale TextWerk-Dokumentliste; Dateien, die ausschließlich in Apples Dateien-App liegen, kann die Web-App nicht automatisch abgleichen.
