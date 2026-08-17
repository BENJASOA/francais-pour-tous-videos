# Serveur vidéo gratuit — Français Pour Tous

Ce dossier est destiné au dépôt public `BENJASOA/francais-pour-tous-videos`. L’APK lit automatiquement `catalogue-videos.json` au démarrage, directement depuis le dépôt public. Aucun compte Google, Supabase ou abonnement serveur n’est requis.

## Publication initiale sans connexion Google

1. Connectez-vous à **GitHub** avec votre méthode habituelle, sans utiliser le bouton Google si vous ne le souhaitez pas.
2. Ouvrez `https://github.com/BENJASOA/francais-pour-tous-videos`.
3. Cliquez sur **Add file**, puis **Upload files**.
4. Téléversez `catalogue-videos.json`, `README.md` et le dossier `videos/` de ce pack.
5. Cliquez sur **Commit changes**.

> L’APK cherchera automatiquement le fichier à cette adresse : `https://raw.githubusercontent.com/BENJASOA/francais-pour-tous-videos/main/catalogue-videos.json`.

## Ajouter une vidéo plus tard

Copiez le fichier MP4 dans `videos/`, puis ajoutez une entrée dans `catalogue-videos.json`. Enregistrez le fichier : les utilisateurs verront la nouvelle vidéo au prochain démarrage avec Internet.

```json
{
  "id": "a1-bonjour-001",
  "title": "A1 · Dire bonjour et se présenter",
  "description": "Explication français–malagasy.",
  "level": "A1",
  "access": "free",
  "url": "videos/a1-bonjour-001.mp4",
  "sizeMb": 18
}
```

| Niveau | Valeur `access` | Règle dans l’APK |
|---|---|---|
| A1 | `free` | Lecture et téléchargement gratuits. |
| A2, B1, B2, C1, C2 | `vip` | Lecture et téléchargement après activation VIP de 30 jours. |

> Les fichiers placés dans un dépôt public sont accessibles par leur adresse directe. Le contrôle VIP est appliqué dans l’APK, mais un serveur public ne peut pas empêcher le partage d’un lien MP4 direct.

Gardez les MP4 sous **100 Mo par fichier** pour pouvoir les importer facilement dans GitHub. Préférez une compression 720p pour réduire le forfait Internet des apprenants.
