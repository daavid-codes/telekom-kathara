# Kathará ZH – megoldási útmutató és parancs-puska

Feladat: [[Kathará gyakorló ZH _ ELTE Moodle]] · Online változat: [Claude doc](https://claude.ai/artifact/PRdmrawMdgEMNJipFJjALU)

## Hogyan használd ezt a jegyzetet

A gyakorló ZH (kód: `ZF49zydLb93S`) teljes megoldása, feladatonként: mit kell beírni, melyik eszközön, és miért működik. Ezekkel a parancsokkal az ellenőrző 20/20 pontot adott.

**Keresés ZH közben (Ctrl+F):** minden fejezet elején van egy `#címke`. Ezekre keress:

| Címke | Mit találsz ott |
| --- | --- |
| `#CIMTERV` | Melyik eszköz melyik interfészén milyen IP van |
| `#MUNKAMENET` | `tests.py start / check / stop`, belépés az eszközbe, beadás |
| `#IP` | 1–2. feladat: címek beállítása (`ip addr`) |
| `#DHCP` | 3. feladat: kea szerver az r4-en, `dhclient` a PC-ken |
| `#DEFAULT` | 4. feladat: alapértelmezett útvonal a pc3-on és a pc4-en |
| `#ROUTE` | 5. feladat: statikus útvonalak mind a négy routeren |
| `#TUZFAL` | 6. feladat: echo-reply tiltás az r2-n |
| `#NAT` | 7–8. feladat: MASQUERADE az r4-en és az r2-n |
| `#DNAT` | 9. feladat: port forwarding az r1-en |
| `#TESZT` | ping, traceroute, links, tcpdump, listázó parancsok |
| `#HIBA` | Tünet → ok → javítás táblázat |
| `#MINDEN` | A teljes megoldás eszközönként, egyben bemásolható |

Ha a ZH-n más változatot kapsz (más IP-k, más eszközök), a parancsok szerkezete ugyanaz: csak a címeket, interfészeket és hálózatokat cseréld a saját topológiád szerint. Ehhez minden fejezetben ott az általános forma is (`<...>` jelöli a cserélendő részt).

## Topológia és címterv `#CIMTERV`

Hat hálózat van, négy router láncban köti össze őket: r4 – r3 – r2 – r1. A pc1 és a pc2 DHCP-vel kap címet az r4-től, a pc3 és a pc4 címe statikus.

![[kathara-zh-topologia.png]]

A vonal melletti `.x` a cím utolsó bájtja az adott hálózatban; a bal oldali szürke szöveg azt mutatja, melyik routeren melyik feladat van.

| Eszköz | Interfész | IP-cím / maszk | Hálózat | Mi van a túloldalon |
| --- | --- | --- | --- | --- |
| pc1 | eth0 | DHCP (.101 vagy .102) | 172.23.200.0/24 | sw2 → r4 |
| pc2 | eth0 | DHCP (.101 vagy .102) | 172.23.200.0/24 | sw3 → r4 |
| r4 | eth0 | 172.23.200.1/24 | 172.23.200.0/24 | sw1 (pc1, pc2 felé) |
| r4 | eth1 | 64.122.52.2/24 | 64.122.52.0/24 | r3 eth0 |
| r3 | eth0 | 64.122.52.1/24 | 64.122.52.0/24 | r4 eth1 |
| r3 | eth1 | 98.208.131.1/24 | 98.208.131.0/24 | r2 eth2 |
| r2 | eth2 | 98.208.131.2/24 | 98.208.131.0/24 | r3 eth1 |
| r2 | eth1 | 218.112.156.1/24 | 218.112.156.0/24 | r1 eth1 |
| r2 | eth0 | 172.23.110.254/24 | 172.23.110.0/24 | pc4 |
| pc4 | eth0 | 172.23.110.100/24 | 172.23.110.0/24 | r2 eth0 |
| r1 | eth1 | 218.112.156.2/24 | 218.112.156.0/24 | r2 eth1 |
| r1 | eth0 | 172.23.49.254/24 | 172.23.49.0/24 | pc3 |
| pc3 | eth0 | 172.23.49.100/24 | 172.23.49.0/24 | r1 eth0 |

**Az ábra rövidítése:** a vonal mellett álló `.2` azt jelenti, hogy a cím a vonal hálózatából jön, az utolsó bájt 2. Például az r4 és az r3 közötti `64.122.52.0/24` vonalon az r4 oldalán `.2` áll, tehát az r4 eth1 címe `64.122.52.2/24`.

**Melyik interfész hova megy, ha az ábra nem egyértelmű?** A `lab/lab.conf` fájlban az `r2[1]="r1r2"` sor azt jelenti: az r2 **eth1** interfésze az `r1r2` nevű ütközési tartományban van, vagyis az r1 felé néz. A szögletes zárójelben lévő szám az eth sorszáma. Futás közben az eszközön az `ip -br link` mutatja az interfészeket.

**A switchekkel nincs dolgod.** Az sw1, sw2 és sw3 indításkor bridge-et (`br0`) kap, bekapcsolt STP-vel. A három switch háromszöget alkot, ami hurok; ezt az STP vágja el, ezért nem szabad kikapcsolni. Mivel a switchek a 2. rétegben dolgoznak, IP-cím sem kell rájuk.

## ZH munkamenet: indítás, belépés, ellenőrzés, beadás `#MUNKAMENET`

Két terminálablak kell: az egyikben a csomag gyökérmappájában (ahol a `tests.py` van) futtatod a `tests.py` parancsait, a másikban (vagy továbbiakban) a `lab` mappából lépsz be az eszközökbe.

```bash
# 1. ablak – a csomag mappájában (Docker Desktop fusson!)
python tests.py start              # elindítja a hálózatot (kathara lstart); első alkalommal Docker-képet épít
python tests.py check ZF49zydLb93S # rögzíti az állapotot, értékel, kiírja a Moodle-kódokat
python tests.py stop               # leállítja a hálózatot (kathara lclean)

# 2. ablak – a lab mappában
cd lab
kathara connect r4                 # Linux / Mac
.\connect.bat r4                   # Windows (PowerShell)
exit                               # kilépés az eszközből (a hálózat fut tovább)
```

**Mit csinál a háttérben?**

- `start`: ha még nincs `telkom_labor` Docker-kép, felépíti (kathara/frr + kea DHCP, apache2, bind9), majd minden eszközt külön konténerként elindít. Minden eszköz indításkor lefuttatja a `shared.startup`-ot, ami beállítja a felvevőt (`zh_rec`).
- A felvevő minden Enter után naplózza a kiadott parancsot és az eszköz teljes állapotát (interfészek, route-ok, iptables, kea, DHCP-bérlet) a `lab/shared/<eszköz>.log` fájlba, a sima parancstörténetet pedig a `lab/shared/<eszköz>.startup` fájlba. Az értékelő ezekből dolgozik.
- `check`: lekéri minden futó eszköz aktuális állapotát, majd egy `python:3.12-slim` konténerben lefuttatja az értékelőt. Kiírja feladatrészenként, hány tétel helyes, és a hozzá tartozó kódot.
- `stop`: a konténerek leállnak, a futó beállítások elvesznek, de a `lab/shared` naplói megmaradnak. Amit korábban már helyesen beállítottál, az továbbra is pontot ér.

**Szabályok, amik pontot érnek:**

- A `lab/shared` mappát ne töröld, és a fájljait ne szerkeszd kézzel.
- A parancsokat az eszköz terminálján belül add ki (`kathara connect` / `connect.bat`), mert csak így naplózódnak.
- A kód kis- és nagybetűre érzékeny, pontosan másold ki.
- A Moodle-kód attól függ, hány tétel helyes. A végén mindig futtasd le újra a `check`-et, és a **legutolsó** kódokat írd be.
- A végén a `lab/shared` mappát tömörítsd `.zip`-be, és töltsd fel a 2. kérdéshez (max. 1 MB).
- A `tesztek` mappa kódját nem szabad visszafejteni.

**Apple Silicon Mac:** a Docker Desktopban kapcsold be a Settings → General → *Use Rosetta for x86_64/amd64 emulation* opciót, különben a `check` nem fut le.

## 1–2. feladat: IP-címek beállítása `#IP`

Minden statikus címet az `ip address add <cím>/<prefix> dev <interfész>` paranccsal adsz meg, a `/24`-gyel együtt. Ez a rész 3 pontot ér (11 ellenőrzött tétel).

**Általános forma és a hozzá tartozó parancsok:**

```bash
ip address add <IP>/<prefix> dev <ethX>   # cím hozzáadása (rövidítve: ip a add ... / ip addr add ...)
ip address del <IP>/<prefix> dev <ethX>   # rossz cím törlése (pontosan ugyanazzal a prefixszel)
ip -br addr                               # rövid lista: interfész, állapot (UP/DOWN), címek
ip link set dev <ethX> up                 # interfész felkapcsolása, ha DOWN állapotú
```

- `ip address add`: a kernel az interfészhez rendeli a címet, és **automatikusan** felvesz egy `proto kernel` útvonalat a hálózatra (pl. `172.23.49.0/24 dev eth0`). Ezért a közvetlenül csatlakozó hálózatokhoz soha nem kell statikus route.
- A `/24` kötelező. Nélküle a cím `/32` lesz, nem jön létre a hálózati útvonal, és semmi nem lesz elérhető.
- A kathara eszközökön az interfészek alapból UP állapotúak, de ha az `ip -br addr` DOWN-t mutat, kapcsold fel.
- Hibás címet nem lehet „átírni”: előbb `del`, aztán `add` a jóval.

**A feladat parancsai, eszközönként:**

```bash
# pc3
ip address add 172.23.49.100/24 dev eth0

# pc4
ip address add 172.23.110.100/24 dev eth0

# r1
ip address add 172.23.49.254/24 dev eth0
ip address add 218.112.156.2/24 dev eth1

# r2
ip address add 172.23.110.254/24 dev eth0
ip address add 218.112.156.1/24 dev eth1
ip address add 98.208.131.2/24 dev eth2

# r3
ip address add 64.122.52.1/24 dev eth0
ip address add 98.208.131.1/24 dev eth1

# r4
ip address add 172.23.200.1/24 dev eth0
ip address add 64.122.52.2/24 dev eth1
```

**Ellenőrzés:** `ip -br addr` minden eszközön, majd ping a szomszédra. Például az r1-ről `ping -c 2 218.112.156.1` (r2) és `ping -c 2 172.23.49.100` (pc3). Ha a szomszéd pingje megy, az adott link címezése jó. A távolabbi eszközök csak a route-ok után lesznek elérhetők.

## 3. feladat: DHCP-szerver az r4-en, DHCP-kliens a pc1-en és a pc2-n `#DHCP`

Az r4-en a kea DHCP-szerver osztja ki a `172.23.200.101` és `.102` címet az eth0-n, 172.23.200.1 átjáróval. A pc1 és a pc2 `dhclient`-tel kér címet. Ez a rész 2 pontot ér (9 tétel: a config, a szerver futása, és hogy a PC-k a helyes címet, maszkot, átjárót és bérleti időt kapták).

**Hogyan működik a DHCP (DORA):** a kliens szórásos *Discover* üzenetet küld a hálózatba, a szerver *Offer*-rel ajánl egy címet a poolból, a kliens *Request*-tel elkéri, a szerver *Ack*-kal jóváhagyja. Az Ack-ban jönnek az opciók is (maszk, átjáró, bérleti idő), ezekből a kliens beállítja a címét és a default route-ját. A szórás a switcheken át eljut az r4 eth0-jáig, de routeren nem megy tovább, ezért kell a szervernek ezen az interfészen figyelnie.

### 3.1 Előfeltétel: az r4 eth0 címe

```bash
# r4
ip -br addr                              # ott van-e a 172.23.200.1/24 az eth0-n?
ip address add 172.23.200.1/24 dev eth0  # ha nincs
```

A kea csak olyan interfészen tud kiszolgálni, amelynek van címe abban az alhálózatban, amit kiosztani akar. Ha a szervert a cím előtt indítottad, indítsd újra.

### 3.2 A konfigurációs fájl (`/etc/kea/kea-dhcp4.conf`)

```bash
# r4
mv /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.old   # a gyári config félretétele

cat > /etc/kea/kea-dhcp4.conf <<'EOF'
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "eth0" ]
    },
    "valid-lifetime": 1800,
    "max-valid-lifetime": 3600,
    "subnet4": [
      {
        "subnet": "172.23.200.0/24",
        "pools": [
          { "pool": "172.23.200.101 - 172.23.200.102" }
        ],
        "option-data": [
          { "name": "routers", "data": "172.23.200.1" },
          { "name": "subnet-mask", "data": "255.255.255.0" }
        ]
      }
    ]
  }
}
EOF
```

A `cat > fájl <<'EOF' ... EOF` (heredoc) a két `EOF` közötti szöveget írja a fájlba; az idézőjeles `'EOF'` miatt a shell semmit nem helyettesít benne. Ugyanezt `nano /etc/kea/kea-dhcp4.conf`-fal is beírhatod (mentés: Ctrl+O, Enter; kilépés: Ctrl+X).

| Kulcs | Jelentése | Ebben a feladatban |
| --- | --- | --- |
| `interfaces-config.interfaces` | Melyik interfészen figyeljen a szerver | `["eth0"]` |
| `valid-lifetime` | Alapértelmezett bérleti idő, másodpercben | 1800 |
| `max-valid-lifetime` | A kliens ennyinél hosszabbat nem kérhet | 3600 |
| `subnet4[].subnet` | A kiszolgált alhálózat | 172.23.200.0/24 |
| `pools[].pool` | A kiosztható tartomány (zárt intervallum, szóközök a kötőjel körül) | .101 – .102 |
| `option-data` `routers` | A kliens default gateway-e (DHCP option 3) | 172.23.200.1 |
| `option-data` `subnet-mask` | Hálózati maszk (option 1) | 255.255.255.0 |
| `option-data` `domain-name-servers` | DNS-szerver (option 6) | most nem kell |

**JSON-csapdák:** az utolsó elem után (`]` vagy `}` előtt) ne legyen vessző; minden kulcs és szöveg dupla idézőjelben; a számok (1800, 3600) idézőjel nélkül. A pool ne tartalmazza a router címét (.1).

A ZH-felvevő minden mentés után maga ellenőrzi a fájlt, és kiírja, ha hibás. Kézzel:

```bash
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf     # szintaxis-ellenőrzés; ERROR nem lehet a kimenetben
```

### 3.3 A szerver indítása

```bash
# r4
systemctl restart kea-dhcp4-server   # (újra)indítás: ilyenkor olvassa be a configot
systemctl status kea-dhcp4-server    # "active (running)" kell
```

A futó szerver a configot csak indításkor olvassa be. Minden config-módosítás és minden r4 eth0 címváltozás után `restart` kell.

### 3.4 Címkérés a PC-ken

```bash
# pc1, majd ugyanígy a pc2
dhclient eth0        # címet kér az eth0-n (dhclient -v: részletes kimenettel, látszik a DORA)
dhclient -r          # a bérlet elengedése és a cím törlése (config-módosítás után előbb ez, aztán újra dhclient)
```

**Ellenőrzés a PC-n:**

```bash
ip -br addr                          # eth0: 172.23.200.101/24 vagy .102/24 (dynamic)
ip route                             # default via 172.23.200.1 dev eth0
cat /var/lib/dhcp/dhclient.leases    # fixed-address, option subnet-mask, option routers, option dhcp-lease-time 1800
```

**Fontos:** a `dhclient`-et csak a pc1-en és a pc2-n futtasd, az r4-en soha. Különben a router saját magának foglal le egy címet a két kiosztható közül, és a második PC már nem kap. Ha mégis megtörtént, a javítás a `#HIBA` fejezetben van.

## 4. feladat: alapértelmezett útvonal a pc3-on és a pc4-en `#DEFAULT`

A pc3 minden nem helyi forgalmat az r1-nek (172.23.49.254), a pc4 az r2-nek (172.23.110.254) küld. Ez a rész 2 pontot ér (2 tétel).

```bash
# Általános forma
ip route add default via <a saját router IP-je a PC hálózatában>

# pc3
ip route add default via 172.23.49.254

# pc4
ip route add default via 172.23.110.254
```

- A `default` ugyanaz, mint a `0.0.0.0/0`: minden célra illeszkedik, de a leghosszabb előtag szabálya miatt csak akkor használja a kernel, ha nincs pontosabb bejegyzés.
- A `via` címnek közvetlenül elérhetőnek kell lennie (a PC saját hálózatában). Ha a PC-nek még nincs címe, a parancs `Nexthop has invalid gateway` hibát ad: előbb az IP-cím, utána a route.
- A pc1 és a pc2 default route-ja a DHCP `routers` opciójából jön, ott nincs teendő.
- Rossz bejegyzés törlése: `ip route del default`.

**Ellenőrzés:** `ip route` → `default via 172.23.49.254 dev eth0` (pc3).

## 5. feladat: statikus útvonalak minden routeren `#ROUTE`

Mind a négy routeren minden olyan hálózathoz kell egy külön `ip route add` sor, amelyhez nem csatlakozik közvetlenül: összesen 15 bejegyzés (r1: 4, r2: 3, r3: 4, r4: 4). Ez a rész 6 pontot ér. A routereken default route **nem** helyettesíti ezeket.

```bash
# Általános forma
ip route add <célhálózat>/<prefix> via <a következő router címe a közös linken>
ip route del <célhálózat>/<prefix> via <IP>   # rossz bejegyzés törlése
ip route                                        # routing tábla
```

**Levezetés, három lépésben (bármilyen topológián működik):**

1. Írd fel az összes hálózatot (itt hat van).
2. Minden routernél húzd ki azokat, amelyekben van saját címe (ezek `proto kernel` bejegyzések, maguktól léteznek).
3. A maradékhoz a `via` = a szomszéd router címe azon a linken, amelyik a cél **irányába** esik. Láncban ez egyszerű: ami tőled balra van, az a bal szomszédon át érhető el, ami jobbra, az a jobb szomszédon át.

| Célhálózat | r4 | r3 | r2 | r1 |
| --- | --- | --- | --- | --- |
| 172.23.200.0/24 (pc1, pc2) | közvetlen | via 64.122.52.2 | via 98.208.131.1 | via 218.112.156.1 |
| 64.122.52.0/24 (r4–r3) | közvetlen | közvetlen | via 98.208.131.1 | via 218.112.156.1 |
| 98.208.131.0/24 (r3–r2) | via 64.122.52.1 | közvetlen | közvetlen | via 218.112.156.1 |
| 172.23.110.0/24 (pc4) | via 64.122.52.1 | via 98.208.131.2 | közvetlen | via 218.112.156.1 |
| 218.112.156.0/24 (r2–r1) | via 64.122.52.1 | via 98.208.131.2 | közvetlen | közvetlen |
| 172.23.49.0/24 (pc3) | via 64.122.52.1 | via 98.208.131.2 | via 218.112.156.2 | közvetlen |

**A parancsok:**

```bash
# r1 – minden az r2 (218.112.156.1) felé
ip route add 172.23.200.0/24 via 218.112.156.1
ip route add 64.122.52.0/24 via 218.112.156.1
ip route add 98.208.131.0/24 via 218.112.156.1
ip route add 172.23.110.0/24 via 218.112.156.1

# r2 – balra az r3 (98.208.131.1), jobbra az r1 (218.112.156.2)
ip route add 172.23.200.0/24 via 98.208.131.1
ip route add 64.122.52.0/24 via 98.208.131.1
ip route add 172.23.49.0/24 via 218.112.156.2

# r3 – balra az r4 (64.122.52.2), jobbra az r2 (98.208.131.2)
ip route add 172.23.200.0/24 via 64.122.52.2
ip route add 172.23.110.0/24 via 98.208.131.2
ip route add 218.112.156.0/24 via 98.208.131.2
ip route add 172.23.49.0/24 via 98.208.131.2

# r4 – minden az r3 (64.122.52.1) felé
ip route add 98.208.131.0/24 via 64.122.52.1
ip route add 172.23.110.0/24 via 64.122.52.1
ip route add 218.112.156.0/24 via 64.122.52.1
ip route add 172.23.49.0/24 via 64.122.52.1
```

**Miért kell mindenhol?** A ping csak akkor sikeres, ha a kérés oda és a válasz vissza is útvonalat talál. Ha például az r3-ról hiányzik a `172.23.49.0/24`, a pc1 kérése eljut a pc3-hoz, de a válasz az r3-n elakad.

**Csomagtovábbítás:** a routerek akkor továbbítanak, ha az `ip_forward` 1. A kathara routereken ez alapból be van kapcsolva; ha mégsem: `sysctl -w net.ipv4.ip_forward=1`.

**Ellenőrzés:** `ip route` minden routeren (a közvetlenek `proto kernel`, a felvettek `via` sorok), majd a pc1-ről `ping -c 2 172.23.49.100` és `ping -c 2 172.23.110.100`. Ha valahol elakad, a `traceroute -n <cél>` megmutatja, melyik routernél.

## 6. feladat: echo-reply tiltása az r2-n `#TUZFAL`

Az r2 FORWARD láncába három külön DROP szabály kell, a `172.23.200.101`, `.102` és `.1` forráscímre, csak `echo-reply` típusú ICMP-re. Ez a rész 3 pontot ér (3 tétel: címenként egy).

```bash
# r2
iptables -A FORWARD -p icmp --icmp-type echo-reply -s 172.23.200.101 -j DROP
iptables -A FORWARD -p icmp --icmp-type echo-reply -s 172.23.200.102 -j DROP
iptables -A FORWARD -p icmp --icmp-type echo-reply -s 172.23.200.1 -j DROP
```

| Kapcsoló | Jelentése |
| --- | --- |
| `-t filter` | A szűrő tábla; ez az alapértelmezett, el is hagyható |
| `-A FORWARD` / `-I FORWARD` | Szabály a lánc végére (append) / elejére (insert). Üres láncnál mindegy |
| `FORWARD` | A routeren **áthaladó** csomagok. Az `INPUT` a routernek szóló, az `OUTPUT` a router által küldött csomagokra vonatkozik |
| `-p icmp --icmp-type echo-reply` | Csak a ping válaszai (0-s típus); a kérés az `echo-request` (8-as) |
| `-s <IP>` | Forráscím. Címenként külön szabály kell, mert a feladat így kéri (egy `/24`-es szabály nem ér pontot) |
| `-j DROP` | Eldobja, válasz nélkül (a `REJECT` hibaüzenetet is küldene) |

**Miért pont így viselkedik a teszt?**

- **pc3 pingeli a pc1-et:** a kérés (echo-request) átmegy, de a pc1 válasza (echo-reply, forrás 172.23.200.101) az r2-n fennakad. A pc3 nem kap választ. Ugyanígy az r4 .1-es címére.
- **pc1 pingeli a pc3-at:** itt a válasz forrása a pc3 (172.23.49.100), arra nincs szabály, tehát a ping működik.
- **Miért nem zavar bele az r4 NAT-ja?** Az r4 csak a pc1/pc2 által *indított* kapcsolatokat fordítja (64.122.52.2-re). Ha a pc3 indítja a pinget, a válasz ugyanahhoz a kapcsolathoz tartozik, amelyiknél nem volt címfordítás, így az eredeti 172.23.200.x forrással érkezik az r2-re, és a szabály elkapja.

**Listázás és törlés:**

```bash
iptables -S FORWARD                     # szabályok parancs formában
iptables -L FORWARD -n -v --line-numbers  # táblázat sorszámmal és találatszámlálóval (pkts)
iptables -D FORWARD 2                   # a 2. szabály törlése
```

A `-v` kimenet `pkts` oszlopa megmutatja, hányszor illeszkedett a szabály: ha a pc3-ról pingelsz, és a szám nő, a szabály dolgozik.

**Tesztelés:** a pc1-ről `ping -c 2 172.23.49.100` megy; a pc3-ról `ping -c 2 172.23.200.101`, `.102` és `.1` 100% csomagvesztéssel áll meg.

## 7–8. feladat: NAT MASQUERADE-del az r4-en és az r2-n `#NAT`

Mindkét routeren egyetlen sor a `nat` tábla `POSTROUTING` láncába, a belső hálózattal (`-s`) és a kimenő interfésszel (`-o eth1`). Ez a rész 2 pontot ér (2 tétel).

```bash
# Általános forma
iptables -t nat -A POSTROUTING -s <belső hálózat>/<prefix> -o <kimenő interfész> -j MASQUERADE

# r4 (7. feladat)
iptables -t nat -A POSTROUTING -s 172.23.200.0/24 -o eth1 -j MASQUERADE

# r2 (8. feladat)
iptables -t nat -A POSTROUTING -s 172.23.110.0/24 -o eth1 -j MASQUERADE
```

**Hogyan működik:**

- A `POSTROUTING` a routing-döntés **után**, közvetlenül a kiküldés előtt fut, ezért itt már tudható a kimenő interfész (`-o`).
- A `MASQUERADE` a csomag forráscímét a kimenő interfész aktuális címére cseréli (r4: 64.122.52.2, r2: 218.112.156.1). Az `SNAT --to-source <IP>` ugyanezt fix címmel csinálná; a feladat MASQUERADE-et kér.
- A kernel (conntrack) megjegyzi a fordítást, és a válaszcsomagok célcímét automatikusan visszafordítja az eredeti belső címre. Ehhez nem kell külön szabály.
- A fordítás csak a kapcsolat első csomagjánál dől el, tehát csak a belülről indított kapcsolatokat érinti.
- Az `-o eth1`-et ne hagyd le: nélküle is működhet, de az ellenőrző a feladat szövege szerinti szabályt keresi.

**Listázás és törlés (a `-t nat` mindig kell, különben a filter táblát látod):**

```bash
iptables -t nat -S                           # NAT szabályok parancs formában
iptables -t nat -L POSTROUTING -n -v --line-numbers
iptables -t nat -D POSTROUTING 1             # az 1. szabály törlése
```

**Tesztelés:** a pc3-on indíts `tcpdump -n icmp`-et, és pingeld meg a pc3-at:

- a pc1-ről → a forrás `64.122.52.2` (az r4 eth1-e), nem 172.23.200.x;
- a pc4-ről → a forrás `218.112.156.1` (az r2 eth1-e), nem 172.23.110.100.

A `tcpdump`-ból Ctrl+C-vel lépsz ki.

## 9. feladat: port forwarding az r1-en `#DNAT`

Az r1 218.112.156.2-es címére, a 80-as TCP-portra érkező kéréseket a `nat` tábla `PREROUTING` láncában kell átirányítani a pc3-ra (172.23.49.100:80). Ez a rész 2 pontot ér (1 tétel).

```bash
# Általános forma
iptables -t nat -A PREROUTING -i <külső interfész> -d <router publikus IP> -p tcp --dport <port> -j DNAT --to-destination <belső IP>:<port>

# r1
iptables -t nat -A PREROUTING -i eth1 -d 218.112.156.2 -p tcp --dport 80 -j DNAT --to-destination 172.23.49.100:80
```

| Kapcsoló | Jelentése |
| --- | --- |
| `-t nat -A PREROUTING` | A beérkező csomagot a routing-döntés **előtt** írja át, így a router már az új célcím (pc3) felé továbbítja |
| `-i eth1` | Csak a külső oldalról (az r2 felől) érkező csomagokra; minden más eszköz erről jön |
| `-d 218.112.156.2` | Az r1 publikus címére szóló csomagok |
| `-p tcp --dport 80` | Csak a HTTP-forgalom. A `--dport` csak `-p tcp` vagy `-p udp` után használható |
| `-j DNAT --to-destination 172.23.49.100:80` | A célcím (és port) átírása a pc3-ra |

**A teljes út:** a kérés a 218.112.156.2:80-ra érkezik → az r1 PREROUTING-ja átírja 172.23.49.100:80-ra → a FORWARD láncon át az eth0-n kimegy a pc3-hoz → a pc3 válasza a default route-on visszamegy az r1-hez → a conntrack visszafordítja a forrást 218.112.156.2-re. Ezért kell a pc3-on a default route (4. feladat), és ezért kell a többi routeren a 218.112.156.0/24 felé vezető útvonal.

**A webszerver:** a pc3-on az apache2 indításkor elindul (a `pc3.startup` beállítja az oldalt). Ha mégsem fut: `systemctl start apache2`, ellenőrzés: `systemctl status apache2`.

**Tesztelés egy másik eszközről** (pl. pc4, r2, pc1):

```bash
links 218.112.156.2          # szöveges böngésző; kilépés: q, majd Enter
links -dump 218.112.156.2    # csak kiírja az oldalt, nem kell kilépni
```

A várt kimenet: *Hello World! This is a sample public website.*

Az r1-ről és a pc3-ról ez a teszt nem működik, és ez nem hiba: az r1 saját csomagjai nem mennek át a PREROUTING-on, a pc3-ról pedig nem az eth1-en érkezik a kérés.

**Listázás:** `iptables -t nat -S PREROUTING`.

## Tesztelés és diagnosztika `#TESZT`

Ezek a parancsok semmit nem állítanak át, bármikor nyugodtan kiadhatók; a felvevő ugyan naplózza őket, de nem vonnak le pontot.

| Parancs | Mire jó |
| --- | --- |
| `ip -br addr` | Interfészek, állapotuk és címeik egy sorban |
| `ip -br link` | Csak az interfészek és az UP/DOWN állapot |
| `ip route` | Routing tábla (`proto kernel` = közvetlen, `via` = felvett, `default` = alapértelmezett) |
| `ip route get <IP>` | Melyik bejegyzéssel, melyik interfészen és átjárón menne ki egy csomag |
| `ping -c 3 <IP>` | Elérhetőség, 3 csomaggal (`-c` nélkül Ctrl+C-ig fut) |
| `traceroute -n <IP>` | Melyik routerig jut el a csomag; ahol `* * *` lesz, ott a hiba |
| `tcpdump -n -i eth0` | Az interfészen átmenő forgalom; `icmp` vagy `port 80` szűrővel szűkíthető |
| `iptables -S` | Filter tábla szabályai parancs formában |
| `iptables -t nat -S` | NAT tábla szabályai |
| `iptables -L -n -v --line-numbers` | Szabályok sorszámmal és találatszámlálóval |
| `cat /proc/sys/net/ipv4/ip_forward` | 1 = a router továbbít csomagokat |
| `systemctl status kea-dhcp4-server` | Fut-e a DHCP-szerver |
| `kea-dhcp4 -t /etc/kea/kea-dhcp4.conf` | A DHCP-config szintaxisa |
| `cat /var/lib/dhcp/dhclient.leases` | A PC által kapott DHCP-bérlet részletei |
| `links -dump <IP>` | Weboldal letöltése és kiírása |

**A teljes hálózat gyors tesztje (a tűzfal előtt):**

```bash
# pc1-ről: minden másik hálózat elérhető
ping -c 2 172.23.49.100     # pc3
ping -c 2 172.23.110.100    # pc4

# pc4-ről
ping -c 2 172.23.49.100     # pc3
ping -c 2 172.23.200.1      # r4

# bármelyik eszközről, ami nem az r1 vagy a pc3
links -dump 218.112.156.2   # "This is a sample public website"
```

**A tűzfal után:** a pc3-ról a `ping -c 2 172.23.200.101` már nem kap választ, a pc1-ről a pc3 pingje viszont továbbra is megy.

## Hibaelhárítás: tünet → ok → javítás `#HIBA`

A leggyakoribb hibák a ZH-n, a tünet szerint keresve.

| Tünet | Valószínű ok | Javítás |
| --- | --- | --- |
| `ip -br addr` szerint a cím `/32` | Lemaradt a `/24` | `ip addr del <IP>/32 dev ethX`, majd `ip addr add <IP>/24 dev ethX` |
| Rossz interfészre került a cím | Elcserélt eth0/eth1 | `ip addr del` a rosszról, `add` a jóra; ellenőrizd a `lab.conf`-ban |
| `ip route add ...` → `Nexthop has invalid gateway` | A `via` cím nem közvetlen szomszéd, vagy még nincs IP az interfészen | Előbb az IP, és a `via` a közös link túlsó címe legyen |
| `RTNETLINK answers: File exists` | Ez a cím vagy route már létezik | Semmi, vagy töröld és add hozzá újra, ha rossz |
| A szomszéd pingje megy, a távoli nem | Hiányzó route oda- vagy visszafelé | `traceroute -n` megmutatja, hol akad el; ott `ip route` |
| A pc nem kap DHCP-címet, a `dhclient` csak vár | A kea az r4 eth0 címe előtt indult, vagy nem fut | r4: `ip -br addr`, `systemctl restart kea-dhcp4-server`, `systemctl status ...` |
| A kea nem indul el | Hibás JSON (felesleges vessző, hiányzó idézőjel) | `kea-dhcp4 -t /etc/kea/kea-dhcp4.conf`, javítsd, `restart` |
| A config javítása után a PC még a régi adatokat mutatja | A futó szerver és a kliens a régit használja | r4: `restart`; PC: `dhclient -r`, majd `dhclient eth0` |
| A második PC nem kap címet | Az r4-en futott `dhclient`, ami lefoglalt egy címet | Lásd lent: „Takarítás az r4-en” |
| A tűzfal után a pc1 sem éri el a pc3-at | `echo-request`-et tiltottál `echo-reply` helyett, vagy `-d`-t írtál `-s` helyett | `iptables -L FORWARD -n --line-numbers`, `-D FORWARD <szám>`, újra helyesen |
| A NAT „nem látszik” az `iptables -S`-ben | A filter táblát listázod | `iptables -t nat -S` |
| `links` nem hozza az oldalt | Hiányzó DNAT, default route a pc3-on vagy route a 218.112.156.0/24 felé, vagy nem fut az apache | Sorban: r1 `iptables -t nat -S`; pc3 `ip route`, `systemctl status apache2` |
| A `check` nem fut le Macen | Hiányzó x86-emuláció | Docker Desktop → Rosetta bekapcsolása, újraindítás |

**Takarítás az r4-en, ha ott futott `dhclient`:**

```bash
# r4
dhclient -r                                  # a bérlet elengedése
ip -br addr                                  # ha maradt .101 vagy .102 az eth0-n:
ip addr del 172.23.200.101/24 dev eth0
ip -br addr                                  # a 172.23.200.1/24-nek meg kell maradnia
rm -f /var/lib/kea/kea-leases4.csv           # a szerver régi bérleteinek törlése
systemctl restart kea-dhcp4-server
# utána a pc1-en és a pc2-n: dhclient -r, majd dhclient eth0
```

**Végső megoldás, ha valami teljesen összekuszálódott:** `python tests.py stop`, majd `start`. A futó beállítások elvesznek, de amit korábban helyesen beállítottál, az a pontozásban megmarad. Az új kezdéshez a `#MINDEN` fejezet blokkjait másold be újra.

## Teljes megoldás eszközönként és villám-ellenőrzőlista `#MINDEN`

Minden eszköz teljes parancssora egy blokkban, ebben a sorrendben bemásolva működik. A sorrend számít: előbb a routerek, mert a DHCP-szervernek kell az r4 eth0 címe, és a PC-k csak a szerver indítása után kérhetnek címet.

```bash
# ===== r1 =====
ip address add 172.23.49.254/24 dev eth0
ip address add 218.112.156.2/24 dev eth1
ip route add 172.23.200.0/24 via 218.112.156.1
ip route add 64.122.52.0/24 via 218.112.156.1
ip route add 98.208.131.0/24 via 218.112.156.1
ip route add 172.23.110.0/24 via 218.112.156.1
iptables -t nat -A PREROUTING -i eth1 -d 218.112.156.2 -p tcp --dport 80 -j DNAT --to-destination 172.23.49.100:80
```

```bash
# ===== r2 =====
ip address add 172.23.110.254/24 dev eth0
ip address add 218.112.156.1/24 dev eth1
ip address add 98.208.131.2/24 dev eth2
ip route add 172.23.200.0/24 via 98.208.131.1
ip route add 64.122.52.0/24 via 98.208.131.1
ip route add 172.23.49.0/24 via 218.112.156.2
iptables -t nat -A POSTROUTING -s 172.23.110.0/24 -o eth1 -j MASQUERADE
iptables -A FORWARD -p icmp --icmp-type echo-reply -s 172.23.200.101 -j DROP
iptables -A FORWARD -p icmp --icmp-type echo-reply -s 172.23.200.102 -j DROP
iptables -A FORWARD -p icmp --icmp-type echo-reply -s 172.23.200.1 -j DROP
```

```bash
# ===== r3 =====
ip address add 64.122.52.1/24 dev eth0
ip address add 98.208.131.1/24 dev eth1
ip route add 172.23.200.0/24 via 64.122.52.2
ip route add 172.23.110.0/24 via 98.208.131.2
ip route add 218.112.156.0/24 via 98.208.131.2
ip route add 172.23.49.0/24 via 98.208.131.2
```

```bash
# ===== r4 =====
ip address add 172.23.200.1/24 dev eth0
ip address add 64.122.52.2/24 dev eth1
ip route add 98.208.131.0/24 via 64.122.52.1
ip route add 172.23.110.0/24 via 64.122.52.1
ip route add 218.112.156.0/24 via 64.122.52.1
ip route add 172.23.49.0/24 via 64.122.52.1
iptables -t nat -A POSTROUTING -s 172.23.200.0/24 -o eth1 -j MASQUERADE
mv /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.old
cat > /etc/kea/kea-dhcp4.conf <<'EOF'
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": [ "eth0" ] },
    "valid-lifetime": 1800,
    "max-valid-lifetime": 3600,
    "subnet4": [
      {
        "subnet": "172.23.200.0/24",
        "pools": [ { "pool": "172.23.200.101 - 172.23.200.102" } ],
        "option-data": [
          { "name": "routers", "data": "172.23.200.1" },
          { "name": "subnet-mask", "data": "255.255.255.0" }
        ]
      }
    ]
  }
}
EOF
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
systemctl restart kea-dhcp4-server
systemctl status kea-dhcp4-server
```

```bash
# ===== pc3 =====
ip address add 172.23.49.100/24 dev eth0
ip route add default via 172.23.49.254

# ===== pc4 =====
ip address add 172.23.110.100/24 dev eth0
ip route add default via 172.23.110.254

# ===== pc1 és pc2 (az r4 DHCP-szervere után!) =====
dhclient eth0
ip -br addr
ip route
```

**Villám-ellenőrzőlista (a pontszámokkal):**

- [ ] Docker Desktop fut, `python tests.py start` lefutott, a `lab` mappában vagy a másik ablakban
- [ ] IP-címek (3 pont): mind a 11 statikus cím, `/24`-gyel, a jó interfészen
- [ ] DHCP (2 pont): az r4 eth0 címe → config → `kea-dhcp4 -t` → `restart` → `dhclient` a pc1-en és a pc2-n
- [ ] Default route-ok (2 pont): pc3 → .254, pc4 → .254
- [ ] Statikus route-ok (6 pont): 15 bejegyzés (4 + 3 + 4 + 4), routereken nincs default
- [ ] Ping-teszt: a pc1 eléri a pc3-at és a pc4-et
- [ ] Tűzfal (3 pont): 3 külön `echo-reply` DROP az r2 FORWARD láncában
- [ ] NAT (2 pont): r4 és r2, mindkettő `-o eth1`-gyel
- [ ] Port forwarding (2 pont): r1 PREROUTING DNAT, `links -dump 218.112.156.2` működik
- [ ] `python tests.py check ZF49zydLb93S` újra a végén, a legutolsó kódok a Moodle-be
- [ ] A `lab/shared` mappa `.zip`-be tömörítve és feltöltve

Breko Repo: https://github.com/Brekoo13/Telkom_Kathara
