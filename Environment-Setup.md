## 1) Clone repo
* `git clone https://github.com/openai/coinrun.git`

* `cd coinrun`

## 2) Build image
* (On Apple Silicon Macs, add --platform linux/amd64)
`docker build -t coinrun .`

* Apple Silicon alternative:
` docker build --platform linux/amd64 -t coinrun .`

## 3) Smoke test the environment
* `docker run --rm coinrun python -m coinrun.random_agent`
* `docker run --platform linux/amd64 -it coinrun-image /bin/bash`


# Interacting with the game manually
## 0) Installing brew + XQuartz
a) Use these on your Mac host: install Homebrew (if needed): 
* `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

b) install XQuartz
* `brew install --cask xquartz`

c) launch it once
* `open -a XQuartz`

d) (Optional) verification:
* `mdfind "kMDItemCFBundleIdentifier == 'org.xquartz.X11'" `

If brew isn’t found after install, run what
## 1) On Mac host terminal (Darwin), enable XQuartz network X11 and restart
* `defaults write org.xquartz.X11 nolisten_tcp -bool false`
* `defaults write org.xquartz.X11 enable_iglx -bool true`
* `killall XQuartz 2>/dev/null || trueopen -a XQuartz`
## 2) On Mac host terminal, allow local X11 clients and verify listener
* `xhost +localhost`
* `xhost +127.0.0.1`
* `lsof -nP -iTCP:6000 -sTCP:LISTEN`
## 3) Inside Docker container, point GUI apps to host X server
* `export DISPLAY=host.docker.internal:0.0`
* `export QT_X11_NO_MITSHM=1`
* `export LIBGL_ALWAYS_INDIRECT=1`
* `python -m coinrun.interactive`


# Setup for rendering videos
1) Install Xvfb in the container, then run:
* `apt-get update && apt-get install -y xvfb xauth`
2) Add/Install packages 
* `apt-get update && apt-get install -y \
  xvfb \
  libgl1-mesa-glx \
  libgl1-mesa-dri \
  libglu1-mesa \
  mesa-utils`
3) Run rendering script
* `LIBGL_ALWAYS_SOFTWARE=1 xvfb-run -a -s "-screen 0 1024x768x24 +extension GLX +render -noreset" \
  python -m coinrun.enjoy --restore-id <YOUR-RUN-ID> --hres`