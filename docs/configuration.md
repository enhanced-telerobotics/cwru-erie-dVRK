# Configuration layout

[Back to quick start](../README.md). Run commands from the repository root
after sourcing your ROS 2 and dVRK workspace.

## Configuration layout

- `arm/`: arm configurations, MTM gravity compensation, and the local SUJ kinematic copy.
- `io/`: robot, gripper, and Si SUJ IO configurations and potentiometer lookup tables.
- `system/`: system configurations with explicit relative paths to arm and IO files.
- `tool/`: custom instrument index, instrument definitions, and Si arm kinematics for the custom tools.
- `cal/`: calibration source files.
- `sdi/`: SDI capture, stereo alignment, and HRSV/OpenXR video configurations.
- `sim/`: simulator runtime and video configurations.
- `launch/`: ROS 2 launch files run directly by path.

Si SUJ system configurations include `io/` in `settings.path` because dVRK
locates SUJ IO files by name. The hardware launch files set the working directory
to this repository; run direct `dvrk_system` commands from here as well.
Potentiometer lookup-table paths use the `io/` prefix because the IO loader
resolves them from the working directory.
The SUJ arm configurations continue to use the upstream `kinematic/suj-si.json`.

## Custom instruments

Each dedicated Si arm configuration uses `FIXED` detection to select a model
number assigned in software. Set the PSM's `arm_file` in the system
configuration to the path for the installed instrument.

| Instrument | Fixed selection | `arm_file` path | Insertion range |
| --- | --- | --- | --- |
| Non-geared Large Needle Driver with ForceN | `LND_FORCEN:420906` | `../arm/PSM-420906-ForceN.json` | 50–240 mm |
| Geared Cadiere Forceps with HEX10 | `CF_HEX10:420949` | `../arm/PSM-420949-HEX10.json` | 120–290 mm |
| Geared Long Tip Forceps 420048 with HEX10 | `LTF_HEX10:420948` | `../arm/PSM-420948-HEX10.json` | 120–290 mm |

The HEX10 definitions use the geared Large Needle Driver 420006 roll coupling
coefficient of `1.5333`. Cadiere Forceps 420049 uses the ForceN Large Needle
Driver's ±70° wrist pitch and yaw engagement targets. Long Tip Forceps 420048
uses the stock dVRK Long Tip Forceps targets of ±10°. The cannula depth threshold
for engagement is 50 mm for ForceN and 120 mm for HEX10.

The arm files use the PSM1 and PSM2 SUJ mounting pitch of `-0.78540` radians.
For PSM3, use `-0.26180` radians. Run from the repository root so dVRK can
resolve the instrument files listed in the [custom index](../tool/custom-tool-index.json).
