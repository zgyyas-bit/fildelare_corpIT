# Uppgift 4 - Samba


## 1. Syfte

Meningen med uppgift 4 var att göra så att den befintliga NFS-katalogen blir tillgänglig även från Windows med hjälp av en programvara som heter Samba. I Samba används nätverksprotokollet SMB (Server Message Block) tillskillnad för Linux-klieter som använder nätverksprotokollet NFS (Network File System). 

Jag kunde återanvända vagrants skapade server och två Linux-klienterna som hade konfigurerats med Ansible i tidigare uppgifter. 

trots att de använder olika protokoll för fildelning (SMB respektive NFS) var målet att Windows och Linux-klienterna ska kunna komma åt samma filer på servern. 

## 2. Installation av Samba

Jag startade de befintliga Vagrant-maskinerna från Git Bash i Windows:

vagrant up

Därefter anslöt jag till servern:

vagrant ssh server

Jag installerade Samba på servern med följande kommando:

sudo dnf install -y samba

För att kontrollera att installationen lyckades körde jag:

smbd --version

Resultatet visade att Samba version 4.24.5 var installerad.

Samba gör det möjligt för Windows att komma åt filer och kataloger på en Linux-server genom protokollet SMB.

## 3. Konfiguration av Samba

Den befintliga katalogen gjordes tillgänglig via Sama genom några ändringar i konfigurationsfilen:

sudo vi /etc/samba/smb.conf

Längst ner i filen lade jag till följande konfiguration:

[shared]
    path = /srv/nfs/shared
    browseable = yes
    read only = no
    valid users = vagrant

 Med det menas att katalogen /srv/nfs/shared ska vara synlig i nätverket under namnet shared och endast användare från vagrant ska ha tillgång till att läsa och skriva filer i katalogen, med tillåteslen av  filsystemets behörigheter förstås. 

För att kontrollera att konfigurationen var korrekt körde jag:

testparm -s

Resultatet visade att konfigurationsfilen kunde läsas in utan konfigurationsfel.

Genom att återanvända katalogen /srv/nfs/shared behöver jag inte skapa en separat katalog för Windows. Alla klienter kan alltså komma åt samma filer på servern. 

## 4. Användare och Säkerhetsinställningar

För att komma åt den delade katalogen från Windows behövde jag tillåta Samba-trafik genom brandvägg. Jag använde vagrant som Samba-användare. Detta genom följande kommando:

sudo smbpasswd -a vagrant

Därefter fick jag ange och bekräfta ett lösenord för Samba-användaren.

Denna inställning gör att man måste identifiera sig med användarnamn och lösenord för att få tillgång till den delade katalogen från Windows.Efter brandväggen var löst var jag tvungen att ta itu med en annan lager av säkerhet i Linux, nämligen SELInux (Security-Enhanced Linux).  

Jag kontrollerade att SELinux var aktiv med kommandot: 

getenforce

Resultatet visade Enforcing.

För att ge Samba tillgång till den delade katalogen körde jag:

sudo semanage fcontext -a -t samba_share_t "/srv/nfs/shared(/.*)?"
sudo restorecon -Rv /srv/nfs/shared

Det första kommandot talar om för SELinux att katalogen får användas av Samba. Det andra kommandot tillämpar inställningen.

På detta sätt kunde jag tillåta fildelning utan att behöva stänga av brandväggen eller SELinux.

## 5. Start av Samba-tjänsten

Efter konfigurationen, startade jag Samba-tjänsten med kommandot:
 
sudo systemctl enable --now smb

Detta startar Samba direkt och ser dessutom till att tjänsten startas automatiskt vid varje omstart av servern.

För att kontrollera att tjänsten var igång körde jag:

systemctl is-active smb

Resultatet visade active, vilket betyder att Samba-tjänsten var igång.

Servern var nu redo att ta emot anslutningar från Windows.

## 6. Anslutning från Windows

Den delade katalogen kunde jag komma åt i Windows genom att öppna utförskaren i Windows och Skriva följande sökväg i adressfältet:

\\192.168.56.20\shared

IP-adressen tillhör Vagrant-servern och shared är namnet på den delade katalogen i Samba.

Jag kunde nu se de filer som tidigare hade skapats på servern och de två Linux-klienterna.

![Åtkomst till delad katalog från Windows](screenshots/uppgift4/01-samba-windows-access.png)

Detta bekräftade att Windows kan komma åt samma delade katalog som Linux-klienterna, men genom SMB istället för NFS.

## 7. Testning och verifiering

Jag testade om Windows även kunde skriva till den delade katalogen genom att skapa en txtfil med namnet windows.txt direkt från utforskaren. I filen skrev jag: Denna fil skapades I Windows.

Därefter kontrollerade jag filens innehåll på servern:

cat /srv/nfs/shared/windows.txt

Jag kontrollerade sedan samma fil på båda Linux-klienterna:

cat /mnt/nfs/shared/windows.txt

Båda klienterna kunde läsa filen och dess innehåll.

![Verifiering av fildelning mellan Windows och Linux](screenshots/uppgift4/02-samba-nfs-verification.png)

Jag såg också till att stänga av allt och starta om datorn samt de tre virtuella maskinerna med vagrant up.

På servern kontrollerade jag att båda tjänsterna var aktiva och inställda på automatisk start:

systemctl is-active nfs-server smb
systemctl is-enabled nfs-server smb

Resultaten visade active och enabled för båda tjänsterna. Allt fungerade utan några problem. 

## 8. Resultat

Vid uppgiftens slut har jag nu en fungerande fildelningslösning där både Widows och Linux kan komma åt samma delade katalog på servern. 

Linux-klienterna använder NFS medan Windows använder SMB genom Samba. Filerna lagras på samma server och blir tillgängliga för alla klienter. 

Lösningen fungerar även efter omstart av datorn utan att någon ny konfiguration behövs. Brandväggen och SELinux är fortfarande aktiva. 

Genom att återanvända den befintliga servern och katalogen kunde jag utöka fildelningslösningen utan att behöva skapa ytterligare virtuella maskiner. 


