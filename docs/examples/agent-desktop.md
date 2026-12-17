# Run graphical applications with headless X11

You can run graphical Linux applications in a headless Slicer microVM using a virtual X11 display.

X11 applications connect to the virtual display to draw windows and receive keyboard and mouse input.

You can use a virtual display to:

* Test graphical applications and capture screenshots.
* Give an AI agent control of a graphical application that has no API.
* Automate recording a video demo of one or more applications.

This example shows how to run Firefox, give an AI agent control of the browser and record a session. You can optionally [connect over VNC](#connect-over-vnc-optional) to watch the agent work or take over using your own mouse and keyboard.

## Start a virtual display

Follow the [walkthrough](/getting-started/walkthrough) to start Slicer, then run the following commands from your computer.

Launch a new VM named `desktop`:

```bash
slicer vm add vm --name desktop --rm --wait
```

Xvfb (X virtual framebuffer) is an X11 display server that uses a framebuffer in memory instead of a physical display.

Install Xvfb along with `xauth` and a set of fonts.

```bash
slicer vm exec desktop -- \
  "sudo apt-get update && sudo apt-get install -y --no-install-recommends \
    xvfb xauth fonts-dejavu-core"
```

Create an authentication cookie for display `:99`.

```bash
slicer vm exec desktop -- \
  'touch ~/.Xauthority && chmod 600 ~/.Xauthority && xauth add :99 . "$(mcookie)"'
```

Use [`slicer vm bg exec`](/tasks/execute-commands#long-running-commands-bg-exec) to run Xvfb in the background with a 1280 × 720 display.

```bash
slicer vm bg exec desktop -- \
  Xvfb :99 -screen 0 1280x720x24 -nolisten tcp \
  -auth /home/ubuntu/.Xauthority
```

## Connect over VNC (optional)

VNC lets you view the virtual display and control applications with your mouse and keyboard. You can skip this step if you only need to capture screenshots or record a session.

Install `x11vnc` and set a VNC password. Accept the default location for the password file when prompted.

```bash
slicer vm exec desktop -- \
  "sudo DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends x11vnc"
slicer vm shell desktop --bootstrap 'exec x11vnc -storepasswd'
```

The shell closes once you've set the password. Start the VNC server and use [Slicer port forwarding](/tasks/expose-ports) to forward port `5900` in the VM to your computer. The `-shared` flag can be used to allow yourself and an agent to connect at the same time.

```bash
slicer vm bg exec desktop -- x11vnc -display :99 -localhost -rfbport 5900 \
  -rfbauth /home/ubuntu/.vnc/passwd -forever -shared

slicer vm forward desktop -L 127.0.0.1:15900:127.0.0.1:5900
```

Leave the port forward running and use a second terminal for the remaining commands.

Connect your VNC viewer to `127.0.0.1` on port `15900`. On a Mac, you can use Screen Sharing.

```bash
open vnc://127.0.0.1:15900
```

Enter your VNC password to connect. The display will be blank until you start a graphical application.

## Run a browser

Install Openbox, a lightweight window manager, and the dependencies for Firefox.

```bash
slicer vm exec desktop -- \
  "sudo apt-get install -y --no-install-recommends openbox curl xz-utils \
    libgtk-3-0 libasound2 libx11-xcb1 libdbus-glib-1-2"
```

Download [Firefox from Mozilla](https://support.mozilla.org/en-US/kb/install-firefox-linux) for the VM's architecture and extract it in the home directory.

```bash
slicer vm exec desktop -- '
  case "$(uname -m)" in
    x86_64) os=linux64 ;;
    aarch64) os=linux64-aarch64 ;;
    *) echo "Unsupported architecture" >&2; exit 1 ;;
  esac
  curl -fsSL "https://download.mozilla.org/?product=firefox-latest&os=$os&lang=en-US" \
    -o /tmp/firefox.tar.xz && tar -xJf /tmp/firefox.tar.xz -C "$HOME"'
```

Set `DISPLAY=:99` for both applications so they use the virtual display.

```bash
slicer vm bg exec desktop -- env DISPLAY=:99 openbox
slicer vm bg exec desktop -- env DISPLAY=:99 \
  /home/ubuntu/firefox/firefox https://docs.slicervm.com/
```

If Firefox shows a welcome screen on first launch, [connect over VNC](#connect-over-vnc-optional) to complete the setup.

## Computer use

Computer use lets an AI agent operate an application through its graphical interface. This is useful for testing a workflow as a user would or automating a task that the application's API doesn't support.

An AI agent with vision capabilities can interact with applications on the virtual display by taking screenshots and sending keyboard and mouse input.

Install ImageMagick to capture the display and `xdotool` to move the mouse, click and type.

```bash
slicer vm exec desktop -- \
  "sudo apt-get install -y --no-install-recommends imagemagick xdotool"
```

With the [Slicer agent skills](/getting-started/agent-computer#install-the-agent-skills), an agent can run commands inside the VM and retrieve screenshots to decide what to do next.

For example, the agent can capture the virtual display and copy the screenshot to the host.

```bash
slicer vm exec desktop -- "DISPLAY=:99 import -window root /tmp/browser.png"
slicer vm cp desktop:/tmp/browser.png ./browser.png
```

If the screenshot shows Firefox is in focus, the agent can send Ctrl+L to focus the address bar and capture the display again.

```bash
slicer vm exec desktop -- "DISPLAY=:99 xdotool key ctrl+l sleep 0.5"
slicer vm exec desktop -- "DISPLAY=:99 import -window root /tmp/browser.png"
slicer vm cp desktop:/tmp/browser.png ./browser.png
```

The agent can check that the URL is selected before typing a new address. It can repeat this process after each action until the task is complete.

An agent with a VNC client can also control the display directly without access to the Slicer CLI.

## Record a session

You can record the virtual display to create demo videos, review an agent's actions or investigate a failed browser test.

Use FFmpeg to capture ten seconds of the display and copy the recording to your computer.

```bash
slicer vm exec desktop -- "sudo apt-get install -y --no-install-recommends ffmpeg"

slicer vm exec desktop -- \
  "ffmpeg -y -f x11grab -video_size 1280x720 -framerate 25 -i :99.0 \
    -t 10 -c:v libx264 -pix_fmt yuv420p /tmp/demo.mp4"

slicer vm cp desktop:/tmp/demo.mp4 ./demo.mp4
```

## Clean up

When you're done, stop the port forward with `Control+C` if you started one, and run `slicer vm delete desktop` to stop the VM and discard its disk.
