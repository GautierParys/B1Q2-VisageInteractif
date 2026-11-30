# Visage interactif — Entity Unknown

Projet d'expérimentation interactive développé sous **p5.js** en 1ʳᵉ année de bachelier à l'**HEAJ** (Haute École Albert Jacquard).

---

## 📌 Contexte & Concept

Le dispositif fonctionne comme un **miroir interactif** : il exploite le flux vidéo de la webcam pour analyser les expressions du visage en temps réel via un modèle de tracking facial. L'entité à l'écran reproduit instantanément les mouvements du regard et de la bouche de l'utilisateur.

Baptisée **Entity Unknown**, cette création mêle fragments minéraux, textures organiques et touches picturales pour composer un masque hybride en constante mutation.

---

## 🎨 Direction artistique

- **Esthétique papercraft :** un rendu visuel brut et texturé, découpé façon collage.
- **Animation artisanale :** cadence d'images volontairement réduite (8–12 fps) pour accentuer l'aspect artisanal et stop-motion.
- **Déclinaisons :** plusieurs variations d'ambiances et de textures (eau, terre, textures picturales).

---

## 🖐️ Interactions & Fonctionnalités

- **Tracking facial (FaceMesh) :** 
  - Détection de l'orientation de l'iris et de la pupille.
  - Détection de l'ouverture et de la fermeture de la bouche.
- **Navigation par geste (HandPose) :**
  - Montrez votre main à la caméra.
  - Pincez le pouce et l'index, puis glissez la main vers la droite (swipe) pour faire défiler les différents masques.

---

## 🛠️ Technologies

- **[p5.js](https://p5js.org/)** — Rendu graphique, canevas et animations.
- **[ml5.js](https://ml5js.org/)** — Modèles de détection en temps réel (FaceMesh & HandPose).
- **HTML5 / CSS3** — Intégration et mise en page responsive.
