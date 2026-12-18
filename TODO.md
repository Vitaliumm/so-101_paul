# TODO — SO-101

_Dernière mise à jour : 18 décembre 2026_

Prochaines étapes, dans l'ordre. État du projet et pièges : [docs/BILAN_PAUL.md](docs/BILAN_PAUL.md).

## 1. Finir l'installation sur le PC Ubuntu
- [x] Dépôts côte à côte dans `~/Documents/so-101/` (`so-101_paul` + `lerobot` au commit `d3793b7e`)
- [x] Calibrations copiées dans `~/.cache/huggingface/lerobot/calibration/`
- [x] Miniforge (`~/miniforge3`) + env `lerobot` + `pip install -e ".[core_scripts,feetech]"` + `evdev` / `ffmpeg` (conda)
- [x] Ajout au groupe `dialout`
- [ ] **Se déconnecter / reconnecter** de la session Ubuntu (pour que `dialout` soit actif) → vérifier avec `groups`
- [ ] **Se connecter à Hugging Face** : `conda activate lerobot` puis `hf auth login` (compte `PaulTannous`) → `hf auth whoami`
- [ ] Commiter / pousser les docs mises à jour (README, TODO, BILAN, README_PAUL)

## 2. Premier branchement du matériel
- [ ] Brancher les 2 bras + l'alimentation du follower + la caméra
- [ ] Trouver les ports : `ls /dev/ttyACM* /dev/video*` puis `lerobot-find-port`
- [ ] Trouver la caméra USB : `/dev/video0` et `/dev/video1` = **webcam intégrée du ProBook**, la caméra du poignet sera probablement `/dev/video2`.
      Tester : `ffplay -an -f v4l2 -input_format mjpeg -video_size 640x480 /dev/video2`
- [ ] Noter les nouveaux ports / caméra dans [docs/BILAN_PAUL.md](docs/BILAN_PAUL.md) et les remplacer dans les commandes de [docs/README_PAUL.md](docs/README_PAUL.md)
- [ ] Tester le son : `spd-say "épisode 0"` (le vrai `spd-say` d'Ubuntu, plus de bricolage Windows)

## 3. Test de bout en bout
- [ ] Téléopération leader → follower (sans enregistrer). Si « Mismatch between calibration values… Press ENTER » : **ne pas appuyer sur Entrée**, Ctrl+C, ports inversés.

## 4. Reprendre le travail là où il s'était arrêté
- [ ] **Lancer `lerobot-rollout`** avec `PaulTannous/hf_act_recordpolicy0` (commande dans [docs/README_PAUL.md](docs/README_PAUL.md)) et observer : réussite ? saccades ? « Control loop is running slower » ?
- [ ] Selon le résultat : plus d'épisodes, positions du cube plus variées, meilleur éclairage, ou entraînement plus long
- [ ] Optionnel : visualiser le dataset (`lerobot-dataset-viz --repo-id PaulTannous/cube-40ep --episode-index 0`) et rejouer un épisode (`lerobot-replay`)

## Sécurité
- [ ] **Révoquer la clé API wandb** sur le site wandb : elle était écrite en clair dans `docs/README_PAUL.md` (retirée du fichier, mais elle reste dans l'historique git / sur GitHub). En générer une nouvelle si besoin, et ne la garder que hors du dépôt.
