# Prisme.ai MCP sur Mac : les commandes à copier

Installer le serveur MCP de [Prisme.ai](https://github.com/prismeai/prismeai-mcp) sur un Mac d'entreprise et y enregistrer son jeton.

Ce guide suppose que tu as déjà fait deux choses :

- ajouter le réglage `chat.plugins.marketplaces` dans VS Code ;
- installer l'extension Prisme.ai.

## Comment s'en servir

1. Ouvre **une seule** fenêtre de Terminal et garde-la ouverte jusqu'à la fin.
2. Colle le **bloc 0** après y avoir remplacé les deux adresses : ce sont les seules choses à remplacer.
3. Colle ensuite les blocs suivants **tels quels**, avec le bouton de copie en haut à droite de chaque bloc.

Si tu fermes le Terminal, recolle le bloc 0 avant de continuer.

> Le jeton ne se colle **jamais** dans ces blocs ni dans un chat d'IA. On le donne seulement quand une commande le demande, et la saisie est masquée.

---

## Bloc 0 — Tes valeurs (à remplacer)

Remplace `REMPLACER-adresse-api` et `REMPLACER-adresse-plateforme` par les adresses fournies, en gardant les guillemets. Que l'adresse de l'API finisse par `/v2` ou non, le bloc s'en occupe.

```bash
API="https://REMPLACER-adresse-api"
PLATEFORME="https://REMPLACER-adresse-plateforme"
API="${API%/}"; API="${API%/v2}"; PLATEFORME="${PLATEFORME%/}"
H="${API#https://}"; H="${H%%/*}"
CONF="$HOME/.prisme-ai-mcp"; CA="$CONF/ca.pem"
mkdir -p "$CONF"
echo "API        : $API/v2"
echo "PLATEFORME : $PLATEFORME"
echo "MACHINE    : $H"
```

Les trois lignes affichées doivent correspondre à tes adresses.

---

## Bloc 1 — Retrouver l'outil installé par VS Code

```bash
PLUGIN=$(find "$HOME/.vscode" "$HOME/Library/Application Support/Code" -path '*prisme*' -name index.js 2>/dev/null | grep /build/ | head -n 1)
echo "OUTIL : ${PLUGIN:-INTROUVABLE}"
node --version
```

- `OUTIL` doit afficher un chemin qui finit par `build/index.js`.
- `node --version` doit afficher `v18` ou plus.

---

## Bloc 2 — Le certificat de l'entreprise pour Node

Node ne lit pas le trousseau du Mac : on lui en fait une copie dans un fichier.

```bash
security find-certificate -a -p /Library/Keychains/System.keychain /System/Library/Keychains/SystemRootCertificates.keychain "$HOME/Library/Keychains/login.keychain-db" > "$CA"
echo "certificats copiés : $(grep -c 'BEGIN CERTIFICATE' "$CA")"
API="$API" NODE_EXTRA_CA_CERTS="$CA" node -e "fetch(process.env.API+'/v2/me').then(r=>console.log('RESULTAT : HTTP',r.status)).catch(e=>console.log('RESULTAT : ERREUR',(e.cause&&e.cause.code)||e.message))"
```

| `RESULTAT` | Que faire |
|---|---|
| `HTTP 401` ou `HTTP 403` | le certificat est bon (la requête est refusée parce qu'on n'a pas encore envoyé de jeton) : passe au **bloc 4** |
| `ERREUR UNABLE_TO_VERIFY_LEAF_SIGNATURE` ou `UNABLE_TO_GET_ISSUER_CERT_LOCALLY` | il manque le certificat intermédiaire : passe au **bloc 3** |
| autre `ERREUR` | note le message et demande de l'aide |

---

## Bloc 3 — Ajouter le certificat intermédiaire (seulement si le bloc 2 a dit ERREUR)

### 3.1 Voir qui a signé le certificat de l'API

```bash
openssl s_client -connect "$H:443" -servername "$H" </dev/null 2>/dev/null | openssl x509 -noout -issuer -text | grep -E "issuer=|CA Issuers"
```

Cette commande affiche :

- une ligne `issuer=` avec un `CN = ...` : c'est le nom de l'autorité ;
- parfois une ligne `CA Issuers - URI:http...` : c'est l'adresse où télécharger son certificat.

### 3.2 Option A : le prendre dans le trousseau, par son nom

Remplace `REMPLACER-nom-CN` par le texte qui suit `CN = ` dans le résultat du 3.1. Un morceau du nom suffit.

```bash
NOM="REMPLACER-nom-CN"
security find-certificate -a -c "$NOM" -p >> "$CA"
echo "certificats dans le fichier : $(grep -c 'BEGIN CERTIFICATE' "$CA")"
```

Le nombre doit avoir augmenté depuis le bloc 2. S'il est resté le même, c'est que le Mac n'a pas ce certificat : utilise l'option B.

### 3.3 Option B : le télécharger, par l'adresse « CA Issuers »

Remplace `REMPLACER-adresse-CA-Issuers` par l'adresse qui suit `URI:` dans le résultat du 3.1.

```bash
U="REMPLACER-adresse-CA-Issuers"
curl -sS "$U" -o "$CONF/inter.crt"
openssl x509 -inform DER -in "$CONF/inter.crt" -out "$CONF/inter.pem" 2>/dev/null || openssl x509 -in "$CONF/inter.crt" -out "$CONF/inter.pem"
cat "$CONF/inter.pem" >> "$CA"
echo "certificats dans le fichier : $(grep -c 'BEGIN CERTIFICATE' "$CA")"
```

### 3.4 Retester

```bash
API="$API" NODE_EXTRA_CA_CERTS="$CA" node -e "fetch(process.env.API+'/v2/me').then(r=>console.log('RESULTAT : HTTP',r.status)).catch(e=>console.log('RESULTAT : ERREUR',(e.cause&&e.cause.code)||e.message))"
```

Il faut `HTTP 401` ou `HTTP 403` avant de passer au bloc 4.

---

## Bloc 4 — Enregistrer le jeton

Avant ce bloc, crée un jeton sur la plateforme, à l'adresse `PLATEFORME/settings/tokens`, et copie-le.

```bash
echo "Chemin du certificat a donner si on te le demande : $CA"
NODE_EXTRA_CA_CERTS="$CA" node "$PLUGIN" set-token entreprise --api-url "$API/v2" --studio-url "$PLATEFORME" --config-dir "$CONF"
```

La commande pose des questions une par une :

- **jeton** : colle-le. Rien ne s'affiche quand tu le colles, c'est normal ;
- **adresse de l'API ou de la plateforme**, si elle les redemande : appuie sur Entrée si une valeur est proposée, sinon colle l'adresse affichée par le bloc 0 ;
- **NODE_EXTRA_CA_CERTS** : colle le chemin affiché sur la première ligne. Il commence par `/Users/`. N'utilise pas `~`.

À la fin, elle doit dire que le jeton est valide. Si elle dit qu'il est invalide alors que le bloc 2 ou le 3.4 répondait `HTTP 401` ou `403`, vérifie trois choses :

- le jeton a été créé sur **cette** plateforme, pas sur une autre ;
- il a été copié en entier, sans espace avant ni après ;
- il n'a pas déjà expiré.

---

## Bloc 5 — Vérifier que la passerelle d'IA accepte Claude Code (facultatif)

Ce bloc sert seulement si tu veux faire tourner Claude Code avec le jeton de l'entreprise au lieu d'un compte Anthropic.

```bash
read -rs "T?Jeton (saisie masquee) : "; echo
curl -sS -o /dev/null -w "RESULTAT : HTTP %{http_code}\n" "$API/v1/messages" -H "Authorization: Bearer $T" -H "anthropic-version: 2023-06-01" -H "content-type: application/json" -d '{"model":"claude-sonnet-4-5","max_tokens":20,"messages":[{"role":"user","content":"ping"}]}'
unset T
```

| `RESULTAT` | Ce que ça veut dire |
|---|---|
| `HTTP 200` | la passerelle accepte le format de Claude Code |
| `HTTP 400` | la passerelle répond, mais le nom du modèle est sans doute mauvais : demande la liste des modèles |
| `HTTP 401` ou `403` | le jeton est refusé à cette adresse |
| `HTTP 404` | la passerelle n'accepte pas le format d'Anthropic : Claude Code ne peut pas s'y brancher directement |

---

## Raccourcis du clavier Mac (AZERTY)

| Caractère | Touches |
|---|---|
| `~` tilde | `⌥ Option` + `N`, puis espace |
| `\|` barre verticale | `⌥ Option` + `⇧ Maj` + `L` |
| `\` barre oblique inversée | `⌥ Option` + `⇧ Maj` + `:` |
| `{` `}` accolades | `⌥ Option` + `(` et `⌥ Option` + `)` |
| `[` `]` crochets | `⌥ Option` + `⇧ Maj` + `(` et `⌥ Option` + `⇧ Maj` + `)` |
