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

Ce bloc fait trois choses :

1. il te demande le jeton une seule fois, en saisie masquée ;
2. il le vérifie lui-même auprès de l'API ;
3. il l'enregistre sans passer par le proxy de l'entreprise. La commande `set-token` passe par le proxy si les variables de proxy du Mac sont définies, et répond alors « invalide » même quand le jeton est bon.

```bash
echo "proxy defini dans ce terminal : $(env | grep -i -c -E '^(https?|all)_proxy=')"
read -rs "PRISME_TOKEN?Jeton (saisie masquee) : "; echo; export PRISME_TOKEN
echo "longueur du jeton : ${#PRISME_TOKEN}"
API="$API" NODE_EXTRA_CA_CERTS="$CA" node -e "fetch(process.env.API+'/v2/me',{headers:{Authorization:'Bearer '+process.env.PRISME_TOKEN}}).then(r=>console.log('JETON : HTTP',r.status)).catch(e=>console.log('JETON : ERREUR',(e.cause&&e.cause.code)||e.message))"
echo "Chemin du certificat a donner si on te le demande : $CA"
env -u HTTPS_PROXY -u https_proxy -u HTTP_PROXY -u http_proxy -u ALL_PROXY -u all_proxy NODE_EXTRA_CA_CERTS="$CA" node "$PLUGIN" set-token entreprise --api-url "$API/v2" --studio-url "$PLATEFORME" --config-dir "$CONF"
unset PRISME_TOKEN
```

Le jeton n'est demandé **qu'une fois**, au début. Si la commande pose d'autres questions :

- **adresse de l'API ou de la plateforme** : appuie sur Entrée si une valeur est proposée, sinon colle l'adresse affichée par le bloc 0 ;
- **NODE_EXTRA_CA_CERTS** : colle le chemin affiché juste avant. Il commence par `/Users/`. N'utilise pas `~`.

Pour lire le résultat :

| Ce qui s'affiche | Ce que ça veut dire |
|---|---|
| `JETON : HTTP 200` puis `Saved token for "entreprise"` | c'est fini |
| `JETON : HTTP 200`, mais `set-token` échoue quand même | ce n'est ni le jeton ni le proxy : note le message complet de `set-token` (il contient le code HTTP) et demande de l'aide |
| `JETON : HTTP 401` ou `403` | c'est vraiment le jeton : vérifie qu'il vient de **cette** plateforme (`PLATEFORME/settings/tokens`), qu'il n'a pas expiré, et que la longueur affichée n'est pas `0` ni une petite valeur. Un jeton fait en général plus de 100 caractères. |
| `longueur du jeton : 0` | le collage n'a pas marché : relance le bloc et colle avec `⌘ Cmd` + `V`, puis Entrée |

---

## Bloc 5 — Vérifier que la passerelle d'IA accepte Claude Code (facultatif)

Ce bloc sert seulement si tu veux faire tourner Claude Code avec le jeton de l'entreprise au lieu d'un compte Anthropic.

```bash
read -rs "T?Jeton (saisie masquee) : "; echo
curl -sS --noproxy "$H" -o /dev/null -w "RESULTAT : HTTP %{http_code}\n" "$API/v1/messages" -H "Authorization: Bearer $T" -H "anthropic-version: 2023-06-01" -H "content-type: application/json" -d '{"model":"claude-sonnet-4-5","max_tokens":20,"messages":[{"role":"user","content":"ping"}]}'
unset T
```

| `RESULTAT` | Ce que ça veut dire |
|---|---|
| `HTTP 200` | la passerelle accepte le format de Claude Code |
| `HTTP 400` | la passerelle répond, mais le nom du modèle est sans doute mauvais : demande la liste des modèles |
| `HTTP 401` ou `403` | le jeton est refusé à cette adresse |
| `HTTP 404` | la passerelle n'accepte pas le format d'Anthropic : Claude Code ne peut pas s'y brancher directement |

---

## Bloc 6 — Lancer Claude Code sur la passerelle (seulement si le bloc 5 a donné HTTP 200)

Claude Code ne demande pas de se connecter quand ces variables sont posées. Elles ne valent que pour ce terminal : il faudra recoller le bloc 0 puis ce bloc à chaque nouvelle fenêtre.

```bash
read -rs "ANTHROPIC_AUTH_TOKEN?Jeton (saisie masquee) : "; echo; export ANTHROPIC_AUTH_TOKEN
export ANTHROPIC_BASE_URL="$API"
export NO_PROXY="$H,${NO_PROXY:-}" no_proxy="$H,${no_proxy:-}"
export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
claude
```

Si le bloc 5 a donné `HTTP 400`, demande le nom exact du modèle, puis ajoute cette ligne avant `claude` (en remplaçant le nom) :
`export ANTHROPIC_MODEL="REMPLACER-nom-du-modele"`.

---

## Bloc 7 — Donner les outils Prisme.ai à Claude Code (quand Claude Code marche)

```bash
claude mcp add prisme-ai -s user -e PRISME_CONFIG_DIR="$CONF" -e NODE_EXTRA_CA_CERTS="$CA" -e NO_PROXY="$H" -e no_proxy="$H" -- "$(command -v node)" "$PLUGIN"
claude mcp list
```

`claude mcp list` doit afficher `prisme-ai` avec `Connected`.

Si l'extension VS Code est mise à jour et que `prisme-ai` ne se connecte plus, c'est que son dossier a changé. Recolle alors le bloc 0 et le bloc 1, puis lance `claude mcp remove prisme-ai -s user` avant de rejouer ce bloc.

---

## Raccourcis du clavier Mac (AZERTY)

| Caractère | Touches |
|---|---|
| `~` tilde | `⌥ Option` + `N`, puis espace |
| `\|` barre verticale | `⌥ Option` + `⇧ Maj` + `L` |
| `\` barre oblique inversée | `⌥ Option` + `⇧ Maj` + `:` |
| `{` `}` accolades | `⌥ Option` + `(` et `⌥ Option` + `)` |
| `[` `]` crochets | `⌥ Option` + `⇧ Maj` + `(` et `⌥ Option` + `⇧ Maj` + `)` |
