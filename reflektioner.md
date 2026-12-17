# Reflektioner – Fildelare CorpIT

## Uppgift 0 – Uppvärmning

jag började uppgiften med att repetera mina tidigare kunskaper inom Git och och SSH. Sedan skapade jag en .gitignore för att undvika att känsliga och onödiga filer hamnar på Github. Jag tycker om att skapa ett alias för att lättare navigera till projektmappen. jag hamnade inte i någon svårighet här.

## Uppgift 1 - NFS

Under denna uppgift har jag lärt mig hur NFS fungerar och hur flera klienter kan dela filer via en gemensam server. Jag har också fått bättre kunskaper om nätverk, IP-adresser, kloning av virtuella maskiner och SSH.

Jag har lärt mig hur man använder brandväggar och filbehörigheter för att göra fildelningen säkrare. Under uppgiftens gång stötte jag på flera svårigheter. Eftersom jag hade klonat klient maskinerna från nfs-server hade alla samma maskinidentitet och SSH-värdnycklar.Jag fick generera nya maskin identiteter och SSH-nycklar för klienterna. När jag installerade Oracle Linux valde jag Minimal install för att spara på diskutrymme och resursanvändning, detta ledde till att vim saknades. jag fick då installera vim med dnf i samtliga 3 maskinerna. Ett annat problem jag stötte på var att klient 1 fick två IP-adresser, vilket jag löste genom att ändra nätverksinställningarna.

Till slut testade jag att fildelningen fungerade på alla tre maskiner, även efter omstart. Jag använde ChatGPT som stöd för att förstå olika begrepp, kommandon och lösa problem under arbetets gång.      

## Uppgift 2 - Vagrant

Uppgift 2 gick väldigt smidigt och snabbt i jämförelse med den manuella processen i uppgift 1. Den manuella installationen var dock inte helt onödigt, utan gav mig en bättre förståelse för vad Vagrant faktiskt automatiserar och hur mycket den förenklar processen. 

Med hjälp av en vagrantfile kunde jag skapa flera virtuella maskiner och bestämma hur mycket minne, processokraft och vilka IP-adresser de ska ha.

En svårighet som jag stötte på var att min SSH-nyckel från Windows inte var registrerad på GitHub. Detta löste jag genom att lägga till min befintliga publika SSH-nyckel.

Jag valde att använda andra IP-adresser än i uppgift 1 för att undvika IP-problem samt begränsade resurserna för att inte belasta värddatorn i onödan.

Jag har fått en bättre förståelse för Infrastructure as Code (IaC) och hur automatisering kan spara på tid, samtidigt som risken för mänskliga fel minskar och man kan enkelt återskapa infrastrukturen.

Jag använde AI som stöd för felsökning, förståelse av Vagrants som helhet och olika begrepp.

## Uppgift 3 - Ansible

Medans Vagrant skapade våra maskiner handlade uppgift 3 om att automatisera NFS-konfigurationen på de tre virtuella maskinerna via automatiseringsverktyget Ansible. Ännu en gång, ska vi i denna uppgift automatisera det som vi hade gjort manuellt i uppgift 1. 

Eftersom Ansible behöver en Control Node, en dator som styr andra maskiner (Managed Nodes), valde jag att använda min befintliga Oracle Linux VM (oracle-linux-dba26). Jag hade därmed fyra virtuella maskiner involverade i denna uppgift. Ansible behövde endast installeras på min Control Node.

Sedan konfigurerade jag nätverket genom att lägga till en Host-only-nätverksadapter och tilldela den en IP-adress. Jag skapade även ett SSH-nyckelpar för att möjliggöra automatisk anslutning till de andra maskinerna. 

Nästa steg innebar att skapa en inventory.ini-fil med en lista över de maskiner som Ansible skulle hantera. Jag installerade även extra verktyget ansible.posix för att hantera brandväggar och montering av filsystem.

Därefter skapade jag en playbook som innehöll instruktioner om vad Ansible skulle konfigurera. Slutresultatet blev en automatisk NFS-konfiguration med fungerande fildelning mellan de tre maskinerna. 

Jag kände att den här uppgiften var betydligt mer tidskrävande och utmanande än Vagrant-uppgiften. Den krävde mer förberedelse också i och med att det var ett nytt ämne som vi inte hade gått igenom på lektionerna. De största svårigheterna var portkonflikter och konfigurationen av brandväggen. 

Det viktigaste jag lärde mig från uppgift 3 var nog att automatisering inte alltid innebär mindre arbete. Tvärtom kan den kräva omfattande arbete i början, men när instruktionerna väl är skrivna kan samma arbete upprepas automatiskt. den sparar på tid i längden och minskar risker för mänskligta fel under manuellt arbete.

Jag använde youtube, google och AI som stöd för att förstå Ansible, felsöka problem samt förstå olika kommandon och begrepp.    

## Uppgift 4 - Samba

Samba var något helt nytt för mig och det var intressant att lära sig hur den fungerar och hur man kan dela filer mellan Linux och Windows, där en gemensam katalog kunde användas både av Linux-klienter via NFS och windows via Samba.

Denna uppgift kändes enklare och mer straighforward än uppgift 3. Det berodde nog på att jag kunde återanvända den befintliga servern och gemensamma katalogen. Jag lärde mig hur  windows kunde komma åt den delade katalogen utan attförsämra säkerheten eller behöva stänga av brandväggen och SELinux.  

Slutligen testade jag hela lösningen efter omstart av datorn, för att bekräfta att allt fungerade som den skulle, vilket det gjorde. 

Jag använde ChatGPT som stöd för konfiguration, felsökning och för att förstå de olika kommandon. 







