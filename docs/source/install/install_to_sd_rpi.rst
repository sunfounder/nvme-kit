.. note::

    Hallo, willkommen in der SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts Community auf Facebook! Tauche gemeinsam mit anderen Enthusiasten tiefer in Raspberry Pi, Arduino und ESP32 ein.

    **Warum beitreten?**

    - **Experten-Support**: Löse Probleme nach dem Kauf sowie technische Herausforderungen mit Unterstützung unserer Community und unseres Teams.
    - **Lernen & Teilen**: Tausche Tipps und Anleitungen aus, um deine Fähigkeiten weiter auszubauen.
    - **Exklusive Vorschauen**: Erhalte frühzeitigen Zugriff auf neue Produktankündigungen und exklusive Einblicke.
    - **Spezielle Rabatte**: Profitiere von exklusiven Rabatten auf unsere neuesten Produkte.
    - **Festliche Aktionen und Gewinnspiele**: Nimm an Gewinnspielen und saisonalen Aktionen teil.

    👉 Bereit, gemeinsam mit uns zu entdecken und kreativ zu werden? Klicke auf [|link_sf_facebook|] und tritt noch heute bei!

.. _install_os_sd_rpi:

Installation des Betriebssystems auf einer Micro-SD-Karte
============================================================
Wenn du eine Micro-SD-Karte verwendest, kannst du dem folgenden Leitfaden folgen, um das System auf deine Micro-SD-Karte zu installieren.

.. .. raw:: html

..     <iframe width="700" height="500" src="https://www.youtube.com/embed/-5rTwJ0oMVM?start=343&end=414&si=je5SaLccHzjjEhuD" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

**Erforderliche Komponenten**

* Ein Computer oder Laptop
* Eine Micro-SD-Karte und ein Kartenleser

**Schritte**

#. Setze deine SD-Karte mithilfe eines Kartenlesers in deinen Computer oder Laptop ein.

#. Öffne den |link_rpi_imager|, klicke auf **Raspberry Pi Device** und wähle in der Dropdown-Liste das Modell **Raspberry Pi 5** aus.

   .. image:: img/os_choose_device_pi5.png
      :width: 90%

#. Wähle **Operating System** und entscheide dich für die empfohlene Betriebssystemversion.

   .. image:: img/os_choose_os.png
      :width: 90%

#. Klicke auf **Choose Storage** und wähle das passende Speichermedium für die Installation aus.

   .. image:: img/os_choose_sd.png
      :width: 90%

#. Klicke auf **NEXT** und anschließend auf **EDIT SETTINGS**, um deine Betriebssystemeinstellungen anzupassen.

   .. image:: img/os_enter_setting.png
      :width: 90%


   * Lege einen **Hostname** für deinen Raspberry Pi fest. Der Hostname ist die Netzwerkkennung deines Raspberry Pi. Du kannst auf deinen Pi über ``<hostname>.local`` oder ``<hostname>.lan`` zugreifen.

     .. image:: img/os_set_hostname.png


   * Erstelle einen **Benutzernamen** und ein **Passwort** für das Administratorkonto des Raspberry Pi. Das Festlegen eigener Zugangsdaten ist wichtig, da der Raspberry Pi kein Standardpasswort besitzt.

     .. image:: img/os_set_username.png      

   * Konfiguriere das WLAN, indem du die **SSID** und das **Passwort** deines Netzwerks angibst.

     .. note::

       Stelle sicher, dass du das ``Wireless LAN country`` entsprechend des zweibuchstabigen `ISO/IEC-Alpha-2-Codes <https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements>`_ deines Landes einstellst.

     .. image:: img/os_set_wifi.png


   * Um dich aus der Ferne mit deinem Raspberry Pi zu verbinden, aktiviere SSH im Reiter **Services**.

     * Verwende für die **Passwortauthentifizierung** die Zugangsdaten aus dem Reiter „General“.
     * Für die Public-Key-Authentifizierung wähle „Allow public-key authentication only“. Wenn du bereits einen RSA-Schlüssel besitzt, wird dieser verwendet. Falls nicht, klicke auf „Run SSH-keygen“, um ein neues Schlüsselpaar zu erzeugen.

     .. image:: img/os_enable_ssh.png

   * Im Menü **Options** kannst du konfigurieren, wie sich der Imager beim Schreiben verhält – etwa ob ein Signalton abgespielt, das Medium ausgeworfen oder Telemetrie aktiviert werden soll.

     .. image:: img/os_options.png

#. Wenn du alle Anpassungen vorgenommen hast, klicke auf **Save**, um deine Einstellungen zu speichern. Klicke danach auf **Yes**, um sie während der Image-Erstellung anzuwenden.

   .. image:: img/os_click_yes.png
      :width: 90%


#. Falls sich auf der SD-Karte bereits Daten befinden, sichere diese unbedingt, um Datenverlust zu vermeiden. Klicke auf **Yes**, wenn kein Backup erforderlich ist.

   .. image:: img/os_continue.png
      :width: 90%


#. Sobald das Fenster "Write Successful" erscheint, wurde dein Image vollständig geschrieben und verifiziert. Jetzt kannst du deinen Raspberry Pi direkt von der Micro-SD-Karte starten!

   .. image:: img/os_finish.png
      :width: 90%
