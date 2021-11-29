This page contains notes specific to building and running Ignition on macOS using the Metal render system.

## Install Ignition from source 

In this step we build a version of Ignition that uses the Metal graphics API rather than OpenGL.

### Patch the `osrf/homebrew-simulation/ogre2.2.rb` brew formula

For the Qt application in ignition-gui to render a 3D scene using Metal, the MinimalScene plugin must have direct access to the rendered GPU texture. This requires a change to the `Ogre::MetalTextureGPU` class in Ogre2 which has been merged into the `main` branch of ogre-next, but has not yet been back-ported to ogre2.2. This patch makes the changes available in the `osrf/homebrew-simulation` tap which is easier to use than manually building ogre-next from the github repo.

The patch is on this branch: https://github.com/srmainwaring/homebrew-simulation/tree/feature/ogre2.2-metal-texture-gpu and is applied using the following commands:

```bash
$ cd /usr/local/Homebrew/Library/Taps/osrf/homebrew-simulation
$ git remote add fork https://github.com/srmainwaring/homebrew-simulation
$ git fetch
$ git checkout fork/feature/ogre2.2-metal-texture-gpu
$ brew reinstall --build-from-source ogre2.2
```




