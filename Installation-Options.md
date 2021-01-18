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

### Example: TC358743 HDMI to CSI capture chip

If you're using a [Toshiba TC358743-based HDMI capture chip](https://github.com/mtlynch/tinypilot/wiki/HDMI-Capture-Devices#toshiba-tc358743-capture-devices), the following installation options optimize performance with that chip:

```bash
export TINYPILOT_INSTALL_VARS="ustreamer_capture_device=tc358743"
curl \
  --silent \
  --show-error \
  https://raw.githubusercontent.com/mtlynch/tinypilot/master/quick-install | \
    bash - && \
  sudo reboot
```

* Note: The ustreamer_capture_device variable is special in that it's "sticky." It persists across installations unless you perform another install explicitly changing it.

### Making installation options permanent

These settings apply to only the current shell session. If you'd like to apply these installation options on every update, add them to your `.bashrc` file:

```bash
echo 'export TINYPILOT_INSTALL_VARS="ustreamer_resolution=1280x720 tinypilot_repo_branch=1.0.2"' >> ~/.bashrc
. ~/.bashrc
```

## Developer installation

If you're interested in contributing to TinyPilot, follow these instructions to install the required developer packages in your development environment:

```bash
python3.7 -m venv venv && \
  . venv/bin/activate && \
  pip install --requirement requirements.txt && \
  pip install --requirement dev_requirements.txt && \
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
./dev-scripts/serve-dev
```

## Use proxy

This procedures shows how to install TinyPilot using proxy.

1. get `quick-install` script.

```bash
sudo su
export http_proxy=http://<proxy server address>:<proxy port>/
# if you use proxy which requires login:
# export http_proxy=http://<user id>:<password>@<proxy server address>:<proxy port>/
export https_proxy=${http_proxy}
wget --no-check-certificate https://raw.githubusercontent.com/mtlynch/tinypilot/master/quick-install
```

2. Edit `quick-install` and save as `quick-install-proxy`

```bash
sed -e 's/sudo apt-get/sudo -E apt-get/' quick-install > quick-install-proxy
sed -i -e 's/pip install/pip --trusted-host pypi.org --trusted-host files.pythonhosted.org install/' quick-install-proxy
sed -i -e 's/ansible-galaxy install --/ansible-galaxy install --ignore-cert --/' quick-install-proxy
```

3. run `quick-install-proxy`

```bash
export TINYPILOT_INSTALL_VARS="tinypilot_pip_args='--trusted-host pypi.org --trusted-host files.pythonhosted.org'"
git config --global ssl.Verify false
bash quick-install-proxy && git config --global ssl.Verify true && reboot
```