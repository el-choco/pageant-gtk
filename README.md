# Pageant GTK

[English](#english) · [Deutsch](#deutsch)

## English

Pageant GTK is a small desktop interface for PuTTY’s Pageant SSH agent on Debian. It lets you load PuTTY private keys (`.ppk`), inspect their comments and SHA-256 fingerprints, and unload individual keys. It runs in the GNOME system tray and can launch PuTTY with the agent it manages.

### Installation

Download `pageant-gtk_0.2.0_all.deb` from the **Releases** section. Open a terminal in the download directory and run:

```bash
sudo apt install ./pageant-gtk_0.2.0_all.deb
```

The package targets Debian 13 with GNOME. APT installs the required PuTTY, Python and GTK packages. The tray icon needs an active AppIndicator or StatusNotifierItem host. If your GNOME session does not already have one, install `gnome-shell-extension-appindicator` and enable it in **Extensions**. Sign out and back in if the extension does not appear immediately.

### Usage

1. Open **Pageant für GNOME** from the application menu, or run `pageant-gtk`.
2. Click **Schlüssel hinzufügen** (Add key) and select a `.ppk` file. Pageant prompts for the passphrase if the key is protected.
3. Click **PuTTY öffnen** (Open PuTTY) and open your saved SSH session. PuTTY inherits the socket for this Pageant instance.
4. To unload a key, select it and click **Schlüssel entladen** (Unload key). This removes it from the agent’s memory and leaves the file on disk.

With tray support active, the window’s **X** button hides it and keeps the keys available. The minimize button leaves the window in the taskbar. From the tray menu, **Schlüssel anzeigen** restores the window, **PuTTY öffnen** starts PuTTY, and **Pageant beenden** stops the agent and unloads its keys. Without tray support, **X** exits the application. Version 0.2.0 starts with an empty agent and has no built-in autostart.

### Using the agent with other SSH clients

OpenSSH and other compatible clients can use this agent when launched with its socket in `SSH_AUTH_SOCK`. The socket is created on each start. Pageant GTK supplies it automatically when you use **PuTTY öffnen**. This setup leaves your existing session-wide SSH agent configuration in place.

### Uninstall

```bash
sudo apt remove pageant-gtk
```

Pageant GTK is an independent front end for PuTTY Pageant. When reporting an issue, include your Debian version, desktop environment and Pageant GTK version. Keep private keys and passphrases out of the report.

## Deutsch

Pageant GTK ist eine kleine grafische Oberfläche für den PuTTY-SSH-Agenten Pageant unter Debian. Du kannst private PuTTY-Schlüssel (`.ppk`) laden, ihre Kommentare und SHA-256-Fingerabdrücke ansehen und einzelne Schlüssel entladen. Die App läuft im GNOME-Infobereich und kann PuTTY mit dem von ihr verwalteten Agenten starten.

### Installation

Lade `pageant-gtk_0.2.0_all.deb` im Bereich **Releases** herunter. Öffne ein Terminal im Downloadordner und führe aus:

```bash
sudo apt install ./pageant-gtk_0.2.0_all.deb
```

Das Paket ist für Debian 13 mit GNOME gedacht. APT installiert die benötigten PuTTY-, Python- und GTK-Pakete. Das Tray-Symbol braucht eine aktive AppIndicator- oder StatusNotifierItem-Unterstützung. Falls deine GNOME-Sitzung diese noch nicht hat, installiere `gnome-shell-extension-appindicator` und aktiviere die Erweiterung in **Erweiterungen**. Wenn sie dort noch nicht erscheint, melde dich einmal ab und wieder an.

### Benutzung

1. Öffne **Pageant für GNOME** im Anwendungsmenü oder starte es mit `pageant-gtk`.
2. Klicke auf **Schlüssel hinzufügen** und wähle eine `.ppk`-Datei. Bei einem geschützten Schlüssel fragt Pageant nach der Passphrase.
3. Klicke auf **PuTTY öffnen** und öffne deine gespeicherte SSH-Sitzung. PuTTY erhält den Socket dieser Pageant-Instanz.
4. Zum Entladen wählst du einen Schlüssel aus und klickst auf **Schlüssel entladen**. Dadurch wird er aus dem Agenten entfernt. Die Datei bleibt auf der Festplatte.

Mit aktivem Tray blendet **X** das Fenster aus und die Schlüssel bleiben verfügbar. Die Minus-Taste minimiert das Fenster in die Taskleiste. Im Tray-Menü holt **Schlüssel anzeigen** das Fenster zurück, **PuTTY öffnen** startet PuTTY, und **Pageant beenden** beendet den Agenten und entlädt die Schlüssel. Ohne Tray-Unterstützung beendet **X** die App. Version 0.2.0 startet mit leerem Agenten und hat keinen eingebauten Autostart.

### Agent mit anderen SSH-Clients verwenden

OpenSSH und andere kompatible Clients können den Agenten verwenden, wenn sie mit seinem Socket in `SSH_AUTH_SOCK` gestartet werden. Der Socket wird bei jedem Start neu angelegt. Über **PuTTY öffnen** wird er automatisch übergeben. Die Agent-Konfiguration deiner GNOME-Sitzung bleibt dabei erhalten.

### Deinstallation

```bash
sudo apt remove pageant-gtk
```

Pageant GTK ist eine eigenständige Oberfläche für PuTTY Pageant. Gib bei einer Fehlermeldung deine Debian-Version, die Desktop-Umgebung und die Pageant-GTK-Version an. Private Schlüssel und Passphrasen gehören nicht in den Fehlerbericht.
