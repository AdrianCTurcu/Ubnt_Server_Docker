# 🖥️ Ubuntu Server + 🐳 Docker
## 🚀 Laborator Junior DevOps

Ghid pentru configurarea rețelei și instalarea Docker Engine, Git și Docker Compose pe Ubuntu Server. Sistemul identificat în laborator este **Ubuntu 26.04.1 LTS**, hostname **devops**, utilizator **viking**.

## 🏠 Serverul fizic din laborator

| Element | Configurație confirmată |
|---|---|
| Gazdă | PC fizic cu Ubuntu, accesibil în rețeaua locală |
| IPv4 LAN observat | 192.168.1.130 |
| Adresă bridge Docker observată | 172.17.0.1 |
| SSH / PuTTY | 192.168.1.130, port 22, utilizator viking |
| Portainer după instalare | https://192.168.1.130:9443 |
| Test Docker | Hello from Docker! confirmat în terminal |
| Compose | v5.8.1 afișat în terminal |

Adresa 172.17.0.1 aparține rețelei interne Docker. Pentru conectarea de pe alt calculator folosește adresa LAN 192.168.1.130. Pe un alt server folosește IP-ul lui real. O adresă obținută prin DHCP se poate schimba. Pentru o adresă stabilă poți configura o rezervare DHCP în router.

**Pe acest PC fizic nu avem VirtualBox și nu configurăm Port Forwarding pentru acces din LAN.** Secțiunea despre VirtualBox de mai jos este o alternativă pentru un laborator în VM. Calculatorul Windows și serverul trebuie să se poată comunica în rețeaua locală.

Aceste instrucțiuni se execută în consola Ubuntu sau într-o sesiune SSH/PuTTY. Ai nevoie de un cont cu sudo și de acces la internet pentru instalarea pachetelor.

```text
💻 Windows · PuTTY / VS Code
       │ SSH
       ▼
🖥️ Ubuntu Server · devops
       ├── 🌐 Rețea configurată prin Netplan
       ├── 🐙 Git
       └── 🐳 Docker Engine
              └── 📦 Containerele aplicațiilor
```

## 🔎 1. Identifică sistemul și placa de rețea

```bash
cat /etc/os-release
hostname
whoami
ip -br link
ip -br address
ip route
ls -l /etc/netplan/
sudo netplan get
```

În laborator folosim Ubuntu, deci managerul de pachete este **apt**. Comanda dnf folosită anterior pentru Amazon Linux nu se aplică acestui server.

Interfața Ethernet poate avea numele **enp0s3**, **ens18** sau **eno1**. Folosește numele afișat pe serverul tău. Interfața lo este loopback.

## 🔌 2. Conectează adaptorul

### 🖥️ Server fizic

Conectează cablul Ethernet între server și router sau switch. Linux trebuie să detecteze placa înainte să îi poți configura IP-ul. Dacă nu apare în ip -br link, verifică hardware-ul și driverul.

### 📦 Mașină virtuală în VirtualBox

Cu VM-ul oprit normal, deschide **Settings → Network → Adapter 1**. Bifează **Enable Network Adapter** și **Cable Connected**.

| Mod | Cum îl folosești |
|---|---|
| NAT | VM-ul poate ieși pe internet. Accesul din Windows se face prin Port Forwarding. |
| Bridged Adapter | VM-ul primește IP din rețeaua locală dacă există DHCP. Selectează adaptorul fizic activ al gazdei. |
| Host-only Adapter | Comunicare între gazdă și VM. DHCP trebuie activat în rețeaua VirtualBox sau configurezi IP static. Internetul necesită altă rută. |

Setarea dhcp4 cere o adresă unui server DHCP existent. Nu creează un serviciu DHCP.

## 🌐 3. Activează DHCP IPv4 cu Netplan

Exemplul folosește **enp0s3** și renderer-ul **networkd**. Adaptează numele și păstrează renderer-ul existent dacă sistemul folosește NetworkManager. Pentru Wi-Fi sunt necesare și setările wireless.

Înainte de modificări, salvează configurația:

```bash
sudo cp -a /etc/netplan "/etc/netplan-backup-$(date +%Y%m%d-%H%M%S)"
```

Verifică fișierele și editează-l pe cel care definește interfața. Numele de mai jos este un exemplu:

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Dacă nu există o definiție pentru interfață, poți crea /etc/netplan/01-network.yaml. Netplan combină fișierele YAML, deci evită definiții contradictorii.

Pentru un server cu o singură interfață Ethernet:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: true
```

Înlocuiește enp0s3 cu numele real și folosește spații pentru indentare. Păstrează configurația celorlalte interfețe. Dacă treci complet de la static la DHCP, elimină din definiția acestei interfețe adresele, rutele și DNS-urile statice care nu mai sunt necesare.

În nano salvezi cu **Ctrl+O → Enter → Ctrl+X**. Adaptează calea din comanda chmod la fișierul editat:

```bash
sudo chmod 600 /etc/netplan/50-cloud-init.yaml
sudo netplan generate
sudo netplan try --timeout 120
```

Fă schimbarea din consola fizică sau VirtualBox când este posibil. Verifică accesul și confirmă cu Enter înainte de expirarea testului. Fără confirmare, Netplan încearcă revenirea la configurația precedentă. Dacă pierzi SSH, verifică rezultatul în consolă.

Dacă fișierul este generat de cloud-init, citește avertismentul din antet. Poate fi rescris. Stabilește cine gestionează rețeaua înainte să dezactivezi acel mecanism.

## ✅ 4. Verifică IP-ul, ruta și DNS-ul

```bash
ip -br address
ip route
resolvectl status
getent hosts download.docker.com
```

Caută o adresă IPv4, o rută default pentru internet și un răspuns DNS.

| Problemă | Verificare |
|---|---|
| Interfața nu apare | Placă, driver sau adaptorul virtual |
| Interfața apare DOWN | Cablu și Cable Connected. Temporar poți folosi sudo ip link set enp0s3 up |
| Nu primești IPv4 | DHCP disponibil și numele corect în Netplan |
| Ai IPv4, fără acces extern | Ruta default și accesul permis de rețea |
| Numele nu se rezolvă | resolvectl status și DNS |
| Configurația nu se aplică | sudo netplan generate și sudo journalctl -u systemd-networkd -b --no-pager |

## 🔐 5. Acces SSH din Windows

Dacă SSH nu este instalat, din consola Ubuntu:

```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
```

Pentru un server fizic sau Bridged, folosește în PuTTY **IP-ul Ubuntu**, port **22**, protocol **SSH**, utilizator **viking** sau contul tău real. Dacă firewall-ul este activ, permite SSH potrivit regulilor rețelei înainte să te bazezi pe conexiune.

Pentru **VirtualBox NAT**, adaugă regula TCP cu Host IP 127.0.0.1, Host Port 2222, Guest IP gol și Guest Port 22. În PuTTY folosește 127.0.0.1 și portul 2222. Nu adăuga această redirecționare pe router pentru laboratorul local.

## 🐳 6. Instalează Docker din depozitul oficial

### 🧰 Pregătește pachetele și cheia depozitului

Pe o instalare nouă:

```bash
sudo apt update
sudo apt install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Dacă ai instalat anterior docker.io, podman-docker, containerd sau alte pachete Docker din Ubuntu, verifică [secțiunea oficială despre pachetele incompatibile](https://docs.docker.com/engine/install/ubuntu/#uninstall-old-versions) înainte să continui. În captura laboratorului Docker nu era instalat.

### 📥 Configurează sursa APT

Copiază tot blocul, inclusiv ultimul EOF:

```bash
sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Comanda citește versiunea și arhitectura serverului. Pe Ubuntu 26.04, numele distribuției este resolute. Folosește această procedură pe versiuni Ubuntu acceptate de Docker.

### 🚀 Instalează Engine, Buildx și Compose

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

| Pachet | Rol |
|---|---|
| docker-ce | Docker Engine, serviciul care rulează containerele |
| docker-ce-cli | Comanda docker |
| containerd.io | Componentă pentru execuția containerelor |
| docker-buildx-plugin | Construirea imaginilor |
| docker-compose-plugin | Gestionarea aplicațiilor definite în Compose YAML |

## 🧪 7. Testează Docker

```bash
sudo systemctl is-active docker
sudo docker version
sudo docker run --rm hello-world
sudo docker compose version
git --version
sudo docker ps
```

Rezultatul așteptat este serviciul active, versiunile client/server Docker și mesajul Hello from Docker. Containerul de test se termină și este eliminat prin --rm. Imaginea descărcată rămâne locală. Un tabel docker ps gol este normal dacă nu ai alte aplicații pornite.

Păstrăm sudo pentru comenzile Docker. Nu este necesar să modifici permisiunile socketului pentru acest ghid.

## 🩺 8. Erorile întâlnite în laborator

| Mesaj | Cauză și soluție |
|---|---|
| dnf: command not found | Serverul este Ubuntu. Folosește apt și depozitul Docker pentru Ubuntu. |
| Unit docker.service does not exist | Docker nu a fost instalat. Rezolvă întâi instalarea pachetelor. |
| docker: command not found | Executabilul lipsește. Verifică rezultatul apt install. |
| Cannot connect to the Docker daemon | Verifică sudo systemctl status docker și sudo journalctl -u docker -b --no-pager. |
| Permission denied la docker.sock | Folosește sudo. Nu aplica chmod 777 pe socket. |
| Descărcările eșuează | Verifică IP, rută, DNS și mesajele concrete din apt sau curl. |

## 🐳 9. Instalează Portainer Community Edition

Portainer este interfața web pentru containerele, imaginile, volumele și rețelele Docker ale serverului. La prima verificare, docker ps a afișat numai antetul tabelului. Acest lucru înseamnă că nu erau containere active.

În PuTTY, pe Ubuntu, verifică întâi dacă există deja Portainer:

```bash
sudo docker ps -a --filter name=portainer
```

Dacă nu există containerul, creează volumul pentru configurație și pornește aplicația:

```bash
sudo docker volume create portainer_data
sudo docker run -d \
  --name portainer \
  --restart=always \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:lts
```

| Opțiune | Rol |
|---|---|
| -d | Rulează în fundal și afișează ID-ul containerului |
| --name portainer | Atribuie numele containerului |
| --restart=always | Configurează repornirea automată |
| -p 9443:9443 | Publică interfața HTTPS pe portul serverului 9443 |
| docker.sock | Permite administrarea Docker de către Portainer |
| portainer_data:/data | Păstrează configurația când containerul este recreat |
| portainer/portainer-ce:lts | Imaginea Portainer Community Edition, canalul LTS |

Socketul Docker oferă acces administrativ asupra containerelor și gazdei. Protejează contul Portainer și păstrează accesul în rețeaua laboratorului.

Dacă primești o eroare că numele există deja, inspectează containerul. Dacă este oprit, poți porni instanța existentă cu sudo docker start portainer.

### 🌐 Deschide interfața din Windows

Verifică în PuTTY:

```bash
sudo docker ps --filter name=portainer
hostname -I
```

Din browserul Windows accesează **[Portainer pe serverul fizic](https://192.168.1.130:9443/)**. Portainer folosește implicit un certificat autosemnat. La avertismentul HTTPS verifică adresa și continuă pentru acest serviciu local recunoscut.

Nu folosi 127.0.0.1 în browserul altui PC. Aceasta ar indica acel PC, nu serverul Ubuntu. Nu este necesară o regulă pe router pentru acces în aceeași rețea locală.

### 🔐 Creează administratorul și obține Setup token

1. În pagina New Portainer installation alege numele administratorului, de exemplu admin.
2. Introdu și confirmă o parolă de minimum 12 caractere.
3. Dacă apare câmpul Setup token, obține valoarea din PuTTY:

```bash
sudo docker logs portainer 2>&1 | grep -i token
```

4. Copiază numai valoarea tokenului în câmpul Setup token și apasă **Create user**.
5. Alege **Get Started → local → Containers** pentru a vedea containerele acestui server.

Tokenul și parola nu se salvează în Git, README sau capturi publice. Dacă configurarea inițială a expirat, repornește Portainer cu sudo docker restart portainer, reîncarcă pagina și consultă cel mai recent jurnal în privat. Nu reseta volumul cu date pentru a remedia un timeout.

## 🩺 10. Verifică accesul la Portainer

În PowerShell pe Windows:

```powershell
Test-NetConnection 192.168.1.130 -Port 9443
Start-Process 'https://192.168.1.130:9443/'
```

Dacă portul nu răspunde, verifică întâi în PuTTY:

```bash
sudo docker ps -a --filter name=portainer
sudo docker inspect --format '{{.State.Status}}' portainer
sudo docker port portainer
sudo ufw status
```

Consultă sudo docker logs --tail 50 portainer în privat. Jurnalul poate conține tokenul inițial. Confirmă că IP-ul serverului este încă 192.168.1.130 și că nu există o separare între clienți în rețeaua Wi-Fi. Dacă un firewall filtrează accesul, adaptează regulile la rețeaua ta. Porturile publicate de Docker interacționează cu regulile firewall ale gazdei. Vezi [documentația Docker pentru filtrarea traficului](https://docs.docker.com/engine/network/packet-filtering-firewalls/).

## 🌤️ 11. Instalează Meteo Zărnești + curs valutar din GitHub

🚀 **Confirmat în laborator:** aplicația a fost construită și pornită pe PC-ul fizic Ubuntu. Pagina este accesibilă din browser la **[http://192.168.1.130:8082/](http://192.168.1.130:8082/)**.

| Componentă | Valoare |
|---|---|
| Cod sursă | [AdrianCTurcu/Docker_Python_meteo](https://github.com/AdrianCTurcu/Docker_Python_meteo) |
| Director Ubuntu | /home/viking/proiecte/meteo-app |
| Imagine construită local | meteo-app:1.1 |
| Container | meteo-app |
| Mapare Docker | 8082 pe Ubuntu → 5000 în container |
| Aplicație | Python și Flask, cu vreme de la Open-Meteo și curs EUR/USD în RON prin Frankfurter |

### 📥 Clonează proiectul în PuTTY

Pe o instalare nouă, cu directorul destinație liber:

```bash
mkdir -p ~/proiecte
git clone https://github.com/AdrianCTurcu/Docker_Python_meteo.git ~/proiecte/meteo-app
cd ~/proiecte/meteo-app
ls -la
```

Dacă directorul există deja, verifică ce conține înainte să continui. Git descarcă sursele, Dockerfile și documentația. Imaginea Docker se construiește pe server din aceste fișiere.

### 🔐 Autentificare pentru repository privat

În laborator, GitHub a solicitat autentificare, iar clonarea a reușit după folosirea unui token.

1. În GitHub deschide [crearea unui Fine-grained Personal Access Token](https://github.com/settings/personal-access-tokens/new).
2. Alege numele Ubuntu-Meteo și o expirare scurtă, de exemplu 7 zile.
3. La Resource owner selectează AdrianCTurcu. La Repository access selectează numai Docker_Python_meteo.
4. Adaugă permisiunea Repository permissions → Contents → Read-only și generează tokenul.
5. La promptul Git din PuTTY folosește AdrianCTurcu drept username și tokenul drept password. Parola contului GitHub nu se folosește pentru această operație HTTPS.

Tokenul nu apare când îl lipești în terminal. Păstrează-l în vault și nu îl include în URL, cod, README sau capturi. Un secret salvat într-un mediu nu se transmite automat în sesiunea PuTTY a altui server. Pentru un repository public, clonarea poate funcționa fără token.

### 🐳 Construiește și pornește aplicația

Din directorul proiectului în Ubuntu:

```bash
cd ~/proiecte/meteo-app
sudo docker build -t meteo-app:1.1 .
```

După terminarea cu succes a construirii, verifică dacă numele este liber cu sudo docker ps -a --filter name=meteo-app. Pentru prima pornire:

```bash
sudo docker run -d \
  --name meteo-app \
  --restart unless-stopped \
  -p 8082:5000 \
  meteo-app:1.1
```

Dacă instanța există și este oprită, folosește sudo docker start meteo-app. Nu repeta docker run pentru același nume.

### 🌐 Accesează și verifică

În PuTTY:

```bash
sudo docker ps --filter name=meteo-app
sudo docker logs --tail 30 meteo-app
curl -i http://127.0.0.1:8082/api/weather
curl -i http://127.0.0.1:8082/api/currency
```

Din Windows, în aceeași rețea locală, deschide **http://192.168.1.130:8082/**. Folosește HTTP. Pentru Portainer adresa este separată, **https://192.168.1.130:9443/**, cu HTTPS.

Nu este necesar Port Forwarding pentru acest server fizic. În Portainer găsești instanța în **local → Containers → meteo-app**. Aceasta a fost creată cu docker run, separat de stivele Compose.

⏱️ Pagina verifică vremea la 30 s. Cursul valutar se verifică la o oră și folosește cache în memorie. VM-ul din laboratorul precedent și acest PC fizic sunt instalări independente ale aceleiași aplicații.

Serverul trebuie să poată ieși pe internet către Open-Meteo și Frankfurter pentru date noi. Pagina poate fi accesibilă local chiar dacă unul dintre furnizori este temporar indisponibil. Serverul Flask folosit aici este destinat laboratorului.

### 🔄 Administrare

| Acțiune | Comandă |
|---|---|
| Oprire | sudo docker stop meteo-app |
| Pornire | sudo docker start meteo-app |
| Repornire | sudo docker restart meteo-app |
| Jurnal în timp real | sudo docker logs -f meteo-app |

Modificările surselor sau un git pull nu actualizează automat containerul. Pentru publicarea unui cod nou trebuie construită o nouă imagine și recreat containerul. [Ghidul aplicației](https://github.com/AdrianCTurcu/Docker_Python_meteo#readme) descrie și actualizarea cu posibilitate de revenire. Numele de container și metoda de deployment trebuie adaptate acestei instalări cu docker run.

## 📚 Surse și starea ghidului

- [Ubuntu Server · configurarea rețelei](https://documentation.ubuntu.com/server/explanation/networking/configuring-networks/)
- [Netplan · tutorial](https://netplan.readthedocs.io/en/stable/netplan-tutorial/)
- [Docker Engine · instalare oficială Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Portainer CE · instalare pe Docker în Linux](https://docs.portainer.io/start/install-ce/server/docker/linux)

Ghidul este adaptat după identificarea Ubuntu 26.04.1 LTS și adresele comunicate din laborator. Instalarea Docker este confirmată prin testul hello-world și versiunea Compose v5.8.1. Clonarea proiectului meteo, pornirea containerului și accesul în browser au fost confirmate de utilizator. Pașii Portainer și obținerea tokenului au fost furnizați. Finalizarea contului Portainer nu a fost confirmată separat. Configurația exactă a fișierului Netplan și numele interfeței nu au fost verificate pe server. Adaptează exemplele înainte de execuție.
