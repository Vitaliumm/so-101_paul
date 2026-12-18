
# sur window 
usbipd list
usbipd bind --busid <BUSID>

# vérifieer sur wsl 

```bash
lsusb                      # doit lister les CH343 et la caméra
ls /dev/ttyACM*            # les deux bras, ex. /dev/ttyACM0 /dev/ttyACM1
ls /dev/video*             # la caméra, ex. /dev/video0
```

# tester le son 
spd-say "épisode 0" 

# teser retour live camera 
ffplay -an -f v4l2 -input_format mjpeg -video_size 640x480 /dev/video0

# la librairie spy_say a était modifier 
# pour reveni en arrière 
rm ~/miniforge3/envs/lerobot/bin/spd-say
hash -r
which spd-say            # affiche à nouveau /usr/bin/spd-say

# cmd pour enregistrer des épisodes : 
lerobot-record   --robot.type=so101_follower --robot.port=/dev/ttyACM1 --robot.id=orange_follower_arm   --robot.cameras="{front: {type: opencv, index_or_path: /dev/video0, backend: V4L2, fourcc: MJPG, width: 640, height: 480, fps: 30}}"   --teleop.type=so101_leader --teleop.port=/dev/ttyACM0 --teleop.id=orange_leader_arm   --display_data=true   --dataset.repo_id=PaulTannous/cube-10ep   --dataset.num_episodes=3   --dataset.single_task="Grab the black cube"   --dataset.episode_time_s=60   --dataset.reset_time_s=6   --dataset.push_to_hub=false

# api key 
web site : https://forge.coreweave.com/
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

# cmd pour executer une policy entrainer 
lerobot-rollout   --strategy.type=base   --robot.type=so101_follower --robot.port=/dev/ttyACM1 --robot.id=orange_follower_arm   --robot.cameras="{front: {type: opencv, index_or_path: /dev/video0, backend: V4L2, fourcc: MJPG, width: 640, height: 480, fps: 30}}"   --policy.path=PaulTannous/hf_act_recordpolicy0   --policy.device=cpu   --task="Grab the black cube"   --duration=60

