# FirstShot – Download

FirstShot ist die Software für Schützenvereine:
- Wettkämpfe planen, durchführen und auswerten, Schritt für Schritt geführt
- Ergebnisse von elektronischen Ständen oder vom Auswerteplatz
- Live-Anzeige für Beamer und Smartphones
- Online-Anmeldung und Kasse
- Rundenwettkämpfe
- Vereinsverwaltung und Schießbuch

FirstShot läuft auf einem Vereins-PC im eigenen Netz und braucht kein Internet.

## Herunterladen

**[⬇ FirstShot-Setup.exe – neueste Version](https://github.com/irgsmirx/FirstShot-Download/releases/latest/download/FirstShot-Setup.exe)**

Alle Versionen mit ihren Änderungen finden Sie unter [Releases](https://github.com/irgsmirx/FirstShot-Download/releases).

## Voraussetzungen

- Windows 10 oder 11 (64 Bit)
- ein Benutzerkonto mit Administratorrechten
- etwa 400 MB freier Speicherplatz

Die `FirstShot-Setup.exe` enthält alles, auch die Datenbank. Für die Installation brauchen Sie keine Internetverbindung.

## Installieren

1. Doppelklicken Sie auf `FirstShot-Setup.exe` und bestätigen Sie die Frage nach Administratorrechten mit „Ja“.
2. Meldet Windows „Der Computer wurde durch Windows geschützt“, klicken Sie auf „Weitere Informationen“ → „Trotzdem ausführen“.
   Tun Sie das nur bei einer Datei von dieser Seite.
3. Folgen Sie dem Assistenten. Die Vorschläge passen für die meisten Vereine.
4. Öffnen Sie FirstShot über das Startmenü („FirstShot öffnen“). Das Handbuch finden Sie in FirstShot unter „❓ Hilfe“.

**Update:** Führen Sie einfach die neue `FirstShot-Setup.exe` aus, ohne vorher zu deinstallieren. Daten und Einstellungen bleiben
erhalten; die Datenbank wird vorher automatisch gesichert.

## Datei prüfen (optional)

Zu jeder Version gehört die Datei `FirstShot-Setup.exe.sha256`. So vergleichen Sie die Prüfsumme in PowerShell:

```powershell
(Get-FileHash .\FirstShot-Setup.exe -Algorithm SHA256).Hash
```

Der angezeigte Wert muss mit dem in `FirstShot-Setup.exe.sha256` übereinstimmen (Groß- und Kleinschreibung spielt keine Rolle).

## Testversion und Lizenz

- **Ohne Lizenzschlüssel** dürfen Sie FirstShot als Testversion nutzen, mit allen Funktionen. Ausdrucke, Anzeigetafel und
  öffentliche Seiten tragen dann den Hinweis „Testversion“.
- **Mit Lizenzschlüssel** steht dort „Lizenziert für“ und Ihr Vereinsname.
- Eine Lizenz ist dauerhaft nutzbar und enthält Updates für den im Lizenzschlüssel genannten Zeitraum.
- Den Schlüssel tragen Sie in FirstShot unter **Einstellungen → 📜 Lizenz** ein. Die Prüfung läuft auf Ihrem PC, ohne Internet.

Anfragen zu Lizenzen und Nutzungsrechten richten Sie bitte an die Adresse in der [LICENSE](LICENSE).

## Für Spiegelserver und Programme

Die Daten der neuesten Version (Version, Datum, Download-Link, Prüfsumme) stehen hier:
<https://github.com/irgsmirx/FirstShot-Download/releases/latest/download/latest.json>

## Rechtliches

FirstShot ist proprietäre Software. Es gelten die Nutzungsbedingungen in der [LICENSE](LICENSE); sie werden auch mitinstalliert.
Hinweise zu den enthaltenen Open-Source-Komponenten finden Sie in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
Dieses Repository enthält nur die Downloads, keinen Quellcode.
