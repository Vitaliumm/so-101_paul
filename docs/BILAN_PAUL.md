# Bilan SO-101 — où on en est

_Dernière mise à jour : 25 octobre 2026_

## Configuration
- **Windows + WSL2 (Ubuntu 24.04)**. Les ports USB passent à WSL avec **usbipd-win** (installé, v5.3).
- Environnement : `conda activate lerobot`, dans le dossier `~/lerobot`.
- LeRobot local mis à jour le 25 oct. (commit `d3793b7e` du 23 oct.). Ancienne version : `6adf5151` (pour revenir : `git checkout 6adf5151 && pip install -e ".[feetech]"`).
- Bras : follower `orange_follower_arm`, leader `orange_leader_arm` (puces USB CH343, moteurs Feetech → `pip install -e ".[feetech]"`, installe `rustypot`).
- Caméra : `USB2.0_CAM1` → `/dev/video0` (V4L2, MJPG, 640x480, 30 fps). Montée **au poignet du follower** (elle voit la pince).
- Compte Hugging Face : `PaulTannous` (connecté sur le PC : `hf auth whoami`).
- Calibrations (faites le 14 août) : `~/.cache/huggingface/lerobot/calibration/`
- PC : i7-8550U, 7,7 Go de RAM, GPU GeForce 930MX 2 Go **inutilisable** (trop vieux pour le PyTorch actuel) → entraînement sur **Google Colab**, utilisation du modèle sur le CPU du PC.
- Commandes détaillées : [README_PAUL.md](README_PAUL.md)

## Ce qui est fait ✅
1. Montage + calibration des 2 bras
2. Téléopération leader → follower avec caméra et Rerun
3. Premier épisode test (20 oct.) : `PaulTannous/cube-test_20261020_225430`
4. **Dataset de 40 épisodes (25 oct.)** : local `cube-10ep_20261025_175240` (21 113 images), envoyé sur le Hub en privé sous **`PaulTannous/cube-40ep`** (tag `v3.0`)
5. **Entraînement ACT terminé sur Google Colab (Chrome)** → modèle **`PaulTannous/hf_act_recordpolicy0`** (entrées : état des moteurs + caméra `front`)
6. Voix pendant l'enregistrement : script `~/miniforge3/envs/lerobot/bin/spd-say` qui fait parler la voix de Windows (voir pièges)

## En cours 🔧 — tester la politique sur le robot
Commande (le leader n'est pas nécessaire) :
```bash
lerobot-rollout \
  --strategy.type=base \
  --robot.type=so101_follower --robot.port=/dev/ttyACM1 --robot.id=orange_follower_arm \
  --robot.cameras="{front: {type: opencv, index_or_path: /dev/video0, backend: V4L2, fourcc: MJPG, width: 640, height: 480, fps: 30}}" \
  --policy.path=PaulTannous/hf_act_recordpolicy0 \
  --policy.device=cpu \
  --task="Grab the black cube" \
  --duration=60
```
- Problèmes déjà réglés : `dtype, optimizer_fused not valid` (version locale trop vieille → `git pull`) puis `rustypot is required` (→ `pip install -e ".[feetech]"`, fait).
- **Pas encore lancé jusqu'au bout avec le robot.** Au premier lancement après la mise à jour : surveiller tout message de calibration (ne PAS appuyer sur Entrée).
- Ctrl+C pour arrêter (sans risque, rien n'est enregistré).

## Pièges rencontrés (à retenir)
### Robot / WSL
- **Les ports ttyACM changent** à chaque rebranchement (dernièrement : leader = `ttyACM0`, follower = `ttyACM1`). Toujours vérifier avec `lerobot-find-port`.
- Message **« Mismatch between calibration values… Press ENTER »** alors qu'on n'a rien recalibré : les ports leader/follower sont inversés. **Ne pas appuyer sur Entrée**, faire Ctrl+C et corriger les ports.
- La caméra dans **« Persisted »** (`usbipd list`) = partagée mais pas branchée/vue par Windows.
- Après `wsl --shutdown`, refaire les `usbipd attach`.

### Enregistrement
- **Le nom du dataset reçoit automatiquement la date** : `cube-test` → `cube-test_AAAAMMJJ_HHMMSS`.
- **Ne pas faire Ctrl+C pendant `lerobot-record`.** Touches (terminal actif) : `n` = fin de l'épisode / fin du reset, `r` = refaire l'épisode, `q` = arrêter proprement.
- Pour contrôler le rythme soi-même : `--dataset.episode_time_s=600 --dataset.reset_time_s=600` puis `n` pour avancer.
- **Son de WSL qui meurt pendant l'enregistrement** (caméra + Rerun) → `spd-say` muet. Contournement installé : `~/miniforge3/envs/lerobot/bin/spd-say` (voix de Windows via PowerShell). Pour annuler : supprimer ce fichier.

### Outils
- **Flux caméra en direct** : `ffplay -an -f v4l2 -input_format mjpeg -video_size 640x480 /dev/video0` (sans `-an`, ffplay bloque).
- **pytest plante (`No module named 'lark'`)** : ROS Jazzy est chargé dans `~/.bashrc`. Solution : `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 pytest ...`. Les tests de `tests/cameras` n'utilisent pas la vraie caméra.
- Avertissements sans gravité : `Software rasterizer detected` (Rerun sous WSL).

### Google Colab
- Travailler dans **Chrome** (l'extension VS Code marche mais `files.upload()` n'y fonctionne pas, et on ne peut pas passer un serveur de l'un à l'autre).
- `!` devant une commande seulement dans une **cellule** ; pas dans le terminal.
- Dossier de travail : `/content` (effacé en fin de session → modèle à pousser sur le Hub).
- Corrections à faire **à chaque nouveau serveur**, juste après l'installation de LeRobot :
  ```python
  !pip uninstall -y torchao
  !pip install -e "/content/lerobot[transformers-dep,diffusers-dep]"
  ```
- Tag du dataset sur le Hub : doit être la version du format (`v3.0`), pas le texte `_version_` du notebook.
- **Le PC et Colab doivent avoir la même version de LeRobot** (sinon le modèle ne se charge pas sur le PC). Faire `git pull` sur le PC avant/après un entraînement.

## Reste à faire 🔜
1. **Lancer `lerobot-rollout`** et observer le bras (réussite ? saccades ? message « Control loop is running slower » ?).
2. Selon le résultat : plus d'épisodes, positions du cube plus variées, meilleur éclairage, ou entraînement plus long.
3. Optionnel : visualiser le dataset (`lerobot-dataset-viz --repo-id PaulTannous/cube-40ep --episode-index 0`) et rejouer un épisode (`lerobot-replay`).
4. Ménage : supprimer les dossiers vides ou de test dans `~/.cache/huggingface/lerobot/PaulTannous/` (`record-test_202608*`, `cube-test_20261020_223031`, `cube-10ep_*` sauf `cube-10ep_20261025_175240`).

## Checklist de démarrage d'une session
1. Brancher les 2 bras + l'alimentation du follower + la caméra.
2. Windows (PowerShell admin) : `usbipd list` → `usbipd attach --wsl --busid <BUSID>` pour les 2 CH343 et la caméra.
3. WSL : `conda activate lerobot` → `cd ~/lerobot` → `ls /dev/ttyACM* /dev/video*` → `lerobot-find-port`.
