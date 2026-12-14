# Uppgift 2 - Vagrant

## 1. Syfte

Den här uppgiften gick ut på att jag skulle använda Vagrant för att automatisera skapandet av tre virtuella maskiner, en server och två klienter. Detta hade jag redan gjort manuellt i uppgift 1, men den härgången skulle jag använda en konfigurationsfil för att automatisera processen. 

## 2. Förberedelser

Jag utförde uppgiften direkt på Windows via GitBash eftersom enligt uppgiften skulle Vagrant köras på värddatorn och det var där jag hade installerat den sedan innan under lektionen. Jag använde nedanstående kommandon för att kontrollera att Vagrant och Virtualbox var installerade:

vagrant --version
VBoxManage --version

Eftersom Vagrant skapar nya och självständiga virtuella maskiner, behöver man inte de tidigare virtuella maskinerna från uppgift 1 här. 

![Installerade versioner av Vagrant och VirtualBox](screenshots/uppgift2/01-vagrant-virtualbox-version.png)

## 3. Github och SSH

Här behövde jag klona mitt GitHub-repository till värddatorn eftersom uppgift 2 utfördes direkt på Windows. När jag kontrollerade för SSH-anslutningen till Github, fungerade det inte eftersom min SSH-nyckel från Windows inte var registrerad på GitHub. då kollade jag upp mina befintliga SSH-nycklar genom kommandot: 

ls -la ~/.ssh

Jag la då till min SSH-nyckel på GitHub och testade ifall det funkade den här gången, vilket gick utmärkt. Då klonade jag projektet till Windows:

git clone git@github.com:zgyyas-bit/fildelare_corpIT.git
cd fildelare_corpIT
ls -la
git status

kloningen möjliggjorde för mig att arbeta i samma repository som i uppgift 1, men direkt i Windows.

![Lyckad SSH-anslutning och kloning av projektet](screenshots/uppgift2/02-git-clone-windows.png)

## 4. Vagrant-box - Oracle Linux 9

För att kunna skapa virtuella maskiner automatiskt behövs en så kallat Vagrant-box vilket är en färdig mall med ett förinstallerat operativtsystem. Jag kollade om det redan fanns några Vagrant-boxar på min dator genom kommandot:

vagrant box list

Det fanns inte några installerade så jag laddade ner Oracles oficciella Vagrant-box:

vagrant box add oraclelinux/9 https://oracle.github.io/vagrant-projects/boxes/oraclelinux/9.json --provider virtualbox

Mitt val av just Oracle Linux 9 berodde på att CorpIT använder Oracle Linux men även för att behålla samma operativsystem som i uppgift 1. Jag kontrollerade installationen sedan med samma kommando som tidigare coh fick resultatet:

- Box: oraclelinux/9
- Version: 9.8.712
- Provider: VirtualBox

Detta behövdes bara installeras ner en gång eftersom alla tre virtuella maskiner använder samma grundmall. operativsystemet behövde inte installeras manuellt via en ISO-fil som i uppgift 1. 

![Installerad Oracle Linux Vagrant-box](screenshots/uppgift2/03-oracle-linux-vagrant-box.png)


## 5. Vagrantfile - Konfiguration av virtuella maskiner

En Vagrantfile är en fil som säger till Vagrant hur de tre virtuella maskinerna ska skapas och vilka inställningar de ska ha. Detta gjorde jag på Gitbash genom att köra:

vagrant init oraclelinux/9

Genom denna kommando skapades en standardmall som jag sedan kunde öppna och redigera med vim. I vim Vagrantfile tog jag bort standardinnehållet och anpassade filen efter uppgiftens instruktioner. Jag började först med en gemensam konfiguration i Ruby för alla tre vrituella maskiner så att de alla skulle använda Oracle Linux 9, VirtualBox, 1024 MG RAM och 1 virtuell CPU.

Vagrant.configure("2") do |config|
  config.vm.box = "oraclelinux/9"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 1024
    vb.cpus = 1
  end

Precis som i uppgift 1, såg jag även till här att begränsa resurserna eftersom maskinerna inte behöver särskilt mycket minne eller processor för denna Lab. Därefter tillade jag insrällningarna för servern och de två klienterna i Ruby:

config.vm.define "server" do |server|
    server.vm.hostname = "vagrant-server"
    server.vm.network "private_network", ip: "192.168.56.20"
  end

  config.vm.define "client1" do |client1|
    client1.vm.hostname = "vagrant-client1"
    client1.vm.network "private_network", ip: "192.168.56.21"
  end

  config.vm.define "client2" do |client2|
    client2.vm.hostname = "vagrant-client2"
    client2.vm.network "private_network", ip: "192.168.56.22"
  end
end

Varje maskin fick ett eget Hostname och en egen statisk IP-adress. När konfigurationen var färdig kollade jag att filens syntax var korrekt genom:

vagrant validate

resultatet visade då att det var den.

![Vagrantfile och lyckad validering](screenshots/uppgift2/04-vagrantfile-configuration.png)


## 6. Nätverkskonfiguration

Här såg jag till att de tre nya virtuella maskinerna ska kunna kommunicera med varandra. Detta gjorde jag genom att använda Vagrantfile för att automatiskt konfigurera nätverk och ge varje maskin en statisk IP-adress. här använda jag avsiktligt andra IP-adresser än i uppgift 1 för att undvika IP-konflikter mellan de virtuella maskinerna. Även här tilldelade jag varje maksin två nätverkskort:

- eth0 (NAT): Ger maskinen tillgång till internet.
- eth1 (Host-only): Möjlig gör kommunikation mellan maskinerna och värddatorn via ett privat nätverk.

Det som är bra med en statisk IP-adress är att maskinerna behåller samma adress även efter omstart.Här hanterade Vagrant detta automatiskt och jag behövde inte konfigurera nätverkskorten manuellt som i uppgift 1.


## 7. Start av virtuella maskiner


När Vagrantfile var färdig och jag såg till att alla tidigare virtuella maskiner var avstängda, startade jag de tre nya virtuella maskinerna genom att köra: 

Vagrant up

Med detta kommando kunde Vagrant automatiskt skapa tre virtuella maskiner, tilldela RAM-minne och CPU, konfigurera nätverk och IP-adresser, tilldela värdnamn, skappa SSH-anslutningar och starta maskinerna. När processen va färdig kontrollerade jag maskinernas status (vagrant status) och resultatet visade:

server     running (virtualbox)
client1    running (virtualbox)
client2    running (virtualbox)

Alla tre virtuella maskiner hade skapats och var igång. 

![Status för samtliga virtuella maskiner](screenshots/uppgift2/05-vagrant-status.png)

Sedan kontrollerade jag även i VirtualBox att de tre nya maskinerna var igång

![Virtuella maskiner i VirtualBox](screenshots/uppgift2/06-virtualbox-machines.png)



## 8. Verifiering och nätverkstest

När alla tre virtuella maskinerna var igång ville jag kolla om de hade fått rätt värdnamn och IP-adresser samt att de kunde kommunicera med varandra. Jag anslöt först till servern genom vagrant ssh server och sedan körde jag kommandot: 

hostname
whoami
ip -br a

Resultatet visade att servern hade fått rätt värdnamn och IP-adress (192.168.56.20).

![SSH-anslutning till servern](screenshots/uppgift2/07-vagrant-server-ssh.png)

Jag avslutade anslutningen till servern med exit och anslöt sedan upprepade ovanstående process för klient 1. resultatet visade att Klient 1 hade fått rätt värdnamn och IP-adress (192.168.56.21). sedan genomförde jag ett ping-test för att kontrollera kommunikationen mellan servern och klient 1:

ping -c 4 192.168.56.20

Resultatet visade att alla fyra paket skickades och mottogs utan paketförlust, alltså fungerade kommunikationen med servern utmärkt.

![Nätverkstest från klient 1](screenshots/uppgift2/08-vagrant-client1-network.png)


därefter avslutade jag anslutningen till klient med exit och anslöt till klient 2 där jag repeterade ovanstående procedur: Resultatet visade att klient 2 hade också fått rätt värdnamn och IP-adress (192.168.56.22). Den här gången testade jag kommunikationen med servern och klient 1: 

ping -c 4 192.168.56.20
ping -c 4 192.168.56.21

![Nätverkstest från klient 2](screenshots/uppgift2/09-vagrant-client2-network.png)

Samtliga tester visade att Vagrant hade konfigurerat nätverket korrekt och att maskinerna kunde kommunicera med varandra via det privata nätverket. 

## 9. Resultat

sammanfattningsvis lyckade jag skapa tre virtuella maskiner, en server och två klienter, automatiskt med hjälp av Vagrant. 
Jag såg till att alla tre maskiner använder Oracle Linux 9 och har fitt egna värdnamnoch statisk IP-adresser. 
SSH-anslutningarna och nätverkstesterna visade att maskinerna var korrekt konfigurerade. 
Jämfört med uppgift 1 gick processen betydlingt snabbare och krävde mindre manuella steg. 
den största fördelen med Vagrant, utöver smidighet och snabbhet, är att jag kan återanvända samma Vagrantfile för att återskapa miljön vid behov. 
maskinerna är nu redo för uppgift 3, där Ansible ska användas för att automatisera installationen och konfigurationen av NFS. 























