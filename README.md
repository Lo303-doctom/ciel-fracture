# CIEL FRACTURÉ — Lames du Vide (2D)

Jeu d'action-plateforme 2D (style "Hollow Knight-like") jouable dans le navigateur, sans installation, sans compte, 100 % hors-ligne (aucune dépendance).

## Jouer
Ouvrir **index.html** dans un navigateur — c'est tout. Pour jouer entre potes : envoyez le fichier `index.html` (WhatsApp, Discord, clé USB…), il fonctionne seul.

L'ancienne version 3D reste disponible : **3d.html**.

## Contrôles
- **Mobile** : joystick à gauche ; à droite : attaque, saut, dash, potion, compétences 1-2-3
- **PC** : ZQSD/WASD ou flèches · Espace/Z/W = saut (double saut + saut mural) · clic ou J = attaque · Maj = dash · 1/2/3 = compétences · E = potion · Échap = pause

## Le jeu
- 100 paliers plateforme procéduraux, 10 royaumes lumineux (palettes qui changent tous les 10 paliers)
- 6 classes : Chevalier, Épéiste, Archère, Sorcier, Voleur, Nécromancien — chaque classe a ses armes (6 par classe) et 3 compétences évolutives (rang 1-5)
- Boss unique à chaque palier : Golem, Hydre, Invocateur, Spectre, Titan… et le ROI DU CIEL FRACTURÉ (3 phases) au palier 100
- Skill exprès : double saut, saut mural, dash avec i-frames, pogo sur les ennemis et les pics, parades, hitstop et screen-shake
- Farm des paliers conquis (XP, éclats 💎), boutique (potions, charme de renaissance), points de stats et de compétences au Sanctuaire
- Difficulté brutale progressive : le skill compte autant que le farm
- Phrase secrète affichée à la victoire du palier 100 (preuve de fin)
- Sauvegarde locale automatique (localStorage du navigateur) — aucune connexion requise

## Déploiement
GitHub Pages via `.github/workflows/deploy.yml` (Source : GitHub Actions dans Settings > Pages).
