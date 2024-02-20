Folgende Schritte zum Wechsel von einem DHCP-Klient auf eine statische IP-Adresse:

    Greife auf das Terminal des jeweiligen Servers zu.
    Erstelle eine Sicherung der Konfigurationsdatei "sudo cp /etc/network/interfaces /root/".
    Finde den Ethernet-Namen und IP-Adresse für die auf deinem Server bereitgestellten Ethernet-Schnittstelle.
    Editiere nun die Konfigurationsdatei "sudo vim /etc/network/interfaces".
    Setze die Subnetz-Maske mit der Befehlszeile "netmask 255.255.255.0"
    Setze die IP-Adresse des Gateways "gateway 192.168.178.1"
    Setze die IP-Adresse/n des DNS-Auflösers "dns-nameservers 192.168.178.1 8.8.8.8"
    Starte den Netzwerkdienst mit der Befehlszeile "sudo systemctl restart networking.service" neu 
    und überprüfe mit der Befehlszeile "sudo systemctl status networking.service", 
    ob alles reibungslos geklappt hat.

    Beispiel einer Datei /etc/network/interfaces
    (muss angepasst werden)    

    auto eth0
    iface eth0 inet static
    address 192.168.1.155
    netmask 255.0.0.0
    gateway 192.168.1.2
    dns-nameserver 192.168.1.2
   
    nach starten von
    sudo systemctl restart networking.service  

    testen mit ping getwayip
    testen mit ping einer internetadresse

