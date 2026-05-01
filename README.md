# Galaxea R1 Lite — Fold Towels Demo Runbook

End-to-end steps for getting the [OpenGalaxea/GalaxeaVLA](https://github.com/OpenGalaxea/GalaxeaVLA) `fold_towels` demo running on a Galaxea R1 Lite robot, working from a separate GPU host.

The demo uses **two machines**:

| | Robot (R1 Lite, this guide assumes you SSH into it) | Host (separate GPU PC) |
|---|---|---|
| Role | Hardware drivers, ROS 2 topics | Policy inference inside Docker |
| Needs | `~/galaxea/install/...` startup tree | NVIDIA GPU, Docker, NVIDIA Container Toolkit |
| Network | `enp2s0` Ethernet to host | Wired link configured for `10.42.0.0/24` |

Two terminals minimum (one per machine). Do the phases in order.

---

## Phase 0 — Get the missing checkpoint info first

The official `fold_towels` guide lists the model URL as a placeholder (`TODO: Huggingface (xxx)`). Don't proceed until you have:

- [ ] The fold-towels checkpoint download URL (Hugging Face repo / direct link)
- [ ] The exact `<MODEL_DIR_NAME>` the `glx run` command expects
- [ ] Disk-size and license info — VLA checkpoints can easily be 30+ GB

Where to ask: open an issue on https://github.com/OpenGalaxea/GalaxeaVLA, or use Galaxea's support channel.

You can do Phase 1 (host environment setup) in parallel while waiting for this.

---

## Phase 1 — Host machine setup (the GPU PC)

Requirements: Linux (Ubuntu 22.04 recommended), NVIDIA GPU + recent driver, ~50 GB free disk.

### 1.1 Install Docker + NVIDIA Container Toolkit

```bash
# Docker
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
newgrp docker  # or log out and back in

# NVIDIA Container Toolkit (so --gpus all works)
distribution=$(. /etc/os-release; echo $ID$VERSION_ID)
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey \
  | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list \
  | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' \
  | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt update && sudo apt install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker

# Verify
docker run --rm --gpus all nvidia/cuda:12.2.0-base-ubuntu22.04 nvidia-smi
```

You should see your GPU listed.

### 1.2 Allow X11 from the container (optional, for any GUI)

```bash
xhost +local:docker
```

### 1.3 Pull the inference image

```bash
docker pull edp-image-registry-cn-beijing.cr.volces.com/infer-public/galaxea_infer
docker images | grep galaxea_infer
```

If the pull is slow/blocked, ask Galaxea for a mirror.

### 1.4 Start the container (one-time)

```bash
docker run -itd \
  --name galaxea \
  --network host \
  --gpus all \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix/X1:/tmp/.X11-unix/X11 \
  edp-image-registry-cn-beijing.cr.volces.com/infer-public/galaxea_infer:latest
```

Verify with `docker ps`.

### 1.5 Enter the container and download the model

```bash
docker exec -it galaxea bash

# Inside the container:
mkdir -p ~/.galaxea/models
cd ~/.galaxea/models

# If the URL from Phase 0 is a Hugging Face repo:
pip install -U huggingface_hub
huggingface-cli download <HF_REPO_ID> --local-dir ./<MODEL_DIR_NAME>

# Sanity check the layout
ls -la ~/.galaxea/models/<MODEL_DIR_NAME>
```

Keep this shell open — you'll come back to it in Phase 4.

---

## Phase 2 — Network: connect host ↔ robot

The robot expects to see the host on the `10.42.0.0/24` subnet over Ethernet.

1. Plug an Ethernet cable from the host's NIC into the robot's `enp2s0` port.
2. On the host, configure that NIC for the link:

   ```bash
   nmcli con add type ethernet ifname <host-eth-iface> con-name galaxea-link ip4 10.42.0.1/24
   nmcli con up galaxea-link
   ```

   Replace `<host-eth-iface>` with your wired interface (find it with `ip link`).

3. On the robot, confirm the link is up:

   ```bash
   ip addr show enp2s0   # should show state UP and a 10.42.0.X address
   ```

4. From the host, sanity-check connectivity:

   ```bash
   ping -c 3 10.42.0.<ROBOT_PORT>
   ssh r1lite@10.42.0.<ROBOT_PORT>
   ```

If you don't know `<ROBOT_PORT>`: on the robot, `ip -br addr show enp2s0` after plugging in tells you.

---

## Phase 3 — Robot: clean restart

If the robot already has tmux sessions running from a prior boot, kill them so you start known-good (this also picks up any local config edits, e.g. the head-camera YAML fix below).

On the robot (local terminal or via SSH from the host):

```bash
cd ~
tmux kill-server                # kills all HDAS_modules / mobiman / system / tools sessions
ros2 daemon stop
ros2 daemon start
cd ~/galaxea/install/startup_config/share/startup_config/script/
./robot_startup.sh boot ../sessions.d/ATCStandard/R1LITEBody.d/
```

Wait ~30 s for everything to come up, then verify:

```bash
tmux ls                                                                # HDAS_modules, mobiman, system, tools, …
ros2 topic hz /hdas/camera_head/left_raw/image_raw_color/compressed    # ~15 Hz
ros2 topic hz /hdas/feedback_arm_right                                 # ~200 Hz
ros2 topic hz /hdas/feedback_torso                                     # ~500 Hz
ros2 topic echo --once /hdas/bms                                       # battery readout
```

Optional but recommended — re-run the diagnostic and confirm cameras now pass:

```bash
ros2 run rds_ros rds_ros_node
# Press Enter twice through the CAN/HDAS prompts.
# At the state prompt, choose 3 (exit) to skip the arm-pose check.
```

You should no longer see "no msg or low frequency" for the head-camera compressed topics.

---

## Phase 4 — Launch the policy from the host

Back in the `docker exec -it galaxea bash` shell from step 1.5:

```bash
glx discovery 10.42.0.<ROBOT_PORT>     # one-click discovery
glx run <MODEL_DIR_NAME>               # starts server-client inference
```

If `glx` isn't on PATH inside the container, look under `/opt/galaxea` or `/workspace`, or ask Galaxea support — the image should set it up.

---

## Phase 5 — Position the robot for the demo

After calibration (zeroing) but before letting the policy drive, set the torso to the demo pose. **Make sure the area around the robot is clear** — the torso will move.

On the robot:

```bash
ros2 topic pub /motion_target/target_joint_state_torso sensor_msgs/msg/JointState "header:
  stamp: {sec: 0, nanosec: 0}
  frame_id: ''
name: ['']
position: [-0.82, 1.5, 0.5]
velocity: [0]
effort: [0]"
```

Then place the towel on the table per the scene photos in the official guide (`docs/assets/fold_towel_demo/desktop_setup.png`).

---

## Phase 6 — Pre-flight checks (do once before letting the policy drive)

Issues to watch for; resolve or at least be aware of them before any policy run.

1. **`RECEIVE_TIMEOUT` (error_code 16) on every joint** of `/hdas/feedback_status_arm_left` and `/hdas/feedback_status_arm_right`. Position data still publishes, but a VLA pushing fast joint commands is sensitive to this. After the clean restart in Phase 3, re-check:

   ```bash
   ros2 topic echo --once /hdas/feedback_status_arm_right
   ros2 topic echo --once /hdas/feedback_status_arm_left
   ```

   If timeouts persist, file with Galaxea before running the policy.

2. **Right-gripper packet drops** — HDAS log floods with `RIGHT_GRIPPER 超限，整包丢弃`. After restart:

   ```bash
   tmux capture-pane -t HDAS_modules:0 -p -S -200 | grep -c "RIGHT_GRIPPER 超限"
   ```

   If still high, the right gripper likely needs recalibration.

3. **E-stop within reach.** The policy moves both arms in coordinated motions.

---

## Appendix A — Diagnosing the `rds_ros_node` output

Running `ros2 run rds_ros rds_ros_node` produces a per-topic frequency check plus a per-state joint-range check. Common false alarms:

| Symptom | Meaning |
|---|---|
| `/hdas/camera_head/.../compressed 没有输出或频率过低` | The `camera_app` is publishing `CompressedImage` on the **non-suffixed** raw topic instead of `.../compressed`. Fix in Appendix B. |
| `feedback_arm_right 索引7超限：当前范围 [1.77767e+09, …]` | Diagnostic bug — the right arm only has 6 joints (indices 0–5). The "value" is the message header timestamp being read past the array end. Safe to ignore. |
| `feedback_arm_right 索引1/5超限` for joint angles like `-0.88` / `-1.12` | The arm is **physically not in the folded box state** that "option 1" expects. Either pick option 2 (upright) or skip with option 3. |

---

## Appendix B — Head-camera compressed-topic fix

The stock `camera_driver` config publishes `CompressedImage` on `/hdas/camera_head/left_raw/image_raw_color` (no `/compressed` suffix), so the diagnostic and downstream subscribers can't find them. Patch:

```bash
# On the robot
nano ~/galaxea/install/camera_driver/share/camera_driver/config/QQSJ_9037.yaml
```

Change:

```yaml
left_name:  /hdas/camera_head/left_raw/image_raw_color
right_name: /hdas/camera_head/right_raw/image_raw_color
```

to:

```yaml
left_name:  /hdas/camera_head/left_raw/image_raw_color/compressed
right_name: /hdas/camera_head/right_raw/image_raw_color/compressed
```

Then restart only the head-camera launch:

```bash
tmux send-keys -t HDAS_modules:1.0 C-c
sleep 2
tmux send-keys -t HDAS_modules:1.0 './start_r1lite_camera_head.sh' Enter
```

Verify:

```bash
ros2 topic hz /hdas/camera_head/left_raw/image_raw_color/compressed
ros2 topic hz /hdas/camera_head/right_raw/image_raw_color/compressed
```

Both should show ~15 Hz.

> **Heads-up:** this YAML lives under `install/`, so `colcon build camera_driver` will overwrite it. If you can locate the source copy in your `src/` tree, mirror the same change there.

---

## Suggested order if starting from zero

1. Phase 0 — open the GitHub issue / message Galaxea to get the checkpoint URL. **Blocks everything else.**
2. While waiting: Phase 1.1 – 1.4 on the host.
3. When the URL arrives: Phase 1.5.
4. Phase 2 (network).
5. Phase 3 (robot restart).
6. Phase 4 (launch policy).
7. Phases 5 + 6 right before pressing "go".
