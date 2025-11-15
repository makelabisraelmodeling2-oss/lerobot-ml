### Install Ubuntu VM
### Setup CDC-ACM support for SO-100 serial devices
```sh
sudo apt install linux-modules-extra-$(uname -r)
```

### Check that arm controllers are detected in `/dev`:
```sh
user@ubuntu-lerobot-vm:~$ ls -la /dev/*ACM*
crw-rw---- 1 root dialout 166, 0 Nov  8 18:30 /dev/ttyACM0
crw-rw---- 1 root dialout 166, 1 Nov  8 18:29 /dev/ttyACM1
```

### Install docker

Follow instructions:

https://docs.docker.com/engine/install/ubuntu/

https://docs.docker.com/engine/install/linux-postinstall/

### Clone LeRobot
```sh
git clone https://github.com/huggingface/lerobot
```

### Build docker image
```sh
cd lerobot
docker build -f docker/Dockerfile.user -t lerobot-user .
```

### Run docker as privileged + root for `/dev/ttyACM*` access
```sh
docker run --user root --privileged -it \
  -e DISPLAY=$DISPLAY \
  -v /dev:/dev \
  -v ./calibration:/home/user_lerobot/.cache/huggingface/lerobot/calibration \
  -v /home/user_lerobot/.cache/speech-dispatcher/speechd.sock \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  lerobot-user bash
```

(On first time running this command, follow the instructions and the calibration files will be generated and saved to the docker volume).

### Run calibration and teleop
Change device names as necessary:
```
python3 ./src/lerobot/scripts/lerobot_teleoperate.py \
  --teleop.type=so100_leader --teleop.port=/dev/blue_leader --teleop.id=blue_leader \
  --robot.type=so100_follower --robot.port=/dev/blue_follower --robot.id=blue_follower &

python3 ./src/lerobot/scripts/lerobot_teleoperate.py \
  --teleop.type=so100_leader --teleop.port=/dev/orange_leader --teleop.id=orange_leader \
  --robot.type=so100_follower --robot.port=/dev/orange_follower --robot.id=orange_follower &
```

### Stop teleop
```
kill $(pidof python3)
```

### Cameras!

```
python3 ./src/lerobot/scripts/lerobot_teleoperate.py \
  --teleop.type=so100_leader --teleop.port=/dev/blue_leader --teleop.id=blue_leader \
  --robot.type=so100_follower --robot.port=/dev/blue_follower --robot.id=blue_follower \
  --robot.cameras="{ front: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}}" \
  --display_data=true
```

### HuggingFace Login

export HUGGINGFACE_TOKEN=YOUR_HF_TOKEN
export HF_USER=$(hf auth whoami | head -n 1 | cut -d ' ' -f3)

### Record 2 episodes

python3 ./src/lerobot/scripts/lerobot_record.py \
    --robot.type=so100_follower \
    --robot.port=/dev/blue_follower \
    --robot.id=blue_follower \
    --robot.cameras="{ front: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}}" \
    --teleop.type=so100_leader \
    --teleop.port=/dev/blue_leader \
    --teleop.id=blue_leader \
    --display_data=true \
    --dataset.repo_id=${HF_USER}/record-test \
    --dataset.num_episodes=2 \
    --dataset.single_task="Grab the red duplo block"

