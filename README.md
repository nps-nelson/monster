# 👹🎄 Monster Christmas Run — Pro 3D Arcade Game

[![Deploy to GitHub Pages](https://github.com/nps-nelson/monster/actions/workflows/pages.yml/badge.svg)](https://github.com/nps-nelson.github.io/monster/)
*Propulsé par **Three.js**, **Tailwind CSS** et déployé sur **GitHub Pages**.*

---

## 🌟 Aperçu du Projet
**Monster Christmas Run** est un jeu vidéo de course sans fin (*endless runner*) 3D haut de gamme aux accents festifs et hivernaux. Incarnez un monstre personnalisable (Yéti, Krampus) ou un véhicule magique (Voiture, Traîneau, Vélo), dévalez une piste enneigée spacieuse à 3 voies, esquivez les obstacles géométriques, collectez des pièces et déclenchez des boîtes mystères !

Jouable directement en ligne sur mobile et PC : 👉 **[https://nps-nelson.github.io/monster/](https://nps-nelson.github.io/monster/)**

---

## 🕹️ Commandes & Gameplay
- **Mobile (Tactile Sans Inertie)** :
  - **Glissement latéral (Drag)** : Suivi tactile ultra-précis au millimètre. Relâcher le doigt arrête instantanément le personnage sans dérive ni inertie.
  - **Glissement vers le haut (`↑`)** : Sauter par-dessus les obstacles bas.
  - **Glissement vers le bas (`↓`)** : Se baisser / glisser sous les obstacles hauts.
- **PC (Clavier)** :
  - **Flèches Gauche / Droite** ou **Q / D** : Changer de voie (`-4.5`, `0`, `+4.5`).
  - **Flèche Haut** ou **Z** : Sauter.
  - **Flèche Bas** ou **S** : Glisser.

---

## 🏆 Fonctionnalités Clés & Économie
1. **Piste Équitable & Désencombrée** :
   - Route de 16 unités de large avec des bordures de neige reculées à `-10` et `+10`.
   - Génération de spawn garantissant toujours des couloirs libres pour slalomer sans blocage total.
2. **Caméra Cinématique Stable** :
   - Suivi fluide à décalage constant (`LERP`) maintenant le joueur toujours parfaitement au centre de l'écran avec une vue panoramique lointaine.
3. **Boutique & Garage (Shop)** :
   - Utilisez vos pièces (`🪙`) pour débloquer le **Père Noël**, le **Vélo de Neige** ou le **Traîneau Volant**.
4. **Boîte Mystère** :
   - Tous les 50 points, choisissez parmi 3 cadeaux magiques pour découvrir des gains surprises !
5. **Fluidité & Performance Pro** :
   - Zéro pop-up de crash bloquante : passage immédiat et fluide à l'écran de fin de partie.
   - Effet de *Screen Shake* et tempête de 900 flocons de neige 3D.

---

## 🛠️ Architecture Technique
- **Moteur 3D** : Three.js (`r128`) avec gestion de scènes, brouillard exponentiel, éclairage dynamique et ombres portées.
- **UI / Design** : Tailwind CSS avec effets de verre dépoli (*Glassmorphism*) et typographies Google Fonts (*Mountains of Christmas* & *Poppins*).
- **CI / CD** : Workflows GitHub Actions automatisés pour un déploiement continu instantané sur GitHub Pages.

---
*Développé avec passion pour des fêtes inoubliables 2026 ! 🎅🎁✨*
