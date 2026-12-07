# Compte rendu : Observer HTTP, du navigateur à Wireshark

- **Étudiant :** Namiloho Ahmed Aziz Coulibaly
- **Formation :** ING SN2, ESATIC
- **Cours :** Architectures et applications web
- **Date :** 07 / 12 / 2026
- **Environnement :** Windows 11 Professionnel (25H2, build 26200), WampServer 3.2.7 (Apache + PHP), navigateur Google Chrome 158.0.8127.108, Wireshark 5.0.0 avec Npcap 1.89 (capture loopback activée).
- **Dépôt Git :** https://github.com/NAMILOHO/tp-http

---

## 1. Préparation

Trois pages de test ont été créées dans `C:\wamp64\www\tp-http` :

- `formulaire.php` : affiche « Bonjour <nom> » avec deux formulaires (GET et POST).
- `redirige.php` : renvoie immédiatement vers `formulaire.php` avec un en-tête `Location`.
- `test-cache.html` : page statique servant à observer le cache HTTP.

Vérification : `http://localhost/tp-http/formulaire.php` s'affiche correctement (titre « Bonjour », deux champs « Votre nom » avec les boutons « Envoyer en GET » et « Envoyer en POST »).

📸 *Capture 1 : la page formulaire.php affichée dans le navigateur.*

---

## 2. Partie 1 : Observation dans le navigateur (F12 > Réseau)

Réglages : « Désactiver le cache » coché, « Conserver les journaux » coché.

### Étape 1 : Requête simple sur `formulaire.php`

| Élément à relever | Où le trouver | Valeur observée |
| --- | --- | --- |
| Méthode | En-têtes, ligne de requête | `GET` |
| URL complète | En-têtes | `http://localhost/tp-http/formulaire.php` |
| Code de statut | En-têtes, ligne de statut | `200 OK` |
| Version de HTTP | En-têtes | `HTTP/1.1` (confirmé par Wireshark : `GET /tp-http/formulaire.php HTTP/1.1`) |
| `Host` | En-têtes de requête | `localhost` |
| `User-Agent` | En-têtes de requête | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36` |
| `Content-Type` | En-têtes de réponse | `text/html; charset=UTF-8` |
| `Content-Length` | En-têtes de réponse | `447` octets |
| `Server` | En-têtes de réponse | `Apache/2.4.65 (Win64) PHP/8.3.28 mod_fcgid/2.3.10-dev` |
| Durée totale | Onglet Délais (Timings) | ≈ `13 ms` (mise en file 1,44 ms + blocage 1,06 ms + envoi 0,42 ms + attente serveur 8,18 ms + téléchargement 1,91 ms) |

**Commentaire :** la page est servie correctement (200). L'en-tête `Server` révèle la version d'Apache, de PHP et de mod_fcgid, information qu'il faudrait masquer en production (`X-Powered-By: PHP/8.3.28` fait de même). Le temps est très court car le serveur est local (pas de latence réseau) ; l'essentiel est l'attente du serveur (8,18 ms), c'est-à-dire l'exécution du PHP.

📸 *Capture 2 : onglet En-têtes de la requête.*

### Étape 2 : Envoi en GET

- Nom saisi : `Namil`
- URL obtenue : `http://localhost/tp-http/formulaire.php?nom=Namil`
- Où voyagent les données : **dans l'URL** (query string), reçues côté PHP dans `$_GET['nom']`.
- Onglet Paramètres (Payload) : le paramètre `nom` = `Namil` est listé sous « Query string parameters ». La page affiche « Bonjour Namil ».

**Commentaire :** les données sont visibles dans la barre d'adresse, l'historique, les favoris et les journaux du serveur. GET ne convient donc pas aux mots de passe ni aux données personnelles.

📸 *Capture 3 : requête GET avec le paramètre dans l'URL.*

### Étape 3 : Envoi en POST

- Méthode : `POST`
- URL : celle de la page courante. Dans DevTools elle apparaît comme `http://localhost/tp-http/formulaire.php?nom=Namil` (le formulaire reprend l'URL de la page, qui venait d'un envoi GET) ; dans Wireshark, depuis une page vierge : `POST /tp-http/formulaire.php`.
- Où voyagent les données : **dans le corps** de la requête, reçues côté PHP dans `$_POST['nom']`. L'onglet Payload affiche deux rubriques : « Query string parameters » (`nom` = `Namil`, venant de l'URL) et « Form data » (`nom` = `Namil`, venant du corps).
- `Content-Type` de la requête : `application/x-www-form-urlencoded` (confirmé dans Wireshark : `POST /tp-http/formulaire.php HTTP/1.1 (application/x-www-form-urlencoded)`)
- Corps : `nom=Namil` (dans Wireshark, la valeur saisie était `NAMIL` : `nom=NAMIL`)

**Commentaire :** le `Content-Type` indique comment le corps est encodé. Si un script JavaScript envoyait du JSON (`application/json`), `$_POST` resterait vide et il faudrait lire `php://input`.

📸 *Capture 4 : requête POST, rubrique Requête / Payload.*

### Étape 4 : Erreur 404

- URL demandée : `http://localhost/mondossier/absent.php`
- Code de statut : `404 Not Found` (`Content-Length: 302`, `Content-Type: text/html; charset=iso-8859-1`)
- Ce qu'affiche la page : « Not Found — The requested URL was not found on this server. », suivi de la signature `Apache/2.4.65 (Win64) PHP/8.3.28 mod_fcgid/2.3.10-dev Server at localhost Port 80`.

**Commentaire :** le code de statut, et non l'affichage, indique la nature de l'erreur. 404 = ressource introuvable (mauvais chemin ou fichier absent) ; 500 = erreur dans le code serveur (lire le journal d'erreurs PHP). La console signale aussi l'erreur (1 erreur rouge).

### Étape 5 : Redirection

- Requêtes observées : 2
  - 1re requête : `GET /tp-http/redirige.php` → code `302 Found`, en-tête `Location: formulaire.php` (`Content-Length: 0`)
  - 2e requête : `GET /tp-http/formulaire.php` → code `200 OK`

**Explication de ce qu'a fait le navigateur :** le serveur a répondu 302 avec un en-tête `Location` signifiant « va voir ailleurs », sans contenu (longueur 0). Le navigateur a automatiquement lancé une seconde requête vers l'adresse indiquée et affiché la page finale. L'utilisateur ne voit qu'un seul affichage, mais il y a eu deux allers-retours.

📸 *Capture 5 : les deux lignes (302 puis 200) dans l'onglet Réseau.*

### Étape 6 : Le cache (304)

- Cache réactivé (case « Désactiver le cache » décochée), ressource rechargée deux fois : `test-cache.html`
- Code obtenu au second chargement : `304 Not Modified` (0,3 ko transférés, 64 ms), contre `200` (0,6 ko, 67 ms) au premier chargement
- En-tête envoyé par le navigateur : `If-Modified-Since: ____` ou `If-None-Match: ____` *(à copier depuis l'onglet En-têtes de la ligne 304 : cette valeur n'est pas visible sur les captures)*

**Commentaire :** le navigateur garde une copie et demande seulement au serveur si elle a changé. Si non, le serveur répond 304 sans renvoyer le contenu (0,3 ko au lieu de 0,6 ko). Cela accélère le site mais explique le piège « j'ai modifié mon CSS et rien ne change » (solution : Ctrl+F5, ou renommer le fichier `style.css?v=2`). On note aussi que `favicon.ico` est servi `(disk cache)` sans aucune requête réseau.

### Étape 7 : Un vrai site

- Site observé : `abidjan.net`

| Mesure | Valeur |
| --- | --- |
| Nombre de requêtes | `162` |
| Volume transféré | `194 ko` (410 ko de ressources) |
| Temps de chargement complet | `____` s *(lire « Load » dans la barre d'état de l'onglet Réseau : non visible sur la capture)* |
| Versions de HTTP vues | `h2` (majorité) et `http/1.1` (ex. une redirection 302 de synchronisation publicitaire) |

**Commentaire :** une page réelle charge des dizaines, ici 162, de ressources (images, scripts, publicités, pixels de suivi). Plusieurs requêtes publicitaires apparaissent en échec (`failed`) et le temps de certaines dépasse plusieurs secondes. Les sites modernes utilisent HTTP/2 ou HTTP/3, qui envoient plusieurs ressources en parallèle sur une seule connexion.

📸 *Capture 6 : barre d'état de l'onglet Réseau (requêtes, volume, temps) avec la colonne Protocole.*

---

## 3. Partie 2 : Installation de Wireshark

- Wireshark installé : version `5.0.0`
- Npcap installé avec l'option **Support loopback traffic** cochée : **oui** (l'interface de capture loopback est disponible)
- Interface de capture disponible : **Adapter for loopback traffic capture**

Règle respectée : capture uniquement sur ma propre machine.

---

## 4. Partie 3 : Capture et analyse avec Wireshark

### Étape 1 : Interface et filtre de capture

- Interface choisie : **Adapter for loopback traffic capture** (Windows)
- Filtre de capture : `tcp port 80`
- Raison : les échanges avec `localhost` ne passent pas par le Wi-Fi ou l'Ethernet mais par la boucle locale.

### Étape 2 : Capture

Capture démarrée, rechargement de `formulaire.php` avec Ctrl+F5, puis arrêt (carré rouge). Nombre de paquets capturés : `61`.

### Étape 3 : Filtre d'affichage `http`

Lignes restantes : 14 sur 61 (23,0 %), car plusieurs rechargements ont eu lieu. Les deux premières sont :

- `GET /tp-http/formulaire.php HTTP/1.1`
- `HTTP/1.1 200 OK (text/html)`

On voit aussi, à chaque rechargement, la requête automatique de Chrome `GET /.well-known/appspecific/com.chrome.devtools.json` (réponse `404 Not Found`, générée par les DevTools ouverts) et `GET /favicon.ico` (200, `image/x-icon`).

📸 *Capture 7 : liste filtrée avec `http`.*

### Étape 4 : Lecture des couches

| Couche (cours, ch. 1.4) | Ligne dans Wireshark | Information relevée |
| --- | --- | --- |
| Accès réseau | `Null/Loopback` | Type de trame : `Null/Loopback` (4 octets), famille `IPv6 (24)` |
| Internet | `Internet Protocol Version 6` | Source : `::1` ; Destination : `::1` (adresse de bouclage IPv6 ; `localhost` a été résolu en IPv6). Next Header : TCP (6), Hop Limit : 128 |
| Transport | `Transmission Control Protocol` | Port source : `55181` (port éphémère) ; Port destination : `80` ; drapeaux `PSH, ACK` |
| Application | `Hypertext Transfer Protocol` | Méthode : `GET` ; chemin : `/tp-http/formulaire.php` ; en-têtes : `Host`, `Connection`, `User-Agent`, `Accept`, `Accept-Encoding`, `Accept-Language`, ... |

**Commentaire :** chaque couche encapsule la précédente (trame de 776 octets au total, dont 712 octets de données TCP). En cas de panne, on remonte les couches : bonne IP ? bon port ? sinon problème au niveau HTTP. Remarque : on voit `::1` et non `127.0.0.1` car le navigateur a utilisé IPv6 pour joindre `localhost` (ce que confirme `Remote Address [::1]:80` dans DevTools).

📸 *Capture 8 : panneau central du paquet GET, couches dépliées.*

### Étape 5 : Poignée de main TCP

Filtre : `tcp.port == 80`.

Paquets repérés avant la requête HTTP :

| N° | Sens | Drapeaux | Rôle |
| --- | --- | --- | --- |
| `1` | Client → Serveur (55181 → 80) | `[SYN]` | Le client demande l'ouverture de la connexion |
| `2` | Serveur → Client (80 → 55181) | `[SYN, ACK]` | Le serveur accepte et demande aussi la synchronisation |
| `3` | Client → Serveur (55181 → 80) | `[ACK]` | Le client confirme : la connexion est établie |

Fermeture : paquets `[FIN, ACK]` observés ? **oui** : le serveur envoie `[FIN, ACK]` (paquet 15) environ 5 s après la réponse, puis le client répond (paquets 16 à 18). Ce délai correspond à `Keep-Alive: timeout=5` : la connexion est gardée ouverte 5 s avant d'être fermée.

**Schéma du dialogue client-serveur :**

```
   Client (navigateur)                         Serveur (Apache, port 80)
          |                                              |
          |  --------- [SYN] seq=x ------------------->  |   1. "Je veux me connecter"
          |                                              |
          |  <-------- [SYN, ACK] seq=y, ack=x+1 ------  |   2. "D'accord, je suis prêt"
          |                                              |
          |  --------- [ACK] ack=y+1 ----------------->  |   3. "Parfait, connexion établie"
          |                                              |
          |  --------- GET /tp-http/formulaire.php --->  |   Requête HTTP
          |  <-------- HTTP/1.1 200 OK + HTML ---------  |   Réponse HTTP
          |                                              |
          |  <-------- [FIN, ACK] --------------------   |   Fermeture (après ~5 s, keep-alive)
          |  --------- [FIN, ACK] -------------------->  |
```

📸 *Capture 9 : les trois paquets SYN / SYN-ACK / ACK dans Wireshark.*

### Étape 6 : Suivre le flux TCP

Clic droit sur la requête HTTP > Suivre > Flux TCP. La requête apparaît en rouge, la réponse en bleu (conversation entière : 2375 octets, 1 paquet client, 2 paquets serveur).

**Comparaison avec l'onglet Réseau du navigateur :** le contenu est le même (mêmes en-têtes et même HTML : `HTTP/1.1 200 OK`, `Server: Apache/2.4.65 (Win64) PHP/8.3.28 mod_fcgid/2.3.10-dev`, `Content-Length: 447`, `Content-Type: text/html; charset=UTF-8`, puis `<!DOCTYPE html>`...), mais Wireshark le montre brut, tel qu'il a circulé, sans mise en forme. On y voit aussi d'éventuels défauts invisibles ailleurs (espace avant `<?php`, caractère parasite, erreur PHP au milieu d'une réponse).

📸 *Capture 10 (livrable obligatoire) : fenêtre « Suivre le flux TCP ».*

### Étape 7 : Formulaire en POST

Filtre : `http.request.method == "POST"`. Une seule ligne : paquet 26, `POST /tp-http/formulaire.php HTTP/1.1 (application/x-www-form-urlencoded)`, 963 octets.

- *HTML Form URL Encoded* déplié : `nom` = `NAMIL`, visible **en clair** (le volet hexadécimal affiche `nom=NAMIL` en fin de paquet, après les en-têtes, dont `Referer: http://localhost/tp-http/formulaire.php`).

**Conclusion :** sans HTTPS, toute personne capturant le trafic peut lire les données d'un formulaire, y compris un mot de passe. D'où la règle « HTTPS partout ».

📸 *Capture 11 : requête POST avec le champ `nom` en clair.*

### Étape 8 : DNS

Capture sur l'interface principale (Wi-Fi), sans filtre de capture, puis `nslookup www.wikipedia.org` ; filtre d'affichage : `dns.qry.name == "www.wikipedia.org"`.

- Requête : `Standard query 0x0002 A www.wikipedia.org` (paquet 41), accompagnée de `0x0003 AAAA www.wikipedia.org` pour l'IPv6
- Réponse : `Standard query response 0x0002 A www.wikipedia.org CNAME dyna.wikimedia.org A 185.15.59.224` (adresse IP : `185.15.59.224`, TTL 174 s, délai de réponse 12,09 ms)
- Comparaison avec `nslookup` : l'adresse IP affichée par `nslookup` est `____` *(à recopier depuis votre terminal)* ; elle correspond à celle de la réponse DNS capturée : oui / non.

**Commentaire :** le DNS traduit le nom de domaine en adresse IP avant toute connexion. Ici le nom est un alias (CNAME) vers `dyna.wikimedia.org`, qui porte l'adresse. Les requêtes partent vers `fe80::1` (la box/routeur, en adresse locale IPv6). Beaucoup de pannes « le site ne répond pas » sont en fait des pannes DNS.

📸 *Capture 12 : requête et réponse DNS.*

### Étape 9 : HTTPS

Capture sur le Wi-Fi, visite d'un site en HTTPS (ici `https://www.google.com`), filtre `tls`.

- **Client Hello** (TLS 1.3, 591 octets) : *Server Name Indication* (nom du site visible) = `www.google.com`
- **Application Data** : contenu illisible (chiffré). Exemple : `Encrypted Application Data` de 403 octets, le champ n'affichant que `[Application Data Protocol: Hypertext Transfer Protocol]` sans aucun contenu lisible.

| Visible malgré HTTPS | Caché par HTTPS |
| --- | --- |
| Nom du site (SNI) | URL complète (chemin, paramètres) |
| Adresses IP source et destination | En-têtes HTTP |
| Ports | Contenu de la page |
| Volume et rythme des échanges | Données de formulaires, cookies |

📸 *Capture 13 : Client Hello avec le SNI, et paquets Application Data.*

### Étape 10 : Enregistrement

Capture enregistrée au format `.pcapng` : `captures/tp2-http.pcapng`.

> Avertissement : une capture peut contenir des mots de passe ou cookies de session ; ne la partager qu'avec prudence. Ici, elle ne contient que des données de test.

---

## 5. Réponses aux questions

### Question 1 : Pourquoi dit-on que HTTP est sans état ? Comment le serveur reconnaît-il malgré tout un visiteur ?

HTTP est sans état (*stateless*) car chaque requête est traitée de façon indépendante : le serveur ne garde aucune mémoire des requêtes précédentes, il ne sait pas que deux requêtes viennent du même utilisateur.

Pour reconnaître un visiteur, on ajoute un mécanisme par-dessus HTTP : les **cookies**. Le serveur envoie un identifiant (par exemple l'identifiant de session PHP, `PHPSESSID`) avec l'en-tête `Set-Cookie`. Le navigateur le renvoie automatiquement à chaque requête via l'en-tête `Cookie`. Le serveur retrouve alors la **session** associée (données stockées côté serveur). D'autres solutions existent : jetons (par exemple JWT) dans l'en-tête `Authorization`, ou paramètres dans l'URL (déconseillé).

### Question 2 : Où se trouvent les données en GET ? en POST ? L'une des deux est-elle sûre sans HTTPS ?

- **GET :** dans l'URL (query string, `?nom=...`). Elles sont visibles dans la barre d'adresse, l'historique, les favoris et les journaux du serveur.
- **POST :** dans le corps de la requête, avec le `Content-Type` qui indique l'encodage.

**Aucune des deux n'est sûre sans HTTPS.** POST évite d'exposer les données dans l'URL, l'historique et les journaux, mais sans chiffrement le corps circule en clair : on l'a vu dans Wireshark à l'étape 7 (le champ `nom=NAMIL` est lisible). Seul HTTPS protège réellement les données pendant le transport.

### Question 3 : Que contient la réponse à une requête HEAD ?

Commande testée (PowerShell) :

```powershell
curl.exe -I http://localhost/tp-http/formulaire.php
```

Résultat observé :

```
HTTP/1.1 200 OK
Date: Mon, 07 Dec 2026 17:34:44 GMT
Server: Apache/2.4.65 (Win64) PHP/8.3.28 mod_fcgid/2.3.10-dev
X-Powered-By: PHP/8.3.28
Content-Type: text/html; charset=UTF-8
```

Une requête `HEAD` demande **uniquement les en-têtes** de la réponse, **sans le corps** (pas de HTML). On y retrouve la ligne de statut (`HTTP/1.1 200 OK`), `Date`, `Server`, `Content-Type`, etc. Elle sert à vérifier l'existence d'une ressource, sa taille ou sa date de modification sans la télécharger.

### Question 4 : Combien de paquets pour ouvrir une connexion TCP ? À quoi sert chacun ?

**Trois paquets** (poignée de main en trois temps, *three-way handshake*) :

1. `[SYN]` : le client demande l'ouverture et propose son numéro de séquence initial.
2. `[SYN, ACK]` : le serveur accepte, confirme le numéro du client et propose le sien.
3. `[ACK]` : le client confirme. La connexion est établie et HTTP peut commencer.

### Question 5 : Quelles informations Wireshark montre-t-il pour un site en HTTPS, et lesquelles cache-t-il ?

- **Montre :** adresses IP source et destination, ports, la poignée de main TCP, le **nom du site (SNI)** dans le Client Hello TLS, les versions et suites de chiffrement proposées, la taille et le moment des paquets (volume d'échanges). Les requêtes DNS sont aussi visibles si elles ne sont pas chiffrées.
- **Cache :** l'URL complète (chemin et paramètres), les en-têtes HTTP, les cookies, le contenu des pages et les données des formulaires (tout est dans les paquets *Application Data* chiffrés).

---

## 6. Fiche de débogage (synthèse personnelle)

| Symptôme | Outil en premier | Ce que je cherche |
| --- | --- | --- |
| Le formulaire n'envoie rien | Navigateur, Réseau | La requête est-elle partie ? Méthode et champs ? |
| `$_POST` vide en PHP | Navigateur, Payload et en-têtes | Attribut `name`, méthode, `Content-Type` |
| Page blanche / 500 | Journal d'erreurs PHP | Message d'erreur, taille de la réponse |
| 404 | Navigateur | Chemin exact demandé |
| Trop de redirections | Navigateur (journaux conservés) | Chaîne de 301/302 et `Location` |
| CSS non mis à jour | Navigateur | Ressource servie depuis le cache (304) |
| Site ne répond pas | Wireshark, `dns` puis `tcp` | Réponse DNS ? `[SYN]` sans réponse ou `[RST]` ? |

---

## 7. Versionnement (Git)

Commandes exécutées dans le dépôt :

```powershell
git add formulaire.php redirige.php captures/tp2-http.pcapng compte-rendu-monitoring-httpd.md
git commit -m "TP : observation de HTTP (navigateur et Wireshark)"
git push
```

Lien du dépôt : `<à coller>`

---

## 8. Conclusion

Ce TP m'a permis d'observer le même échange HTTP à deux niveaux. Le navigateur montre les requêtes décodées (méthode, en-têtes, codes de statut, cache, redirections) ; Wireshark montre les paquets réels couche par couche (trame, IP, TCP, HTTP), la poignée de main TCP et la résolution DNS. J'ai constaté que, sans HTTPS, les données d'un formulaire circulent en clair, et que HTTPS cache le contenu mais pas le nom du site ni les adresses IP. Ces deux outils sont complémentaires pour localiser une panne : navigateur d'abord pour comprendre ce qui est envoyé et reçu, Wireshark quand le problème est plus bas (DNS, TCP, réseau).

---

## Checklist des livrables

- [ ] Dépôt contenant `formulaire.php`, `redirige.php`, `captures/tp2-http.pcapng`, `compte-rendu-monitoring-httpd.md`
- [x] Tableau de l'étape 1 (navigateur) rempli
- [x] Tableau des couches (Wireshark) rempli
- [x] Schéma de la poignée de main TCP
- [ ] Capture d'écran du flux TCP suivi
- [x] Les 5 questions traitées