# TekNet

Quand tu envoies un message sur Discord, il arrive en une fraction de seconde à
l'autre bout du monde. Mais comment ? Ce sujet te fait découvrir les bases du
**réseau** en les manipulant pour de vrai : tu vas faire parler des programmes
entre eux, perdre des paquets exprès, lire des octets, et finir par récupérer la
recette secrète d'un pâtissier bordelais. 🥐

::: info Ce sujet est fait pour toi 🙌

Aucune connaissance en réseau n'est nécessaire, et **tu n'as pas besoin de savoir
coder** pour les parties 1 à 6 : tout se fait avec un petit outil, `teknet`, que
tu lances dans un terminal. La partie 7 propose de refaire la mission en Python, et la
partie 8 de construire ton propre projet, pour celles et ceux qui veulent aller plus loin.

Si tu bloques, n'hésite pas à demander de l'aide aux Cobras qui encadrent
l'activité Coding Club.

:::

## Au programme

| Partie                          | Ce que tu vas découvrir                        | Durée           |
| ------------------------------- | ---------------------------------------------- | --------------- |
| 1. C'est quoi, un réseau ?      | Les paquets, les adresses IP, les ports        | 15 min          |
| 2. L'adresse IP et le masque    | Le binaire, les réseaux, les routeurs          | 30 min          |
| 3. TCP et UDP                   | Le téléphone et la carte postale               | 30 min          |
| 4. Pertes et désordre           | Ce qui peut mal tourner, et comment TCP répare | 25 min          |
| 5. Protocole texte ou binaire   | Comment se mettre d'accord sur un format       | 25 min          |
| 6. La mission                   | La recette secrète de Paul                     | 30 min          |
| 7. Et en code ? (bonus)         | Refaire tout ça en Python                      | Selon ton envie |
| 8. Ton projet : TekChat (bonus) | Un chat client / serveur en Python, tout seul  | 1 à 3 h         |

## Mise en place

L'outil `teknet` tient en un seul fichier, mais **il n'existe pas en un seul
exemplaire** : un programme est écrit pour un système et un type de processeur
précis. Choisis donc le fichier qui correspond à **ton** cas, il n'y en a qu'un
seul à télécharger.

| Tu es sur...                                          | Télécharge                                                                        | Pourquoi celui-là, et ce qu'il faut savoir                                                                                                                                                                           |
| ----------------------------------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Un ordinateur du Coding Club** (Linux)              | [teknet-linux-x86_64](/teknet/teknet-linux-x86_64){download}                      | Rien à installer. Ces ordinateurs n'ont pas les bibliothèques d'un Linux classique : le fichier contient donc tout ce dont il a besoin.                                                                              |
| **Ton Linux perso** (Ubuntu, Fedora, Debian, Arch...) | [teknet-linux-x86_64](/teknet/teknet-linux-x86_64){download}                      | Le même fichier, pour la même raison : il ne dépend de rien, il marche sur toutes les distributions.                                                                                                                 |
| **Windows 10 ou 11** (ton PC perso)                   | [teknet-windows-x86_64.exe](/teknet/teknet-windows-x86_64.exe){download}          | Un seul `.exe`, sans installation. Windows t'avertira car le programme n'est pas signé (voir l'encadré plus bas).                                                                                                    |
| **Windows avec WSL** (un Linux dans Windows)          | [teknet-linux-x86_64](/teknet/teknet-linux-x86_64){download} dans le terminal WSL | Dans WSL, tu es bien sous Linux. Mais pour discuter avec un voisin (exercice 10), prends plutôt le `.exe` : WSL a son propre réseau virtuel, que tes voisins ne voient pas.                                          |
| **Un Mac** (macOS)                                    | [teknet-sources.zip](/teknet/teknet-sources.zip){download}, à compiler            | Pas de programme prêt à l'emploi : macOS refuse les programmes non signés par Apple (une signature payante), et les Mac récents n'ont pas le même processeur que les anciens. On compile donc le sien, en 2 minutes. |
| **Autre chose** (Raspberry Pi, Linux ARM, BSD...)     | [teknet-sources.zip](/teknet/teknet-sources.zip){download}, à compiler            | Nos programmes sont faits pour les processeurs Intel et AMD (`x86_64`). Sur un autre processeur, il faut le fabriquer pour ta machine : c'est ce que fait la compilation.                                            |

::: tip Je ne sais pas ce que j'ai 🔍

Ouvre un terminal (voir l'encadré suivant) et tape :

```bash
uname -sm
```

- `Linux x86_64` : prends le fichier **Linux**.
- `Linux aarch64` ou `Linux armv7l` : un processeur ARM, **compile** les sources.
- `Darwin arm64` ou `Darwin x86_64` : un Mac, **compile** les sources.

Sur Windows, `uname` n'existe pas : prends le `.exe`.

:::

::: info Les autres fichiers du sujet 📦

- [teknet.zip](/teknet/teknet.zip){download} : les versions Linux et Windows réunies
  dans une archive. Prends-la si ton navigateur refuse de télécharger le fichier
  directement. Une fois décompressée, tes fichiers sont dans le dossier `teknet`.
- [teknet-sources.zip](/teknet/teknet-sources.zip){download} : le code source complet
  de l'outil, pour voir comment il fonctionne ou le recompiler.
- [teknet-solutions.zip](/teknet/teknet-solutions.zip){download} : les programmes
  Python corrigés de la partie 7.

:::

::: tip C'est quoi, un terminal ? 🖥️

Un terminal est une fenêtre dans laquelle on donne des ordres à l'ordinateur en
les écrivant, plutôt qu'en cliquant.

- **Linux** : cherche "Terminal" dans tes applications.
- **Windows** : cherche "PowerShell" dans le menu Démarrer.
- **macOS** : cherche "Terminal" avec Spotlight.

On tape une commande, on appuie sur Entrée, et le résultat s'affiche. La commande
`cd` permet de se déplacer dans un dossier. Par exemple, `cd Téléchargements`
t'emmène là où ton fichier a été téléchargé.

:::

Ouvre un terminal et va dans le dossier où ton navigateur a posé le fichier (en
général `Téléchargements`, ou `Downloads`). Choisis ensuite **l'onglet qui
correspond à ton cas** : on donne un nom plus court au fichier, puis on le lance.

::: code-group

```bash [Linux]
cd Téléchargements              # ou Downloads
mv teknet-linux-x86_64 teknet   # on le renomme
chmod +x teknet                 # on autorise son exécution
./teknet
```

```powershell [Windows]
cd Downloads                     # ou Téléchargements
Rename-Item teknet-windows-x86_64.exe teknet.exe
.\teknet.exe
```

```bash [macOS]
# Décompresse d'abord teknet-sources.zip (un double-clic suffit)
cd Downloads/teknet-sources/tool   # ou Téléchargements
xcode-select --install             # une fenêtre s'ouvre : attends la fin de l'installation
clang++ -std=c++20 -Iinclude src/teknet/*.cpp src/teknet/*/*.cpp -o teknet
./teknet
```

```bash [Autre (compiler)]
# Décompresse d'abord teknet-sources.zip, puis place-toi dans son dossier tool
cd Téléchargements/teknet-sources/tool   # ou Downloads
# Il faut un compilateur C++ : sudo apt install g++   (ou : sudo dnf install gcc-c++)
g++ -std=c++20 -pthread -Iinclude src/teknet/*.cpp src/teknet/*/*.cpp -o teknet
./teknet
```

:::

::: details Pourquoi ces commandes ? 🤔

- **`chmod +x`** (Linux) : par sécurité, un fichier téléchargé n'a pas le droit
  de s'exécuter. Cette commande lui donne ce droit.
- **`.\`** (Windows) : PowerShell ne lance pas un programme du dossier courant
  sans le préciser. Le `.\` veut dire "celui qui est ici".
- **`xcode-select --install`** (macOS) : installe les outils de développement
  d'Apple, dont le compilateur qui transforme le code source en programme.
- **`g++` ou `clang++`** (macOS et autres) : le compilateur. Il lit les fichiers
  `.cpp` du dossier `src` et fabrique le programme `teknet` pour **ta** machine.
  Ça prend une trentaine de secondes, et une seule fois.

:::

Sortie attendue :

```
TekNet : découvre le réseau en le touchant du doigt.

Les commandes, dans l'ordre du sujet :

  teknet me                               Quelle est mon adresse IP ?
  teknet ip 192.168.1.42/24               Décortiquer une IP et son masque
  teknet listen udp 9000                  Attendre des messages et les montrer
  teknet send udp 127.0.0.1 9000 Salut    Envoyer un ou plusieurs messages
  teknet talk 127.0.0.1 4242              Discuter avec un serveur
  teknet chaos 9001 9000 --loss 30        Un facteur qui perd et mélange le courrier
  teknet race --loss 30                   Course UDP contre TCP sur un réseau simulé
  teknet encode 1000                      Un nombre ou un texte, vu en octets
  teknet paul                             Mission finale : la pâtisserie de Paul
  teknet quiz                             Vérifier ce que tu as compris

Pour le détail d'une commande : teknet help listen
```

::: warning Sur Windows ⚠️

Dans tout le sujet, les commandes sont écrites avec `./teknet`. **Sur Windows,
remplace-le par `.\teknet.exe`.**

Windows peut afficher un avertissement car ce programme n'est pas signé :
clique sur _Informations complémentaires_ puis _Exécuter quand même_. Son code
source complet se trouve dans
[teknet-sources.zip](/teknet/teknet-sources.zip){download}.

:::

::: tip Plusieurs terminaux en même temps

Pour faire parler deux programmes, il faudra souvent **plusieurs terminaux
ouverts côte à côte**, tous placés dans le dossier de `teknet`. Pour arrêter un
programme qui tourne, appuie sur `Ctrl+C` dans son terminal.

:::

## Partie 1 : C'est quoi, un réseau ?

Imagine que tu veuilles envoyer un long livre à un ami, mais que **la Poste
n'accepte que des cartes postales**. Tu vas devoir découper le livre, écrire
chaque morceau sur une carte, et poster le tout. Ton ami recevra les cartes une
par une, et devra reconstituer le livre.

Internet fonctionne exactement comme ça. Tout ce qui voyage (un message, une
photo, une vidéo) est découpé en petits morceaux appelés des **paquets**. Un
paquet transporte environ 1500 octets au maximum : une photo de 3 Mo représente
donc environ 2000 paquets !

![Une photo est découpée en paquets numérotés, qui voyagent seuls puis sont remis dans l'ordre](/images/teknet/paquets.svg)

Pour arriver à bon port, chaque paquet porte une adresse, en deux parties.

### L'adresse IP : trouver l'ordinateur

Chaque ordinateur connecté à un réseau possède une **adresse IP**, composée de 4
nombres entre 0 et 255 séparés par des points. Par exemple : `192.168.1.42`.

C'est l'équivalent de l'adresse d'un immeuble.

Et comme une adresse postale, elle se lit **de gauche à droite** : on part de la
grande zone (le pays, l'opérateur), puis on se précise nombre après nombre, jusqu'au
dernier qui désigne **la** machine. À chaque étape, il reste de moins en moins
d'ordinateurs possibles :

![Une adresse IP se lit comme une adresse postale : chaque nombre réduit le nombre d'ordinateurs possibles](/images/teknet/adresse-lecture.svg)

### Le port : trouver le bon programme

Dans ton ordinateur, plusieurs programmes utilisent le réseau en même temps : ton
navigateur, Discord, un jeu... Quand un paquet arrive, comment savoir à qui il
est destiné ? Grâce au **port**, un numéro entre 1 et 65535.

C'est l'équivalent du numéro de la porte dans l'immeuble.

![Une adresse IP trouve l'ordinateur, un port trouve le programme](/images/teknet/adresse-port.svg)

On note souvent les deux ensemble, séparés par `:`. Ainsi, `192.168.1.42:9000`
désigne le programme derrière la porte 9000 de l'ordinateur `192.168.1.42`.

### Exercice 1 : Trouve ton adresse

Quelle est l'adresse de ton ordinateur ? Lance cette commande :

```bash
./teknet me
```

Tu devrais voir quelque chose comme ça (tes adresses seront différentes) :

```
Ton ordinateur s'appelle pc-coding-club.

Ses adresses IP (une par carte réseau) :

  lo                127.0.0.1/8         toi-même (loopback : ça ne sort jamais de ton ordinateur)
  wlan0             192.168.1.42/24     privée (réseau local, invisible depuis Internet)

Le nombre après le / est le masque. Pour tout décortiquer :

  teknet ip 192.168.1.42/24
```

Un ordinateur a une adresse par carte réseau : une pour le Wi-Fi, une pour le
câble... Et il y en a une qu'on retrouve partout : **`127.0.0.1`, qui veut dire
"moi-même"**. Un message envoyé là fait demi-tour sans jamais quitter ton
ordinateur. C'est très pratique pour s'entraîner, et nous allons beaucoup
l'utiliser.

### Exercice 2 : Mesure le voyage

La commande `ping` envoie un petit paquet à une adresse et mesure le temps de
l'aller-retour. Essaie sur toi-même, puis sur un serveur de Google :

::: code-group

```bash [Linux et macOS]
ping -c 4 127.0.0.1
ping -c 4 8.8.8.8
```

```powershell [Windows]
ping 127.0.0.1
ping 8.8.8.8
```

:::

Regarde la valeur `time=` (ou `temps=`). Elle est en millisecondes.

::: details Ce que tu devrais observer

Sur `127.0.0.1`, le temps est quasiment nul (moins d'une milliseconde) : le
paquet ne sort pas de ton ordinateur. Sur `8.8.8.8`, il faut plutôt 10 à 50 ms :
ton paquet a réellement voyagé jusqu'à un serveur et il est revenu !

Certains réseaux bloquent `ping`. Si tu n'as aucune réponse pour `8.8.8.8`, ce
n'est pas grave, passe à la suite.

:::

::: tip À retenir 🧠

- Tout ce qui voyage sur un réseau est découpé en **paquets**.
- **L'adresse IP** trouve l'ordinateur, **le port** trouve le programme.
- `127.0.0.1` désigne toujours ton propre ordinateur.

:::

## Partie 2 : L'adresse IP et le masque

Pourquoi des nombres entre 0 et 255, et pas jusqu'à 1000 ? Pour le comprendre, il
faut regarder comment l'ordinateur les voit.

### Compter en binaire

Un ordinateur ne connaît que des 0 et des 1, appelés des **bits**. Un groupe de 8
bits s'appelle un **octet**. Chaque bit est comme un interrupteur qui ajoute sa
valeur quand il est allumé :

| Valeur de l'interrupteur | 128 | 64  | 32    | 16  | 8     | 4   | 2     | 1   |
| ------------------------ | --- | --- | ----- | --- | ----- | --- | ----- | --- |
| Le nombre 42             | 0   | 0   | **1** | 0   | **1** | 0   | **1** | 0   |

On allume le 32, le 8 et le 2 : `32 + 8 + 2 = 42`. En binaire, 42 s'écrit donc
`00101010`.

![Huit interrupteurs : en allumant le 32, le 8 et le 2, on obtient 42](/images/teknet/binaire.svg)

Si tous les interrupteurs sont allumés, on obtient `128 + 64 + 32 + 16 + 8 + 4 +
2 + 1 = 255`. **C'est le plus grand nombre qui tient sur un octet**, d'où la
limite. Une adresse IP est donc simplement une suite de 4 octets, soit 32 bits.

### Exercice 3 : À toi de convertir

Écris en binaire les nombres `192`, `255` et `7`. Commence par le plus grand
interrupteur possible, puis complète. Tu peux vérifier avec `./teknet encode 192`,
à la ligne `bits`.

::: details Solution

- `192 = 128 + 64`, donc `11000000`
- `255` : tout est allumé, donc `11111111`
- `7 = 4 + 2 + 1`, donc `00000111`

:::

### Le masque : où s'arrête la rue ?

Une adresse IP se coupe en deux morceaux, comme une adresse postale :

- le début est **la partie réseau** : le nom de la rue ;
- la fin est **la partie machine** : le numéro dans la rue.

Toutes les machines d'une même rue partagent le même début d'adresse. Mais où se
trouve la coupure ? C'est **le masque** qui le dit. On peut l'écrire de deux
façons : `/24` veut dire "les 24 premiers bits sont la rue", ce qui s'écrit aussi
`255.255.255.0`.

![Le masque /24 coupe l'adresse en 24 bits de réseau et 8 bits de machine](/images/teknet/masque.svg)

`teknet` peut tout te détailler :

```bash
./teknet ip 192.168.1.42/24
```

Sortie attendue :

```
  Adresse : 192.168.1.42
  Masque  : 255.255.255.0  (/24 : 24 bits de réseau, 8 bits de machine)

                192      168        1       42
  Adresse  11000000 10101000 00000001 00101010
  Masque   11111111 11111111 11111111 00000000
  Réseau   11000000 10101000 00000001 00000000   <- adresse ET masque
  Partie   RRRRRRRR RRRRRRRR RRRRRRRR MMMMMMMM   <- R = réseau, M = machine

  Adresse du réseau     192.168.1.0       le nom de la rue : tous les bits M à 0
  Adresse de diffusion  192.168.1.255     le haut-parleur de la rue : tous les bits M à 1
  Première machine      192.168.1.1
  Dernière machine      192.168.1.254
  Nombre de machines    254               2^8 - 2 (on retire le réseau et la diffusion)
  Type d'adresse        privée (réseau local, invisible depuis Internet)
```

Prenons le temps de lire ça :

- **Adresse ET masque** : on compare les deux bit par bit. Le résultat vaut 1
  seulement si les deux bits valent 1. C'est ce calcul qui donne le nom de la rue.
- **L'adresse de diffusion** permet de parler à toute la rue d'un coup.
- **Le nombre de machines** : il reste 8 bits pour le numéro, soit `2^8 = 256`
  possibilités. On en retire deux (le nom de la rue et le haut-parleur), ce qui
  en laisse 254.

::: tip L'astuce pour les masques simples 💡

Avec `/8`, `/16` ou `/24`, pas besoin de binaire : on garde respectivement 1, 2 ou
3 nombres, et on remplace le reste par des 0. Le réseau de `172.16.4.9/16` est donc
`172.16.0.0`.

:::

### À quoi ça sert ?

Avant d'envoyer un paquet, ton ordinateur applique son masque pour répondre à une
question : **est-ce que le destinataire est dans ma rue ?**

- **Oui** : il lui envoie directement le paquet.
- **Non** : il le confie au **routeur**, le carrefour qui relie les rues entre
  elles. Ta box Internet est un routeur !

![Sur le même réseau les machines se parlent directement, sinon elles passent par un routeur](/images/teknet/rues-routeur.svg)

Pour poser la question à `teknet`, ajoute une deuxième adresse :

```bash
./teknet ip 192.168.1.42/24 192.168.2.10
```

La fin de la sortie attendue :

```
  Est-ce que 192.168.2.10 est sur le même réseau ?

    192.168.1.42     ET masque = 192.168.1.0
    192.168.2.10     ET masque = 192.168.2.0

  NON : rues différentes, il faut passer par un routeur.
```

::: info Adresses privées et publiques

Les adresses en `10.x.x.x`, `172.16.x.x` à `172.31.x.x` et `192.168.x.x` sont
**privées** : elles ne fonctionnent qu'à l'intérieur d'un réseau local, et des
millions de maisons utilisent les mêmes. Vu d'Internet, toute ta maison se cache
derrière une seule adresse **publique**, celle de ta box.

:::

### Exercice 4 : Le calcul de la rue

Trouve les réponses à la main, puis vérifie avec `./teknet ip`.

1. Pour `10.0.5.20/8` : quelle est l'adresse du réseau ? Combien de machines ?
2. Pour `172.16.4.9/16` : quelle est l'adresse de diffusion ? Combien de machines ?
3. `192.168.1.42/24` et `192.168.1.200` sont-elles sur le même réseau ?
4. Et avec `/25`, `192.168.1.42/25` et `192.168.1.200` ? Attention, c'est un piège !

::: details Solution

1. Réseau `10.0.0.0`, et `2^24 - 2 = 16 777 214` machines.
2. Diffusion `172.16.255.255`, et `2^16 - 2 = 65 534` machines.
3. **Oui** : le réseau est `192.168.1.0` pour les deux.
4. **Non !** Le `/25` prend aussi le premier bit du dernier nombre. `42` s'écrit
   `00101010` (il commence par 0), `200` s'écrit `11001000` (il commence par 1). Le
   résultat donne `192.168.1.0` d'un côté et `192.168.1.128` de l'autre : ce ne sont
   pas les mêmes rues.

:::

### Exercice 5 : Ton réseau à toi

Reprends l'adresse et le masque affichés par `./teknet me`, sauf `127.0.0.1`, et
passe-les à `./teknet ip`. Combien de machines peut contenir ton réseau ? Est-il
privé ou public ?

### Quiz : le masque et les réseaux

Pas de commande ici : réponds de tête. Ouvre l'indice si tu bloques, puis la réponse pour te corriger.

**1. Ton ordinateur est `192.168.1.42/24`. Quelle partie de l'adresse est le nom de la rue ?**

- **A.** `192.168.1`
- **B.** `42`
- **C.** `192.168.1.42`

::: details 💡 Un indice

Le `/24` veut dire : les 24 premiers bits sont la rue. Un nombre de l'adresse fait 8 bits.

:::

::: details ✅ La réponse

**A.** 24 bits, c'est 3 nombres de 8 bits : `192.168.1` est la rue. Le `42` est le numéro de la maison dans cette rue.

:::

**2. À quoi sert le masque ?**

- **A.** À chiffrer les paquets
- **B.** À savoir si le destinataire est dans la même rue que moi
- **C.** À choisir le port du programme

::: details 💡 Un indice

Pense à la question que ton ordinateur se pose avant chaque envoi : direct, ou par la box ?

:::

::: details ✅ La réponse

**B.** Il découpe l'adresse en rue et numéro. En comparant les rues, ton ordinateur sait s'il parle directement ou s'il passe par le routeur.

:::

**3. Tu es `192.168.1.42/24` et tu envoies un paquet à `192.168.1.200`. Direct ou par le routeur ?**

- **A.** Direct
- **B.** Par le routeur

::: details 💡 Un indice

Compare les trois premiers nombres des deux adresses.

:::

::: details ✅ La réponse

**A.** Les deux sont dans la rue `192.168.1` : le paquet part directement, sans routeur.

:::

**4. Et vers `8.8.8.8` (un serveur de Google) ?**

- **A.** Direct
- **B.** Par le routeur

::: details 💡 Un indice

`8.8.8` et `192.168.1` : est-ce la même rue ?

:::

::: details ✅ La réponse

**B.** Rue différente : ton ordinateur confie le paquet à la box, qui sait comment atteindre Internet.

:::

**5. Pourquoi les nombres d'une adresse IP s'arrêtent-ils à 255 ?**

- **A.** C'est une règle arbitraire
- **B.** Chaque nombre tient sur un octet, soit 8 bits
- **C.** Au-delà, l'adresse serait trop longue à écrire

::: details 💡 Un indice

Combien de valeurs différentes peut-on écrire avec 8 interrupteurs ?

:::

::: details ✅ La réponse

**B.** Un octet, c'est 8 bits : de `00000000` (0) à `11111111` (255). Une adresse IPv4 est simplement 4 octets.

:::

**6. Ta box et celle de ton voisin ont toutes les deux l'adresse `192.168.1.1`. Est-ce un problème ?**

- **A.** Oui, les deux réseaux vont se mélanger
- **B.** Non, ces adresses ne servent qu'à l'intérieur de chaque maison

::: details 💡 Un indice

Vu d'Internet, une maison se cache derrière une seule adresse publique.

:::

::: details ✅ La réponse

**B.** Les adresses privées (`192.168.x.x`, `10.x.x.x`, `172.16` à `172.31`) ne sortent jamais du réseau local : des millions de maisons utilisent les mêmes.

:::

**7. Passer de `/24` à `/16`, qu'est-ce que ça change pour la rue ?**

- **A.** Elle devient plus grande : elle peut contenir plus de machines
- **B.** Elle devient plus petite
- **C.** Rien, c'est juste une autre écriture

::: details 💡 Un indice

Combien de nombres la rue garde-t-elle dans chaque cas ? Et combien reste-t-il pour numéroter les machines ?

:::

::: details ✅ La réponse

**A.** Avec `/16`, seuls 2 nombres définissent la rue : il en reste 2 pour les machines, donc beaucoup plus de maisons possibles dans la même rue.

:::

::: tip À retenir 🧠

- Une adresse IP fait 4 octets, soit 32 bits.
- Le masque coupe l'adresse en **réseau** (la rue) et **machine** (le numéro).
- Même rue : on se parle directement. Rue différente : on passe par le **routeur**.

:::

## Partie 3 : TCP et UDP

Tu sais maintenant trouver le bon programme sur le bon ordinateur. Mais comment
envoyer les données ? Il existe deux grandes façons de faire, deux **protocoles** :

- **TCP**, c'est **un appel téléphonique**. On compose le numéro, l'autre décroche,
  et on discute. Si tu n'as pas entendu, tu fais répéter. Quand c'est fini, on
  raccroche.
- **UDP**, c'est **une carte postale**. Tu écris l'adresse, tu la postes, et tu
  passes à autre chose. Arrivera-t-elle ? Dans quel ordre ? Tu n'en sauras rien.

![TCP ouvre une connexion et renvoie ce qui se perd, UDP envoie sans rien vérifier](/images/teknet/tcp-vs-udp.svg)

### Exercice 6 : Ta première carte postale

Ouvre deux terminaux. Dans le premier, mets `teknet` à l'écoute en UDP sur le
port 9000 :

```bash
./teknet listen udp 9000
```

Dans le deuxième, envoie un message à ce port, sur ton propre ordinateur :

```bash
./teknet send udp 127.0.0.1 9000 Bonjour
```

Sortie attendue dans le deuxième terminal :

```
UDP : pas de connexion, pas de bonjour, j'envoie directement vers 127.0.0.1:9000.
  -> "Bonjour" (7 octets) parti
Terminé. Est-ce que c'est arrivé ? Aucune idée : UDP ne te le dira jamais.
```

Sortie attendue dans le premier terminal :

```
En écoute en UDP sur le port 9000.
Seul cet ordinateur peut me joindre (127.0.0.1:9000). Ajoute --lan pour ouvrir aux voisins.
Ctrl+C pour arrêter.

[14:37:13] Datagramme de 7 octets, venu de 127.0.0.1:46596
           texte : "Bonjour"
           hexa  : 42 6F 6E 6A 6F 75 72
```

Bravo, tu viens de faire parler deux programmes ! 🎉 Un paquet UDP s'appelle un
**datagramme**. Ne t'occupe pas de la ligne `hexa` pour le moment, nous y
reviendrons dans la partie 5.

Remarque le numéro après `127.0.0.1:` : l'expéditeur aussi possède un port, choisi
au hasard, pour pouvoir recevoir une éventuelle réponse.

### Exercice 7 : Quand personne n'écoute

Que se passe-t-il si personne n'est là pour recevoir ? Arrête le `listen` avec
`Ctrl+C`, puis renvoie le même message :

```bash
./teknet send udp 127.0.0.1 9000 Bonjour
```

Aucune erreur ! Le message est parti et s'est perdu, sans que personne ne le
sache. Essaie maintenant la même chose en TCP :

```bash
./teknet send tcp 127.0.0.1 9000 Bonjour
```

Sortie attendue :

```
TCP : j'appelle 127.0.0.1:9000...
  Personne ne décroche : la machine répond, mais aucun programme n'écoute sur ce port (connection refused).
  Rien n'a été envoyé. Lance d'abord : teknet listen tcp 9000
```

**C'est toute la différence.** TCP commence par appeler : s'il n'y a personne, il
le sait tout de suite. UDP ne vérifie rien.

### Exercice 8 : Ton premier appel

Dans le premier terminal, écoute cette fois en TCP :

```bash
./teknet listen tcp 9000
```

Dans le deuxième, envoie ton message :

```bash
./teknet send tcp 127.0.0.1 9000 Bonjour
```

Sortie attendue dans le premier terminal :

```
[14:37:14] 127.0.0.1:55418 a appelé : la poignée de main est faite (SYN, SYN-ACK, ACK).
[14:37:14] 7 octets reçus de 127.0.0.1:55418
           texte : "Bonjour"
           hexa  : 42 6F 6E 6A 6F 75 72
[14:37:14] 127.0.0.1:55418 a raccroché.
```

Il y a bien trois étapes : l'appel, le message, puis on raccroche. **La poignée de
main** est l'échange de trois petits paquets qui ouvre une connexion TCP :

1. `SYN` : "Allô, tu m'entends ?"
2. `SYN-ACK` : "Oui, je t'entends, et toi ?"
3. `ACK` : "Oui, c'est parti !"

![La poignée de main TCP en trois messages : SYN, SYN-ACK, ACK](/images/teknet/poignee-de-main.svg)

### Exercice 9 : Où sont passés mes messages ?

Voici une différence plus subtile. On va envoyer trois messages d'un coup à un
programme qui lit lentement, grâce à l'option `--slow`.

Commence avec UDP. Dans le premier terminal :

```bash
./teknet listen udp 9000 --slow
```

Dans le deuxième :

```bash
./teknet send udp 127.0.0.1 9000 Bonjour "ca va" "?"
```

Attends quelques secondes : le premier terminal affiche **trois datagrammes
séparés**. Arrête-le avec `Ctrl+C`, et recommence en remplaçant `udp` par `tcp`
dans les deux commandes.

Sortie attendue dans le premier terminal :

```
[14:37:20] 127.0.0.1:46966 a appelé : la poignée de main est faite (SYN, SYN-ACK, ACK).
[14:37:22] 13 octets reçus de 127.0.0.1:46966
           texte : "Bonjourca va?"
           hexa  : 42 6F 6E 6A 6F 75 72 63 61 20 76 61 3F
[14:37:23] 127.0.0.1:46966 a raccroché.
```

Tes trois messages n'en font plus qu'un !

![UDP garde les messages séparés, TCP livre un flux d'octets continu](/images/teknet/frontieres.svg)

TCP est **un tuyau d'octets** : il garantit que tout arrive dans l'ordre, mais il
ne garde pas la trace de l'endroit où finit chaque message. UDP, lui, livre chaque
datagramme entier, ou pas du tout. Retiens bien ce détail, il va revenir dans la
partie 5.

### Exercice 10 : Discute avec ton voisin

C'est le moment de sortir de ton ordinateur ! Mettez-vous à deux. L'un de vous
écoute, avec l'option `--lan` qui ouvre la porte aux autres ordinateurs :

```bash
./teknet listen tcp 6969 --lan
```

La commande affiche l'adresse à donner à ton voisin. L'autre s'y connecte, puis
écrit ce qu'il veut (Entrée pour envoyer) :

```bash
./teknet talk 192.168.1.42 6969    # remplace par l'adresse affichée chez ton voisin
```

Échangez ensuite les rôles.

::: details Ça ne marche pas ?

- **Sur les ordinateurs du Coding Club**, le pare-feu n'ouvre que le port `6969` :
  garde bien ce numéro.
- **Sur Windows**, une fenêtre du pare-feu s'ouvre au premier `--lan` : clique sur
  _Autoriser_.
- **Vous devez être sur le même réseau.** Vérifie avec `./teknet ip` que vos adresses
  sont dans la même rue.
- **Certains réseaux Wi-Fi isolent les appareils** les uns des autres. Si `Aucune
réponse` s'affiche, ce n'est peut-être pas ta faute : essayez sur un autre réseau,
  comme le partage de connexion d'un téléphone.

:::

### Qui utilise quoi ?

| Usage                                   | Protocole                 | Pourquoi                                              |
| --------------------------------------- | ------------------------- | ----------------------------------------------------- |
| Télécharger un fichier, envoyer un mail | TCP                       | Il faut que tout arrive                               |
| Afficher une page web                   | TCP                       | Pareil, une page incomplète est inutilisable          |
| Appel vocal (Discord...)                | UDP                       | Un son en retard ne sert plus à rien                  |
| Jeu en ligne rapide                     | UDP                       | La position d'il y a une seconde n'intéresse personne |
| Trouver l'adresse d'un site (DNS)       | UDP                       | Une toute petite question, une toute petite réponse   |
| Minecraft                               | TCP (Java), UDP (Bedrock) | Les deux choix existent !                             |

Le web le plus récent (HTTP/3) passe d'ailleurs par UDP, et reconstruit sa propre fiabilité
au-dessus. Tu feras la même chose dans la mission !

|                               | TCP                                | UDP                             |
| ----------------------------- | ---------------------------------- | ------------------------------- |
| **L'image**                   | Un appel téléphonique              | Une carte postale               |
| **Connexion avant d'envoyer** | Oui, la poignée de main            | Non                             |
| **Tout arrive ?**             | Oui, sinon la connexion est coupée | Pas forcément                   |
| **Dans l'ordre ?**            | Oui                                | Pas forcément                   |
| **Frontières des messages**   | Non, un tuyau d'octets             | Oui, un datagramme reste entier |
| **Attente**                   | Il attend les confirmations        | Aucune                          |

### Quiz : TCP ou UDP ?

Pas de commande ici : réponds de tête. Ouvre l'indice si tu bloques, puis la réponse pour te corriger.

**1. Tu envoies un fichier important à un ami. Quel protocole ?**

- **A.** TCP
- **B.** UDP

::: details 💡 Un indice

Peut-on se permettre de perdre un morceau du fichier ?

:::

::: details ✅ La réponse

**A.** TCP : tout doit arriver entier et dans l'ordre, quitte à attendre un peu.

:::

**2. Un jeu en ligne envoie la position du joueur 60 fois par seconde. Quel protocole, en général ?**

- **A.** TCP
- **B.** UDP

::: details 💡 Un indice

Que vaut une position vieille d'une seconde, alors que la suivante arrive déjà ?

:::

::: details ✅ La réponse

**B.** UDP : une position en retard ne sert à rien. Attendre un renvoi ferait laguer le jeu.

:::

**3. En UDP, tu envoies un message à un port où personne n'écoute. Qu'est-ce que tu vois ?**

- **A.** Une erreur
- **B.** Rien, tout a l'air normal
- **C.** Le message attend que quelqu'un arrive

::: details 💡 Un indice

Souviens-toi de l'exercice 7 : "Terminé. Est-ce que c'est arrivé ? Aucune idée."

:::

::: details ✅ La réponse

**B.** Pas de connexion, pas d'accusé de réception : UDP envoie et ne sait jamais ce qui s'est passé.

:::

**4. Et la même chose en TCP ?**

- **A.** Rien, tout a l'air normal
- **B.** Une erreur tout de suite : connexion refusée
- **C.** Le message part quand même

::: details 💡 Un indice

TCP commence par appeler avant d'envoyer quoi que ce soit.

:::

::: details ✅ La réponse

**B.** La poignée de main échoue : personne ne décroche. TCP le sait immédiatement et n'envoie rien.

:::

**5. À quoi sert la poignée de main (SYN, SYN-ACK, ACK) ?**

- **A.** À chiffrer la connexion
- **B.** À vérifier que l'autre est là et prêt, avant d'envoyer
- **C.** À choisir le port

::: details 💡 Un indice

Dans l'image du téléphone : que fait-on avant de commencer à parler ?

:::

::: details ✅ La réponse

**B.** C'est le "allô, tu m'entends ?" du téléphone : les deux côtés confirment qu'ils sont prêts.

:::

**6. Tu envoies 3 messages d'un coup en TCP. Que reçoit l'autre côté ?**

- **A.** Toujours 3 messages séparés
- **B.** Des octets dans l'ordre, éventuellement collés en un seul bloc

::: details 💡 Un indice

Souviens-toi de `Bonjourca va?` à l'exercice 9.

:::

::: details ✅ La réponse

**B.** TCP est un tuyau d'octets : il garantit l'ordre, pas les frontières des messages.

:::

## Partie 4 : Pertes et désordre

"Pas forcément", ça veut dire quoi ? Sur un vrai réseau, tes paquets traversent de
nombreux routeurs, et plusieurs choses peuvent arriver :

- **La perte** : un routeur débordé jette des paquets, le Wi-Fi subit des
  interférences...
- **Le désordre** : deux paquets prennent des chemins différents, et le second
  arrive avant le premier.
- **Le doublon** : un même paquet arrive deux fois.

![Sur un réseau, des paquets peuvent se perdre, arriver dans le désordre ou en double](/images/teknet/perte-desordre.svg)

Problème : sur `127.0.0.1`, le réseau est parfait, tu ne verras jamais ça ! C'est
pourquoi `teknet` possède un **facteur farceur** : un programme qui se place entre
l'expéditeur et le destinataire, et qui fait exprès de mal travailler.

![Le relais chaos se place entre l'expéditeur et le destinataire](/images/teknet/montage-chaos.svg)

### Exercice 11 : Le facteur farceur

Il te faut trois terminaux, à lancer dans cet ordre.

Terminal 1, celui qui reçoit :

```bash
./teknet listen udp 9000
```

Terminal 2, le facteur. Il écoute sur le port 9001 et livre au port 9000, avec 30 %
de pertes et 30 % de retards :

```bash
./teknet chaos 9001 9000 --loss 30 --reorder 30
```

Terminal 3, celui qui envoie. Il écrit au facteur (port **9001**), 10 paquets
numérotés :

```bash
./teknet send udp 127.0.0.1 9001 --count 10
```

Le hasard sera différent chez toi, mais voici un exemple. Dans le terminal 2 :

```
[14:37:24] #001 -> "paquet 01/10"                   PERDU
[14:37:24] #002 -> "paquet 02/10"                   transmis
[14:37:24] #003 -> "paquet 03/10"                   PERDU
[14:37:25] #004 -> "paquet 04/10"                   PERDU
[14:37:25] #005 -> "paquet 05/10"                   transmis
[14:37:25] #006 -> "paquet 06/10"                   transmis
[14:37:25] #007 -> "paquet 07/10"                   RETARDÉ de 320 ms
[14:37:25] #008 -> "paquet 08/10"                   PERDU
[14:37:25] #009 -> "paquet 09/10"                   transmis
[14:37:25] #010 -> "paquet 10/10"                   RETARDÉ de 706 ms
```

Et dans le terminal 1, ce qui arrive vraiment :

```
[14:37:24] paquet 02/10  <- TROU : il en manque 1 avant lui
[14:37:25] paquet 05/10  <- TROU : il en manque 2 avant lui
[14:37:25] paquet 06/10
[14:37:25] paquet 09/10  <- TROU : il en manque 2 avant lui
[14:37:25] paquet 07/10  <- EN RETARD : il s'est fait doubler
[14:37:26] paquet 10/10

Bilan : 6 sur 10 sont arrivés
  Jamais arrivés : 1 3 4 8
  Arrivés en retard : 7
```

Et que dit le terminal 3, l'expéditeur ? **Absolument rien.** Pour lui, tout s'est
bien passé !

### Exercice 12 : Joue avec le facteur

Arrête le facteur avec `Ctrl+C`, relance-le avec d'autres réglages, et renvoie les
paquets avec la commande du terminal 3. Essaie de prévoir le résultat avant de
regarder :

```bash
./teknet chaos 9001 9000                    # aucun problème
./teknet chaos 9001 9000 --loss 100         # tout se perd
./teknet chaos 9001 9000 --dup 50           # la moitié arrive en double
./teknet chaos 9001 9000 --reorder 100      # tout est retardé au hasard
```

::: details Vérifie que tu as compris

**Avec `--loss 100`, est-ce que le terminal 3 affiche une erreur ?** Non ! Il dit
toujours "parti". En UDP, l'expéditeur ne peut pas savoir.

**Avec `--reorder 100`, est-ce qu'il y a des pertes ?** Non : tous les paquets
finissent par arriver, mais dans un ordre quelconque, car chacun reçoit un retard
différent.

:::

### Comment réparer ça ?

Si tu devais fiabiliser ces cartes postales, que ferais-tu ? Prends une minute pour
y réfléchir. Voici ce qu'on peut imaginer :

1. **Numéroter chaque paquet.** Le destinataire voit les trous et peut remettre
   dans l'ordre.
2. **Confirmer la réception.** Le destinataire répond "bien reçu, j'attends le
   suivant". Cet accusé de réception s'appelle un **ACK**.
3. **Renvoyer après un silence.** Sans ACK au bout d'un moment, l'expéditeur renvoie
   le paquet.
4. **Mettre de côté ce qui arrive en avance**, en attendant de combler le trou.

![Numéroter, confirmer, renvoyer après un silence et mettre de côté : le paquet 2 perdu est réparé](/images/teknet/fiabilite-tcp.svg)

Félicitations, tu viens d'inventer **TCP** ! C'est exactement ce qu'il fait pour toi,
caché à l'intérieur de ton système d'exploitation, au-dessus de paquets qui peuvent
se perdre à tout moment.

### Exercice 13 : La course

La commande `race` simule le même envoi en UDP et en TCP, et détaille tout ce qui se
passe. Commence avec un réseau parfait :

```bash
./teknet race --packets 4 --loss 0 --reorder 0
```

Puis avec un réseau de mauvaise qualité. L'option `--seed 7` permet d'obtenir le même
hasard que dans cet exemple :

```bash
./teknet race --packets 6 --seed 7
```

Voici la partie TCP, lis-la tranquillement :

```
  temps     expéditeur             destinataire
     0 ms   SYN "allô ?"  ----->
    50 ms                    <---- SYN-ACK "oui, j'écoute"
   100 ms   ACK "c'est parti"  ----->
   100 ms   envoie #1  ----->
   110 ms   envoie #2  ----X perdu en route
   120 ms   envoie #3  ----->
   130 ms   envoie #4  ----->
   170 ms                          reçoit #3 en avance : mis de côté, il manque #1
   170 ms                    X---- ACK "j'attends #1" perdu en route
   180 ms                          reçoit #4 en avance : mis de côté, il manque #1
   180 ms                    <---- ACK "j'attends #1"
   346 ms                          reçoit #1 : donne 1 à l'appli
   346 ms                    X---- ACK "j'attends #2" perdu en route
   400 ms   pas de nouvelle de #1 depuis 300 ms...
   400 ms   renvoie #1  ----->
   450 ms                          reçoit #1 : déjà eu, ignoré
   450 ms                    <---- ACK "j'attends #2"
   500 ms   reçoit l'ACK : tout est bien arrivé jusqu'à #1
   500 ms   envoie #5  ----->
   550 ms                          reçoit #5 en avance : mis de côté, il manque #2
   550 ms                    <---- ACK "j'attends #2"
   800 ms   pas de nouvelle de #2 depuis 300 ms...
   800 ms   renvoie #2  ----->
   850 ms                          reçoit #2 : donne 2, 3, 4, 5 à l'appli
   850 ms                    <---- ACK "j'attends #6"
   900 ms   reçoit l'ACK : tout est bien arrivé jusqu'à #5
   900 ms   envoie #6  ----->
  1086 ms                          reçoit #6 : donne 6 à l'appli
  1086 ms                    <---- ACK "j'attends #7"
  1136 ms   reçoit l'ACK : tout est bien arrivé jusqu'à #6
```

Tout y est : les paquets mis de côté, les ACK perdus eux aussi, le renvoi après le
silence, et un paquet réparé qui libère d'un coup tous ceux qui l'attendaient. Voici
le résultat de la course :

```
                        UDP           TCP
  Paquets reçus         4/6           6/6
  Dans l'ordre          oui           oui
  Paquets envoyés       6             8 + 7 ACK
  Temps total           100 ms        1136 ms

  L'appli reçoit, en UDP : 3 4 5 6
  L'appli reçoit, en TCP : 1 2 3 4 5 6
```

TCP a tout livré, mais il lui a fallu **plus de dix fois plus de temps**. La fiabilité a un
prix !

### Exercice 14 : Le prix de la fiabilité

L'option `--brief` n'affiche que le résultat. Lance ces courses de 10 paquets, sans
retards, avec de plus en plus de pertes, et note le temps de chaque colonne :

```bash
./teknet race --reorder 0 --brief --seed 1 --loss 0
./teknet race --reorder 0 --brief --seed 1 --loss 10
./teknet race --reorder 0 --brief --seed 1 --loss 30
./teknet race --reorder 0 --brief --seed 1 --loss 50
```

::: details Ce que tu devrais obtenir

| Pertes | UDP : reçus | UDP : temps | TCP : reçus | TCP : temps |
| ------ | ----------- | ----------- | ----------- | ----------- |
| 0 %    | 10/10       | 140 ms      | 10/10       | 410 ms      |
| 10 %   | 9/10        | 140 ms      | 10/10       | 800 ms      |
| 30 %   | 5/10        | 140 ms      | 10/10       | 1730 ms     |
| 50 %   | 3/10        | 100 ms      | 10/10       | 14100 ms    |

Plus le réseau est mauvais, plus TCP met de temps, car il attend et il renvoie. UDP
reste rapide, mais il perd de plus en plus de paquets. Il n'y a pas de meilleur
protocole : **tout dépend de ce qu'on envoie**.

Pendant un appel vocal, un son qui arrive avec une seconde de retard est inutile :
mieux vaut un petit trou dans la conversation. Pour un fichier, en revanche, un seul
octet manquant peut tout casser : on préfère attendre.

:::

::: info Une simulation simplifiée

`race` simule un TCP simplifié pour rester lisible. Le vrai TCP est bien plus malin :
il renvoie sans attendre quand il comprend qu'un paquet manque, et il ralentit quand
le réseau sature. Le principe reste le même.

:::

### Quiz : pertes et accusés de réception

Pas de commande ici : réponds de tête. Ouvre l'indice si tu bloques, puis la réponse pour te corriger.

**1. Un routeur jette un paquet UDP. Que sait l'expéditeur ?**

- **A.** Il est prévenu tout de suite
- **B.** Rien : personne ne le prévient
- **C.** Il le voit au bout de quelques secondes

::: details 💡 Un indice

Dans l'exercice 11, que disait le terminal de l'expéditeur ?

:::

::: details ✅ La réponse

**B.** Rien. En UDP, c'est à ton programme de gérer ce cas.

:::

**2. À quoi sert un ACK ?**

- **A.** À numéroter les paquets
- **B.** À confirmer à l'expéditeur que le paquet est bien arrivé
- **C.** À ralentir le réseau

::: details 💡 Un indice

ACK vient de _acknowledgement_ : un accusé de réception.

:::

::: details ✅ La réponse

**B.** Le destinataire répond "bien reçu, j'attends le suivant". Sans cette réponse, l'expéditeur ne peut pas savoir.

:::

**3. Comment TCP s'aperçoit-il qu'un paquet s'est perdu ?**

- **A.** Le réseau le prévient
- **B.** L'ACK n'arrive pas à temps
- **C.** Il ne s'en aperçoit jamais

::: details 💡 Un indice

Qui parle à qui, et qu'est-ce qui manque ?

:::

::: details ✅ La réponse

**B.** Pas d'ACK au bout d'un moment : l'expéditeur renvoie le paquet.

:::

**4. Le paquet 5 arrive avant le paquet 4. Que fait le destinataire TCP ?**

- **A.** Il donne le 5 tout de suite à l'application
- **B.** Il met le 5 de côté et attend le 4
- **C.** Il jette le 5

::: details 💡 Un indice

TCP promet de livrer les octets dans l'ordre.

:::

::: details ✅ La réponse

**B.** Il garde le 5 sous le coude, redemande le 4, puis livre 4 et 5 d'un coup, dans le bon ordre.

:::

**5. Un paquet est bien arrivé, mais son ACK s'est perdu. Que se passe-t-il ?**

- **A.** Le paquet est perdu aussi
- **B.** L'expéditeur renvoie ; le destinataire voit un doublon et l'ignore
- **C.** La connexion est coupée immédiatement

::: details 💡 Un indice

Chaque paquet a un numéro : à quoi ça sert quand il arrive deux fois ?

:::

::: details ✅ La réponse

**B.** L'expéditeur ne peut pas deviner que le paquet est passé : il renvoie. Grâce au numéro, le destinataire reconnaît le doublon et l'ignore.

:::

**6. Pourquoi TCP est-il plus lent qu'UDP sur un mauvais réseau ?**

- **A.** Il envoie plus de données
- **B.** Il attend les accusés de réception et renvoie ce qui manque
- **C.** Il utilise des câbles différents

::: details 💡 Un indice

Regarde la course de l'exercice 13 : 1136 ms contre 100 ms.

:::

::: details ✅ La réponse

**B.** La fiabilité a un prix : plus le réseau est mauvais, plus TCP attend et renvoie. UDP reste rapide, mais perd des paquets.

:::

::: tip À retenir 🧠

- Un réseau peut **perdre**, **mélanger** et **doubler** les paquets.
- UDP laisse le problème à ton programme. TCP le résout, au prix de l'attente.
- TCP repose sur des **numéros**, des **accusés de réception** et des **renvois**.

:::

## Partie 5 : Protocole texte ou binaire

Tu sais faire voyager des octets. Mais encore faut-il que les deux programmes se
comprennent ! C'est le rôle d'un **protocole** : les règles du jeu sur lesquelles on
s'est mis d'accord à l'avance. Qui parle en premier ? À quoi ressemble un message ?
Comment sait-on qu'il est terminé ?

TCP et UDP transportent les octets, mais ce qu'ils signifient, c'est à nous de le
décider. Et il y a deux grandes écoles.

### Le protocole texte

On écrit des phrases que l'humain peut lire. Quand ton navigateur demande une page,
il envoie réellement ce texte :

```
GET /index.html HTTP/1.1
Host: www.epitech.eu
```

Chaque caractère occupe un octet, selon une table appelée
[ASCII](https://man7.org/linux/man-pages/man7/ascii.7.html). Regarde par exemple :

```bash
./teknet encode "OK 12"
```

Sortie attendue :

```
Le texte "OK 12" fait 5 octets :

  car.   hexa   décimal   bits
  O      4F     79        01001111
  K      4B     75        01001011
  (esp)  20     32        00100000
  1      31     49        00110001
  2      32     50        00110010

D'un seul coup : 4F 4B 20 31 32
```

::: tip C'est quoi, cette colonne "hexa" ? 🔢

Écrire 8 bits, c'est long. On utilise donc souvent **l'hexadécimal** : on compte de 0
à 15 avec les chiffres `0` à `9` puis les lettres `A` à `F`. Deux caractères suffisent
alors pour écrire exactement un octet : `4F` veut dire `4 x 16 + 15 = 79`.

C'est la ligne `hexa` que `teknet` t'affiche depuis le début : **ce sont les vrais
octets qui ont voyagé**.

:::

### Le protocole binaire

Regarde maintenant comment s'écrit un nombre dans les deux cas :

```bash
./teknet encode 1000
```

Sortie attendue :

```
Le nombre 1000 peut voyager de deux façons :

  EN TEXTE : chaque chiffre est un caractère (4 octets)
    caractères : '1'  '0'  '0'  '0'
    hexa       :  31   30   30   30

  EN BINAIRE : le nombre lui-même, ça dépend de la taille de la case
    sur 1 octet   : impossible, le maximum est 255
    sur 2 octets  : 03 E8
    sur 4 octets  : 00 00 03 E8
    bits          : 00000011 11101000
    vérification  : 3 x 256 + 232 = 1000
    à l'envers    : E8 03  ("little-endian" : l'ordre interne d'un PC, pas celui du réseau)

En texte : 4 octets. En binaire : 2 octets, pour le même nombre.
```

En binaire, on n'écrit plus de phrases : on remplit **un formulaire**. Chaque case a
une place et une taille fixées à l'avance. Par exemple, pour payer 12 canelés avec le
ticket 7391 :

![Le même message prend 14 octets en texte et 8 octets en binaire](/images/teknet/texte-vs-binaire.svg)

::: info Dans quel sens écrire un nombre ?

Sur plusieurs octets, deux ordres sont possibles. **Big-endian** place l'octet le plus
gros en premier (`03 E8`), comme quand on écrit un nombre sur papier. C'est l'ordre
utilisé sur le réseau. **Little-endian** fait l'inverse (`E8 03`), et c'est l'ordre
interne de ton PC. Si les deux programmes ne sont pas d'accord, 1000 devient 59395 !

:::

![Les octets 03 E8 valent 1000 en big-endian mais 59395 en little-endian](/images/teknet/endian.svg)

|                              | Texte                           | Binaire                                |
| ---------------------------- | ------------------------------- | -------------------------------------- |
| **Un humain peut le lire**   | Oui, et même le taper à la main | Non, il faut sa notice                 |
| **Taille**                   | Plus gros                       | Compact                                |
| **Lecture par le programme** | Il faut découper et convertir   | Directe et rapide                      |
| **Erreurs de format**        | Faciles à repérer               | Difficiles à voir                      |
| **Exemples**                 | HTTP/1.1, mail (SMTP)           | DNS, en-têtes TCP et IP, jeux en ligne |

### Exercice 15 : Vois la différence

Écoute en TCP dans un terminal :

```bash
./teknet listen tcp 9000
```

Dans un autre, envoie le même ordre sous ses deux formes. L'option `--hex` permet
d'envoyer directement des octets :

```bash
./teknet send tcp 127.0.0.1 9000 "PAYER 12 7391"
./teknet send tcp 127.0.0.1 9000 --hex "50 01 00 0C 00 00 1C DF"
```

Sortie attendue dans le premier terminal :

```
[14:37:29] 13 octets reçus de 127.0.0.1:46968
           texte : "PAYER 12 7391"
           hexa  : 50 41 59 45 52 20 31 32 20 37 33 39 31
[14:37:29] 8 octets reçus de 127.0.0.1:33202
           texte : "P·······"
           hexa  : 50 01 00 0C 00 00 1C DF
```

L'un se lit tout seul, l'autre ressemble à du charabia (les `·` sont des octets qui ne
correspondent à aucun caractère affichable). Pourtant, **les deux disent la même
chose**.

### Où finit un message ?

Tu te souviens de l'exercice 9 ? TCP avait collé nos messages ensemble. Un protocole
sur TCP doit donc expliquer comment les découper. Il existe trois solutions classiques :

![Un séparateur, une taille fixe ou la taille d'abord : trois façons de découper un flux d'octets en messages](/images/teknet/fin-de-message.svg)

| Méthode           | Principe                                                              | Exemple                             |
| ----------------- | --------------------------------------------------------------------- | ----------------------------------- |
| Un séparateur     | Un caractère spécial marque la fin, souvent le retour à la ligne `\n` | Les protocoles texte                |
| Une taille fixe   | Tous les messages font le même nombre d'octets                        | Le formulaire de 8 octets ci-dessus |
| La taille d'abord | Les premiers octets annoncent la longueur de la suite                 | La plupart des protocoles binaires  |

En UDP, le problème n'existe pas : le datagramme est déjà un message complet.

### Exercice 16 : Le déchiffrage

Sans regarder la solution :

1. Quels octets représentent le nombre `7391` sur 4 octets ?
2. Quel nombre se cache derrière `00 00 BC 45` ?
3. Combien d'octets économise-t-on en envoyant `4000000000` en binaire sur 4 octets
   plutôt qu'en texte ?

Utilise `./teknet encode`. Pour lire de l'hexadécimal, ajoute `0x` devant :
`./teknet encode 0x0000BC45`.

::: details Solution

1. `00 00 1C DF`
2. `48197`
3. Le texte prend 10 octets, le binaire 4 : on économise 6 octets.

:::

### Quiz : texte, binaire et frontières

Pas de commande ici : réponds de tête. Ouvre l'indice si tu bloques, puis la réponse pour te corriger.

**1. Quel est le gros avantage d'un protocole texte ?**

- **A.** Il est plus petit
- **B.** Il est plus rapide à lire pour le programme
- **C.** Un humain peut le lire et le taper à la main

::: details 💡 Un indice

Tu l'as fait à la main avec `teknet talk` à l'étape 1 de la mission.

:::

::: details ✅ La réponse

**C.** Tu peux le lire, le déboguer et même l'écrire sans programme. Le binaire est plus compact, mais illisible sans sa notice.

:::

**2. Le nombre 1000 en texte (`"1000"`) prend 4 octets. En binaire sur 2 octets, il en prend 2. Pourquoi ?**

- **A.** Le binaire compresse les données
- **B.** Le texte écrit un caractère par chiffre, le binaire stocke le nombre lui-même
- **C.** Le texte est toujours deux fois plus gros

::: details 💡 Un indice

Regarde les lignes `EN TEXTE` et `EN BINAIRE` de `./teknet encode 1000`.

:::

::: details ✅ La réponse

**B.** Un octet par chiffre en texte (`'1'`, `'0'`, `'0'`, `'0'`). En binaire, 2 octets suffisent pour écrire 1000 d'un coup (`03 E8`).

:::

**3. En big-endian, les octets `03 E8` représentent quel nombre ?**

- **A.** 1000
- **B.** 59395

::: details 💡 Un indice

Big-endian : l'octet le plus gros d'abord, comme quand on écrit un nombre.

:::

::: details ✅ La réponse

**A.** `03 E8` = 3 x 256 + 232 = 1000. Lu à l'envers (little-endian), `E8 03` donnerait 59395.

:::

**4. Un message binaire commence par `05 48 65 6C 6C 6F`. Que fait le premier octet, `05` ?**

- **A.** C'est une lettre
- **B.** Il annonce que 5 octets de données suivent
- **C.** C'est le numéro du paquet

::: details 💡 Un indice

Regarde la méthode "la taille d'abord" : combien d'octets viennent après le `05` ?

:::

::: details ✅ La réponse

**B.** C'est la taille d'abord : 5 octets suivent (`48 65 6C 6C 6F`, soit le texte `Hello`). Le destinataire sait ainsi où le message s'arrête.

:::

**5. En UDP, pourquoi n'a-t-on pas besoin de dire où finit chaque message ?**

- **A.** Parce qu'UDP les numérote
- **B.** Parce qu'un datagramme est déjà un message complet
- **C.** Parce qu'UDP les colle ensemble

::: details 💡 Un indice

Souviens-toi de l'exercice 9 : "trois datagrammes séparés".

:::

::: details ✅ La réponse

**B.** UDP garde les frontières : chaque datagramme arrive entier, ou pas du tout. C'est TCP qui colle les octets.

:::

**6. Deux programmes ne sont pas d'accord sur l'ordre des octets. Que risque-t-il d'arriver au nombre 1000 ?**

- **A.** Rien, l'ordinateur corrige tout seul
- **B.** Il est lu comme 59395
- **C.** Le message est refusé par le réseau

::: details 💡 Un indice

Personne ne vérifie : chaque côté lit les octets comme il en a l'habitude.

:::

::: details ✅ La réponse

**B.** Le réseau ne regarde pas le contenu. C'est pour ça qu'on s'est mis d'accord : sur le réseau, c'est toujours big-endian.

:::

::: tip À retenir 🧠

- Un **protocole** est un ensemble de règles communes.
- **Le texte** est lisible et facile à déboguer. **Le binaire** est compact et rapide.
- Sur le réseau, les nombres s'écrivent en **big-endian**.
- Sur TCP, c'est au protocole d'indiquer **où finit chaque message**.

:::

## Partie 6 : La mission

Paul est pâtissier à Bordeaux, et ses canelés sont les meilleurs de la ville. Il veut
bien te donner sa recette secrète, mais il va falloir la mériter : sa boutique est
informatisée, et chaque étape parle un protocole différent !

![Les trois étapes de la mission : le comptoir, la caisse, la recette](/images/teknet/mission-paul.svg)

Ouvre un terminal et ouvre la boutique. **Laisse ce terminal ouvert et garde-le sous
les yeux** : il affiche tout ce que Paul reçoit et t'expliquera tes erreurs.

```bash
./teknet paul
```

::: info Comment on parle à Paul avec `teknet talk` 💬

`talk` fonctionne comme une messagerie, dans **un deuxième terminal** (le premier reste
celui de Paul). À chaque étape, c'est le même geste :

1. Tu lances la commande : `talk` se connecte et te dit `Connecté`.
2. Tu écris ton message, puis tu appuies sur **Entrée** pour l'envoyer.
3. Paul répond juste en dessous, sur une ligne qui commence par `<`.
4. Pour raccrocher : `Ctrl+C`.

Ce qui change d'une étape à l'autre, c'est **ce que tu écris** :

| Étape       | Commande                             | Ce que tu écris                           | Ce que Paul répond                                                          |
| ----------- | ------------------------------------ | ----------------------------------------- | --------------------------------------------------------------------------- |
| 1. Comptoir | `./teknet talk 127.0.0.1 4242`       | Des mots, comme `COMMANDE 12`             | Une phrase, tout de suite                                                   |
| 2. Caisse   | `./teknet talk 127.0.0.1 4243 --hex` | 8 octets en hexa, séparés par des espaces | 8 octets, tout de suite                                                     |
| 3. Recette  | `./teknet talk 127.0.0.1 4244 --udp` | Un ordre comme `RECETTE <code>`           | Plusieurs lignes, après quelques secondes, dans le désordre (et pas toutes) |

:::

### Étape 1 : Le comptoir (TCP, texte)

Le comptoir parle un protocole texte, ligne par ligne, sur le port 4242. Comme c'est du
texte, tu peux lui parler à la main ! Ouvre un deuxième terminal :

```bash
./teknet talk 127.0.0.1 4242
```

Écris un message, appuie sur Entrée : les lignes qui commencent par `<` sont les
réponses de Paul.

| Ce que tu écris     | Ce que ça fait                |
| ------------------- | ----------------------------- |
| `AIDE`              | Donne la liste des commandes  |
| `BONJOUR`           | Dit bonjour, tout simplement  |
| `MENU`              | Affiche la carte              |
| `COMMANDE <nombre>` | Commande ce nombre de canelés |
| `AUREVOIR`          | Raccroche                     |

**Ton objectif : commander 12 canelés et noter ton ticket.**

1. Lance `./teknet talk 127.0.0.1 4242` : Paul t'accueille tout seul.
2. Écris `COMMANDE 12`, puis Entrée.
3. Paul répond `OK 12 canelés, ton ticket est le ...` : **note ce numéro**, c'est ton
   ticket. Il change chaque fois que tu relances `teknet paul`.
4. Raccroche avec `Ctrl+C`.

Essaie aussi de faire des erreurs, comme `COMMANDE douze`, pour voir la réaction de
Paul. Voici un exemple (ton ticket sera différent) :

```
< Bienvenue chez Paul, pâtissier à Bordeaux ! Écris AIDE pour savoir ce que je comprends.
BONJOUR
< Bonjour ! Écris MENU pour voir la carte.
COMMANDE douze
< ERREUR "douze" n'est pas une quantité : écris un nombre (en chiffres) entre 1 et 65535.
COMMANDE 12
< OK 12 canelés, ton ticket est le 7391. Va payer à la caisse : port 4243. Attention, la caisse ne parle qu'en BINAIRE !
```

### Étape 2 : La caisse (TCP, binaire)

La caisse, sur le port 4243, n'accepte qu'un **formulaire de 8 octets**. Pas de phrase,
pas de retour à la ligne : 8 octets, ni plus ni moins.

| Position | Taille   | Case      | Valeur à écrire                |
| -------- | -------- | --------- | ------------------------------ |
| 1        | 1 octet  | Signature | `50`                           |
| 2        | 1 octet  | Type      | `01` (je veux payer)           |
| 3 et 4   | 2 octets | Quantité  | Le nombre de canelés commandés |
| 5 à 8    | 4 octets | Ticket    | Le numéro de ton ticket        |

Pour trouver les octets de tes nombres, regarde les lignes `sur 2 octets` et
`sur 4 octets` de ces commandes (remplace `7391` par ton ticket) :

```bash
./teknet encode 12
./teknet encode 7391
```

Assemble ton formulaire : les 8 octets, **dans l'ordre**, séparés par des espaces. Avec le
ticket de l'exemple (7391) et 12 canelés, on obtient :

| Case   | Signature | Type | Quantité (12) | Ticket (7391) |
| ------ | --------- | ---- | ------------- | ------------- |
| Octets | `50`      | `01` | `00 0C`       | `00 00 1C DF` |

Ce qui donne `50 01 00 0C 00 00 1C DF`. Ouvre maintenant la discussion avec l'option
`--hex` : elle te fait **écrire et lire des octets en hexadécimal**, au lieu du texte.

```bash
./teknet talk 127.0.0.1 4243 --hex
```

Écris tes 8 octets (avec **ton** ticket), puis Entrée. La caisse répond aussitôt :

```
50 01 00 0C 00 00 1C DF
  8 octets envoyés
< 50 81 00 00 00 08 89 3E   (8 octets)
```

La ligne `8 octets envoyés` confirme que ton formulaire est parti. La ligne qui commence par
`<` est la réponse de Paul : elle aussi fait 8 octets, à lire case par case.

![Le formulaire envoyé à la caisse et sa réponse, case par case](/images/teknet/caisse.svg)

La caisse répond avec un formulaire de 8 octets :

| Position | Taille   | Case        | Signification                               |
| -------- | -------- | ----------- | ------------------------------------------- |
| 1        | 1 octet  | Signature   | Toujours `50`                               |
| 2        | 1 octet  | Type        | `81` (voici ton reçu)                       |
| 3        | 1 octet  | Statut      | `00` si tout va bien, voir ci-dessous sinon |
| 4        | 1 octet  | Réservé     | Toujours `00`                               |
| 5 à 8    | 4 octets | Code secret | Le code de l'étape suivante                 |

**Ton objectif : obtenir un statut `00` et retrouver ton code secret.**

1. Regarde la réponse de Paul : 8 octets après le `<`.
2. Le 3ᵉ octet est le statut. **`00` veut dire que tout va bien** ; sinon, ouvre
   "Ça ne marche pas ?" plus bas.
3. Les 4 derniers octets forment ton code secret. Pour le traduire en nombre, colle-les
   après `0x`, sans espaces :

```bash
./teknet encode 0x0008893E
```

```
Le nombre 559422 peut voyager de deux façons :
```

::: details Ça ne marche pas ?

Regarde d'abord le terminal de Paul : il te dit ce qu'il a compris de ton formulaire.

| Statut | Signification                                            |
| ------ | -------------------------------------------------------- |
| `01`   | Le premier octet n'est pas `50`. Es-tu bien en `--hex` ? |
| `02`   | Le deuxième octet n'est pas `01`                         |
| `03`   | Ce ticket n'existe pas. Vérifie ses 4 octets             |
| `04`   | Ce n'est pas la quantité commandée pour ce ticket        |

**Rien ne s'affiche ?** Tu as sûrement envoyé moins de 8 octets. La caisse attend la
suite : le terminal de Paul te le confirme. C'est le problème de la taille fixe !

**Tu as relancé `teknet paul` ?** Paul a tout oublié, il faut recommander.

:::

### Étape 3 : La recette (UDP, en vrac)

Plus que la recette ! Elle est envoyée sur le port 4244, **en UDP et sur un réseau en très
mauvais état**. Ouvre une nouvelle discussion :

```bash
./teknet talk 127.0.0.1 4244 --udp
```

| Ce que tu écris           | Ce que ça fait                                                     |
| ------------------------- | ------------------------------------------------------------------ |
| `RECETTE <code>`          | Paul envoie toutes les lignes de la recette                        |
| `ENCORE <code> <numéros>` | Paul renvoie les lignes demandées, par exemple `ENCORE 559422 3 6` |
| `VALIDE <code> <mot>`     | Paul vérifie le mot secret                                         |

La recette fait 7 lignes, et chacune arrive sous la forme `numéro/total|texte` :

```
< 3/7|N'oublie pas 1 oeuf et 2 jaunes : mélange-les au saladier.
< 5/7|Laisse refroidir, ajoute 10 cl de rhum, puis 24 h au frigo.
< 5/7|Laisse refroidir, ajoute 10 cl de rhum, puis 24 h au frigo.
```

Regarde bien : la ligne 4 manque à l'appel et la ligne 5 arrive deux fois. Certaines lignes
arrivent en retard, d'autres ne viendront jamais, et les renvois peuvent eux aussi se perdre.

**Ton objectif :** c'est à toi de réparer le réseau. Voici comment t'y prendre, pas à pas
(avec le code `559422` de l'exemple : remplace-le par **le tien**).

1. **Demande la recette.** Écris `RECETTE 559422`, puis Entrée, et **attends 3 à 5
   secondes**. En UDP, personne ne dit "j'ai fini" : les lignes arrivent au compte-gouttes,
   sans ordre, et certaines n'arriveront pas.
2. **Note ce que tu as reçu.** Recopie les lignes dans un fichier texte (ou sur papier) et
   coche-les dans la grille ci-dessous, sans compter les doublons.
3. **Redemande ce qui manque.** Pour les lignes absentes, écris `ENCORE` suivi du code et
   des numéros, par exemple `ENCORE 559422 4 6`. Attends de nouveau quelques secondes. Les
   renvois peuvent eux aussi se perdre : recommence jusqu'à avoir les 7 lignes.
4. **Remets dans l'ordre et lis le mot.** Prends la **première lettre de chaque ligne**, de la
   1 à la 7 : elles forment le mot secret.
5. **Valide-le.** Écris `VALIDE 559422` suivi du mot. Paul répond `BRAVO !` et te donne la
   recette. S'il répond `RATE`, il te manque une ligne ou deux sont inversées.

| Ligne | Reçue ? | Première lettre |
| ----- | ------- | --------------- |
| 1/7   |         |                 |
| 2/7   |         |                 |
| 3/7   |         |                 |
| 4/7   |         |                 |
| 5/7   |         |                 |
| 6/7   |         |                 |
| 7/7   |         |                 |

::: info Patience ⏳

Ne retape pas tout de suite si rien ne s'affiche : en UDP, une réponse peut mettre plusieurs
secondes, et ton `ENCORE` peut très bien s'être perdu en route lui aussi.

:::

Une seule ligne dans le désordre et le mot n'a plus aucun sens !

::: info Bravo, tu as la recette de Paul ! 🥐

Prends une seconde pour réaliser ce que tu viens de faire :

- **Au comptoir**, tu as parlé un protocole texte, à la main, sur une connexion TCP.
- **À la caisse**, tu as rempli un formulaire binaire, octet par octet, en big-endian.
- **Pour la recette**, tu as joué le rôle de TCP : numéros, détection des trous, renvois,
  remise en ordre.

C'est exactement ce que font les vrais protocoles, des milliards de fois par seconde.

:::

### Le quiz final

Des petites situations réelles qui mélangent tout le sujet. Prends ton temps : l'indice est là pour t'aider à raisonner, pas à deviner.

**1. Tu écris une messagerie : chaque message doit arriver, dans l'ordre. TCP ou UDP ?**

- **A.** TCP
- **B.** UDP

::: details 💡 Un indice

Un message manquant, ça se voit tout de suite...

:::

::: details ✅ La réponse

**A.** TCP, pour la fiabilité et l'ordre. Il faudra juste marquer la fin de chaque message (séparateur, taille...).

:::

**2. Ton programme envoie la température toutes les secondes. Une mesure perdue n'est pas grave. Quel protocole ?**

- **A.** TCP
- **B.** UDP

::: details 💡 Un indice

La mesure suivante arrive dans une seconde de toute façon.

:::

::: details ✅ La réponse

**B.** UDP : simple et rapide, personne ne souffre d'une valeur perdue.

:::

**3. Tu lances `./teknet send tcp 127.0.0.1 9000 Bonjour` sans avoir lancé `listen`. Que se passe-t-il ?**

- **A.** Le message disparaît sans bruit
- **B.** Connexion refusée : personne n'écoute sur ce port
- **C.** Le message attend qu'un programme arrive

::: details 💡 Un indice

TCP appelle avant d'envoyer. Et si personne ne décroche ?

:::

::: details ✅ La réponse

**B.** La poignée de main échoue : "connection refused". Rien n'a été envoyé.

:::

**4. Tu reçois les octets `50 01 00 0C 00 00 1C DF`. Protocole texte ou binaire ?**

- **A.** Texte
- **B.** Binaire

::: details 💡 Un indice

8 octets, une signature `50 01`... On dirait un formulaire plutôt qu'une phrase.

:::

::: details ✅ La réponse

**B.** Binaire : une taille fixe de 8 octets avec des cases (signature, type, quantité, ticket), comme la caisse de Paul.

:::

**5. Toi et ton voisin lancez chacun `./teknet listen tcp 9000`. Pourquoi ça ne se mélange pas ?**

- **A.** Parce que TCP choisit au hasard
- **B.** Parce que vos ordinateurs ont des adresses IP différentes
- **C.** Ça se mélange en réalité

::: details 💡 Un indice

L'adresse IP trouve l'immeuble, le port trouve la porte.

:::

::: details ✅ La réponse

**B.** Le port 9000 existe dans chaque ordinateur, comme une porte 9000 dans chaque immeuble. Avec l'adresse IP, on sait de quel immeuble on parle.

:::

**6. Ton voisin est en `192.168.2.10`, toi en `192.168.1.42/24`. Que faut-il pour lui parler ?**

- **A.** Rien, c'est le même réseau
- **B.** Un routeur, car vous n'êtes pas dans la même rue
- **C.** Un autre port

::: details 💡 Un indice

Compare les trois premiers nombres de vos adresses.

:::

::: details ✅ La réponse

**B.** `192.168.1` et `192.168.2` sont deux rues différentes : le paquet doit passer par un routeur.

:::

## Partie 7 : Et en code ? (bonus)

Faire tout ça à la main, c'est formateur, mais un peu lent ! Les programmes utilisent
exactement les mêmes mécanismes à travers des **sockets**. Une socket, c'est la prise
réseau de ton programme : tu en crées une, et tu peux envoyer et recevoir à travers elle.

Pour cette partie, il te faut [Python 3](https://www.python.org/downloads/), déjà installé
sur les ordinateurs du Coding Club. Si tu débutes, jette un œil au
<Icon icon="logos:python" /> [Guide langage Python](/guides/python). Si tu bloques,
les trois programmes de la mission sont aussi dans
[teknet-solutions.zip](/teknet/teknet-solutions.zip){download}.

### Créer et lancer un programme Python

Un programme Python est un simple fichier texte qui se termine par `.py`. Il te faut un
**éditeur de code** pour l'écrire : on te montre avec
[Visual Studio Code](https://code.visualstudio.com/) (VS Code), gratuit.

1. **Ouvre un dossier de travail.** Crée un dossier pour la partie 7 (par exemple
   `teknet-python`), puis dans VS Code : _Fichier_, _Ouvrir le dossier..._ et choisis-le.
2. **Crée le fichier.** Dans la colonne de gauche (l'Explorateur), clique sur l'icône
   _Nouveau fichier_ (une feuille avec un `+`), tape son nom, par exemple `envoi.py`, et
   appuie sur Entrée. **L'extension `.py` est importante.** VS Code te propose peut-être
   d'installer l'extension Python : accepte.
3. **Écris le programme.** Copie le code du sujet dans le fichier, puis enregistre avec
   `Ctrl+S` (`Cmd+S` sur Mac). Un point blanc sur l'onglet veut dire "pas enregistré".
4. **Ouvre un terminal dans VS Code.** Menu _Terminal_, puis _Nouveau terminal_ (ou
   `Ctrl+ù` selon ton clavier). Il s'ouvre déjà dans ton dossier.
5. **Lance le programme** en tapant :

```bash
python3 envoi.py
```

Sur **Windows**, la commande est `python envoi.py`. Pour arrêter un programme qui tourne,
`Ctrl+C`.

::: details Ça ne marche pas ?

- **`python3: command not found`** (ou _Python est introuvable_ sur Windows) : essaie
  `python` au lieu de `python3`, et vérifie que Python est installé avec
  `python3 --version`. Sinon, demande de l'aide à un Cobra.
- **`No such file or directory`** : ton terminal n'est pas dans le bon dossier. Dans VS
  Code, le terminal s'ouvre dans le dossier que tu as ouvert à l'étape 1.
- **Plusieurs programmes en même temps** : les programmes qui écoutent (comme
  `recepteur.py`) restent lancés. Ouvre un **deuxième terminal** avec le bouton `+` en haut
  à droite du panneau du terminal, pour lancer `teknet` ou un autre programme à côté.

:::

::: info Tu utilises un autre éditeur ? 🧑‍💻

PyCharm, Notepad++, IDLE... Le principe reste le même : créer un fichier qui finit par
`.py`, l'enregistrer, puis le lancer avec `python3` dans un terminal ouvert dans son
dossier. Mais les menus changent : **demande de l'aide à un Cobra** de l'activité.

:::

### Envoyer en UDP

Lance `./teknet listen udp 9000` dans un terminal, puis écris ce programme dans
`envoi.py` :

```python
import socket

# AF_INET : des adresses IPv4, SOCK_DGRAM : de l'UDP
client = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# Les sockets envoient des octets : le b devant les guillemets transforme le texte en octets
client.sendto(b"Bonjour depuis Python", ("127.0.0.1", 9000))
client.close()
```

Lance-le et regarde ton message arriver : ton programme parle maintenant au réseau !

### Recevoir en UDP

Arrête le `listen`, ton programme va prendre sa place sur le port 9000. Écris
`recepteur.py` :

```python
import socket

serveur = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# bind() réserve le port 9000 pour ce programme
serveur.bind(("127.0.0.1", 9000))
print("J'écoute sur le port 9000. Ctrl+C pour arrêter.")

while True:
    # recvfrom() attend un datagramme, et donne aussi l'adresse de l'expéditeur
    donnees, expediteur = serveur.recvfrom(1024)
    print(expediteur, "a envoyé :", donnees.decode("utf-8", "replace"))
```

Teste-le avec `./teknet send udp 127.0.0.1 9000 --count 5`. Refais ensuite le montage de la
partie 4 : lance `./teknet chaos 9001 9000 --loss 30`, puis envoie vers le port 9001. Ton
programme subit maintenant les pertes !

### Mission : Le comptoir

Automatisons maintenant la mission, avec `./teknet paul` lancé dans un terminal. Voici
`commande.py`, qui passe la commande sur TCP :

```python
# Étape 1 : commander chez Paul, en texte, sur TCP
import socket

PAUL = ("127.0.0.1", 4242)

# On crée une socket TCP (SOCK_STREAM) et on appelle Paul
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect(PAUL)

# TCP est un tuyau d'octets : readline() lit jusqu'au \n, la frontière de nos messages
lecteur = client.makefile("r", encoding="utf-8")
print("Paul :", lecteur.readline().strip())

# Les sockets envoient des octets : b"..." au lieu de "..."
quantite = int(input("Combien de canelés ? "))
client.sendall(f"COMMANDE {quantite}\n".encode())

reponse = lecteur.readline().strip()
print("Paul :", reponse)

# On découpe la phrase pour retrouver le ticket : "... ton ticket est le 7391. Va payer..."
ticket = reponse.split("ticket est le ")[1].split(".")[0]
print("Ton ticket :", ticket)

client.close()
```

Remarque le `\n` à la fin de la commande : sans lui, Paul attendrait la suite de la ligne
indéfiniment. C'est le séparateur de messages de son protocole.

### Mission : La caisse

Pour fabriquer des octets, Python propose le module `struct`. On lui décrit le formulaire
avec une chaîne de format :

| Symbole | Signification                      |
| ------- | ---------------------------------- |
| `!`     | L'ordre du réseau, donc big-endian |
| `B`     | Un nombre sur 1 octet              |
| `H`     | Un nombre sur 2 octets             |
| `I`     | Un nombre sur 4 octets             |

Le formulaire de Paul s'écrit donc `!BBHI` : 1 + 1 + 2 + 4 = 8 octets. Voici `caisse.py` :

```python
# Étape 2 : payer à la caisse, en binaire, sur TCP
import socket
import struct

CAISSE = ("127.0.0.1", 4243)

quantite = int(input("Combien de canelés ? "))
ticket = int(input("Ton ticket : "))

# Le formulaire de 8 octets : "!" = ordre du réseau (big-endian),
# B = 1 octet, H = 2 octets, I = 4 octets
formulaire = struct.pack("!BBHI", 0x50, 0x01, quantite, ticket)
print("J'envoie :", formulaire.hex(" "))

client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect(CAISSE)
client.sendall(formulaire)

# recv() peut rendre moins que demandé : on boucle jusqu'à avoir les 8 octets du reçu
recu = b""
while len(recu) < 8:
    morceau = client.recv(8 - len(recu))
    if not morceau:
        break
    recu += morceau
print("Je reçois :", recu.hex(" "))

signature, type_message, statut, reserve, code = struct.unpack("!BBBBI", recu)
if statut == 0:
    print("Ton code secret :", code)
else:
    print("La caisse refuse, statut :", statut)

client.close()
```

La boucle autour de `recv()` n'est pas là pour faire joli : TCP étant un tuyau, rien ne
garantit que les 8 octets arrivent d'un seul bloc.

### Mission : La recette

À toi de jouer ! Écris `recette.py`, en t'appuyant sur ces indices :

1. Crée une socket UDP et demande la recette avec `RECETTE <code>`.
2. Range chaque ligne reçue dans un dictionnaire `{numéro: texte}`. Ainsi, les doublons
   écrasent la même case et l'ordre d'arrivée n'a plus d'importance.
3. Pour découper une ligne, utilise `texte.split("|", 1)` puis `split("/")`.
4. Utilise `client.settimeout(1.5)` : au bout de 1,5 seconde de silence, `recvfrom()` lève
   une erreur `socket.timeout`. Attrape-la avec `try` / `except` pour redemander les lignes
   manquantes avec `ENCORE`.
5. Quand tu as les 7 lignes, construis le mot secret et envoie-le avec `VALIDE`.

::: details Solution

```python
# Étape 3 : récupérer la recette, sur UDP, malgré un réseau qui perd et mélange tout
import socket
import sys

PAUL = ("127.0.0.1", 4244)
TOTAL = 7  # la recette fait 7 lignes
MAX_SILENCES = 10  # au bout d'un moment, on abandonne : le vrai TCP fait pareil

code = input("Ton code secret : ")

# Une socket UDP (SOCK_DGRAM) : pas de connect, on écrit l'adresse à chaque envoi
client = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# Sans réponse pendant 1,5 seconde, recvfrom() lève une erreur "timeout" au lieu d'attendre pour toujours
client.settimeout(1.5)

# Un dictionnaire numéro -> texte : un doublon écrase la même case, et l'ordre d'arrivée n'a plus d'importance
lignes = {}
silences = 0

client.sendto(f"RECETTE {code}".encode(), PAUL)

while len(lignes) < TOTAL:
    try:
        donnees, expediteur = client.recvfrom(1024)
    except socket.timeout:
        # Le silence : on redemande uniquement ce qui manque
        silences += 1
        if silences > MAX_SILENCES:
            print("Paul ne répond plus : est-ce que teknet paul tourne encore ?")
            sys.exit(1)
        manquantes = [str(n) for n in range(1, TOTAL + 1) if n not in lignes]
        print("Il manque les lignes", " ".join(manquantes), ": je redemande")
        client.sendto(f"ENCORE {code} {' '.join(manquantes)}".encode(), PAUL)
        continue

    texte = donnees.decode()
    if "|" not in texte:  # ce n'est pas une ligne de la recette : une erreur de Paul
        print("Paul :", texte)
        sys.exit(1)

    # "3/7|N'oublie pas..." -> numéro 3, texte "N'oublie pas..."
    entete, phrase = texte.split("|", 1)
    numero = int(entete.split("/")[0])
    print("Reçu la ligne", numero)
    lignes[numero] = phrase

# On remet tout dans l'ordre : la première lettre de chaque ligne donne le mot secret
mot = ""
print()
for numero in range(1, TOTAL + 1):
    print(numero, lignes[numero])
    mot += lignes[numero][0]
print("\nLe mot secret :", mot, "\n")

client.sendto(f"VALIDE {code} {mot}".encode(), PAUL)

# Un doublon en retard peut encore traîner : on attend la vraie réponse
while True:
    texte = client.recvfrom(1024)[0].decode()
    if "|" not in texte:
        print(texte)
        break

client.close()
```

:::

Lance-le plusieurs fois : les pertes changent à chaque fois, mais **ton programme obtient
toujours la recette complète**. Tu viens de construire un mini-protocole fiable au-dessus
d'UDP !

### Pour aller plus loin

Tu en veux encore ? Voici quelques idées, à toi de laisser libre cours à ta créativité :

- **Ton mini-TCP** : écris un expéditeur et un destinataire qui se transmettent un fichier à
  travers `./teknet chaos`, avec des numéros, des ACK et des renvois.
- **Ton protocole** : invente le protocole d'un petit jeu (morpion, pendu...), texte ou
  binaire, et joue contre ton voisin.
- **Voir les vrais paquets** : si tu as [Wireshark](https://www.wireshark.org/), capture
  l'interface de loopback avec le filtre `tcp.port == 9000`, et observe ta poignée de main.
- **Lire la référence** : le
  [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) est le grand classique
  du domaine.

Et si tu veux un vrai défi, sans aucune aide pas à pas : la partie 8 te propose de
construire un **chat** avec ton voisin.

## Partie 8 : Ton projet, TekChat (bonus)

Dans la partie 7, tu as recopié et compris des programmes. Ici, **c'est toi qui écris**.
Le but : un petit **chat en Python**, avec un **serveur** et un **client**, où plusieurs
personnes discutent en même temps. Tu n'auras pas de code à copier : seulement ce que les
programmes doivent faire, les ressources du sujet à relire, et `teknet` pour les tester.

::: warning Avant de commencer : connais-tu les bases de Python ? 🐍

Ce projet suppose que tu sais déjà écrire un petit programme Python : variables,
conditions (`if`), boucles (`for`, `while`), fonctions, listes, dictionnaires, et lire un
message d'erreur pour comprendre ce qui ne va pas.

**Si ce n'est pas encore le cas, fais d'abord un autre sujet du Coding Club**, puis reviens
ici :

- le <Icon icon="logos:python" /> [Guide langage Python](/guides/python), pour
  découvrir les bases ;
- le sujet [Tek Shooter](/subject/tek-shooter), qui
  t'apprend à programmer en Python en créant un petit jeu.

Rien ne t'oblige à faire cette partie : les parties 1 à 7 suffisent pour comprendre le
réseau. Tu peux aussi demander conseil aux Cobras.

:::

::: tip Besoin d'aide en cours de route ? 🧭

Si tu bloques sur une étape, va voir
[Où chercher quand tu bloques](#ou-chercher-quand-tu-bloques), tout en bas de cette partie :
un tableau qui te dit, selon ton problème, quelle partie du sujet relire et quelle page de
documentation ouvrir. Et les Cobras sont là pour t'aider.

:::

::: info Les règles du jeu 🎯

- **Tu codes seul ou seule**, dans deux fichiers : `serveur.py` et `client.py`.
- Le protocole (le "contrat" entre le client et le serveur) est **imposé**, pour que ton
  client puisse discuter avec le serveur de ton voisin, et inversement. C'est tout l'intérêt
  d'un protocole !
- Tu avances **étape par étape** : ne passe à la suivante que lorsque la précédente marche.
- Tu bloques ? Relis d'abord les parties indiquées, puis demande de l'aide aux Cobras.
- Pas besoin de tout finir : chaque étape donne déjà un programme qui marche.

:::

### Le protocole : le contrat

TekChat parle en **TCP**, sur le port **6969** (le seul ouvert sur les ordinateurs du Coding
Club). C'est un **protocole texte** : un message par ligne, qui se termine par un retour à la
ligne (`\n`), en UTF-8, et qui fait au plus 200 caractères.

**Ce que le client envoie :**

| Message        | Ce que ça veut dire                                                                 |
| -------------- | ----------------------------------------------------------------------------------- |
| `PSEUDO <nom>` | Se présenter. Obligatoire en premier. Le nom fait un seul mot, de 1 à 16 caractères |
| `MSG <texte>`  | Envoyer un message à tout le monde                                                  |
| `LISTE`        | Demander qui est connecté                                                           |
| `QUITTER`      | Partir proprement                                                                   |

**Ce que le serveur envoie :**

| Message                       | Ce que ça veut dire                                                 |
| ----------------------------- | ------------------------------------------------------------------- |
| `OK <texte>`                  | La demande est acceptée                                             |
| `ERREUR <texte>`              | La demande est refusée, avec la raison                              |
| `MSG <pseudo> <texte>`        | Message d'un autre utilisateur, envoyé à tous **sauf à son auteur** |
| `ARRIVE <pseudo>`             | Quelqu'un vient de se connecter                                     |
| `PART <pseudo>`               | Quelqu'un vient de partir                                           |
| `LISTE <pseudo> <pseudo> ...` | La réponse à `LISTE` : les pseudos des personnes connectées         |

Voici une conversation complète, pour que tu voies à quoi ça ressemble (`>` pour ce que
l'utilisateur envoie, `<` pour ce qu'il reçoit) :

```
alice > PSEUDO alice
alice < OK bienvenue alice
bob   > PSEUDO bob
bob   < OK bienvenue bob
alice < ARRIVE bob
bob   > MSG salut tout le monde
alice < MSG bob salut tout le monde
alice > LISTE
alice < LISTE alice bob
bob   > QUITTER
bob   < OK à bientôt
alice < PART bob
```

Le protocole ne dit pas tout : **c'est à toi de décider** ce que fait ton serveur dans les
cas qu'il ne prévoit pas (pseudo déjà pris, message vide, commande inconnue...). La règle :
il répond par une ligne `ERREUR ...` qui explique le problème, **et il ne plante jamais**.

### Étape 1 : Un serveur qui accepte un client

**Ce que ton serveur doit faire :**

- Écouter sur le port 6969 et attendre qu'un client se connecte.
- Lire ce que le client envoie, **ligne par ligne**.
- Répondre à `PSEUDO <nom>` par `OK ...`, et à `QUITTER` par `OK ...` puis fermer la
  connexion.
- Répondre `ERREUR ...` à tout le reste. Pour l'instant, un seul client à la fois suffit.

**Comment vérifier :** n'écris pas encore de client, utilise celui que tu as déjà :

```bash
./teknet talk 127.0.0.1 6969
```

Tape `PSEUDO alice` : tu dois recevoir ta réponse, sur une ligne qui commence par `<`.

**Ce qui va te piéger :** TCP est un **tuyau d'octets**, pas une suite de messages
(exercice 9). Un seul envoi peut te revenir en plusieurs morceaux, et plusieurs envois peuvent
arriver collés. C'est à toi de découper sur les retours à la ligne : relis
**"Où finit un message ?"** (partie 5). Et pense que le réseau transporte des **octets**,
alors que tu manipules du **texte** : la partie 7 te montre le passage de l'un à l'autre.

**Tu as fini quand :** `teknet talk` obtient un `OK` à `PSEUDO alice`, puis un `OK` à
`QUITTER`, et que ton serveur est prêt à accueillir un nouveau client ensuite.

### Étape 2 : Le client

**Ce que ton client doit faire :**

- Se connecter à l'adresse et au port donnés **au lancement** du programme (par exemple
  l'adresse IP en premier argument, et 6969 par défaut).
- Demander un pseudo à l'utilisateur, l'envoyer avec `PSEUDO`, et afficher la réponse.
- Ensuite, transformer ce que l'utilisateur tape en `MSG <texte>`, et **afficher tout ce que
  le serveur envoie**, tel quel.
- Quitter proprement quand l'utilisateur tape `/quitter` (il envoie alors `QUITTER`).

**Comment vérifier :** lance ton serveur de l'étape 1 dans un terminal et ton client dans un
autre. Tu peux aussi surveiller ce que ton client envoie avec `./teknet listen tcp 6969`, à
la place de ton serveur.

**Ce qui va te piéger :** ton client doit faire **deux choses à la fois** : attendre que
l'utilisateur tape au clavier, **et** attendre des messages du serveur. Si ton programme se
met à attendre l'un, il rate l'autre. Il faut donc une façon de surveiller les deux : par
exemple deux "fils" d'exécution (des _threads_), ou une fonction qui surveille plusieurs
canaux à la fois. Cherche ces deux pistes dans les ressources en bas de la partie, et choisis
celle qui te parle.

**Tu as fini quand :** tu peux taper un message dans ton client et voir sa réponse du serveur
apparaître **sans appuyer sur Entrée** une deuxième fois.

### Étape 3 : Plusieurs clients à la fois

**Ce que ton serveur doit faire :**

- Accepter **plusieurs clients en même temps**, chacun avec son pseudo.
- Refuser un pseudo déjà pris par un `ERREUR ...`.
- Envoyer `ARRIVE <pseudo>` aux autres quand quelqu'un se présente, et `PART <pseudo>` quand
  quelqu'un part.
- **Diffuser** chaque `MSG` à tous les autres clients (pas à son auteur), sous la forme
  `MSG <pseudo> <texte>`.
- Répondre à `LISTE` avec les pseudos connectés.

**Comment vérifier :** ouvre trois terminaux avec chacun `./teknet talk 127.0.0.1 6969`, puis
reproduis la conversation d'alice et bob du protocole. Chaque message doit apparaître chez
les autres, mais pas chez celui qui l'a écrit.

**Ce qui va te piéger :** ton serveur doit lui aussi faire plusieurs choses à la fois :
attendre de nouveaux clients **et** lire ceux déjà connectés. Même idée que pour le client.
Autre piège : la liste des clients connectés est utilisée par plusieurs fils en même temps
(un client arrive pendant qu'un autre écrit). Deux fils qui modifient la même chose
simultanément peuvent la corrompre : cherche à quoi sert un _verrou_ (_lock_).

**Tu as fini quand :** trois personnes discutent sans que rien ne se perde ni se mélange.

### Étape 4 : Les cas qui font mal

Un vrai serveur ne plante pas quand quelqu'un fait n'importe quoi. Teste ces situations, et
corrige ton serveur tant qu'il ne les gère pas :

| Situation                     | Comment la provoquer                                                                  | Ce que ton serveur doit faire                   |
| ----------------------------- | ------------------------------------------------------------------------------------- | ----------------------------------------------- |
| Un client disparaît d'un coup | `Ctrl+C` dans son terminal                                                            | Ne pas planter, prévenir les autres avec `PART` |
| Plusieurs messages collés     | `./teknet send tcp 127.0.0.1 6969 "PSEUDO a" "MSG salut"`                             | Les traiter **tous les deux**, séparément       |
| Un message coupé en deux      | `./teknet send tcp 127.0.0.1 6969 --hex "4D 53 47"` puis la suite dans un autre envoi | Attendre la fin de la ligne avant de la traiter |
| Parler sans se présenter      | Envoyer `MSG salut` en premier                                                        | Répondre `ERREUR ...`                           |
| Un pseudo déjà pris           | Deux clients avec le même pseudo                                                      | Refuser le deuxième                             |
| Une ligne trop longue         | Un message de plus de 200 caractères                                                  | Répondre `ERREUR ...` sans planter              |
| Une commande inconnue         | Envoyer `BLABLA`                                                                      | Répondre `ERREUR ...`                           |
| Des accents et des emojis     | `MSG été 🥐`                                                                          | Les transmettre sans les abîmer                 |

**Tu as fini quand :** tu as essayé chaque ligne du tableau et que ton serveur est toujours
debout à la fin.

### Étape 5 : L'épreuve du voisin

C'est le moment de vérité : ton client et ton serveur parlent-ils vraiment **le protocole**,
ou seulement entre eux ?

1. Lance ton serveur de façon à ce qu'il accepte les connexions **des autres ordinateurs**,
   pas seulement de ton propre ordinateur. Pense à l'exercice 10 et à l'option `--lan` : ton
   programme a lui aussi un équivalent, sur l'adresse sur laquelle il écoute.
2. Donne ton adresse IP à ton voisin (`./teknet me`) : vous devez être dans la même rue
   (partie 2).
3. Il se connecte avec **son** client à **ton** serveur, puis vous échangez les rôles.
4. Discutez à trois ou quatre !

Si ça ne marche pas, vérifiez d'abord que les deux côtés respectent bien le protocole, ligne
par ligne. Utilise `./teknet talk` comme client de référence : s'il marche avec ton serveur
mais pas ton client (ou l'inverse), tu sais déjà où chercher.

### Pour aller plus loin

- **Des messages privés** : `/w <pseudo> <texte>`, vus seulement par le destinataire. À toi
  d'inventer la ligne du protocole.
- **Un historique** : un nouvel arrivant reçoit les dix derniers messages.
- **Des protections** : limiter le nombre de messages par seconde, ou de clients.
- **Une version binaire** : réécris le protocole en octets, avec une taille d'abord (partie
  5), et compare les tailles.
- **Un jeu** : remplace le chat par le protocole d'un morpion à deux joueurs.
- **Voir les vrais paquets** avec [Wireshark](https://www.wireshark.org/), pendant que ton
  chat tourne.

### Où chercher quand tu bloques

| Ton problème                                              | Où regarder                                                                                                                                             |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Comprendre comment un serveur et un client TCP se parlent | Parties 3 et 7 du sujet, puis le [guide des sockets de Python](https://docs.python.org/fr/3/howto/sockets.html)                                         |
| Les mots à chercher pour un serveur                       | `bind`, `listen`, `accept`, `recv`, `sendall` dans la [documentation du module socket](https://docs.python.org/fr/3/library/socket.html)                |
| Passer du texte aux octets, et inversement                | La partie 7 du sujet, et `encode` / `decode` dans la [documentation de Python](https://docs.python.org/fr/3/library/stdtypes.html#bytes.decode)         |
| Découper ce qui arrive en lignes                          | "Où finit un message ?" (partie 5) et l'exercice 9                                                                                                      |
| Lire les arguments donnés au lancement                    | [`sys.argv`](https://docs.python.org/fr/3/library/sys.html#sys.argv)                                                                                    |
| Faire plusieurs choses à la fois                          | Le module [`threading`](https://docs.python.org/fr/3/library/threading.html), ou le module [`select`](https://docs.python.org/fr/3/library/select.html) |
| Ne pas planter quand un client part                       | Les [exceptions en Python](https://docs.python.org/fr/3/tutorial/errors.html) (`try` / `except`)                                                        |
| Voir ce que tu envoies et reçois vraiment                 | Affiche tes octets bruts avant de les décoder, et compare avec `./teknet talk` et `./teknet listen`                                                     |
| Les bases de Python                                       | Le [Guide langage Python](/guides/python) du club                                                                                                       |
| Une idée de départ                                        | Les programmes de la partie 7, dans [teknet-solutions.zip](/teknet/teknet-solutions.zip){download}                                                      |

## Petit lexique

| Mot                 | Ce que ça veut dire                                                   |
| ------------------- | --------------------------------------------------------------------- |
| **Paquet**          | Un petit morceau de données qui voyage sur le réseau                  |
| **Adresse IP**      | L'adresse d'un ordinateur sur un réseau                               |
| **Port**            | Le numéro qui désigne un programme sur un ordinateur                  |
| **Bit, octet**      | Un 0 ou un 1, et un groupe de 8 bits                                  |
| **Masque**          | Indique où s'arrête la partie réseau d'une adresse                    |
| **Routeur**         | La machine qui relie les réseaux entre eux                            |
| **Loopback**        | L'adresse `127.0.0.1`, ton propre ordinateur                          |
| **TCP**             | Protocole avec connexion : fiable et dans l'ordre                     |
| **UDP**             | Protocole sans connexion : simple et rapide, sans garantie            |
| **Datagramme**      | Un message UDP, livré entier ou pas du tout                           |
| **Poignée de main** | Les 3 paquets (SYN, SYN-ACK, ACK) qui ouvrent une connexion TCP       |
| **ACK**             | Un accusé de réception                                                |
| **Hexadécimal**     | Une écriture compacte des octets, avec 0-9 et A-F                     |
| **Big-endian**      | L'octet le plus gros en premier, l'ordre du réseau                    |
| **Protocole**       | Les règles communes qui permettent à deux programmes de se comprendre |
| **Socket**          | La prise réseau d'un programme                                        |

---

::: info Bravo, tu parles réseau ! 🎉

Adresses, masques, TCP, UDP, pertes, protocoles : tu viens de voir les bases sur lesquelles
repose tout Internet, de ton jeu préféré à tes messages Discord. La prochaine fois qu'un jeu
lague, tu sauras peut-être même dire pourquoi. Et maintenant, va cuire tes canelés !

:::

<!-- Code en ligne dans les encadrés "tip" : lisible (le thème le dessine en bleu sur bleu). Limité à cette page. -->
<style scoped>
.custom-block.tip :not(pre) > code {
  background-color: rgba(0, 0, 0, 0.45) !important;
  color: #ffffff !important;
}
</style>
