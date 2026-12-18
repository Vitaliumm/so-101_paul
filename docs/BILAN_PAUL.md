# Bilan SO-101 — où on en est

_Dernière mise à jour : 18 décembre 2026_

👉 **Prochaines étapes : [../TODO.md](../TODO.md)**

## Configuration (depuis le 18 déc. 2026 : PC Ubuntu natif)
- **HP ProBook 450 G5 sous Ubuntu** (plus de WSL ni de usbipd : les ports USB sont vus directement). Ancienne config : Windows + WSL2 (voir « Historique WSL » en bas).
- Dossiers :
  - `~/Documents/so-101/so-101_paul` : mes fichiers (ce dépôt)
  - `~/Documents/so-101/lerobot` : LeRobot, commit `d3793b7e` (23 oct.), installé en mode éditable → ne pas déplacer le dossier sans relancer `pip install -e`
  - `~/miniforge3` : conda (env `lerobot`, Python 3.12)
- Environnement : `conda activate lerobot`, dans le dossier `~/Documents/so-101/lerobot`.
- Installation : `pip install -e ".[core_scripts,feetech]"` + `conda install -c conda-forge evdev "ffmpeg>=7"`. (Avec cette version de LeRobot, `[feetech]` seul ne suffit plus : il manque `datasets`, `rerun`, `pynput`.)
- Ancienne version de LeRobot : `6adf5151` (pour revenir : `git checkout 6adf5151 && pip install -e ".[core_scripts,feetech]"`).
- Bras : follower `orange_follower_arm`, leader `orange_leader_arm` (puces USB CH343, moteurs Feetech, lib `rustypot`).
- Caméra : `USB2.0_CAM1` (V4L2, MJPG, 640x480, 30 fps), montée **au poignet du follower** (elle voit la pince). **Numéro `/dev/videoX` à revérifier sur ce PC** : `/dev/video0` et `/dev/video1` sont la webcam intégrée.
- Ports des bras sur ce PC : **à déterminer** (`lerobot-find-port`).
- Compte Hugging Face : `PaulTannous` (**pas encore connecté sur ce PC** : `hf auth login`).
- Calibrations (faites le 14 août) : copiées depuis `calibration/` de ce dépôt vers `~/.cache/huggingface/lerobot/calibration/`.
- GPU inutilisable (trop vieux pour le PyTorch actuel) → entraînement sur **Google Colab**, utilisation du modèle sur le CPU du PC.
- Commandes détaillées : [README_PAUL.md](README_PAUL.md)

## Ce qui est fait ✅
1. Montage + calibration des 2 bras
2. Téléopération leader → follower avec caméra et Rerun
3. Premier épisode test (20 oct.) : `PaulTannous/cube-test_20261020_225430`
4. **Dataset de 40 épisodes (25 oct.)** : envoyé sur le Hub en privé sous **`PaulTannous/cube-40ep`** (tag `v3.0`)
5. **Entraînement ACT terminé sur Google Colab (Chrome)** → modèle **`PaulTannous/hf_act_recordpolicy0`** (entrées : état des moteurs + caméra `front`)
6. **Migration vers le PC Ubuntu (18 déc.)** : LeRobot, conda, calibrations installés. Reste : session à rouvrir (groupe `dialout`), connexion HF, ports à retrouver (voir TODO).

## En cours 🔧 — tester la politique sur le robot
Commande (le leader n'est pas nécessaire) — **adapter le port et la caméra au nouveau PC** :
```bash
lerobot-rollout \
  --strategy.type=base \
  --robot.type=so101_follower --robot.port=/dev/ttyACM? --robot.id=orange_follower_arm \
  --robot.cameras="{front: {type: opencv, index_or_path: /dev/video?, backend: V4L2, fourcc: MJPG, width: 640, height: 480, fps: 30}}" \
  --policy.path=PaulTannous/hf_act_recordpolicy0 \
  --policy.device=cpu \
  --task="Grab the black cube" \
  --duration=60
```
- **Pas encore lancé jusqu'au bout avec le robot.** Au premier lancement : surveiller tout message de calibration (ne PAS appuyer sur Entrée).
- Ctrl+C pour arrêter (sans risque, rien n'est enregistré).

## Pièges rencontrés (à retenir)
### Robot
- **Les ports ttyACM changent** à chaque rebranchement. Toujours vérifier avec `lerobot-find-port`.
- Message **« Mismatch between calibration values… Press ENTER »** alors qu'on n'a rien recalibré : les ports leader/follower sont inversés. **Ne pas appuyer sur Entrée**, faire Ctrl+C et corriger les ports.
- « Permission denied » sur `/dev/ttyACM*` : pas dans le groupe `dialout` (ou session pas rouverte après l'ajout).

### Enregistrement
- **Le nom du dataset reçoit automatiquement la date** : `cube-test` → `cube-test_AAAAMMJJ_HHMMSS`.
- **Ne pas faire Ctrl+C pendant `lerobot-record`.** Touches (terminal actif) : `n` = fin de l'épisode / fin du reset, `r` = refaire l'épisode, `q` = arrêter proprement.
- Pour contrôler le rythme soi-même : `--dataset.episode_time_s=600 --dataset.reset_time_s=600` puis `n` pour avancer.

### Installation
- `pip install` qui échoue sur **`evdev`** : il faut le compiler → l'installer plutôt avec `conda install -c conda-forge evdev`.

### Outils
- **Flux caméra en direct** : `ffplay -an -f v4l2 -input_format mjpeg -video_size 640x480 /dev/videoX` (sans `-an`, ffplay bloque).
- **pytest plante (`No module named 'lark'`)** si ROS est chargé dans `~/.bashrc` : `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 pytest ...`.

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
- **Le PC et Colab doivent avoir la même version de LeRobot** (sinon le modèle ne se charge pas sur le PC). Aujourd'hui : `d3793b7e` des deux côtés.

## Checklist de démarrage d'une session
1. Brancher les 2 bras + l'alimentation du follower + la caméra.
2. `conda activate lerobot` → `cd ~/Documents/so-101/lerobot`
3. `ls /dev/ttyACM* /dev/video*` → `lerobot-find-port` (et vérifier la caméra avec `ffplay`).

## Historique WSL (ancien PC Windows, jusqu'au 25 oct. 2026)
- Ports USB passés à WSL avec **usbipd-win** (`usbipd list` → `usbipd attach --wsl --busid <BUSID>`, à refaire après `wsl --shutdown`).
- Ports à l'époque : leader = `ttyACM0`, follower = `ttyACM1`, caméra = `/dev/video0`.
- Le son de WSL mourait pendant l'enregistrement → script `spd-say` maison qui passait par la voix de Windows. **Pas repris sur Ubuntu.**
- Datasets locaux restés sur l'ancien PC (le seul utile, `cube-10ep_20261025_175240`, est sur le Hub en `PaulTannous/cube-40ep`).
