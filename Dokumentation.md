# TabMenu
Das jQuery Tab-Menü für moziloCMS

## Funktionalität
Das TabMenu Plugin erstellt aus den Unterkategorien der aktuellen Kategorie und deren Inhaltseiten ein navigierbares Tab-Menü, ohne Neuladen der Seite.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das TabMenu Plugin notwendig:
- moziloCMS ab Version 2.0
- Aktiviertes Javascript im Browser

## Download
[TabMenu-master.zip](https://github.com/devmount-mozilo/TabMenu/archive/master.zip) [~30 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte TabMenu Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner TabMenu in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte TabMenu Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {TabMenu} 

Gibt das Tab-Menü aus.

## Administratoreinstellungen
Für dieses Plugin sind keine Administratoreinstellungen verfügbar.

## Beispiel

    {TabMenu}

Ausgabe:

![tabmenu](https://cloud.githubusercontent.com/assets/5441654/24479716/de328d1a-14e0-11e7-906e-2afbc892476a.gif)

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Quellen
https://jqueryui.com/tabs/#vertical

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>