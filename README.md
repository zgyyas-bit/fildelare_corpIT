# fildelare_corpIT


## Introduktion och syfte

CorpIT vill ersätta Microsoft OneDrive med en intern fildelningslösning där företagets information lagras på en egen server. 

Meningen med detta projekt är att skapa en fungerande och säker fildelningslösning som fungerar för både Linux- och Windows-användare.

Projektet deldes upp i fyra steg, från manuell konfiguration, till automatisering och fildelning mellan olika operativsystem. 

## Verktyg och metod

Oracle Linux - Operativsystem för server och klienter
Virtualbox - Skapande och hantering av virtuella maskiner
NFS - fildelning mellan Linux-maskiner
Vagrant - Automatiserat skapande av virtuella maskiner
Ansible - Automatiserad installation och konfiguration
Samba - fildelning mellan Linux och Windows
Git och GitHub - versionshantering och dokumentation


## Uppgift 1 - Manuell NFS-konfiguration

I Uppgift 1 skapade jag tre virtuella maskiner i VirtualBox med Oracle Linux: en NFS-server och två Linux-klienter. 

Jag konfigurerade nätverket, installerade NFS och skapade en gemensam katalog på servern. Därefter monterade jag katalogen på båda klienterna.

Genom att skapa, flytta och läsa testfiler från samtliga maskiner verifierade jag att fildelningen fungerade. 

Maskin              IP-adress
nfs-server          192.168.56.10
nfs-klient1         192.168.56.11
nfs-klient2         192.168.56.12

![Verifiering av NFS-fildelning](screenshots/uppgift1/01-nfs-verification.png)

Skärmbilden visa att NFS-servern och båda Linux-klienterna hat tillgång till samma sex filer i den delade katalogen.

## Uppgift 2 - Vagrant

Istället för att skapa virtuella maskiner manuellt som i uppgift 1, använde jag Vagrant här för att automatisera processen.

I en Vagrantfile definierade jag tre virtuella maksiner med operativsystem, RAM-inne, antal processorkärnor och IP-adresser.

Med kommandot vagrant up kunde jag skapa soch starta samtliga maskiner. 


Maskin              IP-adress

vagrant-server      192.168.56.20
vagrant-client1     192.168.56.21
vagrant-client2     192.168.56.22

Skärm bilden visar att samtliga tre virtuella maskiner är igång. 

Vagrant sparar tid, minskar risken för manuella fel och gör det möjligt att återskapa samma miljö. 

![Samtliga tre Vagrant maskiner igång](screenshots/uppgift2/05-vagrant-status.png)


## uppgift 3 - Ansible (BONUS)

Jag använde Ansible för att automatisera installationen och konfigurationen av NFS på de tre virtuella maskinerna som skapades med Vagrant. 

Jag använde min befintliga Oracle Linux-VM som Control Node för att styra servern och klienterna via SSH.

Men en Inventory-fil bestämde jag vilka maskiner som skulle hanteras och med en playbook angav jag vilka uppgifter Ansible skulle utföra.

![Ansible kan kommunicera med samtliga maskiner](screenshots/uppgift3/06-ansible-ping.png)

skärmbilden vissar att Ansible kommunicerar framgångsrikt med servern och de två klienterna där alla svarar med Success och pong. 

![Linux klienterna kan läsa innehållet i delad katalog](screenshots/uppgift3/16-ansible-final-verification.png)


## Uppgift 4 - Samba (BONUS)

För att även Windows-användare skulle få tillgång till den delade katalogen installerade och konfigurerade jag Samba på den befintliga NFS-servern.

Windows använder SMB för att komma åt katalogen medan Linux-Klienterna använder NFS. 

![Samba windows access](screenshots/uppgift4/01-samba-windows-access.png)

Skärm bilden visar att Windows kan komma åt filerna på Linux-servern direkt från utforskaren. 

![Filer skapad i windows kan delas med Linux-klienter](screenshots/uppgift4/01-samba-nfs-verification.png)
'Skärmbilden visar att en fil som skapades i Windows även kan läsas av Linux-klienterna.

Jag gjorde också ett omstartstest för att säkerställa att fildelningen fortfarande fungerade utan att behöva konfigurera något på nytt. 

## Slutsats

Projektet resulterade i en fungerande intern fildelningslösning för CorpIT där både Linux- och Windows-användare kan komma åt filer på en gemensam server. 

Genom Vagrant och Ansible kunde jag automatisera skapandet och konfigurationen av virtuella maskiner, vilket sparar tid och minskar risken för manuella fel. 

Med Samba kunde jag även inkludera Windows-användare i fildelningslösningen.

Alla funktioner har testats och verifierats. Brandväggen och SELinux har behållits aktiva för bättre säkerhet. 
















