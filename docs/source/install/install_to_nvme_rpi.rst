.. note::

    Hallo und willkommen in der SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts Community auf Facebook! Tauche gemeinsam mit anderen Technikbegeisterten noch tiefer in die Welt von Raspberry Pi, Arduino und ESP32 ein.

    **Warum beitreten?**

    - **Fachkundige Unterstützung**: Löse Probleme nach dem Kauf sowie technische Herausforderungen mit Unterstützung unserer Community und unseres Teams.
    - **Lernen & Teilen**: Tausche Tipps und Anleitungen aus, um deine Fähigkeiten weiter auszubauen.
    - **Exklusive Vorschauen**: Erhalte frühzeitigen Zugriff auf neue Produktankündigungen und exklusive Einblicke.
    - **Spezielle Rabatte**: Profitiere von exklusiven Rabatten auf unsere neuesten Produkte.
    - **Festliche Aktionen und Gewinnspiele**: Nimm an Gewinnspielen und saisonalen Aktionen teil.

    👉 Bereit, gemeinsam mit uns zu entdecken und kreativ zu werden? Klicke auf [|link_sf_facebook|] und tritt noch heute bei!

.. _install_to_nvme_rpi:

Installation des Betriebssystems auf einer NVMe-SSD
=========================================================
Wenn du eine NVMe-SSD verwendest und über einen Adapter verfügst, um die SSD für die Systeminstallation mit deinem Computer zu verbinden, kannst du die folgende Anleitung für eine schnelle Installation nutzen.

**Required Components**

* Ein Personal Computer
* Eine NVMe SSD
* Ein NVMe-zu-USB-Adapter
* Micro-SD-Karte und Kartenleser

.. _update_bootloader:

1. Aktualisieren des Bootloaders
---------------------------------------

Zuerst musst du den Bootloader des Raspberry Pi 5 aktualisieren, damit dieser zuerst von NVMe, dann von USB und anschließend von der SD-Karte bootet.

.. .. raw:: html

..     <iframe width="700" height="500" src="https://www.youtube.com/embed/tCKTgAeWIjc?start=47&end=95&si=xbmsWGBvCWefX01T" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


.. note::

    Für diesen Schritt wird empfohlen, eine Ersatz-Micro-SD-Karte zu verwenden. Schreibe zunächst den Bootloader auf diese Micro-SD-Karte und setze sie dann direkt in den Raspberry Pi ein, um das Booten von einem NVMe-Gerät zu aktivieren.

    Alternativ kannst du den Bootloader auch direkt auf dein NVMe-Laufwerk schreiben. Setze anschließend die NVMe-SSD in den Raspberry Pi ein, um die Boot-Methode zu ändern. Danach kannst du die SSD wieder mit dem Computer verbinden, das Betriebssystem installieren und sie anschließend zurück in den Raspberry Pi einsetzen.

#. Setze deine Ersatz-Micro-SD-Karte oder NVMe-SSD mithilfe eines Kartenlesers in deinen Computer oder Laptop ein.

#. Öffne im |link_rpi_imager| den Menüpunkt **Raspberry Pi Device** und wähle im Dropdown-Menü das Modell **Raspberry Pi 5** aus.

   .. image:: img/os_choose_device_pi5.png
      :width: 90%

#. Gehe im Reiter **Operating System** nach unten und wähle **Misc utility images**.

   .. image:: img/nvme_misc.png
      :width: 90%

#. Wähle **Bootloader (Pi 5 family)**.

   .. image:: img/nvme_bootloader.png
      :width: 90%


#. Wähle **NVMe/USB Boot**, um das Booten des Raspberry Pi 5 von NVMe vor USB und SD-Karte zu ermöglichen.

   .. image:: img/nvme_nvme_boot.png
      :width: 90%



#. Wähle im Abschnitt **Storage** das richtige Speichergerät für die Installation.

   .. note::

      Achte darauf, das korrekte Gerät auszuwählen. Um Verwechslungen zu vermeiden, trenne ggf. zusätzliche Speichermedien vom Computer.

   .. image:: img/os_choose_sd.png
      :width: 90%


#. Klicke nun auf **NEXT**. Wenn sich bereits Daten auf dem Speichermedium befinden, sichere diese zuvor. Klicke auf **Yes**, wenn keine Sicherung erforderlich ist.

   .. image:: img/os_continue.png
      :width: 90%


#. Kurz darauf erscheint die Meldung, dass **NVMe/USB Boot** erfolgreich auf dein Speichermedium geschrieben wurde.

   .. image:: img/nvme_boot_finish.png
      :width: 90%


#. Jetzt kannst du deine Micro-SD-Karte oder NVMe-SSD in den Raspberry Pi einsetzen. Nach dem Einschalten mit einem USB-C-Netzteil wird der Bootloader aus dem eingelegten Medium in das EEPROM des Raspberry Pi geschrieben.

.. note::

    Danach wird der Raspberry Pi zuerst versuchen, von NVMe zu booten, dann von USB und schließlich von der SD-Karte.

    Schalte den Raspberry Pi aus und entferne die Micro-SD-Karte oder NVMe-SSD.


2. Install OS to NVMe SSD
-----------------------------------

Nun kannst du das Betriebssystem auf deiner NVMe-SSD installieren.


#. Öffne im |link_rpi_imager| den Menüpunkt **Raspberry Pi Device** und wähle den **Raspberry Pi 5** aus.

   .. image:: img/os_choose_device_pi5.png
      :width: 90%

#. Wähle **Operating System** und entscheide dich für die empfohlene Version.

   .. image:: img/os_choose_os.png
      :width: 90%


#. Wähle unter **Storage** die entsprechende NVMe-SSD aus.

   .. image:: img/nvme_ssd_storage.png
      :width: 90%


#. Klicke auf **NEXT** und danach auf **EDIT SETTINGS**, um die Systemeinstellungen anzupassen.

   .. image:: img/os_enter_setting.png
      :width: 90%


   * Lege einen **hostname** für deinen Raspberry Pi fest. Dies ist der Netzwerkname deines Geräts. Du kannst deinen Pi über ``<hostname>.local`` oder ``<hostname>.lan`` erreichen.

     .. image:: img/os_set_hostname.png

   * Erstelle einen **Username** und ein **Password** für das Administrator-Konto des Raspberry Pi. Ein individuelles Login ist entscheidend für die Sicherheit, da der Raspberry Pi kein Standardpasswort besitzt.

     .. image:: img/os_set_username.png

   * Konfiguriere das WLAN, indem du die **SSID** und das **Password** deines Netzwerks eingibst.

     .. note::

       Stelle sicher, dass das Feld ``Wireless LAN country`` auf den entsprechenden zweistelligen `ISO/IEC alpha2 code <https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements>`_ deines Landes gesetzt ist.

     .. image:: img/os_set_wifi.png

   * Um eine Fernverbindung herzustellen, aktiviere SSH im Reiter Services.

     * Für **password authentication** nutze die Zugangsdaten aus dem Reiter General.
     * Für Public-Key-Authentifizierung wähle „Allow public-key authentication only“. Falls ein RSA-Schlüssel vorhanden ist, wird er verwendet. Andernfalls klicke auf „Run SSH-keygen“, um ein neues Schlüsselpaar zu erzeugen.

     .. image:: img/os_enable_ssh.png

   * Im Menü **Options** kannst du das Verhalten des Imager beim Schreiben konfigurieren, z. B. Ton abspielen, Medium nach Fertigstellung auswerfen oder Telemetrie aktivieren.

     .. image:: img/os_options.png

#. Klicke nach Abschluss der Einstellungen auf **Save** und anschließend auf **Yes**, um die Konfiguration beim Schreiben des Images zu übernehmen.

   .. image:: img/os_click_yes.png
      :width: 90%


#. Wenn sich bereits Daten auf der NVMe-SSD befinden, sichere diese zuerst. Klicke auf **Yes**, falls keine Sicherung erforderlich ist.

   .. image:: img/nvme_erase.png
      :width: 90%


#. Sobald das Fenster "Write Successful" erscheint, wurde das Image vollständig geschrieben und überprüft. Dein Raspberry Pi ist nun bereit, direkt von der NVMe-SSD zu booten!

   .. image:: img/nvme_install_finish.png
      :width: 90%
