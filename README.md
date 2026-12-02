# TP1 — SOAP et WSDL (SupNum · Architecture SOA & Web Services)

Service SOAP **Emprunt** de la bibliothèque, réalisé de deux façons : code-first (partie A) et contract-first (partie B).

**Étudiant :** Oussama

## Contenu

| Dossier / fichier | Rôle |
|---|---|
| `emprunt-codefirst/` | Partie A : classes Java annotées, le WSDL est généré par JAX-WS |
| `emprunt-contractfirst/` | Partie B : WSDL écrit à la main, `wsimport` génère l'interface Java |
| `xml/` | Messages SOAP pour `curl` / SoapUI (01-09 : partie A, 10-12 : partie B) |
| `reponses.md` | Réponses aux questions du TP |

## Prérequis

JDK 17, Maven 3.8+, curl (et SoapUI en option). Un seul des deux services tourne à la fois : ils utilisent le port 8080.

## Partie A — code-first

```bash
cd emprunt-codefirst
mvn compile exec:java
# WSDL : http://localhost:8080/bib/EmpruntService?wsdl
```

Dans un autre terminal, depuis la racine du dépôt :

```bash
# Emprunt normal (200)
curl -i -X POST http://localhost:8080/bib/EmpruntService \
  -H 'Content-Type: text/xml; charset=utf-8' -H 'SOAPAction: ""' \
  --data-binary @xml/01-emprunter.xml

# SOAP 1.2 -> VersionMismatch
curl -i -X POST http://localhost:8080/bib/EmpruntService \
  -H 'Content-Type: text/xml; charset=utf-8' -H 'SOAPAction: ""' \
  --data-binary @xml/02-emprunter-12.xml

# Faults : ISBN invalide (Client), livre indisponible, mustUnderstand, numéro invalide
for f in 06-isbn-invalide 07-livre-indisponible 08-mustunderstand 09-rendre-invalide; do
  curl -i -X POST http://localhost:8080/bib/EmpruntService \
    -H 'Content-Type: text/xml; charset=utf-8' -H 'SOAPAction: ""' \
    --data-binary @xml/$f.xml
done

# Vérifier la Fault SOAP 1.2 écrite à la main
xmllint --noout xml/03-fault-sender-12.xml
```

## Partie B — contract-first

Arrêter le serveur de la partie A (Ctrl+C), puis :

```bash
cd emprunt-contractfirst
mvn generate-sources          # wsimport -> target/generated-sources/wsimport/
mvn compile exec:java

curl -i -X POST http://localhost:8080/bib/EmpruntService \
  -H 'Content-Type: text/xml; charset=utf-8' \
  -H 'SOAPAction: "http://supnum.mr/bib/emprunterLivre"' \
  --data-binary @../xml/10-emprunter-contractfirst.xml
```

(adapter le chemin `xml/` selon le dossier courant : `../xml/…`). Remplacer `10` par `11` (livre indisponible) ou `12` (ISBN invalide, refusé par `@SchemaValidation`).

Pour tester « sans `@SchemaValidation` », mettre l'annotation en commentaire dans `EmpruntServiceImpl.java` et redémarrer.
