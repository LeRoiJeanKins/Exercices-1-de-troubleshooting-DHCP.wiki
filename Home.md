# Troubleshooting serveur DHCP
* Auteur(s) : Mustafa Hasanov
* Date : 11/11/2025
## 1. Bug Report

* Des pc sous linux 6.8.0-87-generic ne peuvent plus avoir accès à internet. 
* Lorsque l'ont fait un "ping" en console ou qu'on essaye de faire une rechercher internet, on a un "time-out".
* Dans un cas normal, le ping devrait nous montrer le temps que met nos octets à arriver et la recherche internet devrait nous montrer la page concernée.

## 2. Collecte des symptômes

### ping : 
* ping vers google.com sur la machine de la direction.
* resultat attendu : 64 bytes from google.com (::1): icmp_seq=1 ttl=64 time=x ms
* resultat obtenu : ping: google.com: Temporary failure in name resolution  
<br><br>
* ping vers 1.1.1.1
* resultat attendu : 64 bytes from 1.1.1.1: icmp_seq=1 ttl=127 time=x ms
* resultat obtenu : 64 bytes from 1.1.1.1: icmp_seq=1 ttl=127 time=6.55 ms  
<br><br>
* analyse : étant donné que le ping vers 1.1.1.1 fonctionne, la connexion internet est fonctionnel. Cela signifie que le problème vient du résolveur DNS qui n'arrive pas à associer google.com à une ip

### nslookup : 
* nslookup vers google.com sur la machine de la direction
* resultat attendu : serveur : x.x.x.x ; Address : x.x.x.x:x ; ...
* resultat obtenu : communications error to 192.168.0.1#53: connection refused  // l'ip du serveur DCHP
* analyse : L'erreur obtenu confirme l'hypotèse précédente, notre réseau n'arrive plus de serveur DNS fonctionnel

## 3. Identification et description du problème

* Le bug de ce réseau est le fait qu'on n'arrive pas à accéder à des url mais uniquement à des ip. Il y a également un autre problème, "nslookup" renvoie l'ip du serveur DHCP et pas celui du resolveur
* Le probème doit probablement venir du DNS qui n'arrive pas à fournir le nom de domaine aux utilisateurs.
* Le problème est probablement lier au serveur DHCP qui a la mauvaise addresse ip
Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.

## 4. Proposition de solution

Pour que le système refonctionne, le fichier dhcp.conf du serveur dhcp à été modifié. L'ip de "domain-name-server" est passé de 198.168.0.1 à 192.168.0.2.
Pour modifier ce fichier on peut y accèder avec "nano /etc/dhcp/dhcpd.conf" dans le serveur DHCP

<img width="532" height="242" alt="image" src="https://github.com/user-attachments/assets/15fdd035-15df-4a6a-acc0-9b08bd4d256c" />
<img width="798" height="196" alt="image" src="https://github.com/user-attachments/assets/e7cdcc7b-16d8-4f1e-8cd3-592b2eafda6a" />

