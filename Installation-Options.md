## Simple installation

For a simple installation/upgrade of TinyPilot, see the [instructions in the main README](https://github.com/mtlynch/tinypilot/blob/master/README.md#simple-installation).

## Advanced installation

To choose configuration options for the install, specify them in the `TINYPILOT_INSTALL_VARS` environment variable.

Possible variables are available in:

* [TinyPilot settings](https://github.com/mtlynch/ansible-role-tinypilot/blob/master/defaults/main.yml)
* [uStreamer settings](https://github.com/mtlynch/ansible-role-ustreamer/blob/master/defaults/main.yml)
* [nginx settings](https://github.com/geerlingguy/ansible-role-nginx/blob/master/defaults/main.yml)

### Example: custom resolution and release version

Here's an example that installs TinyPilot with a desired capture resolution of 1280x720 and chooses the 1.0.2 version of TinyPilot.

```bash
export TINYPILOT_INSTALL_VARS="ustreamer_resolution=1280x720 tinypilot_repo_branch=1.0.2"
curl \
  --silent \
  --show-error \
  https://raw.githubusercontent.com/mtlynch/tinypilot/master/quick-install | \
    bash - && \
  sudo reboot
```

### Example: CSI to HDMI capture chip

If you're using a [Toshiba TC358743-based HDMI capture chip](https://github.com/mtlynch/tinypilot/wiki/HDMI-Capture-Devices#toshiba-tc358743-capture-devices), the following installation options optimize performance with that chip:

```bash
# Clear any previous ustreamer builds
sudo rm -rf /opt/ustreamer
export TINYPILOT_INSTALL_VARS="ustreamer_encoder=omx ustreamer_format=uyvy ustreamer_workers=3 ustreamer_persistent=true ustreamer_use_dv_timings=true ustreamer_drop_same_frames=30"
curl \
  --silent \
  --show-error \
  https://raw.githubusercontent.com/mtlynch/tinypilot/master/quick-install | \
    bash - && \
  sudo reboot
```


### Making installation options permanent

These settings apply to only the current shell session. If you'd like to apply these installation options on every update, add them to your `.bashrc` file:

```bash
echo 'export TINYPILOT_INSTALL_VARS="ustreamer_resolution=1280x720 tinypilot_repo_branch=1.0.2"' >> ~/.bashrc
. ~/.bashrc
```

## Remote installation

If you have Ansible installed on your local machine, you can configure TinyPilot on a Raspberry Pi device using the [TinyPilot Ansible role](https://github.com/mtlynch/ansible-role-tinypilot). To configure TinyPilot remotely, run the following commands from your Ansible control node:

```bash
PI_HOSTNAME="raspberrypi" # Change to your pi's hostname
PI_SSH_USERNAME="pi"      # Change to your Pi username

# Install the TinyPilot Ansible role
ansible-galaxy install mtlynch.tinypilot

# Create a minimal Ansible playbook to configure your Pi
echo "- hosts: $PI_HOSTNAME
  roles:
    - role: mtlynch.tinypilot" > install.yml

ansible-playbook \
  --inventory "$PI_HOSTNAME", \
  --user "$PI_SSH_USERNAME" \
  --ask-pass \
  --become \
  --become-method sudo \
  install.yml

ansible \
  "$PI_HOSTNAME" \
  -m reboot \
  --inventory "$PI_HOSTNAME", \
  --user "$PI_SSH_USERNAME" \
  --ask-pass \
  --become \
  --become-method sudo
```

After running these commands, you should be able to access TinyPilot through a web browser at:

* [http://raspberrypi/](http://raspberrypi/)

## Developer installation

If you're interested in contributing to TinyPilot, follow these instructions to install the required developer packages in your development environment:

```bash
python3.7 -m venv venv
. venv/bin/activate
pip install --requirement requirements.txt
pip install --requirement dev_requirements.txt

npm install prettier@2.0.5
```

To run TinyPilot's build scripts, run:

```bash
./dev-scripts/build
```

To enable TinyPilot's Git hooks, run:

```bash
./hooks/enable_hooks
```

To run TinyPilot on a non-Pi machine, run:

```bash
PORT=8000 KEYBOARD_PATH=/dev/null MOUSE_PATH=/dev/null ./app/main.py
```
