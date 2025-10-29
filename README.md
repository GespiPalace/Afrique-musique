# Afrique Musique — Boutique (sans abonnement)

Ce pack contient une boutique HTML/CSS **sans back‑end** où les paiements se font **directement aux artistes** (OM / Wave / Moov / Carte).

## Fichiers
- `index.html` : boutique (albums/singles) + explications paiement direct.
- `album.html` : page détail album (boutons paiement + upload de reçu *placeholder*, à connecter à votre back‑end).
- `covers/*.svg` : jaquettes factices vectorielles.
- `audio/` : placez vos extraits (MP3).

## Déploiement rapide
- Ouvrez `index.html` localement pour tester.
- Hébergez sur GitHub Pages, Netlify ou Vercel (glisser‑déposer) pour être en ligne.

## À connecter (back‑end)
1. **Génération d'instructions** (USSD, QR, ID marchand) par artiste.
2. **Webhook/validation** : réception d’un reçu (upload) ou callback PSP → marquer la commande payée.
3. **Lien de téléchargement** : générer un lien unique et l’envoyer (email/SMS).

## Personnalisation
- Modifiez les cartes albums dans `index.html` (prix, liens).
- Dans `album.html`, remplissez le dictionnaire `albums{}` (ID marchands, textes).

Bon build !
