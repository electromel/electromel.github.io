# electromel.github.io

Site statique servant la cle publique attendue par la Tesla Fleet API.

Tesla la telecharge a l'enregistrement du compte partenaire, a un emplacement
impose :

```
https://electromel.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem
```

## Pourquoi `.nojekyll`

GitHub Pages passe le depot dans Jekyll, qui ignore les dossiers commencant par
un point. Sans le fichier `.nojekyll` a la racine, `.well-known/` n'est pas
publie et le chemin ci-dessus renvoie 404.

## Cle privee

Elle n'est pas dans ce depot : `C:\DEV\tesla-keys\private-key.pem`.
C'est elle qui signerait les commandes vehicule via `tesla-http-proxy`. La
perdre impose de regenerer la paire et de refaire l'enregistrement partenaire.

## Verification

```
curl -I https://electromel.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem
```

Doit repondre 200, sans redirection.
