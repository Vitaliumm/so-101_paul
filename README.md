# so-101_paul

Mes fichiers perso pour le bras SO-101 avec [LeRobot](https://github.com/huggingface/lerobot).

## Contenu
- `docs/` : README_PAUL (antisèche commandes), BILAN_PAUL (journal / todo), contrats d'interface
- `policy_train_paul/` : notebook d'entraînement ACT (Colab)
- `calibration/` : calibration des bras `orange_follower_arm` / `orange_leader_arm`

## Sur Hugging Face (PaulTannous)
- Dataset : `PaulTannous/cube-40ep` (privé, 40 épisodes)
- Modèle : `PaulTannous/hf_act_recordpolicy0` (ACT)

## Installation sur une nouvelle machine (Ubuntu)
```bash
# 1. Ce dépôt
git clone git@github.com:Vitaliumm/so-101_paul.git ~/so-101_paul

# 2. Calibration à l'endroit où LeRobot la cherche
mkdir -p ~/.cache/huggingface/lerobot
cp -r ~/so-101_paul/calibration ~/.cache/huggingface/lerobot/

# 3. LeRobot, même version que celle utilisée avec Colab
git clone https://github.com/huggingface/lerobot.git ~/lerobot
cd ~/lerobot && git checkout d3793b7e
# installer miniforge puis :
conda create -n lerobot python=3.12 -y && conda activate lerobot
pip install -e ".[feetech]"

# 4. Accès série aux bras (Ubuntu natif, plus besoin de usbipd)
sudo usermod -aG dialout $USER   # puis se déconnecter / reconnecter
lerobot-find-port                # les ports changent par rapport à WSL

# 5. Hugging Face
hf auth login
```
