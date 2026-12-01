# Recommended distros

Require some form of atomic or immutable to be here

## How they were chosen?

- Per hardware
- Per use case
- Experience
- Tooling and stack involved
- Rapid modern technology integration
- Low overhead and increased efficiency
- Experience

## What influenced me to choose this list

Whenever I distrohopped, I always appended almost ALL changes to a post install script in case anything goes wrong.
This was for me to ensure OS reproducbility across installs and defend ricing/tweak progress from wiping away.

If there is an app you want to run on a 24/7 headless server
and they do not provide a headless/pure CLI variant or doesn't run without a desktop,
contact the developer to make a CLI variant or abandon it entirely.
Your server does not deserve to run a desktop environment just for that.
You will reduce component lifespan needlessly.
A server is a server and a desktop is a desktop.

## Desktop x86-64 only

[Bluefin Dakota](https://projectbluefin.io/dakota/)

- Modern tooling like systemd-boot, uutils
- Significantly reduced legacy bloat like dnf and rpm components
- Rolling release GNOME OS, though high stability
- Preset AI, Development, CLI integrations
- Smooth delta updates
- Homebrew ready

## Gaming Desktop/HTPC/Handheld x86-64 only

[Bazzite](https://bazzite.gg/)

- Best for dedicated serious competitive gaming PCs
- Seamless controllers and hardware support
- Suitable for gaming consoles or HTPCs
- Dedicated Gamescope and Big Picture Mode presence

## Servers

### [Bluefin Server](https://projectbluefin.io/server/)

- To be decided

### BuildStream based bootc image

- Ability to remove package management bloat
- Lower upstream complexity

## Installation media creation

### Ventoy

- For multi ISO setups, not requiring flash
- Even a phone can move a file to it and you can use it
- Good for a dedicated recovery USB
- Works by hacky workarounds, which can sometimes conflict with modern images or cause dracut errors
- Unstable at times, may not map layouts correctly as intended by the image creator
- Good for live only session type images, though some persistence options may work
- You can sha256sum individual images

### Direct flash tools or dd

- Work reliably most of the time
- Data verification is tool dependent
- Lets image makers use strict path mapping to the live loop files
- eg. Etcher, Fedora Media Writer, Impression and Rufus
- Rufus supports windows to go, if you want
