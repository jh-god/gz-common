# Gazebo Fortress 16-bit Heightmap Patch

## Overview

This fork is based on the `ignition-common4_4.8.1` tag and contains a
targeted workaround for Gazebo Fortress.

Gazebo Fortress can read 16-bit height data, but
`ImageHeightmap::MaxElevation()` calls `Image::MaxColor()`, which produces a
large number of `Image: Coordinates out of range` errors for a single-channel
16-bit PNG. This patch avoids that unsupported scan for `L_INT16` heightmaps
and returns the normalized maximum elevation (`1.0`) directly.

The patch is intended for heightmaps whose grayscale values use approximately
the full 16-bit range from `0` to `65535`. The heightmap's physical elevation
range is still configured by the Z component of the SDF `<size>` element.

## Compatibility

- Ubuntu 22.04
- ROS 2 Humble
- Gazebo Fortress
- Ignition Common 4.8.1
- Single-channel 16-bit grayscale PNG heightmaps

This is a narrowly scoped downstream workaround, not a general replacement
for all upstream 16-bit image handling.

## Clone

```bash
git clone --branch fortress-16bit-heightmap-fix \
  https://github.com/jh-god/gz-common.git
cd gz-common
```

## Build and install

Build from the root of this repository:

```bash
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=$HOME/opt/ignition-common4-16bit \
  -DBUILD_TESTING=OFF

cmake --build build -j4
cmake --install build
```

The custom library is installed under
`$HOME/opt/ignition-common4-16bit`; it does not overwrite the system copy.

## Run Gazebo with the patched library

In the same terminal that will launch Gazebo:

```bash
export LD_LIBRARY_PATH=$HOME/opt/ignition-common4-16bit/lib:$LD_LIBRARY_PATH

source /opt/ros/humble/setup.bash
source $HOME/ros2_ws/install/setup.bash

ros2 launch rough_terrain_sim rough_terrain.launch.py
```

The environment variable applies only to the current terminal session. A new
terminal uses the system Ignition Common library unless the variable is
exported again.

## Heightmap requirements

Check the input file:

```bash
file terrain_heightmap_1024_gray16.png
```

Expected format:

```text
PNG image data, 1024 x 1024, 16-bit grayscale, non-interlaced
```

Reference the same heightmap from both the collision and visual geometry:

```xml
<heightmap>
  <uri>model://rough_terrain/heightmaps/terrain_heightmap_1024_gray16.png</uri>
  <size>50 50 3.17</size>
  <pos>0 0 0</pos>
</heightmap>
```

For a 3.17 m elevation range, a 16-bit heightmap has a theoretical vertical
quantization interval of approximately `3.17 / 65535 = 0.0000484 m`.

## Disable the patch

Close the terminal and launch Gazebo from a new terminal without modifying
`LD_LIBRARY_PATH`. Alternatively, remove the custom path from
`LD_LIBRARY_PATH` before launching Gazebo.

The files under `$HOME/opt/ignition-common4-16bit` can remain installed
without affecting applications unless that path is selected through the
environment.

## Limitations

- The workaround applies only to `L_INT16` images.
- The image should use approximately the full `0` to `65535` grayscale range.
- RGB 16-bit images should be converted to single-channel 16-bit grayscale.
- Do not install this fork over the system libraries with `sudo make install`.
- Future upstream updates should be reviewed before rebasing this patch.

The related upstream general fix was introduced in
[gazebosim/gz-common#439](https://github.com/gazebosim/gz-common/pull/439)
for Gazebo Common 5.
