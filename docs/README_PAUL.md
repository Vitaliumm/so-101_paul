# Antisèche commandes SO-101 (Ubuntu)

Avant tout : `conda activate lerobot` puis `cd ~/Documents/so-101/lerobot`.

⚠️ Les ports (`/dev/ttyACM?`) et la caméra (`/dev/video?`) sont à vérifier à chaque session et à remplacer dans les commandes ci-dessous.

# vérifier le matériel

```bash
lsusb                      # doit lister les CH343 et la caméra
ls /dev/ttyACM*            # les deux bras
ls /dev/video*             # video0/video1 = webcam intégrée du ProBook, la caméra USB vient après
lerobot-find-port          # identifier quel port est quel bras
```

# tester le son
spd-say "épisode 0"

# tester retour live caméra
ffplay -an -f v4l2 -input_format mjpeg -video_size 640x480 /dev/video2

# cmd pour enregistrer des épisodes :
lerobot-record   --robot.type=so101_follower --robot.port=/dev/ttyACM1 --robot.id=orange_follower_arm   --robot.cameras="{front: {type: opencv, index_or_path: /dev/video2, backend: V4L2, fourcc: MJPG, width: 640, height: 480, fps: 30}}"   --teleop.type=so101_leader --teleop.port=/dev/ttyACM0 --teleop.id=orange_leader_arm   --display_data=true   --dataset.repo_id=PaulTannous/cube-10ep   --dataset.num_episodes=3   --dataset.single_task="Grab the black cube"   --dataset.episode_time_s=60   --dataset.reset_time_s=6   --dataset.push_to_hub=false

# api key wandb
site : https://forge.coreweave.com/
La clé n'est plus écrite ici (ne jamais mettre de clé dans le dépôt). La stocker avec `wandb login` ou dans un fichier hors du dépôt.

# cmd pour exécuter une policy entraînée
lerobot-rollout   --strategy.type=base   --robot.type=so101_follower --robot.port=/dev/ttyACM1 --robot.id=orange_follower_arm   --robot.cameras="{front: {type: opencv, index_or_path: /dev/video2, backend: V4L2, fourcc: MJPG, width: 640, height: 480, fps: 30}}"   --policy.path=PaulTannous/hf_act_recordpolicy0   --policy.device=cpu   --task="Grab the black cube"   --duration=60
