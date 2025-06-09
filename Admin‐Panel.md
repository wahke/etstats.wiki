
# ⚙️ Admin-Panel

Das Admin-Panel ermöglicht die Verwaltung der Serververbindung, Spielerstatistiken und Systemfunktionen innerhalb von **ETStats Web**.

---

## 🛠️ Funktionen

| Bereich               | Beschreibung |
|------------------------|-------------|
| **Server-Einstellungen** | Ändere Server-IP und Port (für `live.php`) |
| **Logdateien hochladen** | Lade `.log`-Dateien hoch und lasse sie automatisch verarbeiten |
| **Admin-Zugriff**        | Zugriff nur für berechtigte Nutzer (später Login-System) |

---

## 🔐 Aufruf

Du findest das Admin-Panel unter:

```
/pages/admin.php
```

Die Seite ist im Standardzustand **nicht geschützt** – es wird empfohlen, nach der Installation eine Authentifizierung zu ergänzen.

---

## 🔧 Serverdaten ändern

1. Öffne `/pages/admin.php`
2. Gib die **IP-Adresse** deines ET-Servers ein (z. B. `127.0.0.1`)
3. Gib den **Port** ein (Standard: `27960`)
4. Klicke auf **„Speichern“**

✅ Diese Werte werden in der Datenbank (`settings`) gespeichert und von `live.php` genutzt.

---

## 📤 Logdateien hochladen

1. Gehe zu `/uploads/upload.php`
2. Wähle eine `.log`-Datei von deinem Server (z. B. `etconsole.log`)
3. Lade sie hoch – sie wird automatisch geparst

### Unterstützte Logevents:

- `Kill:` (z. B. `PlayerA killed PlayerB by MOD_MP40`)
- [weitere folgen mit Updates]

---

## 🔐 Adminkonto

Beim Setup wird automatisch ein Admin-Benutzer in der Tabelle `admins` angelegt.  
Zukünftige Versionen werden Login und Rechtevergabe unterstützen.

---

## 🧼 Sicherheitshinweise

- **Lösche `setup.php` nach dem Setup!**
- **Schütze `admin.php` mit Login** oder `.htaccess`, z. B.:
  ```apacheconf
  AuthType Basic
  AuthName "Admin Bereich"
  AuthUserFile /pfad/zur/.htpasswd
  Require valid-user
  ```

---

## 🔁 Weitere Tools (geplant)

- Admin-Seite zum Spieler bearbeiten/löschen
- Statistik-Reset
- Log-Import per Cronjob oder FTP

---

📖 Zurück zur [Installation](Installation.md)
