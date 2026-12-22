# Projet
Dépôt tommcol/Nin9_score, branche main. Le code observé au 22 décembre 2026 correspond à Nine Scores, compteur de parties physiques.
Architecture : worker.js embarque HTML, CSS, JavaScript et moteur NineRules exposé par /rules.js. Le Worker sert les ressources en GET/HEAD. Sauvegarde navigateur via localStorage. wrangler.jsonc configure le Worker nine-scores.
Le projet produit Cap Zéro vise aussi des jeux mobiles, bots, salons, profils et progression; leur implémentation n'est pas attestée dans ce dépôt. Ne pas assimiler le Worker nine-scores au Worker cap-zero sans vérification.
