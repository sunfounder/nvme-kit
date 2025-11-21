.. note::

    Hallo und willkommen in der SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts Community auf Facebook! Tauche gemeinsam mit anderen Technikbegeisterten noch tiefer in die Welt von Raspberry Pi, Arduino und ESP32 ein.

    **Warum beitreten?**

    - **Expertenunterstützung**: Löse Probleme nach dem Kauf sowie technische Herausforderungen mit Unterstützung unserer Community und unseres Teams.
    - **Lernen & Teilen**: Tausche Tipps und Anleitungen aus, um deine Fähigkeiten gezielt zu erweitern.
    - **Exklusive Vorschauen**: Erhalte frühzeitigen Zugriff auf neue Produktankündigungen und exklusive Einblicke.
    - **Spezielle Rabatte**: Profitiere von exklusiven Rabatten auf unsere neuesten Produkte.
    - **Festliche Aktionen und Gewinnspiele**: Nimm an saisonalen Aktionen und spannenden Gewinnspielen teil.

    👉 Bereit, gemeinsam mit uns Neues zu entdecken und kreativ zu werden? Klicke auf [|link_sf_facebook|] und tritt noch heute bei!


Setting Up OpenMediaVault
=====================================

.. warning::

   OpenMediaVault **does not** support installation on the Raspberry Pi OS desktop.

   Bitte stelle sicher, dass du das richtige Betriebssystem installiert und das Netzwerk korrekt konfiguriert hast.  
   Das Vorgehen entspricht :ref:`install_os_sd_rpi`, jedoch musst du bei der Image-Auswahl **Raspberry Pi OS Lite** aus Raspberry Pi OS (other) auswählen.

   .. image:: img/omv/omv-install-1.png

OpenMediaVault (kurz OMV) ist ein Open-Source-Netzwerkspeichersystem (NAS) auf Basis von Debian Linux.  
Es wurde für Privatanwender und kleine Büros entwickelt und vereinfacht die Speicherverwaltung, während es vielseitige Netzwerkdienste bereitstellt.

Bitte folge diesen Schritten, um OpenMediaVault auf deinem Raspberry Pi zu installieren:

1. Connect to Your Raspberry Pi Using SSH
---------------------------------------------------------------

   Gib folgenden Befehl im Terminal ein:

   .. code-block:: bash

      ssh pi@raspberrypi.local

   Wenn du Windows nutzt, verwende PuTTY oder einen anderen SSH-Client, um dich mit deinem Raspberry Pi zu verbinden.

2. Install OpenMediaVault
----------------------------

   Gib im Terminal folgende Befehle ein:

   .. code-block:: bash

      wget https://github.com/OpenMediaVault-Plugin-Developers/installScript/raw/master/install  
      chmod +x install  
      sudo ./install -n

   Dadurch wird das Installationsskript für OpenMediaVault heruntergeladen und ausgeführt.  
   Starte deinen Raspberry Pi nicht neu, nachdem die Installation abgeschlossen ist.

3. Access OpenMediaVault
-----------------------------

   Gib folgende Adresse in deinem Browser ein, um OpenMediaVault aufzurufen:

   .. code-block:: bash

      http://raspberrypi.local

   .. note:: Wenn die oben genannte Adresse nicht reagiert, versuche stattdessen die IP-Adresse, z. B. http://192.168.1.100.

   Du wirst zur Login-Seite weitergeleitet. Melde dich mit dem Standardbenutzer und Passwort an:  
   Benutzername: ``admin``  
   Passwort: ``openmediavault``

   .. image:: img/omv/omv-login.png

   Nach der Anmeldung erscheint die Hauptoberfläche von OpenMediaVault.

   .. image:: img/omv/omv-main.png

   Jetzt hast du OpenMediaVault erfolgreich installiert und kannst mit der Konfiguration deiner Speicherlösung beginnen.



4. Set Up RAID (Optional)
---------------------------------------

   NVMe-RAID kombiniert mehrere NVMe-SSDs mittels RAID-Technologie, um die hohe Geschwindigkeit des NVMe-Protokolls optimal zu nutzen und Redundanz bzw. Leistungssteigerungen zu erzielen. Gängige Modi sind RAID 0, 1, 5, 10 usw. Bei zwei NVMe-SSDs werden meist RAID 0 und RAID 1 verwendet.

   * RAID 0 teilt Daten in Streifen auf und verteilt diese auf mehrere Laufwerke, um maximale Lese-/Schreibgeschwindigkeit zu erreichen. Es bietet **keine** Redundanz — fällt eine SSD aus, sind alle Daten verloren.

   * RAID 1 spiegelt Daten zwischen mehreren Laufwerken und bietet dadurch Redundanz. Die Leistung orientiert sich an der Geschwindigkeit einer einzelnen SSD. Fällt eine SSD aus, bleibt die Kopie erhalten.

   .. note:: Für RAID 0 oder RAID 1 müssen mindestens **2 Laufwerke** eingebunden sein. Bei RAID 0 entspricht die RAID-Kapazität der Summe aller Laufwerke. Bei RAID 1 entspricht sie der Kapazität der **kleinsten** SSD.

   1. Öffne im Menü ``System`` den Punkt ``Plugins``, suche nach ``openmediavault-md`` und installiere das Plugin.

   .. image:: img/omv/omv-raid-1.png

   2. Öffne im Menü ``Storage`` den Punkt ``Disks`` und lösche beide SSDs.

   .. image:: img/omv/omv-raid-2.png

   3. Beachte: Dieser Vorgang löscht **alle Daten** auf den SSDs. Sichere deine wichtigen Daten vorher.

   .. image:: img/omv/omv-raid-3.png

   4. Als Löschmodus reicht ``QUICK`` aus.

   .. image:: img/omv/omv-raid-4.png

   5. Öffne den Reiter ``Multiple Device`` und klicke auf ``Create``.

   .. image:: img/omv/omv-raid-5.png

   6. Wähle im Feld *Level* entweder Stripe (RAID 0) oder Mirror (RAID 1).  
      Wähle dann die zuvor gelöschten Laufwerke aus.  
      Klicke auf ``Save`` und warte auf den Abschluss der RAID-Einrichtung.

   .. image:: img/omv/omv-raid-6.png

   .. note:: Falls ein Fehler (500 – Internal Server Error) erscheint, starte das OMV-System neu.

   7. Bestätige die Änderungen mit dem ``Apply``-Button.

   .. image:: img/omv/omv-raid-7.png

   8. Warte, bis der RAID-Status ``100%`` erreicht hat.

   .. image:: img/omv/omv-raid-8.png


5. Configure Storage
-----------------------

   Öffne links im Menü den Punkt ``Storage`` und dann den Reiter ``Disks``. Du siehst nun alle Laufwerke deines Raspberry Pi. Stelle sicher, dass deine NVMe-SSD über das NVMe PIP erkannt wird.

   .. image:: img/omv/omv-disk.png

   1. Öffne ``File System`` und erstelle anschließend ein neues Dateisystem. Wähle ``ext4`` als Typ.

   .. image:: img/omv/omv-mount.png

   2. Wähle das Gerät aus und speichere.

   .. note:: Wenn du RAID eingerichtet hast, erscheint auch das RAID-Gerät in der Liste.

   .. image:: img/omv/omv-mount-2.png

   3. Ein Fortschrittsfenster zeigt die Erstellung des Dateisystems an.

   .. image:: img/omv/omv-mount-3.png

   4. Wähle danach das neu erstellte Dateisystem im Reiter ``Mount`` und mounte es.

   .. image:: img/omv/omv-mount-4.png

   .. note:: Mit zwei Laufwerken kannst du den Vorgang für das zweite Laufwerk wiederholen.

   5. Klicke auf Apply — danach erscheint dein Laufwerk im Dateisystem.

   .. image:: img/omv/omv-mount-5.png

   An diesem Punkt haben Sie OpenMediaVault erfolgreich konfiguriert und Ihre Festplatten eingebunden. Sie können nun OpenMediaVault zur Verwaltung Ihres Speichers nutzen.


6. Create a Shared Folder
---------------------------------------

   1. Öffne ``Storage`` → ``Shared Folders`` und klicke auf ``Create``.

   .. image:: img/omv/omv-share-1.png

   2. Geben Sie auf der Seite ``Create Shared Folder`` den Namen des freigegebenen Ordners ein, wählen Sie die Festplatte aus, die Sie freigeben möchten, legen Sie den Pfad des Ordners fest und konfigurieren Sie die entsprechenden Berechtigungen. Klicken Sie anschließend auf ``Save``.

   .. image:: img/omv/omv-share-2.png

   3. Nach dem Erstellen erscheint der Ordner in der Liste. Klicke auf ``Apply``.

   .. image:: img/omv/omv-share-3.png

   Sie haben nun erfolgreich einen freigegebenen Ordner erstellt.


7. Create a New User
---------------------------------------

   Um auf den Ordner zuzugreifen, müssen wir einen neuen Benutzer erstellen. Bitte folgen Sie diesen Schritten:

   1. Öffne ``User`` → ``Create``.

   .. image:: img/omv/omv-user-1.png

   2. Geben Sie auf der Seite ``Create User`` den Benutzernamen und das Passwort des neuen Nutzers ein und klicken Sie anschließend auf ``Save``.

   .. image:: img/omv/omv-user-2.png

   Sie haben nun erfolgreich einen neuen Benutzer erstellt.


8. Set Permissions for the New User
---------------------------------------

   1. Öffnen Sie auf der Seite ``Shared Folders`` den soeben erstellten gemeinsamen Ordner und klicken Sie anschließend auf die Schaltfläche ``Permissions``.

   .. image:: img/omv/omv-user-3.png

   2. Legen Sie auf der Seite ``Permissions`` die gewünschten Berechtigungen fest und klicken Sie anschließend auf ``Save``.

   .. image:: img/omv/omv-user-4.png

   3. Nachdem Sie die Einstellungen abgeschlossen haben, klicken Sie auf die Schaltfläche ``Apply``.

   .. image:: img/omv/omv-user-5.png

   Sie können nun mit diesem neuen Benutzer auf Ihren freigegebenen Ordner zugreifen.


9. Configure the SMB Service
---------------------------------------

   1. Öffnen Sie auf der Seite ``Services`` den Reiter ``SMB/CIFS`` > ``Setting`` und aktivieren Sie die Option ``Enable``. Klicken Sie anschließend auf ``Save``.

   .. image:: img/omv/omv-smb-1.png

   2. Übernehmen Sie die Änderungen, indem Sie auf die Schaltfläche ``Apply`` klicken.

   .. image:: img/omv/omv-smb-2.png

   3. Öffnen Sie die Seite ``Shares`` und klicken Sie auf die Schaltfläche ``Create``.

   .. image:: img/omv/omv-smb-3.png

   4. Wählen Sie auf der Seite ``Create Share`` den Pfad des freigegebenen Ordners aus und klicken Sie anschließend auf ``Save``. Auf dieser Seite stehen Ihnen zudem zahlreiche weitere Optionen zur Konfiguration zur Verfügung.

   .. image:: img/omv/omv-smb-4.png

   5. Klicken Sie auf ``Apply``.

   .. image:: img/omv/omv-smb-5.png

   Sie haben den SMB-Dienst nun erfolgreich eingerichtet und können über das SMB-Protokoll auf Ihren freigegebenen Ordner zugreifen.


10. Access the Shared Folder on Windows
-------------------------------------------

   1. Öffnen Sie ``This PC`` und klicken Sie anschließend auf ``Map network drive``.

   .. image:: img/omv/omv-network-location-1.png

   2. Geben Sie im Dialogfeld unter ``Folder`` die IP-Adresse Ihres Raspberry Pi ein, beispielsweise ``\\192.168.1.100\``, oder dessen Hostname, z. B. ``\\pi.local\``.

   .. image:: img/omv/omv-network-location-2.png

   3. Klicken Sie auf die Schaltfläche zum Durchsuchen und wählen Sie den freigegebenen Ordner aus, auf den Sie zugreifen möchten. Währenddessen müssen Sie den zuvor erstellten Benutzernamen und das Passwort eingeben.

   .. image:: img/omv/omv-network-location-3.png

   4. Aktivieren Sie „Reconnect at sign-in“ und klicken Sie anschließend auf ``Finish``.

   .. image:: img/omv/omv-network-location-4.png
   
   5. Sie können nun auf den NAS-Freigabeordner zugreifen.

   .. image:: img/omv/omv-network-location-5.png

10. Access the Shared Folder on Mac
-------------------------------------

   1. Öffnen Sie im ``Go``-Menü den Eintrag ``Connect to Server``.

   .. image:: img/omv/omv-mac-1.png

   2. Geben Sie im Dialogfeld die IP-Adresse Ihres Raspberry Pi ein, z. B. ``smb://192.168.1.100``, oder dessen Hostname, z. B. ``smb://pi.local``.

   .. image:: img/omv/omv-mac-2.png

   3. Klicken Sie auf die Schaltfläche ``Connect``.

   .. image:: img/omv/omv-mac-3.png

   4. Geben Sie im Dialogfeld den zuvor erstellten Benutzernamen und das Passwort ein und klicken Sie anschließend erneut auf ``Connect``.

   .. image:: img/omv/omv-mac-4.png

   5. Sie können nun auf den NAS-Freigabeordner zugreifen.

   .. image:: img/omv/omv-mac-5.png
