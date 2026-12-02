# TP1 — SOAP et WSDL : réponses

**Étudiant :** Oussama  
**Module :** Architecture SOA & Web Services — SupNum, Licence Informatique, 2026-2027

> Les extraits de réponses (faultcode, faultstring, codes HTTP) sont ceux attendus de Metro (JAX-WS RI 4.0.2).
> Les valeurs exactes sont à confirmer par vos propres exécutions ; collez ici vos captures ou sorties `curl` dans le dossier `captures/` si vous le souhaitez.

---

## Partie A — Code-first

### Étape 1 — Créer et lancer le service

**1. Quelle annotation fait de `EmpruntService` un service web ? Quelle annotation fait de `LivreIndisponibleException` une erreur déclarée dans le contrat ?**

- `@WebService` (`jakarta.jws`) sur la classe `EmpruntService` en fait un service web : JAX-WS génère le WSDL à partir de ses méthodes `@WebMethod`.
- `@WebFault(name = "LivreIndisponible", targetNamespace = "http://supnum.mr/bib")` sur `LivreIndisponibleException`, combinée à `throws LivreIndisponibleException` dans la signature de `emprunterLivre`, en fait une erreur déclarée : elle apparaît dans le WSDL comme `wsdl:fault` de l'opération, avec son élément XSD `LivreIndisponible` pour le `detail`.

**2. Pourquoi les classes de données doivent-elles avoir un constructeur vide ?**

JAXB (qui convertit objets Java ↔ XML) crée les objets par réflexion quand il désérialise un message XML. Il instancie d'abord l'objet puis remplit les champs ; il ne sait pas quels arguments passer à un constructeur paramétré. Sans constructeur sans argument, JAXB échoue (`does not have a no-arg default constructor`).

### Étape 2 — Lire le WSDL généré

**1. Quelle est l'URL du service ? Quelles sont les deux opérations et leurs messages d'entrée et de sortie ?**

- URL (élément `service` → `port` → `soap:address`) : `http://localhost:8080/bib/EmpruntService`.
- Opérations du `portType` :
  - `emprunterLivre` : entrée = message `emprunterLivre`, sortie = message `emprunterLivreResponse`, plus le `fault` `LivreIndisponible`.
  - `rendreLivre` : entrée = message `rendreLivre`, sortie = message `rendreLivreResponse`.

(Les noms exacts des `message` sont à relire dans votre WSDL ; Metro les nomme d'après les opérations.)

**2. Quel style et quel use le binding déclare-t-il ? SOAP 1.1 ou 1.2 ?**

`<soap:binding style="document" transport="http://schemas.xmlsoap.org/soap/http"/>` et `<soap:body use="literal"/>` : **document/literal** (wrapped). L'espace de noms `http://schemas.xmlsoap.org/wsdl/soap/` indique **SOAP 1.1** (SOAP 1.2 utiliserait `.../wsdl/soap12/`).

**3. Quel type XSD pour `isbn` et `dateRetour` ? La règle de format de l'ISBN apparaît-elle ?**

`isbn` → `xs:string`, `dateRetour` → `xs:string` (car ce sont des `String` en Java). **La règle de format n'apparaît pas** : l'expression régulière n'existe que dans le code Java (`Pattern ISBN`), le contrat ne la documente pas.

**4. Dans la requête SoapUI, `idAdherent` et `isbn` portent-ils un préfixe d'espace de noms ?**

**Non.** Seul l'élément enveloppe `<ns2:emprunterLivre>` est qualifié par `http://supnum.mr/bib`. Le schéma généré a `elementFormDefault="unqualified"` : les éléments enfants (`idAdherent`, `isbn`) n'ont pas d'espace de noms.

**5. Dans l'onglet Raw, où voyez-vous HTTP, XML, SOAP ? Rôle de chacun, et du WSDL.**

- **HTTP** : la ligne `POST /bib/EmpruntService HTTP/1.1` et les en-têtes (`Content-Type: text/xml`, `SOAPAction`, `Content-Length`) → c'est le **transport** : il achemine le message d'un client au serveur.
- **XML** : tout le corps du message est du texte XML bien formé avec espaces de noms → c'est le **format** de données.
- **SOAP** : la structure `Envelope` / `Header` / `Body` (et `Fault`) → c'est le **protocole de messagerie** : il définit l'enveloppe et le traitement des en-têtes et des erreurs.
- **WSDL** : n'est pas dans le message ; c'est le **contrat** décrivant opérations, messages, types, binding et adresse. SoapUI s'en sert pour construire automatiquement la requête.

### Étape 3 — Envoyer des messages SOAP

Fichiers : `xml/01-emprunter.xml`, `xml/02-emprunter-12.xml`, `xml/05-rendre-corrige.xml`.

**1. Pourquoi POST, même pour lire une information ?**

SOAP place la requête dans un document XML qui doit voyager dans le **corps** HTTP ; `GET` n'a pas de corps. L'opération à appeler est identifiée par l'élément du `Body` (et `SOAPAction`), pas par le verbe HTTP ni l'URL : SOAP n'utilise HTTP que comme transport, contrairement à REST qui exploite la sémantique des verbes.

**2. Le bloc `jeton` du Header a-t-il empêché le traitement ? Pourquoi ?**

**Non.** Un bloc d'en-tête SOAP sans `mustUnderstand="1"` est facultatif : si le nœud ne le comprend pas (aucun handler n'est enregistré), il l'ignore et traite le `Body` normalement.

**3. Que répond le service au message SOAP 1.2 ?**

Une **Fault `VersionMismatch`** (HTTP 500) : le service n'accepte que l'espace de noms d'enveloppe SOAP 1.1 (`http://schemas.xmlsoap.org/soap/envelope/`), car le binding lu à l'étape 2 est un binding **SOAP 1.1** (`wsdl/soap`). Pour accepter SOAP 1.2, il faudrait un binding SOAP 1.2 (`@BindingType(SOAPBinding.SOAP12HTTP_BINDING)` en code-first).

**4. Les cinq erreurs du dernier message (`xml/04-message-errone.xml`) et leur correction (`xml/05-rendre-corrige.xml`)**

| # | Erreur | Correction | Erreur côté serveur ? |
|---|--------|------------|-----------------------|
| 1 | `<soap:envelope>` en minuscule (XML est sensible à la casse ; la balise fermante est `</soap:Envelope>`) | `<soap:Envelope>` | Oui : XML mal formé (balises non appariées), le message est rejeté avant tout traitement |
| 2 | Espace de noms `http://supnum.mr/bibliotheque` | `http://supnum.mr/bib` | Oui : l'élément `rendreLivre` n'est pas dans l'espace de noms du service, aucune opération ne correspond (Fault) |
| 3 | Balise fermante `</rendreLivre>` sans préfixe `bib:` | `</bib:rendreLivre>` | Oui : XML mal formé |
| 4 | `Header` placé **après** le `Body` | `Header` avant `Body` | Pas forcément : Metro ne valide pas strictement la structure de l'enveloppe, le message peut passer ; c'est pourtant contraire à la spécification SOAP |
| 5 | Paramètre `<bib:numero>` : mauvais nom (le WSDL dit `numeroEmprunt`) et préfixe `bib:` alors que les enfants sont non qualifiés | `<numeroEmprunt>…</numeroEmprunt>` | **Non** : JAXB ignore l'élément inconnu, `numeroEmprunt` vaut `null`. Avec la version de base (qui renvoie `0`), la réponse est « correcte » ; avec le contrôle de l'étape 4.4, on obtient une Fault Client « Numéro d'emprunt inconnu : null » |

Les erreurs 4 et 5 sont les plus dangereuses : le serveur ne se plaint pas toujours, alors que le message est faux.

### Étape 4 — Provoquer et construire des Faults

Fichiers : `xml/06-isbn-invalide.xml`, `07-livre-indisponible.xml`, `08-mustunderstand.xml`, `09-rendre-invalide.xml`, `03-fault-sender-12.xml`.

**1. Cas 1 et 2 : faultcode, faultstring et code HTTP ?**

| Cas | faultcode | faultstring | HTTP |
|-----|-----------|-------------|------|
| 1 — ISBN `978-2-10` | `soap:Client` | `ISBN mal formé : 978-2-10` | 500 |
| 2 — ISBN `978-2-10-074444-4` | `soap:Server` | `Livre indisponible` | 500 |

**2. Dans le cas 2, que contient `<detail>` ? Où sa structure est-elle décrite dans le WSDL ?**

`<detail>` contient l'élément `<ns2:LivreIndisponible>` avec `<isbn>978-2-10-074444-4</isbn>` et `<retourPrevu>2026-12-02</retourPrevu>` (le contenu de `LivreIndisponibleInfo`). Sa structure est décrite par : `wsdl:portType/wsdl:operation/wsdl:fault` → le `wsdl:message` correspondant → l'élément XSD `LivreIndisponible` dans `wsdl:types` (schéma). Le binding le liste aussi avec `soap:fault`.

**3. Quel code JAX-WS a-t-il choisi pour le livre indisponible ? Client ou serveur ? Que choisiriez-vous ?**

JAX-WS a choisi **`Server`** par défaut pour toute exception métier déclarée (`@WebFault`). Je choisirais **`Client`** (`Sender` en SOAP 1.2) : le service fonctionne correctement, c'est la demande du client qui ne peut pas être satisfaite en l'état (le livre est sorti) ; réessayer la même requête telle quelle donnera le même résultat. `Server` est réservé aux pannes du service (base de données indisponible, bug, etc.).

**4. Que se passe-t-il avec `mustUnderstand="1"` ? Et avec `"0"` ?**

- Avec `"1"` : le service ne comprend pas le bloc `jeton` (aucun handler) et doit refuser : il renvoie une Fault **`MustUnderstand`** (HTTP 500), sans exécuter l'opération.
- Avec `"0"` (ou sans l'attribut) : le bloc est facultatif, ignoré, le traitement se déroule normalement.

**5. Différences entre votre Fault 1.2 et les Faults 1.1 reçues**

| SOAP 1.1 | SOAP 1.2 |
|----------|----------|
| `faultcode` (`Client`/`Server`) | `soap:Code/soap:Value` (`Sender`/`Receiver`) |
| `faultstring` | `soap:Reason/soap:Text xml:lang="fr"` (langue obligatoire) |
| `faultactor` | `soap:Role` / `soap:Node` |
| `detail` (sans espace de noms) | `soap:Detail` (dans l'espace de noms SOAP) |
| Éléments enfants de `Fault` non qualifiés | Tous les éléments qualifiés par l'espace de noms SOAP 1.2 |
| HTTP 500 pour toutes les Faults | Recommandation du binding HTTP : 400 pour `Sender`, 500 pour `Receiver` |

---

## Partie B — Contract-first

### Étape 5 — Générer le code depuis le WSDL

**1. Opération, message de fault et action SOAP dans ce WSDL**

- Opération : `emprunterLivre` (dans le `portType` `EmpruntPortType`).
- Message de fault : `bib:LivreIndisponibleFault` (fault nommé `LivreIndisponible`, dont l'élément est `bib:LivreIndisponible`).
- Action SOAP (binding) : `http://supnum.mr/bib/emprunterLivre`.

**2. Signature de `emprunterLivre` dans `EmpruntPortType`**

```java
EmpruntType emprunterLivre(String idAdherent, String isbn) throws LivreIndisponibleFault;
```

(annotée `@WebMethod(action = "http://supnum.mr/bib/emprunterLivre")` et `@WebResult(name = "emprunt")`).

**3. Type Java généré pour `dateRetour` ? Comparaison avec la partie A**

`javax.xml.datatype.XMLGregorianCalendar` (car le schéma déclare `xs:date`), alors qu'en partie A c'était un simple `String`, `xs:string` dans le WSDL. Le contrat contract-first est plus précis (type date, motif ISBN).

**4. Nom de la classe d'exception générée et origine du nom**

`LivreIndisponibleFault`. Le nom vient du **`wsdl:message name="LivreIndisponibleFault"`** référencé par le `wsdl:fault`, et non de l'élément XSD. L'élément `LivreIndisponible` donne, lui, la classe de données `LivreIndisponible` retournée par `getFaultInfo()`.

### Étape 6 — Implémenter et comparer

**1. Le WSDL publié est-il celui fourni ? Contient-il le motif de l'ISBN et `xs:date` ?**

Oui, grâce à `wsdlLocation="wsdl/EmpruntService.wsdl"`, Metro publie **le WSDL fourni** (seule l'adresse `soap:address` est ajustée à l'URL réelle). Il contient bien `IsbnType` avec le `xs:pattern` et les types `xs:date`.

**2. Avez-vous dû modifier `01-emprunter.xml` ?**

**Oui.** Ce WSDL déclare `elementFormDefault="qualified"` : les enfants `idAdherent` et `isbn` doivent être **préfixés** (`<bib:idAdherent>`), contrairement à la partie A. D'où le fichier `xml/10-emprunter-contractfirst.xml`. Il faut aussi envoyer `SOAPAction: "http://supnum.mr/bib/emprunterLivre"`.

**3. Sans `@SchemaValidation`, l'ISBN `978-2-10` est-il refusé ? Et avec ? Quelle Fault ?**

- **Sans** : non refusé. JAXB n'applique pas les facettes XSD (le type Java est un `String`), le service répond normalement.
- **Avec** : refusé avant d'arriver à l'implémentation, par une Fault (`Client`) dont le message indique une erreur de validation (`cvc-pattern-valid : Value '978-2-10' is not facet-valid with respect to pattern …`).

**4. Sans `wsdlLocation` : qu'est-ce qui change dans le WSDL publié ?**

Metro ne reprend plus le WSDL fourni mais **le régénère à partir des annotations** (comme en code-first) : le motif `IsbnType` disparaît (`xs:string`), les noms de messages/binding/schéma changent, et l'adresse/structure ne correspondent plus au contrat d'origine. On perd l'intérêt du contract-first.

---

## Conclusion — Choisir et rendre

**1. Deux différences observées entre les WSDL des parties A et B**

1. **Types** : A → `xs:string` pour l'ISBN et la date, aucun motif ; B → `IsbnType` (pattern) et `xs:date`.
2. **Qualification des éléments** : A → enfants non qualifiés (`elementFormDefault` par défaut) ; B → qualifiés (`bib:`).
3. (Aussi) noms de `portType`/`binding`/`message` choisis par l'outil en A et par nous en B ; `soapAction` vide en A, renseigné en B ; schéma importé via `?xsd=1` en A, intégré dans le WSDL en B.

**2. Si on renomme le champ `dateRetour` dans le code, quel projet voit son contrat changer ? Quel risque pour les clients ?**

Le projet **code-first** : le WSDL est généré depuis le code, donc l'élément XML change de nom sans que personne ne l'ait décidé. Les clients existants qui envoient/attendent `dateRetour` cassent silencieusement (champ ignoré ou `null`, échec de validation). En contract-first, le WSDL ne change que si on le modifie volontairement.

**3. Quelle approche pour le service Paiement (Scolarité .NET, Bibliothèque PHP, portail Node.js) ? Et pour un prototype interne de deux jours ?**

- **Paiement** : **contract-first** — plusieurs équipes et langages partagent le contrat ; il doit être stable, versionné, négocié et validé avant d'écrire le code, indépendamment de Java.
- **Prototype interne de deux jours** : **code-first** — un seul consommateur, rapidité maximale ; on figera le WSDL avant toute mise en production.
