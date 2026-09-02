# 🔐 Cryptographie avec OpenSSL

> **Travaux Pratiques — Sécurité des Systèmes d'Information**

**Chiffrement · Asymétrie RSA · Signature Numérique · Certificats X.509**

---

## 📚 Informations

|                         |                                     |
| ----------------------- | ----------------------------------- |
| **Module**              | Sécurité des Systèmes d'Information |
| **Outil**               | OpenSSL — ligne de commande Linux   |
| **Année universitaire** | 2025–2026                           |
| **Étudiant**            | Rayen Ameur                         |

---

## 📖 Introduction

La cryptographie est la science qui permet de protéger l'information contre tout accès non autorisé, d'assurer l'intégrité des données et d'authentifier les parties communicantes.

Ce TP a pour objectif de mettre en pratique les principaux mécanismes cryptographiques à l'aide de **OpenSSL**, une bibliothèque open-source largement utilisée en production.

Les travaux sont organisés en quatre parties :

1. 🔑 **Chiffrement symétrique** — RC4, DES
2. 🔐 **Chiffrement asymétrique** — RSA
3. ✍️ **Signature numérique**
4. 📜 **Certificats numériques X.509**

---

# 1. 🔑 Chiffrement Symétrique

## 1.1 Principes

Le chiffrement symétrique utilise **une seule clé secrète** partagée entre l'émetteur et le récepteur.

Cette clé sert à la fois au **chiffrement** et au **déchiffrement** du message.

Les algorithmes symétriques sont rapides et adaptés au chiffrement de grandes quantités de données.

Deux algorithmes sont étudiés dans ce TP :

* **RC4** — chiffrement par flot
* **DES** — chiffrement par bloc

### RC4 — Rivest Cipher 4

RC4 est un algorithme de chiffrement par flot. Il génère un flux de bits pseudo-aléatoires (*keystream*) à partir de la clé, puis le combine avec le texte clair via un XOR.

> ⚠️ RC4 est aujourd'hui considéré comme vulnérable et n'est plus recommandé pour les applications de sécurité modernes.

### DES — Data Encryption Standard

DES est un algorithme de chiffrement par bloc développé dans les années 1970.

* Taille des blocs : **64 bits**
* Taille effective de la clé : **56 bits**

DES est aujourd'hui obsolète en raison de sa longueur de clé insuffisante. Son étude reste néanmoins fondamentale pour comprendre les mécanismes des chiffrements modernes, notamment **AES**.

---

## 1.2 Étape 1 — Création du fichier source

Créer un fichier texte contenant le message à chiffrer avec l'éditeur `gedit` :

```bash
gedit fichier_nom_eleve
```

Le fichier contient un texte en clair, par exemple :

```text
Bonjour je suis Ahmed
```

Ce fichier servira de référence tout au long du TP.

---

## 1.3 Étape 2 — Chiffrement avec RC4

Le chiffrement RC4 est appliqué avec :

```bash
openssl enc -rc4 -in fichier_nom_eleve -out fichier_chiff_rc
```

OpenSSL demande un mot de passe qui sera utilisé pour dériver la clé.

Pour vérifier que le fichier chiffré est illisible :

```bash
cat fichier_chiff_rc
```

> 📌 Le fichier de sortie contient des données binaires chiffrées. Le texte original n'est plus visible.

---

## 1.4 Étape 3 — Déchiffrement avec RC4

Le déchiffrement s'effectue avec le flag `-d` :

```bash
openssl enc -rc4 -d -in fichier_chiff_rc -out fichier_dechiff_rc
```

Vérifier que le fichier déchiffré est identique au fichier original :

```bash
diff fichier_nom_eleve fichier_dechiff_rc
```

> 📌 Si `diff` ne produit aucune sortie, les deux fichiers sont strictement identiques. Le chiffrement/déchiffrement est donc réversible.

---

## 1.5 Étape 4 — Chiffrement et déchiffrement avec DES

### Chiffrement

```bash
openssl enc -des -in fichier_nom_eleve -out fichier_chiff_des -k 0123456789ABCDEF
```

### Déchiffrement

```bash
openssl enc -des -d -in fichier_chiff_des -out fichier_dechiff_des -k 0123456789ABCDEF
```

### Vérification

```bash
diff fichier_nom_eleve fichier_dechiff_des
```

> 📌 La même clé DES doit être utilisée pour chiffrer et déchiffrer. C'est le principe fondamental de la cryptographie symétrique.

---

# 2. 🔐 Chiffrement Asymétrique RSA

## 2.1 Principes

La cryptographie asymétrique, ou cryptographie à clé publique, utilise une **paire de clés mathématiquement liées** :

* 🔓 **Clé publique** — peut être diffusée
* 🔐 **Clé privée** — doit rester secrète

Ce qui est chiffré avec la clé publique ne peut être déchiffré qu'avec la clé privée correspondante.

**RSA** (*Rivest–Shamir–Adleman*, 1977) est l'un des algorithmes asymétriques les plus célèbres.

Sa sécurité repose sur la difficulté de factoriser de très grands nombres entiers.

---

## 2.2 Étape 5 — Génération de la paire de clés RSA

Générer une clé RSA de 1024 bits :

```bash
openssl genrsa -out rsakey.pem 1024
```

Afficher le fichier brut :

```bash
cat rsakey.pem
```

Afficher la structure interne de la clé :

```bash
openssl rsa -in rsakey.pem -text -noout
```

Le fichier `rsakey.pem` contient la **clé privée RSA** encodée en Base64 au format PEM.

Il commence notamment par :

```text
-----BEGIN RSA PRIVATE KEY-----
```

et contient les paramètres RSA tels que :

* `n` — modulus
* `e` — exposant public
* `d` — exposant privé
* `p`, `q` — nombres premiers

---

## 2.3 Étape 6 — Extraction de la clé publique

Extraire la clé publique à partir de la clé privée :

```bash
openssl rsa -in rsakey.pem -pubout -out rsapubkey.pem
```

La clé publique peut être distribuée librement.

Elle contient notamment le **modulus** et l'**exposant public**.

---

## 2.4 Étape 7 — Protection de la clé privée par AES-256

La clé privée RSA est elle-même chiffrée avec **AES-256-CBC** :

```bash
openssl enc -aes-256-cbc -in rsakey.pem -out rsakeyencaes.pem
```

> 📌 Chiffrer une clé privée avec un algorithme symétrique fort permet de la protéger en cas de vol du fichier. Sans le mot de passe, son contenu reste illisible.

---

## 2.5 Étape 8 — Chiffrement et déchiffrement avec RSA

### Chiffrement avec la clé publique

```bash
openssl pkeyutl -pubin -inkey rsapubkey.pem -in fichier_nom_eleve -encrypt -out fichier_chiff_rsa
```

Seul le détenteur de la clé privée correspondante pourra déchiffrer le fichier.

### Déchiffrement avec la clé privée

```bash
openssl pkeyutl -inkey rsakey.pem -in fichier_chiff_rsa -decrypt -out fichier_dechiff_rsa
```

### Vérification

```bash
diff fichier_nom_eleve fichier_dechiff_rsa
```

> 📌 RSA est beaucoup plus lent que le chiffrement symétrique. En pratique, il est généralement utilisé pour protéger une clé symétrique dans une **architecture de chiffrement hybride**, plutôt que pour chiffrer directement de grandes quantités de données.

---

# 3. ✍️ Signature Numérique

## 3.1 Principes

La signature numérique permet notamment de garantir :

* **Authentification** — le document provient bien du signataire
* **Intégrité** — le document n'a pas été modifié depuis sa signature

Le processus se déroule en deux phases :

1. Calcul d'une **empreinte cryptographique** du message original.
2. Utilisation de la **clé privée** du signataire pour produire la signature.

Pour vérifier la signature, le destinataire utilise la clé publique du signataire et compare l'empreinte retrouvée avec celle calculée à partir du message reçu.

---

## 3.2 Étape 9 — Calcul des empreintes cryptographiques

### MD5

MD5 produit une empreinte de **128 bits**, soit 32 caractères hexadécimaux :

```bash
openssl dgst -md5 -out fichier_nom_eleve.md5 fichier_nom_eleve
```

### SHA-1

SHA-1 produit une empreinte de **160 bits**, soit 40 caractères hexadécimaux :

```bash
openssl dgst -sha1 -out fichier_nom_eleve.sha1 fichier_nom_eleve
```

### Comparaison

| Algorithme  |   Taille | Taille hexadécimale | Statut                          |
| ----------- | -------: | ------------------: | ------------------------------- |
| **MD5**     | 128 bits |       32 caractères | ⚠️ Déprécié — collisions        |
| **SHA-1**   | 160 bits |       40 caractères | ⚠️ Déprécié — étudié dans le TP |
| **SHA-256** | 256 bits |       64 caractères | ✅ Recommandé                    |

> 📌 MD5 et SHA-1 sont aujourd'hui considérés comme insuffisants pour les usages sécurisés modernes. **SHA-256** ou **SHA-3** sont recommandés.

---

## 3.3 Étape 10 — Signature du fichier avec la clé privée

Signer l'empreinte SHA-1 avec la clé privée RSA :

```bash
openssl rsautl -sign -in fichier_nom_eleve.sha1 -inkey rsakey.pem -out fichier_sig
```

> 📌 La **clé privée** est utilisée pour créer la signature. Seul le propriétaire de cette clé peut créer une signature correspondante.

---

## 3.4 Étape 11 — Vérification de la signature

Vérifier la signature avec la clé publique :

```bash
openssl rsautl -verify -in fichier_sig -out empreinte2 -pubin -inkey rsapubkey.pem
```

Comparer ensuite l'empreinte retrouvée avec l'empreinte originale :

```bash
diff fichier_nom_eleve.sha1 empreinte2
```

> 📌 La **clé publique** est utilisée pour vérifier la signature. Toute personne disposant de cette clé peut effectuer cette vérification.

---

# 4. 📜 Certificat Numérique X.509

## 4.1 Principes

Un certificat numérique **X.509** est un document électronique qui associe une **clé publique** à une **identité** :

* Personne
* Serveur
* Organisation

Le certificat est signé par une **Autorité de Certification (AC / CA — Certificate Authority)**, qui joue le rôle de tiers de confiance.

### Chaîne de confiance

La logique est la suivante :

```text
Autorité de Certification (CA)
            │
            │ signe
            ▼
     Certificat serveur
            │
            │ contient
            ▼
       Clé publique
```

Si vous faites confiance à l'AC et que celle-ci a signé le certificat du serveur, vous pouvez faire confiance à la clé publique associée au serveur.

C'est l'un des fondements du **HTTPS**.

Un certificat X.509 contient notamment :

* Nom du titulaire (`CN`, `O`, `C`, ...)
* Clé publique
* Période de validité
* Nom de l'AC signataire
* Signature numérique de l'AC

---

## 4.2 Étape 12 — Génération de la clé privée du serveur

```bash
openssl genrsa -out server_cle.pem 1024
```

Cette clé privée appartient au serveur.

> ⚠️ Elle ne doit jamais être divulguée.

---

## 4.3 Étape 13 — Création d'une requête CSR

Une **CSR (Certificate Signing Request)** est une demande de certificat contenant la clé publique du serveur ainsi que ses informations d'identité.

Créer la CSR :

```bash
openssl req -new -key server_cle.pem -out server_cert.pem
```

OpenSSL demande notamment :

* Pays (`C`)
* État (`ST`)
* Ville (`L`)
* Organisation (`O`)
* Unité (`OU`)
* Nom commun (`CN`)
* Email

La CSR est ensuite envoyée à l'Autorité de Certification pour signature.

---

## 4.4 Étape 14 — Auto-signature du certificat

Pour les environnements de test, il est possible de créer un certificat auto-signé valable **1 an** :

```bash
openssl req -new -x509 -days 365 -key server_cle.pem -out server_cert.crt
```

Afficher les informations détaillées du certificat :

```bash
openssl x509 -in server_cert.crt -text -noout
```

> 📌 Un certificat auto-signé ne sera pas reconnu comme fiable par les navigateurs puisqu'il n'existe pas de chaîne de confiance vers une Autorité de Certification reconnue.

Il est principalement utilisé dans les environnements :

* Développement
* Tests
* Laboratoires

---

## 4.5 Étape 15 — Signature par une Autorité de Certification

Créer notre propre Autorité de Certification avec une clé privée et un certificat auto-signé valable **2 ans** :

```bash
openssl genrsa -out cakey.pem 2048
```

Créer le certificat de l'AC :

```bash
openssl req -new -x509 -days 730 -key cakey.pem -out ca.crt
```

L'AC peut ensuite signer le certificat serveur :

```bash
openssl x509 -req \
  -in server_cert.pem \
  -out server.crt \
  -CA ca.crt \
  -CAkey cakey.pem \
  -CAcreateserial \
  -CAserial ca.srl
```

La structure obtenue est :

```text
        Root CA
          │
          │ signe
          ▼
   Server Certificate
          │
          ▼
     Server Public Key
```

> 📌 Dans ce TP, notre AC est une **AC racine auto-signée**. En production, une véritable Autorité de Certification effectue cette étape après avoir vérifié l'identité du demandeur.

---

# 🎯 Conclusion

Ce TP a permis d'explorer de façon pratique plusieurs mécanismes fondamentaux de la sécurité cryptographique.

### 🔑 Chiffrement symétrique

**RC4** et **DES** permettent d'assurer la confidentialité avec de bonnes performances, mais nécessitent le partage préalable d'une clé secrète.

### 🔐 Chiffrement asymétrique

**RSA** permet de résoudre le problème de distribution de clé grâce à une paire de clés publique/privée, au prix d'une plus grande complexité calculatoire.

### ✍️ Signature numérique

La signature numérique combine le **hachage** et la **cryptographie asymétrique** afin de garantir l'intégrité et l'authenticité des données.

### 📜 Certificats X.509

Les certificats X.509 et les Autorités de Certification permettent de construire une **infrastructure de confiance (PKI)** indispensable au fonctionnement sécurisé d'Internet, notamment pour :

* HTTPS
* VPN
* Signature de code
* Authentification

---

## 🛠️ Technologies utilisées

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge\&logo=linux\&logoColor=black)
![OpenSSL](https://img.shields.io/badge/OpenSSL-721412?style=for-the-badge\&logo=openssl\&logoColor=white)
![Cryptography](https://img.shields.io/badge/Cryptography-000000?style=for-the-badge)

---

> **OpenSSL** constitue un outil pédagogique et professionnel permettant de comprendre et de mettre en œuvre les principaux mécanismes cryptographiques utilisés dans les systèmes d'information modernes.
