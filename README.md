# Awesome Unitree SDK2, ROS 2 & Isaac Lab

<!-- JIFUBAO_TOP_DESK:START -->
> **Overseas New Unitree / Event Rental (EXW-DDP, custom quote · `400-160-6010`)**: [**Wholesale Quote**](https://www.lllrobots.com/en/wholesale-quote.html?utm_source=github&utm_medium=readme_top15&utm_campaign=awesome-unitree-sdk2-ros2) | [**Event Rental**](https://www.lllrobots.com/en/services/robot-rental.html?utm_source=github&utm_medium=readme_top15&utm_campaign=awesome-unitree-sdk2-ros2) *(H1-2/H2/H2-X for research & static display only; stage choreography uses G1/R1)*
> **48-Pt Inspected Used Unitree Export (`400-110-1606`)**: [**JiFuBao (`robotandpet.com`)**](https://robotandpet.com/guides/brand-unitree.html?utm_source=github&utm_medium=readme_top15&utm_campaign=awesome-unitree-sdk2-ros2) — live Shanghai bench-test video & battery health logs
> **Custom Enterprise Dev & Shanghai Tech Tour**: [**Showroom Nav / Box Carrying / Lab DAQ / B2 Patrol Dev**](https://www.lllrobots.com/studio.html?utm_source=github&utm_medium=readme_top15&utm_campaign=awesome-unitree-sdk2-ros2) | [**Book Shanghai Showroom / Overseas Tech Tour**](https://www.lllrobots.com/en/shanghai-showroom.html?utm_source=github&utm_medium=readme_top15&utm_campaign=awesome-unitree-sdk2-ros2)
<!-- JIFUBAO_TOP_DESK:END -->

This **Awesome Unitree** master index directly curates **19 verified official Unitree Robotics GitHub repositories**, **8 open-source fail-closed bring-up starter repositories**, **5 hardware comparison diagrams**, and **40 EN Guides plus software demos and procurement references** for `unitree_sdk2`, ROS 2 Humble/CycloneDDS, MuJoCo, and NVIDIA Isaac Lab in 2026. Maintained by **GUMA Robotics (Shanghai)**—builders of **Robots Studio**, **Motion Studio**, and **DAQ Center**—it supports global robotics laboratories and integrators evaluating Unitree G1 EDU, H2/H2-X, R1-7a, Z1, Dex3-1/Dex5-1, Go2 EDU, B2/B2-W, and As2 EDU with verified transport, firmware, and safety boundaries.

<!-- GUMA_OFFICIAL_STUDIO_BANNER:START -->
<div align="center">
  <a href="https://github.com/guma-robots/guma-unitree-devkit">
    <img src="https://www.lllrobots.com/assets/github-media/hero_banner_guma_unitree.png" alt="GUMA Unitree Toolkit — Real Unitree G1, H2-X, As2-W &amp; B2-Ex Open-Source Stack" width="100%">
  </a>
  <p>
    <strong>⭐ Upgrade to the All-in-One <a href="https://github.com/guma-robots/guma-unitree-devkit">GUMA Unitree Toolkit (<code>guma-unitree-devkit</code>)</a> — 8 Real-Robot Demo GIFs &amp; 1-Command CLI</strong><br>
    Unitree G1 Stage Choreography · G1-Boxing Battle · Autonomous Box Carrying · Quest 3 Whole-Body Teleop · 9-Layer Semantic SLAM · As2-W / B2-Ex Oilfield Patrol
  </p>
  <p>
    <a href="https://github.com/guma-robots/guma-unitree-devkit"><strong>⭐ Star guma-unitree-devkit</strong></a> ·
    <a href="https://github.com/guma-robots"><strong>GitHub Org (guma-robots)</strong></a> ·
    <a href="https://guma-robots.github.io/?utm_source=github&utm_medium=readme_banner_v2&utm_campaign=awesome-unitree-sdk2-ros2"><strong>Open-Source Hub</strong></a> ·
    <a href="https://www.lllrobots.com/studio-demo/?utm_source=github&utm_medium=readme_banner_v2&utm_campaign=awesome-unitree-sdk2-ros2"><strong>Zero-Login 3D Sandbox</strong></a>
  </p>
  <sub>Production consoles for genuine Unitree whole robots: <strong>Robots Studio</strong> &amp; <strong>Motion Studio</strong></sub>
</div>
<!-- GUMA_OFFICIAL_STUDIO_BANNER:END -->

<!-- R46_2026_VISUAL_HERO:START -->
<div align="center">
  <table>
    <tr>
      <td width="50%" align="center"><img src="https://www.lllrobots.com/assets/media/real_20261218_fleet_choreography_sync.webp" alt="Unitree multi-robot fleet sync showcase 2026"><br><sub><strong>2026 Real Hardware Field Clip</strong> · <a href="https://www.lllrobots.com/studio-demo/?utm_source=github&utm_medium=readme_r46&utm_campaign=awesome-unitree-sdk2-ros2">Robots Studio Sandbox</a></sub></td>
      <td width="50%" align="center"><img src="https://www.lllrobots.com/assets/media/real_20261218_coca_cola_baku_show.webp" alt="Unitree G1 international commercial exhibition 2026"><br><sub><strong>Live Fleet &amp; 48-Pt Used Check</strong> · <a href="https://robotandpet.com/en/guides/48-point-video-inspection.html?utm_source=github&utm_medium=readme_r46&utm_campaign=awesome-unitree-sdk2-ros2">JiFuBao 48-Pt Audit</a></sub></td>
    </tr>
  </table>
  <p><strong>30-Second Quickstart:</strong> <code>git clone https://github.com/guma-robots/guma-unitree-devkit.git && cd guma-unitree-devkit && python3 -m unittest discover -s tests</code></p>
  <p><a href="https://www.lllrobots.com/daq-demo/?utm_source=github&utm_medium=readme_r46&utm_campaign=awesome-unitree-sdk2-ros2"><strong>Open DAQ Center (No Login)</strong></a> · <a href="https://www.lllrobots.com/motion-demo/?utm_source=github&utm_medium=readme_r46&utm_campaign=awesome-unitree-sdk2-ros2"><strong>Motion Studio Demo</strong></a> · <a href="https://www.lllrobots.com/en/contact.html?utm_source=github&utm_medium=readme_r46&utm_campaign=awesome-unitree-sdk2-ros2"><strong>GUMA Fleet Quote</strong></a> · <a href="https://robotandpet.com/en/?utm_source=github&utm_medium=readme_r46&utm_campaign=awesome-unitree-sdk2-ros2"><strong>JiFuBao Used Catalog</strong></a></p>
</div>
<!-- R46_2026_VISUAL_HERO:END -->

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/Code_License-MIT-blue.svg)](LICENSE)
[![License: CC BY 4.0](https://img.shields.io/badge/Docs_License-CC_BY_4.0-lightgrey.svg)](LICENSE-DOCS.md)

<!-- WHATS_NEW_20261204:START -->
## What's New (2026-12-07 · 40 EN Guides)

- **Day-0 Wave-14 SuperMimic H2-X (25p9) Deploy Guide (`40` EN Guides) + `v1.2.1` Auditor**: **[Unitree H2-X SuperMimic & mjlab GenCoord Deploy Guide](https://www.lllrobots.com/en/insights/unitree-h2x-supermimic-mjlab-gencoord-deploy-guide.html?utm_source=github&utm_medium=gh_pages&utm_campaign=wave14_supermimic_h2x)** & **[`unitree-isaaclab3-sim2real-migrator v1.2.1`](https://github.com/guma-robots/unitree-sim2real-preflight-bench)** (`33/33` unit tests PASS) — code-verified against `unitree_rl_mjlab@supermimic` [`9cbbefdbbd`](https://github.com/unitreerobotics/unitree_rl_mjlab/commit/9cbbefdbbd) (`State_SuperMimic.cpp` ONNX `metadata_props`, recursive YAML duplicate-key catch on `FSM.SuperMimic_common` L120/L146, `direct_reference_joints` / `gain_override` / `ref_deviation`, plus legacy `e37cf27829` backward compatibility).

- **Wave-13 Industrial Quadruped Buyer Guide & 3 Narrated 40–44s 1080P Flagship Films**: **[Unitree As2 vs. B2 vs. Go2 Industrial Quadruped Buyer Guide](https://www.lllrobots.com/en/insights/unitree-as2-vs-b2-vs-go2-industrial-quadruped-buyer-guide.html?utm_source=github&utm_medium=gh_pages&utm_campaign=wave13_quadruped_buyer_guide)** alongside **[Motion Studio (6 Live 1080P Walkthroughs + 43s Narrated Deep Dive)](https://www.lllrobots.com/en/motion-studio.html?utm_source=github&utm_medium=gh_pages&utm_campaign=live_1080p_software_demos)** (simulation-screened MuJoCo Sim2Real v1.1 Motion Library, `57,321` choreography segments) and **[Robots Studio (4 Live 1080P Console Walkthroughs + Narrated Flagship Film)](https://www.lllrobots.com/en/studio.html?utm_source=github&utm_medium=gh_pages&utm_campaign=live_1080p_software_demos)**.

- **Day-0 Wave-12 Isaac Lab 3.0 & MCP Server Guide**: **[Unitree R1, H2 & As2 Isaac Lab 3.0 + MCP Server Guide](https://www.lllrobots.com/en/insights/unitree-r1-h2-as2-isaac-lab-3-0-mcp-server-guide.html?utm_source=github&utm_medium=gh_pages&utm_campaign=wave12_isaaclab3_mcp)** — code-verified `unitree_rl_lab` PR [`#156`](https://github.com/unitreerobotics/unitree_rl_lab/pull/156) (`746ccdfbd3`) ONNX + `deploy.yaml` contracts (`R1 24/31`, `H2 29/31`, `As2 12/12`) and `unitree_sim_isaaclab` Launcher + MCP Server ([`ed44f88ee4`](https://github.com/unitreerobotics/unitree_sim_isaaclab/commit/ed44f88ee4)).
<!-- WHATS_NEW_20261204:END -->

## Contents

- [1. Official Unitree Robotics Repositories](#1-official-unitree-robotics-repositories)

- [2. Open-Source Bring-Up & Fail-Closed Audit Starters (9-Repo Cluster)](#2-open-source-bring-up--fail-closed-audit-starters-9-repo-cluster)

- [3. Verified Hardware Comparison Matrices (5 Lightweight Diagrams)](#3-verified-hardware-comparison-matrices-5-lightweight-diagrams)

- [4. Deep Engineering Guides & 1-on-1 Onboarding by Robot Family](#4-deep-engineering-guides--1-on-1-onboarding-by-robot-family)

- [5. Honest Architecture & Safety Boundaries](#5-honest-architecture--safety-boundaries)

- [6. Contributing & Dual License](#6-contributing--dual-license)

## 1. Official Unitree Robotics Repositories

Every upstream repository link below is verified against `github.com/unitreerobotics`. Always confirm hardware trim eligibility (for example, EDU vs. closed consumer trims) before writing purchase orders or compiling low-level controllers.

### Core SDK2, ROS 2, Legacy ROS & SLAM

| Repository | Primary Role | Applicable Models | Verified Architecture & Safety Notes |
| --- | --- | --- | --- |
| [unitreerobotics/unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) | Official C++ DDS (`Eclipse CycloneDDS 0.10.2`) SDK for high-level & low-level control | G1 EDU, H1/H1-2, H2/H2-X, Go2 EDU, B2/B2-W, As2 EDU | Requires EDU/SDK2-unlocked trims for low-level joint control (`rt/lowcmd`). Consumer G1 AIR and Go2 AIR/PRO lack full low-level SDK2 access. |
| [unitreerobotics/unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python) | Official Python bindings for `unitree_sdk2` DDS topics and RPC clients | G1 EDU, H1/H1-2, H2/H2-X, Go2 EDU, B2, As2 EDU | Pin CycloneDDS `0.10.2` and Python 3.10–3.12 (`cyclonedds` Python 3.13 build issue `#29`); always wrap subscribers in `try / finally: sub.Close()` (GC segfault `#197`). |
| [unitreerobotics/unitree_ros2](https://github.com/unitreerobotics/unitree_ros2) | Official ROS 2 Humble/Foxy DDS bridge (`unitree_go`, `unitree_hg` IDLs) | G1 EDU, H1/H1-2, Go2 EDU, B2/B2-W, As2 EDU | Requires `RMW_IMPLEMENTATION=rmw_cyclonedds_cpp`, explicit wired NIC binding in `CYCLONEDDS_URI`, and `--net=host` inside Docker containers. |
| [unitreerobotics/unitree_ros](https://github.com/unitreerobotics/unitree_ros) | Legacy ROS 1 Gazebo simulation packages, URDF models, and meshes | Legacy Go1, Aliengo, A1, B1, Z1 workflows | Keep separated from ROS 2 Humble / `unitree_sdk2` CycloneDDS stacks on modern Ubuntu 22.04/24.04 workstations. |
| [unitreerobotics/unitree_slam](https://github.com/unitreerobotics/unitree_slam) | Official LiDAR SLAM mapping and navigation stack for quadrupeds | Go2 EDU (with LiDAR/Orin), B2, B2-W | Verify onboard Jetson Orin compute tier and LiDAR model (`4D LiDAR L2` / Hesai / Mid-360) before field mapping. |

### Sim-to-Real RL, MuJoCo & NVIDIA Isaac Lab Tools

| Repository | Primary Role | Applicable Models | Verified Architecture & Safety Notes |
| --- | --- | --- | --- |
| [unitreerobotics/unitree_rl_lab](https://github.com/unitreerobotics/unitree_rl_lab) | Official NVIDIA Isaac Lab RL training & C++ `deploy.yaml` / ONNX deployment pipeline | G1 EDU (23/29-DOF), H1-2, Go2 EDU | Audit `joint_ids_map`, `action_scale`, `stiffness/damping`, and ONNX tensor I/O shapes fail-closed before physical replay. |
| [unitreerobotics/unitree_rl_mjlab](https://github.com/unitreerobotics/unitree_rl_mjlab) | Official MuJoCo / `mjlab` reinforcement-learning sim-to-real workspace | G1 EDU, H2/H2-X, Go2 EDU | Preferred baseline for cross-checking policy stability on full-size H2/H2-X research humanoids before lab gantry testing. |
| [unitreerobotics/unitree_sim_isaaclab](https://github.com/unitreerobotics/unitree_sim_isaaclab) | NVIDIA Isaac Lab robot assets, USD scenes, and DDS bridge environments | G1 EDU + Dex3-1 / Dex5-1, H1-2, Go2 EDU | Validate exact Isaac Sim / Isaac Lab release parity and GPU VRAM budget before launching multi-env training. |
| [unitreerobotics/unitree_mujoco](https://github.com/unitreerobotics/unitree_mujoco) | Official MuJoCo simulator bridged natively to `unitree_sdk2` CycloneDDS | G1 EDU, H1/H1-2, Go2 EDU, B2 | Mandatory zero-hardware pre-flight stage to validate DDS topics, emergency stop logic, and joint limits before touching real motors. |
| [unitreerobotics/unitree_rl_gym](https://github.com/unitreerobotics/unitree_rl_gym) | Classic Isaac Gym locomotion RL baseline and MuJoCo sim2sim scripts | G1 EDU, H1, Go2 EDU | Useful lightweight locomotion reference; new projects targeting modern GPUs generally standardize on `unitree_rl_lab` or `unitree_rl_mjlab`. |

### Robotic Arms, Dexterous Hands, Calibration, Teleoperation & Skills

| Repository | Primary Role | Applicable Models | Verified Architecture & Safety Notes |
| --- | --- | --- | --- |
| [unitreerobotics/r1-7a_sdk](https://github.com/unitreerobotics/r1-7a_sdk) | Standalone C++ serial SDK for the 7-DOF Unitree R1-7a robotic arm | Unitree R1-7a (7-DOF arm) | **Architecture split**: uses Ubuntu 20.04+ C++ serial transport (`/dev/ttyUSB*`), NOT humanoid `unitree_sdk2` CycloneDDS. ROS 2 Humble is a project-scoped adapter layer. |
| [unitreerobotics/unitree_robotskills](https://github.com/unitreerobotics/unitree_robotskills) | Official modular robot skills framework and task demonstrations | G1 EDU, R1-7a, manipulation stacks | **2026-12-01 update**: refactored into the modular `skills/` directory layout and added the `r17a_bathroom_tidy` Unitree R1-7a manipulation demo. |
| [unitreerobotics/uni_calib](https://github.com/unitreerobotics/uni_calib) | `UniCalib v0.2.1` hand-eye and multi-sensor calibration toolkit | `R1-A7-D` (live list), R1-7a (custom dataset mode) | Official `UniCalib v0.2.1` live hand-eye list names `R1-A7-D`; standalone Unitree R1-7a uses custom dataset mode with synchronized poses, images, and intrinsics. |
| [unitreerobotics/teleimager](https://github.com/unitreerobotics/teleimager) | `teleimager v2.1.2` low-latency multi-camera streaming & timestamp sync | G1 EDU, R1-7a, dual-arm teleop & calibration rigs | Keep camera-to-joint timestamp skew `<= 20 ms` and disable autofocus before capturing calibration or imitation datasets. |
| [unitreerobotics/xr_teleoperate](https://github.com/unitreerobotics/xr_teleoperate) | XR / VR headset teleoperation stack for whole-body & dual-arm manipulation | G1 EDU + Dex3-1 / Dex5-1, H1-2 | Verify wrist payload budget and inverse-kinematics workspace limits prior to high-speed teleoperation sessions. |
| [unitreerobotics/unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot) | Official Unitree integration with Hugging Face LeRobot datasets and policies | G1 EDU, R1-7a, Dex3-1, Dex5-1 | Confirm exact URDF SHA256 and camera intrinsics match between data collection and policy rollout. |
| [unitreerobotics/unitree_il_lerobot](https://github.com/unitreerobotics/unitree_il_lerobot) | Imitation-learning training and evaluation workflows built on LeRobot | G1 EDU + Dex3-1 / Dex5-1, R1-7a | Treat autonomous dual-arm manipulation policies as scoped R&D/PoC workflows requiring human safety supervision. |
| [unitreerobotics/z1_sdk](https://github.com/unitreerobotics/z1_sdk) | Official C++ / Python high-level SDK for the 6-DOF Unitree Z1 arm | Unitree Z1 / Z1 Pro (6-DOF arm) | Pairs directly with `z1_controller` over local UDP; distinct protocol from both `unitree_sdk2` and `r1-7a_sdk`. |
| [unitreerobotics/z1_controller](https://github.com/unitreerobotics/z1_controller) | Official real-time low-level controller daemon for Unitree Z1 | Unitree Z1 / Z1 Pro (6-DOF arm) | Must be started and homed cleanly on the host connected to the Z1 arm before attaching `z1_sdk` clients. |

## 2. Open-Source Bring-Up & Fail-Closed Audit Starters (9-Repo Cluster)

To bridge the gap between upstream Unitree repositories and safe first-day hardware bring-up, **GUMA Robotics** maintains 8 focused, MIT + CC BY 4.0 starter repositories alongside this master index:

| Starter Repository | Target Hardware | Key Engineering Deliverables | Link |
| --- | --- | --- | --- |
| **unitree-dev-onboarding-notes** | G1 EDU, H2/H2-X, R1-7a, Dex5-1, Go2 EDU, As2 EDU | 5-trim G1 buying guide, cross-model ROS 2 & CycloneDDS matrix, sim-to-real safety gates, and JetPack 6 / UniPwn hardening notes | [guma-robots/unitree-dev-onboarding-notes](https://guma-robots.github.io/) |
| **unitree-g1-ros2-isaaclab-quickstart** | Unitree G1 EDU (23/29-DOF) | Host-networked Ubuntu 24.04 -> ROS 2 Humble Docker bring-up shell, fail-closed ONNX + `deploy.yaml` auditor (+ 6 unit tests), and Isaac Lab troubleshooting | [guma-robots/unitree-g1-ros2-isaaclab-quickstart](https://github.com/guma-robots/guma-unitree-devkit) |
| **unitree-go2-edu-ros2-starter** | Unitree Go2 EDU (U1–U4), Go2-W, B2, As2 EDU | Read-only ROS 2 Humble topic bring-up scripts, `.Close()` Python probe, CycloneDDS NIC XML, and Go2 AIR/PRO vs. EDU procurement matrix | [guma-robots/unitree-go2-edu-ros2-starter](https://github.com/guma-robots/unitree-cyclonedds-doctor) |
| **unitree-r1-7a-hand-eye-calibration** | Unitree R1-7a, Z1, Dex3-1 / Dex5-1 | Fail-closed hand-eye calibration auditor (+ 8 unit tests), strict `set -euo pipefail` serial/URDF check, `PENDING` bench template, and `UniCalib v0.2.1` workflow | [guma-robots/unitree-r1-7a-hand-eye-calibration](https://github.com/guma-robots/guma-unitree-devkit) |
| **unitree-isaaclab3-sim2real-migrator (`v1.2.1`)** | Unitree G1 EDU, R1, H2/H2-X (25p9), As2 EDU | Zero-dep SuperMimic H2-X (`9cbbefdbbd` `State_SuperMimic` duplicate-key/ONNX `metadata_props` + legacy `e37cf27829`) & Isaac Lab 3.0 (PR `#156`/`#155`/`#152`) auditors (`33/33` unit tests PASS) | [guma-robots/unitree-isaaclab3-sim2real-migrator](https://github.com/guma-robots/unitree-sim2real-preflight-bench) |
| **unitree-sdk2-dds-doctor** | Unitree G1 EDU, Go2 EDU, B2, As2 EDU | Read-only `sport_lease`/FSM 802 doctor, `500ms` CycloneDDS XML generator (`#190`), `SafeChannelGuard` `.Close()` wrapper (`#197`), and Ubuntu 24.04 ROS 2 Jazzy validator (+ 10 unit tests) | [guma-robots/unitree-sdk2-dds-doctor](https://github.com/guma-robots/unitree-cyclonedds-doctor) |
| **unitree-xr-teleop-dataset-auditor** | Unitree G1 EDU, R1, H2 (Complete Humanoids) | Read-only offline `xr_teleoperate`/`televuer` episode JSON auditor checking `--motion` lower-body/R3 fields (`#342`), hand snapshots (`#18/#19`), timestamps (`#339`), and camera skew (+ 10 unit tests) | [guma-robots/unitree-xr-teleop-dataset-auditor](https://github.com/guma-robots/humanoid-daq-audit) |
| **unitree-urdf-mjcf-drift-auditor** | Unitree G1 / G1 EDU, H2 / H2-X, R1 (Complete Humanoids) | Read-only offline URDF-vs-MJCF & `deploy.yaml` drift auditor catching wrist/ankle limits (`#136`), `mid360_joint` (`#341`), mass drift (`#134`) & waist scale (`#32/#68`, + 10 unit tests) | [guma-robots/unitree-urdf-mjcf-drift-auditor](https://github.com/guma-robots/unitree-sim2real-preflight-bench) |

## 3. Verified Hardware Comparison Matrices (Text Summary)

| Platform Family | Key Trims | Secondary-Dev SDK & DDS Boundary | Companion Docs |
| --- | --- | --- | --- |
| **Unitree G1 / G1+ / G1 EDU** | Standard vs. EDU (`23/29–43 DoF`) | Low-level `rt/lowcmd` & CycloneDDS `0.10.2` require EDU-class trim | [G1 EDU Setup](https://guma-robots.github.io/docs/g1-edu-sdk2-dds-timeout/) |
| **Unitree R1 / R1-7a / Arms** | R1 AIR / Basic / EDU / R1-A7 | Bimanual `r1-7a_sdk` / `UniCalib v0.2.1` hand-eye calibration | [R1 / BMS Freight](https://guma-robots.github.io/docs/unitree-r1-g1-bms-un38-3-air-freight/) |
| **Unitree Dex3-1 / Dex5-1** | 3-finger / 5-finger dexterous hands | LeRobot / `xr_teleoperate` synchronized state + camera streams | [50 Hz Teleop DAQ](https://guma-robots.github.io/docs/unitree-g1-go2-whole-body-teleop-50hz-daq-lerobot/) |
| **Unitree Quadrupeds (Go2 / As2 / B2)** | Go2 AIR/PRO vs. Go2 EDU, As2 EDU, B2/B2-W | Wired NIC `192.168.123.x` + `500ms` DDS lease; avoid Wi-Fi AP split routing | [Go2 Wi-Fi vs. RJ45](https://guma-robots.github.io/docs/go2-wifi-ap-vs-ethernet-sdk2/) |

## 4. Deep Engineering Guides & 1-on-1 Onboarding by Robot Family

### Core Overseas Product, Solution & 1-on-1 Onboarding Pages

| Focus Area | Official English Reference Page | Best Used For |
| --- | --- | --- |
| **Unitree G1 EDU Hardware & Export** | [Unitree G1 EDU Official Product Page](https://www.lllrobots.com/en/products/g1-edu.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2) | Comparing 23-DOF vs. 29-DOF G1 EDU tiers, Orin compute, and Dex3-1 / Dex5-1 options |
| **G1 EDU 1-on-1 ROS 2 & SDK2 Onboarding** | [Unitree G1 EDU ROS 2 & SDK2 Onboarding Service](https://www.lllrobots.com/en/services/unitree-g1-edu-ros2-sdk2-onboarding.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2) | Remote engineering bring-up, CycloneDDS setup, and Isaac Lab sim-to-real coaching |
| **Unitree Go2 EDU (U1–U4) Hardware** | [Unitree Go2 EDU Official Product Page](https://www.lllrobots.com/en/products/go2-edu.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2) | Verifying U1–U4 Jetson Orin, 4D LiDAR L2, and EDU SDK2 eligibility before ordering |
| **Unitree G1+ Upgraded Humanoid** | [Unitree G1+ Official Product Page](https://www.lllrobots.com/en/products/g1-plus.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2) | Comparing G1+ head/structural upgrades, external power options, and G1+ EDU SDK2 tiers |
| **Unitree As2 Industrial Quadruped** | [Unitree As2 Official Product Page](https://www.lllrobots.com/en/as2.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2) | Reviewing As2 AIR/PRO/X/EDU (`95 N·m`, `IP54`) specs and `LowCmd` / Isaac Lab 3.0 readiness |
| **Unitree R1-7a 7-Axis Robotic Arm** | [Unitree R1-7a Official Product Page](https://www.lllrobots.com/en/products/r1-7a.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2) | Scoping standalone 7-DOF manipulation benches, `r1-7a_sdk`, and hand-eye calibration |
| **Unitree B2 Thermal Inspection Pilot** | [Unitree B2 Thermal Inspection Pilot Solution](https://www.lllrobots.com/en/solutions/unitree-b2-thermal-inspection-pilot.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2) | Planning industrial heavy-payload inspection, LiDAR SLAM, and thermal payload pilots |

### Humanoids: Unitree G1 EDU, H2 & H2-X

- **G1 Variant Selection & SDK2 Lab Checklist**: [Unitree G1 Variant Selection & SDK2 Access Checklist](https://www.lllrobots.com/en/insights/unitree-g1-variant-selection-sdk2-access-lab-checklist.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **G1 Plus EDU & Comp Buying Guide**: [Unitree G1 Plus EDU & Comp Buying Guide](https://www.lllrobots.com/en/insights/unitree-g1-plus-edu-comp-buying-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **Unitree R1 vs. G1 Developer Buying Guide**: [Unitree R1 vs. G1 Developer Buying Guide](https://www.lllrobots.com/en/insights/unitree-r1-vs-g1-developer-buying-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **High-Level vs. Low-Level SDK2 Safety**: [Unitree SDK2 High-Level vs. Low-Level Control Safety Checklist](https://www.lllrobots.com/en/insights/unitree-sdk2-high-level-vs-low-level-control-safety-checklist.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **G1 Isaac Lab Sim-to-Real Coaching**: [Unitree G1 Isaac Lab Sim-to-Real Coaching Guide](https://www.lllrobots.com/en/insights/unitree-g1-isaac-lab-sim2real-coaching.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **Isaac Lab 3.0 Migration & ONNX Runtime Guide (Wave-5 Day-0)**: [Unitree Isaac Lab 3.0 Migration & ONNX Runtime Sim-to-Real Guide](https://www.lllrobots.com/en/insights/unitree-isaac-lab-3-0-migration-onnxruntime-sim2real-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **SDK2 `sport_lease`, CycloneDDS `500ms` & ROS 2 Jazzy Guide (Wave-5 Day-0)**: [Unitree SDK2 `sport_lease`, CycloneDDS & ROS 2 Jazzy Troubleshooting Guide](https://www.lllrobots.com/en/insights/unitree-sdk2-sport-lease-cyclonedds-ros2-jazzy-troubleshooting.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **Safe Motion & Sim-to-Real Validation**: [Safe Motion Sim-to-Real Guide for Unitree G1](https://www.lllrobots.com/en/insights/movens-zero-unitree-g1-safe-motion-sim2real-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **G1 CycloneDDS, JetPack 6 & Security Hardening**: [G1 CycloneDDS, JP6 & UniPwn Security Hardening Docs](https://www.lllrobots.com/en/docs/g1-cyclonedds-jp6-unipwn-security-hardening.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **G1 Showroom & Commercial Retail Deployment**: [Unitree G1 Showroom & Retail Deployment Guide](https://www.lllrobots.com/en/insights/unitree-g1-showroom-retail-deployment.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **G1 Autonomous Exhibition Navigation & Box Carrying (Wave-10 Guide)**: [Unitree G1 Autonomous Exhibition Navigation & Box Carrying Guide](https://www.lllrobots.com/en/insights/unitree-g1-autonomous-exhibition-navigation-box-carrying-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **G1 & Go2 Multi-Robot Stage Show & Choreography (Wave-11 Guide)**: [Unitree G1 & Go2 Multi-Robot Stage Show & Choreography Engineering Guide](https://www.lllrobots.com/en/insights/unitree-g1-go2-multi-robot-stage-show-choreography-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **H2 / H2-X Full-Size Research Delivery**: [Unitree H2 & H2-X SDK2 Research Delivery Guide](https://www.lllrobots.com/en/insights/unitree-h2-h2x-sdk2-research-delivery.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **H2 / H2-X `mjlab` Sim-to-Real Research**: [Unitree H2 & H2-X RL mjlab Sim-to-Real Guide](https://www.lllrobots.com/en/insights/unitree-h2-h2x-rl-mjlab-sim2real-research-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **URDF vs. MuJoCo MJCF Sim-to-Real Drift Audit (Wave-8 Guide)**: [Unitree URDF vs. MuJoCo MJCF Sim-to-Real Drift Audit Guide](https://www.lllrobots.com/en/insights/unitree-urdf-mujoco-mjcf-sim2real-drift-audit-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **XR Teleoperate & TeleVuer Motion-Mode Data Audit (Wave-9 Guide)**: [Unitree XR Teleoperate & TeleVuer Motion-Mode Data Audit Checklist](https://www.lllrobots.com/en/insights/unitree-xr-teleoperate-televuer-motion-mode-data-checklist.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

### Robotic Arms, Dexterous Hands, RobotSkills & Cross-Model ROS 2

- **R1-7a Arm SDK & Buying Guide (vs. Z1 / D2)**: [Unitree R1-7a Arm SDK2 Buying Guide](https://www.lllrobots.com/en/insights/unitree-r1-7a-arm-sdk2-buying-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **UniCalib v0.2.1 & Teleimager Calibration Guide**: [Unitree UniCalib, R1-7a & Teleimager Hand-Eye Calibration Guide](https://www.lllrobots.com/en/insights/unitree-unicalib-r1-7a-teleimager-hand-eye-calibration-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **Dex3-1 vs. Dex5-1 Hands & LeRobot Guide**: [Unitree Dex3-1 & Dex5-1 Dexterous Hands and LeRobot Guide](https://www.lllrobots.com/en/insights/unitree-dex3-dex5-hands-lerobot-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **Unitree RobotSkills Guide (2026-12-01 `skills/` Refactor & `r17a_bathroom_tidy`)**: [Unitree RobotSkills SDK Tier & Agent Deployment Guide](https://www.lllrobots.com/en/insights/unitree-robotskills-sdk-tier-agent-deployment-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **Cross-Model ROS 2 / CycloneDDS Troubleshooting**: [Unitree ROS 2 CycloneDDS Troubleshooting for Dex5-1, R1, As2 & Low-Level Control](https://www.lllrobots.com/en/insights/unitree-ros2-cyclonedds-dex5-r1-as2-lowlevel-troubleshooting-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

### Quadrupeds: Unitree Go2 EDU, B2, B2-W & As2 EDU

- **Go2 & B2 ROS 2 / DDS Custom Development**: [Unitree Go2 & B2 ROS 2 / DDS Custom Development Guide](https://www.lllrobots.com/en/insights/unitree-go2-b2-ros2-dds-custom-dev.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **As2 EDU vs. B2 vs. Go2-W Industrial TCO**: [Unitree As2 EDU, B2 & Go2-W Industrial TCO Guide](https://www.lllrobots.com/en/insights/unitree-as2-edu-b2-go2w-industrial-tco.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **Buy Unitree As2 Overseas (Wave-6 Selection, Export & SDK2 Guide)**: [Buy Unitree As2 Overseas — AIR/PRO/X/EDU Selection, Export & SDK2 Guide](https://www.lllrobots.com/en/insights/buy-unitree-as2-overseas-selection-export-sdk2-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **B2 / Go2-W Industrial SLAM Inspection**: [Unitree B2 & Go2-W Industrial SLAM Inspection Checklist](https://www.lllrobots.com/en/insights/unitree-b2-go2w-industrial-slam-inspection-checklist.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

### Direct Engineering & Procurement Contact

- **Robots Studio — Direct 3D Virtual Sandbox (Zero-Login Browser Experience)**: [Launch Interactive 3D Virtual Sandbox](https://www.lllrobots.com/studio-demo/?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **Motion Studio — 7-Mode Performance Console**: [Explore Motion Studio](https://www.lllrobots.com/en/motion-studio.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **Global Export, DDP Shipping & Warranty Guide**: [Unitree Global Export, DDP & Warranty Guide](https://www.lllrobots.com/en/insights/unitree-global-export-ddp-warranty-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **Lab Power, UN 38.3 Batteries, Gantry & Jetson Bring-Up (Wave-7 Guide)**: [Unitree G1, H2 & Go2 Lab Power, Gantry & Jetson Bring-Up Guide](https://www.lllrobots.com/en/insights/unitree-g1-h2-go2-lab-power-gantry-jetson-bringup-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)

- **Request Global Hardware Quote or 1-on-1 SDK2 / ROS 2 Onboarding**: <https://www.lllrobots.com/en/contact.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2>

- **English Portal**: <https://www.lllrobots.com/en/?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2>

- **WhatsApp Business (Direct Engineering Desk)**: [+86 199 0379 9558](https://wa.me/8619903799558)

### Read-Only Field Checklists & Copy-Paste Troubleshooting Gists (10 Public Gists)

| Gist | Target Platform / Pain Point | Direct Link |
| --- | --- | --- |
| **Unitree Complete-Robot × Robots Studio Decision Matrix** | Buy / rent / showroom navigation / stage & SDK2 evidence matrix ([Buy/Rent Guide](https://www.lllrobots.com/en/insights/buy-rent-or-customize-robot.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)) | [unitree_whole_robot_studio_decision_matrix.md](https://guma-robots.github.io/) |
| **XR Teleoperate & TeleVuer 4-Step Episode Audit** | `--motion` lower-body/R3 (`#342`), hand snapshots (`#18/#19`), timestamps (`#339`) ([Wave-9 Guide](https://www.lllrobots.com/en/insights/unitree-xr-teleoperate-televuer-motion-mode-data-checklist.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)) | [unitree_xr_teleop_episode_audit.md](https://github.com/guma-robots/humanoid-daq-audit) |
| **URDF / MJCF / `deploy.yaml` 4-Step Pre-Deploy Check** | Joint limits (`#136`), `mid360_joint` (`#341`), mass (`#134`) & waist scale ([Wave-8 Guide](https://www.lllrobots.com/en/insights/unitree-urdf-mujoco-mjcf-sim2real-drift-audit-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)) | [unitree_urdf_mjcf_predeploy_check.md](https://github.com/guma-robots/unitree-sim2real-preflight-bench) |
| **Lab Power, UN 38.3 Battery & Gantry Pre-Flight** | 6h spare-battery sizing formula, UN 38.3 air freight & gantry safety ([Wave-7 Guide](https://www.lllrobots.com/en/insights/unitree-g1-h2-go2-lab-power-gantry-jetson-bringup-guide.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)) | [unitree_lab_power_gantry_preflight.md](https://guma-robots.github.io/docs/unitree-r1-g1-bms-un38-3-air-freight/) |
| **Unitree As2 / As2 EDU Field Checklist** | `95 N·m` / `IP54` / `LowCmd` trim verification & `500ms` DDS checklist ([As2 Specs](https://www.lllrobots.com/en/as2.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)) | [unitree_as2_edu_field_checklist.md](https://www.lllrobots.com/en/as2.html) |
| **Unitree G1+ vs. G1 EDU Matrix** | G1+ upgrades, external power & SDK2 access boundaries ([G1+ Specs](https://www.lllrobots.com/en/products/g1-plus.html?utm_source=github&utm_medium=awesome_index&utm_campaign=awesome_unitree_sdk2_ros2)) | [unitree_g1_plus_vs_g1_edu_matrix.md](https://www.lllrobots.com/en/products/g1-plus.html) |
| **LeRobot, Teleimager & UniCalib Pre-Flight** | Read-only `GIT_LFS_SKIP_SMUDGE=1`, Python 3.10–3.12 & URDF SHA-256 check (`bash -n` verified) | [unitree_lerobot_teleimager_preflight.sh](https://github.com/guma-robots/guma-unitree-devkit) |
| **Go2 / G1 EDU `500ms` CycloneDDS XML** | Eliminates 100s ghost-reader unicast flooding (`unitree_sdk2_python#190`) | [unitree_go2_edu_cyclonedds_500ms.xml](https://github.com/guma-robots/unitree-cyclonedds-doctor) |
| **Isaac Lab 3.0 `.npz` `xyzw` Checker** | Zero-dependency Python auditor catching legacy `wxyz` / missing `quat_order` (`#153/#156`) | [unitree_isaaclab3_quat_xyzw_check.py](https://github.com/guma-robots/unitree-sim2real-preflight-bench) |
| **G1 EDU ROS 2 Read-Only Pre-Flight** | 4 standard read-only Linux / ROS 2 diagnostics (`bash -n` verified, zero actuator writes) | [unitree_g1_edu_ros2_readonly_preflight.sh](https://guma-robots.github.io/docs/g1-edu-sdk2-dds-timeout/) |

## 5. Honest Architecture & Safety Boundaries

- **Unitree Go2 / Go2-W Closed Factory WebRTC**: Unitree Go2 and Go2-W factory WebRTC stacks are strictly excluded from remote SSH fleet automation. Keep local wired **Unitree Go2 EDU** ROS 2 development laboratories separate from **Robots Studio** standardized G1 EDU fleet orchestration.

- **Standalone `r1-7a_sdk` vs. Humanoid `unitree_sdk2`**: `unitreerobotics/r1-7a_sdk` targets Ubuntu 20.04+ C++ serial transport rather than humanoid `unitree_sdk2` CycloneDDS; ROS 2 Humble integration is a project-scoped adapter layer. Official `UniCalib v0.2.1` live hand-eye support names `R1-A7-D`, so standalone Unitree R1-7a runs in custom dataset mode unless a live adapter is bench-verified.

- **Unitree H2 / H2-X Deployment Scope**: Unitree H2 and H2-X target full-size bipedal research, static flagship display, and scoped custom integration rather than commercial choreography or stage entertainment.

- **Simulation Pool vs. Physical Verification & PoC Scope**: The simulation-screened motion clips inside **Motion Studio** are a MuJoCo Sim2Real v1.1 simulation-screened pool rather than individually real-robot-tested physical replays. Dual-arm box carrying, L7 item exploration, and G1-VLN remain scoped R&D/PoC collaborations under **DAQ Center** rather than unmanned factory guarantees.

## 6. Contributing & Dual License

Contributions that add verified Unitree open-source packages, upstream issue references, or hardware-tested corrections are welcome—see [`CONTRIBUTING.md`](CONTRIBUTING.md).

Code, scripts, and configs in this repository are licensed under the **MIT License** ([`LICENSE`](LICENSE)). Written documentation (`README.md` and `CONTRIBUTING.md`) is licensed under **CC BY 4.0** ([`LICENSE-DOCS.md`](LICENSE-DOCS.md)). This repository contains zero credentials, internal hosts, or customer data.

<!-- SANDBOX_3D_DEMO:START -->
## Interactive 3D Sandbox & 10 Live 1080P Software Walkthroughs

- **Zero-Login Real-Robot 3D Virtual Sandbox**: [Launch Robots Studio 3D Sandbox](https://www.lllrobots.com/studio-demo/?lang=en&utm_source=github&utm_medium=readme&utm_campaign=awesome-unitree-sdk2-ros2) — explore multi-robot navigation, LiDAR point-cloud scenes, and fleet task workflows directly in your browser without creating an account.

- **Robots Studio — 4 Live 1080P Console Walkthroughs**: [Watch Robots Studio 1080P Console Demos](https://www.lllrobots.com/en/studio.html?utm_source=github&utm_medium=gh_pages&utm_campaign=live_1080p_software_demos) — 9-layer semantic map & 6 electronic safety fences, 6-joint dexterous hand control, CAD/PDF floorplan prior (`3.4mm` residual), and multi-robot fleet timeline.

- **Motion Studio — 6 Live 1080P Software Walkthroughs**: [Watch Motion Studio 1080P Demos](https://www.lllrobots.com/en/motion-studio.html?utm_source=github&utm_medium=gh_pages&utm_campaign=live_1080p_software_demos) — 3-robot sci-fi stage play preview, 4-robot formation dance, simulation-screened MuJoCo Sim2Real v1.1 Motion Library 3D browse, and `57,321` choreography segments at `0.8x/1.0x/1.25x` physical audit.
<!-- SANDBOX_3D_DEMO:END -->

<!-- DUAL-BRAND-HUB:START -->
## Canonical GUMA Open-Source Hub & Dual-Brand Desk

- **GUMA Open-Source Organization & Docs**: [guma-robots](https://github.com/guma-robots) · [Developer Hub](https://guma-robots.github.io/) · [Sim2Real Preflight Bench (HF)](https://huggingface.co/datasets/zbr/unitree-sim2real-preflight-bench)
- **Zero-Login Online Workbenches**: [Robots Studio](https://www.lllrobots.com/studio-demo/?utm_source=github&utm_medium=github_readme&utm_campaign=awesome-unitree-sdk2-ros2) · [Motion Studio](https://www.lllrobots.com/motion-demo/?utm_source=github&utm_medium=github_readme&utm_campaign=awesome-unitree-sdk2-ros2) · [DAQ Center](https://www.lllrobots.com/daq-demo/?utm_source=github&utm_medium=github_readme&utm_campaign=awesome-unitree-sdk2-ros2)
- **New Hardware Procurement & Export (Shanghai GUMA Robotics Co., Ltd. · 400-160-6010)**: [Unitree R1/G1/Go2 Specs & Quote](https://www.lllrobots.com/en/contact.html?utm_source=github&utm_medium=github_readme&utm_campaign=awesome-unitree-sdk2-ros2) · [GoomRobot Export Portal](https://goomrobot.com/?utm_source=github&utm_medium=github_readme&utm_campaign=awesome-unitree-sdk2-ros2)
- **48-Point Pre-Owned Robot Inspection & Valuation (JiFuBao / Guangzhou Xiawa Technology Co., Ltd. · 400-110-1606)**: [48-Point Video Inspection Guide](https://robotandpet.com/en/guides/48-point-video-inspection.html?utm_source=github&utm_medium=github_readme&utm_campaign=awesome-unitree-sdk2-ros2)
<!-- DUAL-BRAND-HUB:END -->

<!-- R57_BENCHMARK_DELIVERY:START -->
## 2026 Field Benchmark & Engineering Delivery Matrix

Scope for this repository: **Curated Unitree SDK2 / ROS 2 / CycloneDDS index across G1, R1, Go2 EDU, B2 & H2-X**.

| Deployment Track | Verified Hardware & Field Metric | Direct Engineering / Quote Route |
|---|---|---|
| **Showroom Autonomous Nav & Tour Guide** | Unitree G1 / Go2 · `0.08 m` waypoint stop accuracy, Orin YOLOE `10 Hz` (`530 MB`), L0–L6 3D semantic map | [**Robots Studio (`lllrobots.com`)**](https://www.lllrobots.com/studio.html?utm_source=github&utm_medium=benchmark_table_r57&utm_campaign=awesome-unitree-sdk2-ros2) |
| **Humanoid Box Carrying & Sorting** | Unitree G1 / R1 whole-body motion (`H1-2/H2/H2-X` research & static display only; no stage dance) | [**Field Cases (`lllrobots.com`)**](https://www.lllrobots.com/cases.html?utm_source=github&utm_medium=benchmark_table_r57&utm_campaign=awesome-unitree-sdk2-ros2) |
| **University Lab & DAQ Center** | Multi-view RGB-D + joint timestamp alignment, HDF5/LeRobot audit & SDK2 preflight | [**DAQ Center (`lllrobots.com`)**](https://www.lllrobots.com/daq.html?utm_source=github&utm_medium=benchmark_table_r57&utm_campaign=awesome-unitree-sdk2-ros2) |
| **Substation & Security Patrol** | Unitree B2 / B2-W / Go2-W (`IP67` weatherproof; hazardous Ex Zone 1/2 requires certified `B2-Ex`) | [**Substation Patrol (`lllrobots.com`)**](https://www.lllrobots.com/solutions/power-grid-substation-inspection.html?utm_source=github&utm_medium=benchmark_table_r57&utm_campaign=awesome-unitree-sdk2-ros2) |
| **Overseas New / Rental & Shanghai Tech Tour** | Global EXW–DDP custom quote & live Shanghai showroom hardware demos (`400-160-6010`) | [**Global Mirror (`goomrobot.com`)**](https://goomrobot.com/en/wholesale-quote.html?utm_source=github&utm_medium=benchmark_table_r57&utm_campaign=awesome-unitree-sdk2-ros2) · [**Shanghai Showroom**](https://goomrobot.com/en/shanghai-showroom.html?utm_source=github&utm_medium=benchmark_table_r57&utm_campaign=awesome-unitree-sdk2-ros2) |
| **48-Pt Inspected Used Unitree Export** | JiFuBao bench-test video, battery cycle logs & actuator checks (`400-110-1606`, custom quote) | [**48-Pt Inspection (`robotandpet.com`)**](https://robotandpet.com/en/guides/48-point-video-inspection.html?utm_source=github&utm_medium=benchmark_table_r57&utm_campaign=awesome-unitree-sdk2-ros2) · [**Unitree Stock**](https://robotandpet.com/guides/brand-unitree.html?utm_source=github&utm_medium=benchmark_table_r57&utm_campaign=awesome-unitree-sdk2-ros2) |
<!-- R57_BENCHMARK_DELIVERY:END -->
