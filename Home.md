Welcome to the Entfernt-Vereint wiki!
Anleitung zur Installation

Achtung: Der Laptop wird komplett neu aufgesetzt, vorhandene Daten werden gelöscht!!
Software-Download

    Download von Xubuntu 32 bit hier unter http://ftp.uni-kl.de/pub/linux/ubuntu-dvd/xubuntu/releases/18.04/release/xubuntu-18.04.4-desktop-i386.iso

Schreiben der ISO auf USB-Stick

    Unter Linux: Doppelklick auf die ISO und dann per Medienwiederherstellung auf Stick brennen
    Unter Windows oder Linux: Brennen mit https://www.balena.io/etcher

Booten vom USB-Stick

    bei den meisten Laptops nach dem einschalten F12 drücken
    Sprache Deutsch wählen
    Start der Installation (komplette Festplatte verwenden, alle vorhandenen Daten werden gelöscht).
    Den Anweisungen auf dem Bildschirm folgen.
    Während der Installation den Download von Aktualisierungen erlauben
    Nutzer & Rechnername und Passwort eingeben
    Option Autologin "Automatisch anmelden" auswählen
    Abwarten bis die Installation abgeschlossen ist,

Reboot

    Konsole Öffnen (STRG + T)
    sudo apt-get update
    sudo apt-get upgrade -y
    sudo apt-get install git python3-tk chromium-browser -y

Einstellungen Chromium

    Chromium starten und Einstellungen auswählen
    Standardbrowser → Als Standard-Browser festlegen
    Darstellung → "Titelleiste und Ränder des Systems verwenden" → Deaktivieren
    Datenschutz & Sicherheit → Website-Einstellungen
    Kamera → Nicht nachfragen
    Mikrofon → Nicht nachfragen

Installation und erste Konfiguration der App

    Konsole Öffnen (STRG + T)
    git clone https://github.com/rojoka/Entfernt-Vereint.git
    cd Entfernt-Vereint/
    python3 menu.py (dann das Programm wieder schließen)
    Nun die namen.txt editieren (nano namen.txt)
    Name der Einrichtung
    Namen der Bewohner oder Fantasienamen
    Speichern per (STRG + O) Schließen per (STRG + X)

Fernwartung (optional)

    Download https://anydesk.com/de/downloads/linux → Debian / Ubuntu / Mint (32 Bit)
    DEB-Paket anklicken
    Installieren (sudo passwort eingeben)

Autostart

    Konsole öffnen
    cp ./Entfernt-Vereint/start_jitsi.sh ./
    chmod +x start_jitsi.sh

    sudo cat <<EOF >> /etc/xdg/autostart/jitsiStart.desktop
    [Desktop Entry]
    Type=Application
    Name=JitsiStart
    Comment=Start for Jitsi
    Exec=/home/dingfabrik/start_jitsi.sh
    Terminal=FALSE
    EOF

    [Desktop Entry]
    Type=Application
    Name=JitsiStart
    Comment=Start for Jitsi
    Exec=/home/dingfabrik/start_jitsi.sh
    Terminal=FALSE

Keyring deaktivieren

    Konsole öffnen
    rm .local/share/keyring/*
    Chromium starten und wieder schliessen
    Man wird nach einem Passwort für keyring gefragt, diese Abfrage mit Enter bestätigen (ohne Eingabe eines Passworts)
    Chromium schliessen
