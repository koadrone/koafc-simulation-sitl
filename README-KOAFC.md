# KOAFC Plane Simulation - SITL flight controller source (ArduPlane 4.7.3)

This branch holds the source of the simulated flight controller that ships with the KOAFC Plane Simulation, and nothing
else. The program is:

| Shipped program | Says on start | Branch / tag here | Upstream ArduPilot base | KOAFC changes |
|---|---|---|---|---|
| `ardupilot\build\sitl\bin\arduplane-4.7.3.exe` | ArduPlane V4.7.3 (53fb1e14) | `plane-4.7.3` / `koafc-sitl-plane-4.7.3` | `d9c5097c3d8333435712ffed86bca8ce00c4bb46` (tag Plane-4.7.3) | 3 files, +18 / -1 |

The short commit the program prints, 53fb1e14, is the commit it was built from in a checkout that keeps ArduPilot's
history (Plane-4.7.3 plus KOAFC's changes). This branch has the same files without that history, so its commits have
other ids; the ArduPilot files of `koafc-sitl-plane-4.7.3` are those of 53fb1e14, with the submodules added as plain
files.

This branch has these commits, in order:

1. The upstream ArduPilot tree at tag Plane-4.7.3. It includes the submodules the SITL build uses, as plain files; the
   commit message lists each submodule's commit. Not included, because the SITL build does not use them: ChibiOS,
   CrashDebug, gbenchmark, gsoap, gtest.
2. KOAFC's changes.
3. This file.

The rest of the KOAFC Plane Simulation (the simulator itself, its launcher, maps and assets) is not ArduPilot and is not
here.

## KOAFC's changes

The same three changes as in `koafc-sitl-4.6.3` and `koafc-sitl-4.7.1` (not limited to SITL in the code, but only the
SITL build is shipped):
- `libraries/AP_GPS/AP_GPS.cpp`: 230400 baud is tried first when detecting the GPS.
- `libraries/AP_NavEKF3/AP_NavEKF3_Control.cpp`: the gyro bias counts as learned after 2.5 s.
- `libraries/AP_NavEKF3/AP_NavEKF3_VehicleStatus.cpp`: no 10 s GPS stability wait before the EKF aligns, and the GPS
  quality checks (speed / vertical accuracy, innovations) are passed, so the simulated GPS is never called a glitch.

`git show koafc-sitl-plane-4.7.3~1` shows the exact changes.

## Building (Windows, Cygwin, as the shipped program was built)

The shipped program was built on Windows 10 under Cygwin 64-bit with ArduPilot's own waf.

1. Install Cygwin 64-bit and set it up for ArduPilot as ArduPilot's guide says
   (https://ardupilot.org/dev/docs/building-setup-windows-cygwin.html). In short, the packages are gcc-g++, make,
   git, python3, python3-devel, python3-pip, python3-future, python3-lxml, libxml2-devel and libxslt-devel, then
   `pip3 install empy==3.3.4 pexpect dronecan`.
2. In the Cygwin terminal:

   ```sh
   git clone <this repository> koafc-sitl && cd koafc-sitl
   git checkout koafc-sitl-plane-4.7.3
   python3.9 ./waf configure --board sitl --no-submodule-update
   python3.9 ./waf plane
   ```

3. The program is at `build/sitl/bin/arduplane.exe`. The KOAFC Plane Simulation ships it as `arduplane-4.7.3.exe`.
4. It needs Cygwin's runtime beside it, copied unmodified from Cygwin's `bin` folder: cygwin1.dll,
   cyggcc_s-seh-1.dll, cygstdc++-6.dll, cygiconv-2.dll and cygintl-8.dll.

The submodules are already in the tree as plain files, so the build must not try to update them:
`--no-submodule-update` says so, and neither `git submodule update` nor a network connection is needed.

## Licence

ArduPilot is free software under the GNU General Public License version 3 or later; see `COPYING.txt`. KOAFC's
changes are under the same licence. Copyright (c) ArduPilot Development Team and contributors; the changes, KOAFC.
