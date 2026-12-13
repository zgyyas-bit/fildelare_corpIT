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

## Uppgift 4 - Samba

