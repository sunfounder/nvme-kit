.. note::

    Hallo und herzlich willkommen in der SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts Community auf Facebook! Vertiefe dein Wissen über Raspberry Pi, Arduino und ESP32 gemeinsam mit anderen Technikbegeisterten.

    **Warum beitreten?**

    - **Experten-Support**: Löse Probleme nach dem Kauf sowie technische Herausforderungen mit Unterstützung unserer Community und unseres Teams.
    - **Lernen & Teilen**: Tausche Tipps und Anleitungen aus, um deine Fähigkeiten weiter auszubauen.
    - **Exklusive Vorschauen**: Erhalte frühzeitigen Zugriff auf neue Produktankündigungen und exklusive Einblicke.
    - **Spezielle Rabatte**: Profitiere von exklusiven Rabatten auf unsere neuesten Produkte.
    - **Festliche Aktionen und Gewinnspiele**: Nimm an Gewinnspielen und saisonalen Aktionen teil.

    👉 Bereit, gemeinsam mit uns Neues zu entdecken und kreativ zu werden? Klicke auf [|link_sf_facebook|] und tritt noch heute bei!



======================
FAQ – NVMe Kit Serie
======================

Dieser Abschnitt beantwortet häufig gestellte Fragen zur **SunFounder NVMe Kit Serie**, einschließlich
sowohl **Dual NVMe Raft** als auch **General NVMe PIP**.

Wenn du nicht sicher bist, welches Kit du besitzt, siehe :ref:`identify_model`.

.. contents::
   :local:
   :depth: 2
   :backlinks: none

Allgemeine Fragen
====================

Q1. Wie identifiziere ich mein NVMe Kit?
--------------------------------------------------------

Das **Dual NVMe Raft** unterstützt zwei NVMe-SSDs, während das **General NVMe PIP** nur eine SSD unterstützt.
Wenn dein Board zwei M.2-Steckplätze und eine größere Bauform besitzt, handelt es sich um das Dual NVMe Raft.

Q2. Meine PWR-LED leuchtet nicht – was sollte ich überprüfen?
-------------------------------------------------------------------
1. Stelle sicher, dass das FPC-(PCIe-)Kabel korrekt angeschlossen und richtig ausgerichtet ist.  
2. Verwende das offizielle **27-W-Netzteil für den Raspberry Pi 5** — zu schwache Netzteile können dazu führen, dass die LED aus bleibt.  
3. Prüfe, ob der **FORCE EN**-Jumper richtig gesetzt ist.  
4. Wenn die LED weiterhin aus bleibt, versuche eine externe 5-V-Stromversorgung anzuschließen.

Q3. Die SSD wird vom System nicht erkannt.
-----------------------------------------------------------------
Prüfe Folgendes:

- Führe ``dmesg | grep pcie`` aus, um die PCIe-Initialisierung zu überprüfen.  
- Führe ``lspci`` und ``ls /dev/nvme*`` aus, um zu sehen, ob die SSD erscheint.  
- Stelle sicher, dass ``dtparam=pciex1`` oder ``dtparam=nvme`` in ``/boot/firmware/config.txt`` eingetragen ist.  
- Setze die SSD oder das Kabel erneut ein bzw. tausche sie testweise aus.

Q4. Der Raspberry Pi kann nicht von der NVMe-SSD booten.
-------------------------------------------------------------------

- Stelle sicher, dass du den **Bootloader auf NVMe/USB-Modus aktualisiert** hast.  
- Prüfe, ob die EEPROM-Bootreihenfolge auf PCIe zuerst gesetzt ist.  
- Verifiziere, dass ``dtparam=pciex1_no_l0s=on`` aktiviert ist.  
- Stelle sicher, dass die NVMe-SSD ein gültiges Betriebssystem-Image enthält (siehe :ref:`install_raspberry_os`).

Q5. Was ist der „FORCE ENABLE“-Jumper?
--------------------------------------------------------------
Der FORCE-EN-Jumper (J4) aktiviert die 3,3-V-Versorgung der NVMe-SSDs manuell, wenn das PCIe-Power-Signal nicht anliegt.  
Nutze ihn nur, wenn sich die SSD nicht automatisch einschaltet.

Q6. Kann ich ein längeres FPC-Kabel verwenden?
---------------------------------------------------------
Nicht empfohlen. Das beiliegende Kabel ist auf Signalqualität abgestimmt.
Längere Kabel können zu Instabilität oder Erkennungsfehlern führen.

Q7. Warum wird meine SSD sehr heiß?
--------------------------------------------------------
NVMe-SSDs können unter Last hohe Temperaturen erreichen.

- Sorge für ausreichenden Luftstrom oder aktive Kühlung.  
- Vermeide geschlossene Gehäuse für Raspberry Pi und NVMe-Board.  
- Manche SSDs drosseln ihre Leistung über 70 °C; das ist normal.

Q8. Die SSD wird erkannt, lässt sich aber nicht formatieren.
-------------------------------------------------------------------
Wenn die SSD in ``lsblk`` sichtbar ist, aber nicht formatiert werden kann:

- Stelle sicher, dass sie nicht eingehängt (gemountet) ist.  
- Nutze ``sudo fdisk /dev/nvme0n1``, um alte Partitionen zu löschen.  
- Formatiere anschließend mit ``mkfs.ext4 /dev/nvme0n1p1``.

Q9. Die Power-LED flackert oder NVMe trennt sich unter Last.
------------------------------------------------------------------------------
Das deutet meist auf **unzureichende Stromversorgung** hin.

- Verwende ein originales 27-W-Raspberry-Pi-Netzteil.  
- Vermeide zusätzliche Verbraucher an denselben USB-Ports.  
- Nutze ggf. den externen 5-V-Eingang des Boards.

Q10. PCIe oder NVMe initialisiert nach Änderungen nicht.
--------------------------------------------------------------------------------
Wenn ``dmesg`` PCIe-Fehler zeigt:

- Überprüfe die Syntax in ``/boot/firmware/config.txt``.  
- Entferne doppelte oder fehlerhafte ``dtparam``-Einträge.  
- Setze den Bootloader bei Bedarf mit einem Micro-SD-Recovery-Image zurück.

Q11. Ist es sicher, Raspberry Pi OS zu aktualisieren?
-----------------------------------------------------------------
Ja. Updates werden empfohlen, aber sichere vorher deine Daten.  
Bei Bootproblemen nach einem Update: Bootloader mit Raspberry Pi Imager neu flashen.

Q12. Kann ich mein bestehendes OS auf eine NVMe-SSD kopieren?
----------------------------------------------------------------------

Ja. Nutze den **SD Card Copier** in Raspberry Pi OS, um deine Micro-SD-Karte auf die NVMe-SSD zu duplizieren.  
Siehe :ref:`copy_sd_to_nvme_rpi`.

Q13. OpenMediaVault (OMV) erkennt meine Laufwerke nicht.
-------------------------------------------------------------------------

- Stelle sicher, dass du **Raspberry Pi OS Lite** installiert hast, nicht die Desktop-Version.  
- Prüfe, ob die SSD korrekt eingehängt und als ext4 formatiert ist.  
- Führe ``lsblk`` aus, um die Erkennung vor dem Start von OMV sicherzustellen.

Q14. Ich erhalte „500 – Internal Server Error“ in OMV beim Einrichten von RAID.
--------------------------------------------------------------------------------
Starte den OMV-Dienst neu:

.. code-block:: bash

   sudo systemctl restart openmediavault

und versuche es erneut. Stelle sicher, dass mindestens zwei Laufwerke für RAID 0/1 vorhanden sind.

Dual NVMe Raft – Spezifische Fragen
=======================================

Q15. Benötigt das Dual NVMe Raft eine Treiberinstallation?
--------------------------------------------------------------------------------
Nein. Raspberry Pi OS Bookworm und die meisten Linux-Kernel unterstützen PCIe-NVMe nativ.

Q16. Werden PCIe-Gen-3-(oder höher)-SSDs unterstützt?
-------------------------------------------------------------------------
Ja, aber alle Geräte laufen mit **PCIe Gen 2**-Geschwindigkeit aufgrund der Raspberry-Pi-5-Hardware.

Q17. Kann ich nur eine NVMe-SSD installieren?
------------------------------------------------------------
Ja, das Board funktioniert mit einer oder zwei SSDs.

Q18. Reduziert die Nutzung beider Steckplätze die Leistung?
----------------------------------------------------------------------
Etwas. Beide Laufwerke teilen sich dieselbe PCIe-2.0-Lane, weshalb die Bandbreite bei gleichzeitigen Transfers aufgeteilt wird.

Q19. Kann ich einen KI-Beschleuniger und eine SSD gleichzeitig nutzen?
--------------------------------------------------------------------------------------
Ja. Du kannst einen **AI-Beschleuniger (z. B. Hailo)** im einen Slot und eine NVMe-SSD im anderen Slot verwenden.

General NVMe PIP – Spezifische Fragen
===========================================

Q20. Unterstützt das NVMe PIP Hot-Swapping?
--------------------------------------------------------------------
Nein. PCIe auf dem Raspberry Pi 5 unterstützt **kein** Hot-Plug.  
Schalte das Gerät immer aus, bevor du SSDs einsteckst oder entfernst.

Q21. Kann das PIP oberhalb oder seitlich am Pi montiert werden?
------------------------------------------------------------------------------
Ja. Es unterstützt **zwei Montagepositionen** (oben oder seitlich) mithilfe der beiliegenden Abstandshalter und FPC-Kabel.  
Achte darauf, dass das Kabel nicht verdreht oder zu stark geknickt wird.

Q22. Benötigt das NVMe PIP eine externe Stromversorgung?
-------------------------------------------------------------------
In der Regel nicht, aber leistungshungrige SSDs (> 5 W) benötigen möglicherweise den 2-Pin-5-V-Eingang.

Kompatibilität und weitere Themen
======================================

Q23. Welche SSDs sind kompatibel?
-----------------------------------------------------------
Siehe :ref:`compatible_nvme_ssds` für eine getestete Liste.  
Vermeide Modelle mit **Phison-Controllern** (z. B. WD SN770, Corsair MP600).

Q24. Warum kann ich nicht mit einer Western Digital Blue SN550 booten?
------------------------------------------------------------------------------------
Ältere Bootloader erkennen dieses Laufwerk nicht.  
Installiere das neueste ``pieeprom-2024-01-24.bin`` über ``sudo rpi-eeprom-update``.

Q25. Kompatibilität zwischen AI Kit, AI HAT+ und NVMe-Modulen
-------------------------------------------------------------------------------------
Das **Raspberry Pi AI Kit** und das **AI HAT+** sind beide *offizielle Raspberry-Pi-Produkte*, unterscheiden sich jedoch im Design:

- **Raspberry Pi AI Kit** enthält ein **M.2 HAT+**-Trägerboard und ein **abnehmbares Hailo-8L-M.2-Modul (2242, M-Key)**.  

   Das KI-Modul ist vormontiert und kann entfernt werden.  
   Dieses M.2-Modul kann **direkt im General NVMe PIP** (M-Key-Slot) installiert werden.  
   Achte dabei auf ausreichende Kühlung und stabile Stromversorgung.

   .. image::  img/output2.jpg
      :width: 400

- **Raspberry Pi AI HAT+** ist ein *integriertes Board* mit fest verlötetem Hailo-Beschleunigerchip (Hailo-8L 13 TOPS oder Hailo-8 26 TOPS).  

   Der Beschleuniger ist nicht entfernbar und **nicht** mit NVMe-Boards kompatibel.  
   Außerdem belegt er die PCIe-Schnittstelle des Pi 5, sodass **keine gleichzeitige Nutzung mit NVMe-Erweiterungen möglich ist**.

   .. image::  img/output3.png
      :width: 400

.. note::
   Wenn du das Hailo-Modul vom AI Kit auf das NVMe PIP überträgst:

   - Prüfe Formfaktor (M.2 2242, M-Key) und Ausrichtung der Abstandshalter.  
   - Stelle ausreichende Kühlung sicher (Hailo-Module können unter Last > 70 °C erreichen).  
   - Verwende das offizielle Raspberry-Pi-AI-Kit-SDK und den Hailo-Treiberstack.

Q26. Unterstützt der Raspberry Pi RAID 0/1?
-------------------------------------------------------------------
Ja, über **Software-RAID** (z. B. mit OpenMediaVault).  
RAID 0 = Leistung, RAID 1 = Redundanz.

Q27. Meine NVMe-SSD verschwindet nach einem Neustart.
---------------------------------------------------------------
Mögliche Ursachen:

- PCIe initialisiert beim Boot nicht (siehe ``config.txt``).  
- Unzureichende Stromversorgung.  
- SSD benötigt mehr als 3 A Anlaufstrom.

Q28. Wo erhalte ich Hilfe oder kann Feedback teilen?
--------------------------------------------------------------------
Tritt unserer offiziellen **SunFounder Raspberry Pi Community** auf Facebook bei, um Unterstützung zu erhalten und Erfahrungen auszutauschen.

