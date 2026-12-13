# Uppgift 1 – NFS-server och Linuxklienter

## 1. Syfte

Här fick jag lära mig hur NFS (Network File System) fungerar och hur flera klienter kan komma åt samma filer på en gemensam server. För att möjliggöra detta behövde jag bygga en virtuell IT-miljö med en server och två klienter som kunde kommunicera med varandra inför NFS-fildelningen. 

## 2. Installation av Oracle Linux

Jag skapade en virtuell maskin i VirtualBox med namnet nfs-server och installerade Oracle Linux 9.9. Jag valde Minimal Install för att undvika onödig resursanvändning och använde en dynamiskt allokerad virtuell hårddisk på 20 GB.

Jag skapade användaren corpadmin med sudo-behörigheter.

Eftersom jag valde en minimal installation saknades vissa verktyg, exempelvis Vim. Detta löste jag genom att installera Vim med följande kommando:

sudo dnf install vim -y

## 3.Kloning av virtuella maskiner

För att undvika att installera operativsystemet från början på varje maskin använde jag istället Full Clone och skapade nfs-client1 och nfs-client2.
Jag såg till att de klonade maskinerna fick nya MAC-adresser. Varje maskin fick även ett eget hostname för att kunna skilja mellan maskinerna.

För att ändra värdnamnet använde jag exempelvis:

sudo hostnamectl set-hostname nfs-client1

## 4. Nätverkskonfiguration

Jag valde att använda NAT tillsammans med Host-only.

NAT används för att ge maskinerna internetåtkomst, medan Host-only gör det möjligt för de virtuella maskinerna och Windows att kommunicera med varandra i ett privat nätverk.

Ett annat viktigt steg var att konfigurera fasta IP-adresser så att maskinerna kunde nås på ett mer förutsägbart sätt.

Maskin                      IP-adress

nfs-server                  192.168.56.10
nfs-client1                 192.168.56.11
nfs-client2                 192.168.56.12
Windows (host)              192.168.56.1

För att konfigurera en statisk IP-adress använde jag nmcli. På servern använde jag följande kommandon:

sudo nmcli connection modify "Wired connection 1" ipv4.addresses 192.168.56.10/24 ipv4.method manual ipv4.never-default yes

sudo nmcli connection up "Wired connection 1"

Jag gjorde motsvarande konfiguration på båda klienterna med deras respektive IP-adresser.

För att kontrollera IP-adresserna använde jag:

ip -br a

Jag använde även ping för att testa och verifiera att nätverket fungerade.

ping -c 4 192.168.56.10

Ett problem jag stötte på var att klient 1 fick dubbla IP-adresser eftersom DHCP fortfarande var aktiverat på Host-only-anslutningen. Detta fick jag lösa genom att ändra nätverkskonfigurationen med nmcli till manuell IP-tilldelning.

## 5. Maskinidentiteter och SSH

Eftersom klienterna skapades genom kloning genererade jag nya maskinidentiteter och SSH-värdnycklar för klienterna så att varje maskin fick en unik identitet.

Jag kontrollerade maskinidentiteterna med:

cat /etc/machine-id

Därefter anslöt jag till samtliga maskiner via SSH i PowerShell för att kunna administrera dem på distans.

ssh corpadmin@192.168.56.10
ssh corpadmin@192.168.56.11
ssh corpadmin@192.168.56.12

## 6. Installation av NFS

När nätverksinfrastrukturen hade byggts klart var det dags att installera NFS för att kunna dela en gemensam katalog på servern.

Jag installerade NFS-paketet med:

sudo dnf install nfs-utils -y

Därefter fick jag starta och aktivera NFS-tjänsten på servern:

sudo systemctl enable --now nfs-server

För att dubbelkolla att tjänsten är aktiv använder jag:

sudo systemctl status nfs-server

## 7. Brandväggskonfiguration

För att öka säkerheten placerade jag serverns två nätverksanslutningar i olika brandväggszoner.

Nätverksanslutning          Brandväggszon

NAT                          Public
Host-Only                    Internal

Jag flyttade Host-only-anslutningen till zonen internal med:
sudo nmcli connection modify "Wired connection 1" connection.zone internal

sudo nmcli connection up "Wired connection 1"

Därefter tillät jag NFS-trafik endast i zonen internal.

sudo firewall-cmd --zone=internal --add-service=nfs --permanent
sudo firewall-cmd --reload

På så sätt tillåts endast NFS-trafik via det privata nätverket vilket minskar obehörig åtkomst.

## 8. Delad katalog och fillbehörigheter

Här skapade jag en gemensam katalog på servern:
sudo mkdir -p /srv/nfs/shared

Därefter ändrade jag katalogens ägare genom kommandot chown och filbehörigheter genom kommandot chmod. Jag gav de behörigheten 770 vilket innebär att ägare och gruppen har rätt att läsa, skriva och komma åt katalogen:

sudo chown corpadmin:corpadmin /srv/nfs/shared
sudo chmod 770 /srv/nfs/shared

Jag kontrollerade även att användaren corpadmin hade samma UID och GID på samtliga maskiner med kommandot:

id corpadmin

Detta är viktigt eftersom NFS använder numeriska identiteter i denna konfiguration för att hantera filbehörigheter.

## 9. Konfiguration av NFS-export

sudo mkdir -p /srv/nfs/shared

Därefter ändrade jag katalogens ägare och filbehörigheter:

sudo chown corpadmin:corpadmin /srv/nfs/shared
sudo chmod 770 /srv/nfs/shared

Kommandot chown används för att ändra ägare och grupp, medan chmod används för att ändra behörigheter.

Behörigheten 770 innebär att ägaren och gruppen har rätt att läsa, skriva och komma åt katalogen, medan övriga användare inte har några behörigheter.

Jag kontrollerade även att användaren corpadmin hade samma UID och GID på samtliga maskiner med kommandot:

id corpadmin

Detta är viktigt eftersom NFS i denna konfiguration använder numeriska användar- och gruppidentiteter för att hantera filbehörigheter.

## 9. Konfiguration av NFS-export

För att bestämma vilka klienter som skulle få tillgång till den gemensamma katalogen redigerade jag filen /etc/exports på servern.

sudo vim /etc/exports

Jag lade till följande rad:

/srv/nfs/shared 192.168.56.11(rw,sync,root_squash) 192.168.56.12(rw,sync,root_squash)

Där rw betyder att klienterna får läsa och skriva filer, sync gör att skrivningar bekräftar först efter att ha sparats, och root-Squash ser till att root-användaren på klienterna inte automatiskt får root-behörigheter i den gemensamma katalogen. 

Jag aktiverade och kontrollerade exporten genom:

sudo exportfs -rav
sudo exportfs -v

## 10. Montering på klienterna

Här installerade jag NFS-paketet på båda klienterna och skapade en monteringspunkt:

sudo dnf install nfs-utils -y
sudo mkdir -p /mnt/nfs/shared

Därefter monterade jag serverns delade katalog på båda klienterna så att de kunde komma åt filerna som en del av deras egen filsystem och fanns lokalt. Jag valde NFS version 4 eftersom den är modernare och har bättre stöd för säkerhet och förenklar brandväggskonfigurationen.

sudo mount -t nfs -o vers=4 192.168.56.10:/srv/nfs/shared /mnt/nfs/shared

Jag använde olika kataloger för servern och klienterna:

Maskin                  Katalog

nfs-server              /srv/nfs/shared
nfs-client1             /mnt/nfs/shared
nfs-client2             /mnt/nfs/shared

Katalogen /srv används på servern för att lagra filer som ska delas, medan /mnt används på klienterna för att komma åt dessa filer via nätverket.

Dennamontering kan kontrolleras genom:

findmnt /mnt/nfs/shared
df -hT /mnt/nfs/shared

## 11. Permanent montering via fstab

Jag ville att den delade katalogen autimatisk skulle monteras varje gång klienterna startades om, därför redigerade jag filen /etc/fstab på båda klienterna.

sudo vim /etc/fstab

Jag lade till följande rad:

192.168.56.10:/srv/nfs/shared /mnt/nfs/shared nfs defaults,_netdev,nofail,vers=4 0 0

Inställningen  _netdev ser till att nätverket är tillgänglig innan den delade katalogen monteras. nofail gör att klienterna kan starta även om servern inte är tillgänglig.

För att kontrollera att konfigurationen var korrekt använde jag:

sudo findmnt --verify --verbose
sudo systemctl daemon-reload

Jag avmonterade sedan katalogen och testade den nya konfigurationen:

sudo umount /mnt/nfs/shared
sudo mount -a
findmnt /mnt/nfs/shared

Jag startade även om båda klienterna för att verifiera att den automatiska monteringen fungerade.

## 12. Testar funktioner och resultatet

Slutligen skapade jag testfiler för att verifiera att samtliga maskiner kunde skapa, läsa, ändra och flytta filer till den gemensamma katalogen.

Jag skapade följande testfiler:

server.txt

client1.txt

client2.txt

server-move.txt

client1-move.txt

client2-move.txt

För att kontrollera att samtliga filer fanns tillgängliga använde jag följande kommando på servern:

ls -l /srv/nfs/shared

På båda klienterna använde jag:

ls -l /mnt/nfs/shared

Samtliga sex testfiler visades på alla tre maskiner. Jag testade även att ändra innehållet i en fil från en klient och kontrollerade att ändringen kunde läsas från den andra klienten.

Resultatet visade att NFS-fildelningen fungerade som planerat, även efter omstart av klienterna.














