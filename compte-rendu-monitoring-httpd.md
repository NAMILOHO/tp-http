# Compte rendu : Observer HTTP, du navigateur à Wireshark

- **Étudiant :** Namiloho Ahmed Aziz Coulibaly
- **Formation :** ING SN2, ESATIC
- **Cours :** Architectures et applications web
- **Date :** 07 / 12 / 2026
- **Environnement :** Windows 11 Professionnel (25H2, build 26200), WampServer 3.2.7, navigateur Google Chrome 158.0.8127.108, Wireshark 5.0.0 avec Npcap 1.89 (loopback activé).
- **Dépôt Git :** À compléter (lien non communiqué).

> Mode d'emploi : remplacer tous les `____` par ce que vous avez réellement observé. Les valeurs entre crochets `[attendu : ...]` sont des repères : si votre observation diffère, notez la vôtre.

---

## 1. Préparation

Deux pages de test ont été créées dans `C:\wamp64\www\mondossier` :

- `formulaire.php` : affiche « Bonjour <nom> » avec deux formulaires (GET et POST).
- `redirige.php` : renvoie immédiatement vers `formulaire.php` avec un en-tête `Location`.

Vérification : `http://localhost/mondossier/formulaire.php` s'affiche correctement.

📸 *Capture 1 : la page formulaire.php affichée dans le navigateur.*

---

## 2. Partie 1 : Observation dans le navigateur (F12 > Réseau)

Réglages : « Désactiver le cache » coché, « Conserver les journaux » coché.

### Étape 1 : Requête simple sur `formulaire.php`

| Élément à relever | Où le trouver | Valeur observée |
| --- | --- | --- |
| Méthode | En-têtes, ligne de requête | `GET` |
| URL complète | En-têtes | `http://localhost/mondossier/formulaire.php` |
| Code de statut | En-têtes, ligne de statut | `200 OK` |
| Version de HTTP | En-têtes | `HTTP/1.1` [attendu : 1.1 en local sans HTTPS] |
| `Host` | En-têtes de requête | `localhost` |
| `User-Agent` | En-têtes de requête | `____` (copier la valeur exacte) |
| `Content-Type` | En-têtes de réponse | `text/html; charset=UTF-8` |
| `Content-Length` | En-têtes de réponse | `____` octets (parfois absent si `Transfer-Encoding: chunked`) |
| `Server` | En-têtes de réponse | `____` [attendu : `Apache/2.4.x (Win64) OpenSSL/... PHP/8.x`] |
| Durée totale | Onglet Délais (Timings) | `____ ms` |

**Commentaire :** la page est servie correctement (200). L'en-tête `Server` révèle la version d'Apache et de PHP, information qu'il faudrait masquer en production. Le temps est très court car le serveur est local (pas de latence réseau).

📸 *Capture 2 : onglet En-têtes de la requête.*

### Étape 2 : Envoi en GET

- Nom saisi : `____`
- URL obtenue : `http://localhost/mondossier/formulaire.php?nom=____`
- Où voyagent les données : **dans l'URL** (query string), reçues côté PHP dans `$_GET['nom']`.
- Onglet Paramètres (Payload) : le paramètre `nom` = `____` est listé.

**Commentaire :** les données sont visibles dans la barre d'adresse, l'historique, les favoris et les journaux du serveur. GET ne convient donc pas aux mots de passe ni aux données personnelles.

📸 *Capture 3 : requête GET avec le paramètre dans l'URL.*

### Étape 3 : Envoi en POST

- Méthode : `POST`
- URL : inchangée (`http://localhost/mondossier/formulaire.php`)
- Où voyagent les données : **dans le corps** de la requête, reçues côté PHP dans `$_POST['nom']`.
- `Content-Type` de la requête : `application/x-www-form-urlencoded` [valeur à confirmer chez vous]
- Corps : `nom=____`

**Commentaire :** le `Content-Type` indique comment le corps est encodé. Si un script JavaScript envoyait du JSON (`application/json`), `$_POST` resterait vide et il faudrait lire `php://input`.

📸 *Capture 4 : requête POST, rubrique Requête / Payload.*

### Étape 4 : Erreur 404

- URL demandée : `http://localhost/mondossier/absent.php`
- Code de statut : `404 Not Found`
- Ce qu'affiche la page : `____` (message d'erreur d'Apache)

**Commentaire :** le code de statut, et non l'affichage, indique la nature de l'erreur. 404 = ressource introuvable (mauvais chemin ou fichier absent) ; 500 = erreur dans le code serveur (lire le journal d'erreurs PHP).

### Étape 5 : Redirection

- Requêtes observées : 2
  - 1re requête : `GET /mondossier/redirige.php` → code `302 Found`, en-tête `Location: formulaire.php`
  - 2e requête : `GET /mondossier/formulaire.php` → code `200 OK`

**Explication de ce qu'a fait le navigateur :** le serveur a répondu 302 avec un en-tête `Location` signifiant « va voir ailleurs ». Le navigateur a automatiquement lancé une seconde requête vers l'adresse indiquée et affiché la page finale. L'utilisateur ne voit qu'un seul affichage, mais il y a eu deux allers-retours.

📸 *Capture 5 : les deux lignes (302 puis 200) dans l'onglet Réseau.*

### Étape 6 : Le cache (304)

- Cache réactivé (case « Désactiver le cache » décochée), ressource rechargée deux fois : `____` (ex. une image ou un fichier .html)
- Code obtenu au second chargement : `____` [attendu : `304 Not Modified`, ou `200 (from disk cache)` selon le navigateur]
- En-tête envoyé par le navigateur : `If-Modified-Since: ____` ou `If-None-Match: ____`

**Commentaire :** le navigateur garde une copie et demande seulement au serveur si elle a changé. Si non, le serveur répond 304 sans renvoyer le contenu. Cela accélère le site mais explique le piège « j'ai modifié mon CSS et rien ne change » (solution : Ctrl+F5, ou renommer le fichier `style.css?v=2`).

### Étape 7 : Un vrai site

- Site observé : `____`

| Mesure | Valeur |
| --- | --- |
| Nombre de requêtes | `____` |
| Volume transféré | `____` Ko / Mo |
| Temps de chargement complet | `____` s |
| Versions de HTTP vues | `____` (ex. `h2`, `h3`, `http/1.1`) |

**Commentaire :** une page réelle charge des dizaines de ressources (images, scripts, polices). Les sites modernes utilisent HTTP/2 ou HTTP/3, qui envoient plusieurs ressources en parallèle sur une seule connexion.

📸 *Capture 6 : barre d'état de l'onglet Réseau (requêtes, volume, temps) avec la colonne Protocole.*

---

## 3. Partie 2 : Installation de Wireshark

- Wireshark installé : version `____`
- Npcap installé avec l'option **Support loopback traffic** cochée : oui / non
- Interface de capture disponible : **Adapter for loopback traffic capture**

Règle respectée : capture uniquement sur ma propre machine.

---

## 4. Partie 3 : Capture et analyse avec Wireshark

### Étape 1 : Interface et filtre de capture

- Interface choisie : **Adapter for loopback traffic capture** (Windows)
- Filtre de capture : `tcp port 80`
- Raison : les échanges avec `localhost` ne passent pas par le Wi-Fi ou l'Ethernet mais par la boucle locale.

### Étape 2 : Capture

Capture démarrée, rechargement de `formulaire.php` avec Ctrl+F5, puis arrêt (carré rouge). Nombre de paquets capturés : `____`.

### Étape 3 : Filtre d'affichage `http`

Lignes restantes : 2.

- `GET /mondossier/formulaire.php HTTP/1.1`
- `HTTP/1.1 200 OK (text/html)`

📸 *Capture 7 : liste filtrée avec `http`.*

### Étape 4 : Lecture des couches

| Couche (cours, ch. 1.4) | Ligne dans Wireshark | Information relevée |
| --- | --- | --- |
| Accès réseau | `Null/Loopback` | Type de trame : `Null/Loopback`, famille `IP (2)` [à confirmer] |
| Internet | `Internet Protocol Version 4` | Source : `127.0.0.1` ; Destination : `127.0.0.1` |
| Transport | `Transmission Control Protocol` | Port source : `____` (port éphémère, ex. 5xxxx) ; Port destination : `80` |
| Application | `Hypertext Transfer Protocol` | Méthode : `GET` ; chemin : `/mondossier/formulaire.php` ; en-têtes : `Host`, `User-Agent`, `Accept`, ... |

**Commentaire :** chaque couche encapsule la précédente. En cas de panne, on remonte les couches : bonne IP ? bon port ? sinon problème au niveau HTTP.

📸 *Capture 8 : panneau central du paquet GET, couches dépliées.*

### Étape 5 : Poignée de main TCP

Filtre : `tcp.port == 80`.

Paquets repérés avant la requête HTTP :

| N° | Sens | Drapeaux | Rôle |
| --- | --- | --- | --- |
| `____` | Client → Serveur | `[SYN]` | Le client demande l'ouverture de la connexion |
| `____` | Serveur → Client | `[SYN, ACK]` | Le serveur accepte et demande aussi la synchronisation |
| `____` | Client → Serveur | `[ACK]` | Le client confirme : la connexion est établie |

Fermeture : paquets `[FIN, ACK]` observés ? oui / non (peuvent arriver plus tard à cause du keep-alive).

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
          |  --------- GET /mondossier/formulaire.php -> |   Requête HTTP
          |  <-------- HTTP/1.1 200 OK + HTML ---------  |   Réponse HTTP
          |                                              |
          |  <-------- [FIN, ACK] --------------------   |   Fermeture (peut être différée)
          |  --------- [FIN, ACK] -------------------->  |
```

📸 *Capture 9 : les trois paquets SYN / SYN-ACK / ACK dans Wireshark.*

### Étape 6 : Suivre le flux TCP

Clic droit sur la requête HTTP > Suivre > Flux TCP. La requête apparaît en rouge, la réponse en bleu.

**Comparaison avec l'onglet Réseau du navigateur :** le contenu est le même (mêmes en-têtes et même HTML), mais Wireshark le montre brut, tel qu'il a circulé, sans mise en forme. On y voit aussi d'éventuels défauts invisibles ailleurs (espace avant `<?php`, caractère parasite, erreur PHP au milieu d'une réponse).

📸 *Capture 10 (livrable obligatoire) : fenêtre « Suivre le flux TCP ».*

### Étape 7 : Formulaire en POST

Filtre : `http.request.method == "POST"`.

- *HTML Form URL Encoded* déplié : `nom` = `____`, visible **en clair**.

**Conclusion :** sans HTTPS, toute personne capturant le trafic peut lire les données d'un formulaire, y compris un mot de passe. D'où la règle « HTTPS partout ».

📸 *Capture 11 : requête POST avec le champ `nom` en clair.*

### Étape 8 : DNS

Capture sur l'interface principale (Wi-Fi/Ethernet), sans filtre de capture, puis `nslookup www.wikipedia.org` ; filtre d'affichage : `dns`.

- Requête : `Standard query 0x____ A www.wikipedia.org`
- Réponse : `Standard query response ... A ____` (adresse IP : `____`)
- Comparaison avec `nslookup` : l'adresse IP affichée par `nslookup` est `____` ; elle correspond à celle de la réponse DNS capturée : oui / non.

**Commentaire :** le DNS traduit le nom de domaine en adresse IP avant toute connexion. Beaucoup de pannes « le site ne répond pas » sont en fait des pannes DNS.

📸 *Capture 12 : requête et réponse DNS.*

### Étape 9 : HTTPS

Capture, visite de `https://fr.wikipedia.org`, filtre `tls` (ou `quic` si HTTP/3).

- **Client Hello** : *Server Name Indication* (nom du site visible) = `____`
- **Application Data** : contenu illisible (chiffré).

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

**Aucune des deux n'est sûre sans HTTPS.** POST évite d'exposer les données dans l'URL, l'historique et les journaux, mais sans chiffrement le corps circule en clair : on l'a vu dans Wireshark à l'étape 7 (le champ `nom` est lisible). Seul HTTPS protège réellement les données pendant le transport.

### Question 3 : Que contient la réponse à une requête HEAD ?

Commande testée (PowerShell) :

```powershell
curl.exe -I http://localhost/mondossier/formulaire.php
```

Résultat observé (coller ici votre sortie réelle) :

```
____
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
- [ ] Tableau de l'étape 1 (navigateur) rempli
- [ ] Tableau des couches (Wireshark) rempli
- [ ] Schéma de la poignée de main TCP
- [ ] Capture d'écran du flux TCP suivi
- [ ] Les 5 questions traitées