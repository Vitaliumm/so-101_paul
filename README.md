# so-101_paul

Mes fichiers perso pour le bras SO-101 avec [LeRobot](https://github.com/huggingface/lerobot).

## Contenu
- `TODO.md` : prochaines étapes (commencer par là)
- `docs/` : README_PAUL (antisèche commandes), BILAN_PAUL (journal / todo), contrats d'interface
- `policy_train_paul/` : notebook d'entraînement ACT (Colab)
- `calibration/` : calibration des bras `orange_follower_arm` / `orange_leader_arm`

## Sur Hugging Face (PaulTannous)
- Dataset : `PaulTannous/cube-40ep` (privé, 40 épisodes)
- Modèle : `PaulTannous/hf_act_recordpolicy0` (ACT)

## Installation sur une nouvelle machine (Ubuntu)
```bash
# Organisation : les deux dépôts côte à côte (un seul dossier à ouvrir dans VS Code)
#   ~/Documents/so-101/so-101_paul   <- ce dépôt
#   ~/Documents/so-101/lerobot       <- LeRobot (ne pas le mettre DANS so-101_paul)
mkdir -p ~/Documents/so-101 && cd ~/Documents/so-101

# 1. Ce dépôt
git clone git@github.com:Vitaliumm/so-101_paul.git

# 2. Calibration à l'endroit où LeRobot la cherche
mkdir -p ~/.cache/huggingface/lerobot
cp -r so-101_paul/calibration ~/.cache/huggingface/lerobot/

# 3. LeRobot, même version que celle utilisée avec Colab
git clone https://github.com/huggingface/lerobot.git
cd lerobot && git checkout d3793b7e
# installer miniforge (dans ~/miniforge3, emplacement par défaut) puis :
conda create -n lerobot python=3.12 -y && conda activate lerobot
conda install -y -c conda-forge evdev "ffmpeg>=7"   # evdev : clavier (pynput) ; ffmpeg : vidéos
pip install -e ".[core_scripts,feetech]"            # record/replay/rerun + moteurs Feetech
# install "editable" : ne pas déplacer le dossier lerobot sans relancer cette commande

# 4. Accès série aux bras (Ubuntu natif, plus besoin de usbipd)
sudo usermod -aG dialout $USER   # puis se déconnecter / reconnecter
lerobot-find-port                # les ports changent par rapport à WSL

# 5. Hugging Face
hf auth login
```
