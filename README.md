# Confiance au travail Gen Z — Business Kit

Business complet pour solopreneur : la confiance des jeunes pros a chuté de 20 points en un an — formation + kit RH pour offrir « le retour ».

## 📁 Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | Page d'accueil immersive 3D (particules WebGL + parallaxe souris), 7 modules, 3 offres, formulaire de commande EmailJS |
| `formation-confiance-genz.md` | La formation complète niveau expert : 7 modules (leçon + exemple réel + exercice), checklist, prix |
| `kit-rh.md` | Le kit RH : atelier 90 min minute par minute, 20 questions d'entretien, checklist d'intégration 30 jours, template de plan d'action |
| `chatbot.js` + `chatbot-config.js` | Widget chatbot FAQ + capture de leads (branché EmailJS) |

## 💰 Offres (prix affichés sur la page)

- **Formation PDF — 27 €** : les 7 modules niveau expert
- **Kit RH complet — 79 €** : formation + atelier + questions + checklist + plan d'action
- **Pack entreprise — 197 €** : licence jusqu'à 25 managers, diffusion interne, fichiers modifiables, mises à jour 12 mois

## ⚙️ Déjà branché (zéro simulateur)

- **Commandes** : le formulaire (nom / email / offre) envoie réellement via EmailJS
  (`service_cy1ytdb`, `template_xpo58cv`, clé `8Pui4ZEqxW2jRVF7h`) avec `{site, name, email, question}`.
- **Chatbot** : FAQ préprogrammée (prix, cible, garantie, licence…) + capture de leads vers le même modèle EmailJS.
- **Garantie** : 14 jours, mentionnée sur la page et dans les FAQ.

## 🚀 Mise en ligne (GitHub Pages)

1. Créez un repo `confiance-genz` sur GitHub.
2. Poussez ces fichiers à la racine du repo.
3. Activez GitHub Pages (Settings → Pages → branch `main`).
4. Site live en ~1 min. Les scripts sont en chemins relatifs (aucun chemin racine-absolu : ça marche en local comme en live).

## ✏️ Personnalisation

- **Prix / textes des offres** : section `#offres` et `<select id="f-offre">` dans `index.html`.
- **Chatbot** : éditez `chatbot-config.js` (nom, welcome, quick, FAQs).
- **Contact** : remplacez `confiancegenz.contact@gmail.com` par votre vraie boîte mail (footer, README, FAQs).
- **Titre héro** : `#titre` dans `index.html`.

## ✅ Vérifications

- `grep -rni "simulation\|simulé\|placeholder\|démo uniquement" .` → 0 résultat
- Config chatbot valide : `node -e "global.window={};eval(require('fs').readFileSync('chatbot-config.js','utf8'));console.log(window.CHATBOT_CONFIG.faqs.length+' FAQs')"`
- Page live : WebGL OK (canvas `#bg` dimensionné), `emailjs` chargé, clic sur « Commander » → envoi réel.
