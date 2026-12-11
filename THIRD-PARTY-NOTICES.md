# Hinweise zu Komponenten Dritter

FirstShot ist proprietäre Software (siehe [LICENSE](LICENSE)). Die folgenden mitgelieferten
Komponenten Dritter unterliegen ihren eigenen Lizenzen; die Lizenzbedingungen gelten jeweils
nur für die betreffende Komponente.

Bei der Weitergabe von Programmpaketen (Build-/Publish-Ausgaben) sind diese Datei und die
vollständigen Lizenztexte beizulegen. Die Texte der Apache License 2.0 und der
PostgreSQL License stehen unter den angegebenen Links. Der Text der MIT License steht am Ende
dieser Datei.

## Laufzeitkomponenten (werden mit der Anwendung ausgeliefert)

| Komponente | Version | Lizenz | Copyright |
|---|---|---|---|
| .NET Runtime, ASP.NET Core, Entity Framework Core, System.IO.Ports, System.Security.Cryptography.Pkcs | 10.0 | MIT | © .NET Foundation and Contributors / Microsoft Corporation |
| Microsoft.AspNetCore.Authentication.JwtBearer | 10.0.13 | MIT | © .NET Foundation and Contributors |
| Microsoft.Extensions.Hosting.WindowsServices (inkl. Microsoft.Extensions.Logging.EventLog, System.ServiceProcess.ServiceController, System.Diagnostics.EventLog) | 10.0.13 | MIT | © .NET Foundation and Contributors |
| ASP.NET Core SignalR JavaScript-Client (`wwwroot/js/lib/signalr.min.js`, `wwwroot-ta/js/lib/signalr.min.js`) | — | MIT | © .NET Foundation and Contributors |
| Npgsql, Npgsql.EntityFrameworkCore.PostgreSQL | 9.0 / 10.0.3 | [PostgreSQL License](https://www.npgsql.org/license.html) | © The Npgsql Development Team |
| BCrypt.Net-Next | 4.2.0 | MIT | © 2006–2021 Chris McKee, Ryan D. Emerle, Damien Miller |
| PDFsharp | 6.2.4 | MIT | © empira Software GmbH |
| LettuceEncrypt | 1.3.3 | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) | © Nate McMaster |
| OpenCvSharp4 (inkl. `runtime.win`, `official.runtime.linux-x64`) | 4.13.0.20260627 | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) | © 2008–2026 shimat |
| OpenCV (native Bibliotheken in den OpenCvSharp-Runtime-Paketen) | 4.13 | [Apache License 2.0](https://github.com/opencv/opencv/blob/4.x/LICENSE) | © OpenCV-Team und Mitwirkende; enthält Bibliotheken Dritter (u. a. libjpeg-turbo, libpng, libtiff, libwebp, zlib) mit eigenen Lizenzen, siehe OpenCV-Lizenzverzeichnis |
| qrcode-generator (`wwwroot/js/lib/qrcode.min.js`, `wwwroot-ta/js/lib/qrcode.min.js`) | — | MIT | © 2009 Kazuhiko Arase |

## Installer (FirstShot-Setup.exe)

Der Windows-Installer enthält zusätzlich zu den Laufzeitkomponenten oben:

| Komponente | Version | Lizenz | Copyright |
|---|---|---|---|
| PostgreSQL (Windows-x64-Binärdateien von EDB, `postgresql-18.6-5-windows-x64-binaries.zip`; installiert nach `pgsql\`) | 18.6 | [PostgreSQL License](https://www.postgresql.org/about/licence/) (Text: `pgsql\server_license.txt`) | © 1996–2025 The PostgreSQL Global Development Group, © 1994 The Regents of the University of California |
| Bibliotheken der PostgreSQL-Binärdateien: OpenSSL, ICU, libxml2, libxslt, zlib, LZ4, Zstandard, libcurl, libwinpthread, GNU libiconv, GNU gettext (libintl) | wie von EDB geliefert | u. a. Apache License 2.0, Unicode License, MIT, zlib, BSD; libiconv und libintl: GNU LGPL 2.1 (Texte: `pgsql\commandlinetools_3rd_party_licenses.txt`) | jeweilige Rechteinhaber |
| Microsoft Visual C++ 2015–2022 Redistributable (x64), `vc_redist.x64.exe` — unverändert mitgeliefert, nur bei fehlender oder älterer Laufzeit still installiert; bleibt bei der Deinstallation von FirstShot erhalten | 14.44.35211 | Microsoft Software License Terms (Lizenzbedingungen von Visual Studio, verteilbarer Code); Lizenztext im Installationsprogramm | © Microsoft Corporation |
| Windows Forms, System.ServiceProcess.ServiceController (.NET) | 10.0 | MIT | © .NET Foundation and Contributors |
| Npgsql | 10.0.3 | [PostgreSQL License](https://www.npgsql.org/license.html) | © The Npgsql Development Team |

Die LGPL-Bibliotheken (libiconv, libintl) werden unverändert als eigenständige DLLs mitgeliefert und
können ausgetauscht werden. Den Quellcode gibt es bei den Projekten (https://www.gnu.org/software/libiconv/,
https://www.gnu.org/software/gettext/); auf Anfrage stellt der Rechteinhaber den Quellcode der
ausgelieferten Versionen bereit (Kontakt siehe [LICENSE](LICENSE)).

## Nur für Entwicklung und Tests (werden nicht ausgeliefert)

| Komponente | Lizenz |
|---|---|
| xUnit, xunit.runner.visualstudio | Apache License 2.0 |
| FluentAssertions 7.x | Apache License 2.0 (ab Version 8 kommerziell; nicht über 7.x hinaus aktualisieren) |
| Moq | BSD-3-Clause |
| Microsoft.NET.Test.Sdk, Microsoft.AspNetCore.Mvc.Testing, Microsoft.EntityFrameworkCore.InMemory, Microsoft.EntityFrameworkCore.Design | MIT |

## Marken

DISAG, SIUS, Meyton, Megalink, RIKA, Häring, Knestel/SAM und weitere genannte Produktnamen
sind Marken ihrer jeweiligen Inhaber. FirstShot steht in keiner Verbindung zu diesen
Herstellern. Die Protokollimplementierungen dienen der Interoperabilität.

## MIT License (Text)

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
