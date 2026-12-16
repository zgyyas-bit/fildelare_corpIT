# Uppgift 3 - Ansible


## 1. Syfte

Detta var en VG uppgift med syftet att automatisera NFS-konfigurationen på de tre virtuella maskinerna som skapades med Vagrant i uppgift 2.

Ansible används för att installera nödvändiga paket, konfigurera NFS-servern och montera den delade katalogen på båda klienterna så att alla maskinerna kan skapa och läsa filer i en gemensam NFS-katalog. Tidigare (i uppgift 1) behövde vi göra allt detta manuellt.

## 2. Installation av Ansible

Jag vill kort nämna att jag såg senare att läraren använde Ubuntu via WSL i Windows för att installera Ansible. Jag insåg att den lösningen skulle ha Fördelen att man inte behöver starta en separat virtuell maskin i VirtualBox.
Tyvärr såg jag det senare och hade redan installerat Ansible på min befintliga Oracle Linux VM och fått det lösningen att fungera för mig. Så jag varlde att fortsätta med den. Båda lösningarna bygger ändå på samma princip, alltså att en control node styr andra maskiner via SSH. I mitt fall användes min Oracle Linux VM (oracle-linux-dba26) som Control Node för att styra de tre virtuella maskinerna. 
Ansible isntallerades på Control Node med kommandot:

sudo dnf install -y ansible-core

Installationen verifierades med:

ansible --version.

![Ansible installation](screenshots/uppgift3/01-ansible-version.png)

## 3. nätverkskonfiguration

För att Ansible ska kunna kommunicera med de tre vagrant-maskinerna lade jag til en host-only-adapter på min Control Node i Virtualbox. jag valde att behålla NAT-adaptern för anslutningen till internet. Jag såg också till att tilldela Control Node med en statisk IP-adress genom följande kommando:

sudo nmcli connection add type ethernet ifname enp0s8 con-name host-only ipv4.addresses 192.168.56.30/24 ipv4.method manual ipv4.never-default yes

sudo nmcli connection up host-only

### IP-adresser

Maskin              IP-adress 

Control Node        192.168.56.30 
NFS-server          192.168.56.20 
Klient 1            192.168.56.21 
Klient 2            192.168.56.22 

Jag kontrollerade nätverkskonfigurationen med kommandot: ip -br a

Control Nodes kommunikation med samtliga tre maskiner testades genom ping:

ping -c 4 192.168.56.20
ping -c 4 192.168.56.21
ping -c 4 192.168.56.22

testerna lyckades med 0 packege loss.

![Nätverkskonfiguration](screenshots/uppgift3/02-control-node-network.png)

![Kommunikation mellan maskinerna](screenshots/uppgift3/03-control-node-connectivity.png) 

## 4. SSH-Konfiguration

I Ansible används SSH för att ansluta till och konfigurera de andra maskinerna. På Contro, ode skapade jag ett separat SSH-nyckeplar:

ssh-keygen -t ed25519 -C "ansible-corpIT" -f ~/.ssh/ansible_ed25519

Den privata nyckel behölls på Control Node, medan den publika nyckeln kopierades till filen `~/.ssh/authorized_keys` på samtliga tre Vagrant-maskiner. Sedan kunde jag verifiera SSH-anslutningarna från Control Node med: 

ssh -i ~/.ssh/ansible_ed25519 vagrant@192.168.56.20 hostname
ssh -i ~/.ssh/ansible_ed25519 vagrant@192.168.56.21 hostname
ssh -i ~/.ssh/ansible_ed25519 vagrant@192.168.56.22 hostname

![Verifiering av SSH-anslutningar](screenshots/uppgift3/04-ansible-ssh-verification.png) 

## 5. Inventory

Jag skapade en Inventory-fil (inventory.ini) i Control Node som innehåller en lista och information om vilka maskiner Ansible ska hantera och hur den ska ansluta till dem. Jag använde kommandon:

mkdir -p ansible
cd ansible
vim inventory.ini

I filen inventory-ini har jag skrivit följande:

[nfs_server]
server ansible_host=192.168.56.20

[nfs_clients]
client1 ansible_host=192.168.56.21
client2 ansible_host=192.168.56.22

[all:vars]
ansible_user=vagrant
ansible_ssh_private_key_file=~/.ssh/ansible_ed25519
ansible_python_interpreter=/usr/bin/python3.9


Maskinerna har delats in i två grupper för att servern och klienterna behövde olika konfigurationer. 

![inventory](Screenshots/uppgift3/05-ansible-inventory.png)

Anslutningarna till samtliga maskiner testades med:

ansible all -i inventory.ini -m ping 

Alla tre maskinerna svarade med `pong`, vilket bekräftade att Ansible kunde kommunicera med dem. 

![Ansible ping](screenshots/uppgift3/06-ansible-ping.png)

## 6. Playbook

Ansible behöver instruktioner som säger till den vad som ska göras. Dessa instruktioner skrivs i en Yaml-format i en fil som kallas för Playbook. Ansible behöver också kunna hantera brandväggen och montera filsystem, därför behövde jag även installera följande collection:
 
ansible-galaxy collection install ansible.posix:1.6.2

Därefter skapade jag filen `nfs-playbook.yml` i katalogen `ansible`. Playbook-filen består av tre delar (Plays):

### Play 1 – Installation av NFS

- Installerar paketet `nfs-utils` på alla tre maskiner.

### Play 2 – Konfiguration av NFS-servern

- Skapar den gemensamma katalogen `/srv/nfs/shared`.
- Ge ägare och rättigheter till katalogen.
- Konfigurerar `/etc/exports`.
- Startar och aktiverar NFS-tjänsten.
- Startar brandväggen och tillåter NFS-trafik i det interna nätverket.

### Play 3 – Konfiguration av NFS-klienterna

- Skapar monteringspunkten `/mnt/nfs/shared`.
- Monterar serverns delade katalog på båda klienterna.
- Gör monteringen permanent.

Du kan hitta den fullständiga playbook-filen här:
[nfs-playbook.yml](ansible/nfs-playbook.yml)

## 7. Körning och testning

Jag körde playbook-filen från katalogen `ansible` medl följande kommando:

ansible-playbook -i inventory.ini nfs-playbook.yml

Ansible genomförde NFS-konfigurationen på samtliga tre maskiner utan några fel. För att testa fildelningen skapades en textfil på varje maskin med hjälp av Ansible: 

ansible nfs_server -i inventory.ini -m shell -a 'echo "Denna fil skapades på servern" > /srv/nfs/shared/server.txt'

ansible client1 -i inventory.ini -m shell -a 'echo "Denna fil skapades av klient 1" > /mnt/nfs/shared/client1.txt'

ansible client2 -i inventory.ini -m shell -a 'echo "Denna fil skapades av klient 2" > /mnt/nfs/shared/client2.txt'

Jag kontrollerade också att båda klienterna kunde läsa innehållet i samtliga tre filer med följande kommando:

ansible nfs_clients -i inventory.ini -m command -a "cat /mnt/nfs/shared/server.txt /mnt/nfs/shared/client1.txt /mnt/nfs/shared/client2.txt"

Resultatet visade att båda klienterna kunde göra det.

![Verifiering av fildelning](screenshots/uppgift3/16-ansible-final-verification.png) 

Testet bekräftade att fildelningen jag hade skapat fungerade utmärkt. 

## 8. Resultat

Avslutningsvis vill jag tillägga att NFS-konfigurationen automatiserades framgångsrikt genom Ansible.

Med en enda playbook kunde jag installera nödvändiga paket, konfigurera NFS-servern och montera den gemensamma katalogen på båda klienterna. 

Alla tre maskiner kunde skapa och läsa varandras filer i den gemensamma NFS-katalogen. 

Vagrant automatiserade skapandet av maskinerna medan Ansible automatiserade deras konfiguration. 























