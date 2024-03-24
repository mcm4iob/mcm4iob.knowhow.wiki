Diese Anleitung beschreibt wie man (z.B. zu Testzwecken) einen fremden PR in einen eigenen Branch in den lokalen Git-Clone mergen kann.

## Voraussetzung:

- Auf Github existiert ein Repository in dem ein noch nicht gemergter PR existiert. Dieser soll zunächst nur im lokalen Git-Clone gemerged werden um ihn z.B, zu testen.
- Github Desktop ist installiert

## Ablauf:

- Auf Githaub den PR öffnen und im unteren Bereich auf "open this in Github Desktop" klicken

![image](https://github.com/mcm4iob/mcm4iob.knowhow/assets/28575778/fb66e4d5-b364-4b2c-a0c5-b8e1d5ccc27e)

- Bei Bedarf das Öffnen durch Github Desktop erlauben:

![image](https://github.com/mcm4iob/mcm4iob.knowhow/assets/28575778/9695d275-c69e-4401-b03d-df774c32f6cc)

- Anschließend öffnet sich auf dem System Github Desktop 

  Dabei wird ein neuer Branch angelegt dessen Name sich vom PR ableitet - im Baispiel oben ist dies PR/157. Dieser Branch kann anschließend ganz Normal verwendet werden. Z.B. kann der Stand dieses Branches mittels "Fetch" auf das lokale System geladen und getestet werden.

![image](https://github.com/mcm4iob/mcm4iob.knowhow/assets/28575778/e7a59ddf-6fd9-4269-8983-c00a1a2fa417)

- Soll der PR ein einen anderen Branch (lokal am Entwicklungssystem) gemerged werden so ist dies wie folgt möglich:

  - Zuerst das Branch Menu öffnen und den Zielbranch auswählen

![image](https://github.com/mcm4iob/mcm4iob.knowhow/assets/28575778/39cfdd0b-3b30-4c89-995a-e1d19e19fe2e)

  - Und anschließend am unteren Rand  "Choose a branch to merge into ..." wählen

![image](https://github.com/mcm4iob/mcm4iob.knowhow/assets/28575778/899c3115-708b-4045-b2ba-63f4da89d0a6)

  - Im sich öffnenden Popup den Branch des PRs wählen und committen

![image](https://github.com/mcm4iob/mcm4iob.knowhow/assets/28575778/ed67af0c-8670-42c0-9403-02db232b7b3a)


Abschließend sollte jedefall mittels "Fetch" die lokale Kopie ("clone") der Dateien synchronisiert werden.

