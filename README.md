![](media/lerobotdepot_logo.png)

Welcome to **LeRobotDepot**. This repository lists open-source hardware, components, 3D-printable projects, and related robots for the [LeRobot library](https://github.com/huggingface/lerobot) community. It helps users discover, build, and contribute to affordable, accessible robotics solutions powered by state-of-the-art AI.

## Start here

- **Building your first arm?** Start with the [SO-100 / SO-101](#catalog-so-arm100), then [compare robot arms](#robot-arms).
- **Want a robot that moves?** Browse [mobile manipulators](#mobile-manipulators), including single- and dual-arm designs.
- **Need two arms or a legged robot?** Jump to [dual-arm robots](#dual-arm-robots) or [legged and humanoid robots](#legged-and-humanoid-robots).
- **Upgrading a build?** Browse [grippers](#grippers), [linear axes and tools](#linear-axes-and-tools), or [vision and teleoperation](#vision-and-teleoperation).
- **Already know your motors?** Use the [motor guide](#motor-guide), then check the motor family in the [catalog index](#catalog-index).

## Browse by robot type

- [Robot arms](#robot-arms)
- [Dual-arm robots](#dual-arm-robots)
- [Mobile manipulators](#mobile-manipulators)
- [Legged and humanoid robots](#legged-and-humanoid-robots)
- [Expressive robots](#expressive-robots)
- [Grippers](#grippers)
- [Linear axes and tools](#linear-axes-and-tools)
- [Task objects and grip materials](#task-objects-and-grip-materials)
- [Vision and teleoperation](#vision-and-teleoperation)
- [Motor guide](#motor-guide) · [Contributing](#contributing) · [Image credits](#image-credits)

## Catalog index

Select a project or its picture to jump to the detailed entry below. Prices are project BOM estimates or vendor listings; **their scope differs**. They are not fresh quotes for every component. Check the linked sources for current prices, shipping, and availability.

### Robot platforms

Each row shows **one price** and **what it covers**. Arm prices use a leader + follower pair when a sourced pair estimate is available. “Extra” means excluded; shipping and taxes may also be extra. Unconfirmed estimates are marked **Not verified**.

**DOF** means degrees of freedom per arm, excluding the gripper, mobile base, lift, and head.

| Preview | Project | Type | Motors | Price | What it covers |
| --- | --- | --- | --- | --- | --- |
| <a href="#catalog-so-arm100"><img src="media/so-arm100.jpg" alt="SO-100 &amp; SO-101 Arms" width="150"></a> | [SO-100 & SO-101 Arms](#catalog-so-arm100) | Robot arm (5 DOF) | Feetech | ≈$230 | 1 leader + 1 follower; BOM parts, printing/cameras extra |
| <a href="#catalog-so-arm102"><img src="https://raw.githubusercontent.com/roboninecom/SO-ARM-102/a62866a6d65efa4be7fd421e318ce8e649ac806a/assets/images/photos/so-arm-102-live.jpg" alt="Robonine SO-ARM 102" title="Photo by Robonine · CC BY 4.0" width="150"></a> | [Robonine SO-ARM 102](#catalog-so-arm102) | Robot arm (5 DOF) | Feetech | ≈$404 | 1 leader + 1 follower; components incl. camera, printing extra |
| <a href="#catalog-am-arm200"><img src="media/am-arm200.jpg" alt="AM-ARM200" title="Banner by Li Yiteng and Wu Zhiyong · Apache-2.0" width="150"></a> | [liyiteng/AM-ARM200](#catalog-am-arm200) | Robot arm (6 DOF) | Feetech | ≈$388 | 1 leader + 1 follower; partial BOM, printing/cameras extra |
| <a href="#catalog-moss-robot-arm"><img src="media/moss-robot-arm.png" alt="jess-moss/moss-robot-arms" width="150"></a> | [jess-moss/moss-robot-arms](#catalog-moss-robot-arm) | Robot arm (5 DOF) | Feetech | ≈$288 | 1 leader + 1 follower; project BOM estimate |
| <a href="#catalog-so-arm107"><img src="media/so-arm107.jpg" alt="ajinkyagorad/SO-ARM107" width="150"></a> | [ajinkyagorad/SO-ARM107](#catalog-so-arm107) | Robot arm (6 DOF) | Feetech | Not listed | SO-100-based build + extra servo |
| <a href="#catalog-so101-6dof"><img src="media/so101-6dof.jpg" alt="SO-101 6-DoF variant" title="6-DoF render by rabhishek100 · Apache-2.0" width="150"></a> | [SO-101 6-DoF variant](#catalog-so101-6dof) | Robot arm (6 DOF) | Feetech | Not listed | — |
| <a href="#catalog-so101-extended"><img src="media/so101-extended.jpg" alt="SO-101 extended arm" title="Extended-arm render by rabhishek100 · Apache-2.0" width="150"></a> | [SO-101 extended arm](#catalog-so101-extended) | Robot arm (5 DOF) | Feetech | Not listed | — |
| <a href="#catalog-el-robot"><img src="media/el_robot.png" alt="norma-core/ElRobot" width="150"></a> | [norma-core/ElRobot](#catalog-el-robot) | Robot arm (7 DOF) | Feetech | ≈$220 | 1 follower; project parts estimate |
| <a href="#catalog-sam-arm"><img src="media/SAM_arm.png" alt="SAM arm" width="150"></a> | [SAM arm](#catalog-sam-arm) | Robot arm (6 DOF) | Feetech | Not verified | Leader + follower; earlier estimate unconfirmed |
| <a href="#catalog-pingti-arm"><img src="media/PingTi-Arm.png" alt="nomorewzx/PingTi-Arm" width="150"></a> | [nomorewzx/PingTi-Arm](#catalog-pingti-arm) | Robot arm (5 DOF) | Feetech | ≈$390 | 1 SO-100 leader + 1 PingTi follower; parts estimate |
| <a href="#catalog-star-arm-102"><img src="https://fashionstar.com.hk/store/wp-content/uploads/2026/04/102-ld-main-image-01-800x800.webp" alt="Star Arm 102-LD" title="Star Arm 102-LD photo by Fashion Star" width="150"></a> | [Fashion Star Star Arm 102](#catalog-star-arm-102) | Robot arm (6 DOF) | Fashion Star UART | $159–$339 | 1 arm, DIY kit or assembled; power adapter extra |
| <a href="#catalog-koch-v1-1"><img src="media/koch-v1-1.png" alt="jess-moss/koch-v1-1" width="150"></a> | [jess-moss/koch-v1-1](#catalog-koch-v1-1) | Robot arm (5 DOF) | Dynamixel | ≈$477 | 1 leader + 1 follower; BOM parts, printing/cameras extra |
| <a href="#catalog-omx"><img src="media/omx.png" alt="robotis/omx" width="150"></a> | [robotis/omx](#catalog-omx) | Robot arm (5 DOF) | Dynamixel | $250 | 1 leader + 1 follower; motor kit, printed parts extra |
| <a href="#catalog-nextis-aira-3d"><img src="media/nextis-aira-3d.jpg" alt="robertorobotics/Nextis-AIRA-3D" title="Frame from the Nextis-AIRA-3D demo by robertorobotics · Apache-2.0" width="150"></a> | [robertorobotics/Nextis-AIRA-3D](#catalog-nextis-aira-3d) | Robot arm (6 DOF) | Damiao + Dynamixel | ≈$1,850 | 1 leader + 1 follower; parts incl. printing, camera extra |
| <a href="#catalog-seeed-rebot"><img src="media/rebot-b601-dm.png" alt="Seeed reBot B601-DM" title="B601-DM render by Seeed Studio · CERN-OHL-W-2.0" width="150"></a> | [Seeed reBot B601-DM](#catalog-seeed-rebot) | Robot arm (6 DOF) | Damiao | $1,499 | 1 assembled follower + gripper; PSU/leader/cameras extra |
| <a href="#catalog-seeed-rebot"><img src="media/rebot-b601-rs.webp" alt="Seeed reBot B601-RS" title="B601-RS render by Seeed Studio · CERN-OHL-W-2.0" width="150"></a> | [Seeed reBot B601-RS](#catalog-seeed-rebot) | Robot arm (6 DOF) | RobStride | $1,699 | 1 assembled follower + gripper; PSU/leader/cameras extra |
| <a href="#catalog-openarm"><img src="media/openarm-2.0.jpg" alt="OpenArm 2.0 bimanual robot" title="OpenArm 2.0 graphic by Enactic · Apache-2.0" width="150"></a> | [Enactic OpenArm 2.0](#catalog-openarm) | Dual-arm (7 DOF each) | Damiao | From $6,500 | Bimanual system; inclusions depend on vendor |
| <a href="#catalog-ab-so-bot"><img src="media/ab-so-bot.png" alt="Mr-C4T/AB-SO-BOT" width="150"></a> | [Mr-C4T/AB-SO-BOT](#catalog-ab-so-bot) | Dual-arm (5 DOF each) | Feetech | Not listed | — |
| <a href="#catalog-dual-scorpion"><img src="media/dual-scorpion.jpg" alt="Dual Scorpion" title="Screenshots from the Dual Scorpion project video" width="150"></a> | [Dual Scorpion](#catalog-dual-scorpion) | Dual-arm (7 DOF each) | Feetech | ≈$637 | 2 leaders + 2 followers; project estimate, cameras extra |
| <a href="#catalog-aloha-2"><img src="media/aloha-2.png" alt="ALOHA 2" width="150"></a> | [ALOHA 2](#catalog-aloha-2) | Dual-arm (6 DOF each) | Dynamixel | Not verified | 2 leaders + 2 followers; retail kit discontinued |
| <a href="#catalog-lekiwi"><img src="media/LeKiwi.png" alt="SIGRobotics-UIUC/LeKiwi" width="150"></a> | [LeKiwi (Feetech)](#catalog-lekiwi) | Mobile arm (5 DOF) | Feetech | ≈$482 | 12 V base + 1 follower + 1 leader; printing extra |
| <a href="#catalog-dynamixellekiwi"><img src="media/DynamixelLeKiwi.png" alt="SIGRobotics-UIUC/LeKiwi" width="150"></a> | [LeKiwi (Dynamixel)](#catalog-dynamixellekiwi) | Mobile arm (5 DOF) | Dynamixel | Not listed | — |
| <a href="#catalog-omnibot"><img src="media/omnibot.jpg" alt="ohho-robotics/ohho-omnibot" width="150"></a> | [ohho-robotics/OmniBot](#catalog-omnibot) | Mobile arm (5 DOF) | Feetech | ≈$750 | mecanum base + Pi 5 + 1 follower + cameras; leader/Quest/GPU/printing extra |
| <a href="#catalog-alohamini"><img src="media/AlohaMini.png" alt="liyiteng/AlohaMini" width="150"></a> | [liyiteng/AlohaMini](#catalog-alohamini) | Mobile dual-arm (5 DOF each) | Feetech | ≈$600 | AlohaMini1 robot parts; leaders/printing extra |
| <a href="#catalog-xlerobot"><img src="media/xlerobot.png" alt="Vector-Wangel/XLeRobot" width="150"></a> | [Vector-Wangel/XLeRobot](#catalog-xlerobot) | Mobile dual-arm (5 DOF each) | Feetech | ≈$660 | Robot parts; leaders/printing/laptop extra |
| <a href="#catalog-bambot"><img src="media/bambot.png" alt="timqian/bambot" width="150"></a> | [timqian/bambot](#catalog-bambot) | Mobile dual-arm (5 DOF each) | Feetech | ≈$300 | Robot parts; leaders/power bank/compute/printing extra |
| <a href="#catalog-openamrobot"><img src="media/openamrobot-2.0.jpg" alt="OpenAMRobot 2.0" title="Renders © 2021–2026 OpenAMRobot (Botshare LTD) and contributors · CC BY 4.0" width="150"></a> | [OpenAMRobot 2.0](#catalog-openamrobot) | Mobile dual-arm (7 DOF each) | Damiao + ZLTECH | €15,100 | DIY kit with base, lift and both arms (pre-order, battery extra) |
| <a href="#catalog-open-duck-mini"><img src="media/open_duck_mini.png" alt="apirrone/Open_Duck_Mini" width="150"></a> | [apirrone/Open_Duck_Mini](#catalog-open-duck-mini) | Biped (LeRobot adapter needed) | Feetech family | ≈€398 | V2 base BOM; expression package extra |
| <a href="#catalog-microduck"><img src="media/microduck.jpg" alt="Full-body Pollen Robotics Microduck" title="Photo by Pollen Robotics" width="150"></a> | [Pollen Robotics Microduck](#catalog-microduck) | Biped (LeRobot support planned) | 15 motors | $399 | Complete robot; introductory pre-order |
| <a href="#catalog-hopejr"><img src="media/hopejr.png" alt="TheRobotStudio/HOPEJr" width="150"></a> | [TheRobotStudio/HOPEJr](#catalog-hopejr) | Humanoid | Feetech family | Not listed | — |
| <a href="#catalog-lelamp"><img src="media/lelamp.jpg" alt="Blue LeLamp prototype" title="Photo by Human Computer Lab · GPL-3.0" width="150"></a> | [LeLamp](#catalog-lelamp) | Expressive desk lamp (5 axes) | Feetech STS3215 | ≈$311 | 1 DIY lamp; U.S. BOM including printed parts, camera extra |

### Add-ons and tools

**SO-10X** refers to the SO-100/SO-101 family. Where a project names only one model, the table keeps that specific model; the family label does not guarantee identical mounting on both.

| Preview | Project | What it adds | Fits / use | Listed price / scope |
| --- | --- | --- | --- | --- |
| <a href="#catalog-grip4so101"><img src="media/grip4so101.jpg" alt="Grip4SO101" title="Gripper illustration by Xiujin Liu · MIT" width="150"></a> | [Grip4SO101](#catalog-grip4so101) | Modular gripper | SO-101 | ≈$90–$100, gripper hardware estimate |
| <a href="#catalog-so-arm101-suction-mount"><img src="media/so-arm101-suction-mount.jpg" alt="SO-ARM101 suction cup and printed mount" title="Image by mnaskret · Apache-2.0" width="150"></a> | [SO-ARM101 Suction Mount](#catalog-so-arm101-suction-mount) | Vacuum end effector | SO-101 | From US$18.95, reference listing |
| <a href="#catalog-pincopen"><img src="media/PincOpen.png" alt="pollen-robotics/PincOpen" width="150"></a> | [pollen-robotics/PincOpen](#catalog-pincopen) | Gripper | SO-100 | ≈€25, gripper |
| <a href="#catalog-so-arm-symmetrical-gripper"><img src="media/so-arm_symmetrical_gripper.png" alt="SiegeLord/Symmetrical Gripper" width="150"></a> | [SiegeLord/Symmetrical Gripper](#catalog-so-arm-symmetrical-gripper) | Gripper | SO-10X family | Not listed |
| <a href="#catalog-so-100-chojins-gripper"><img src="media/so-100_chojins_gripper.png" alt="Chojins/LeRobot-S0-100-Models" width="150"></a> | [Chojins/LeRobot-S0-100-Models](#catalog-so-100-chojins-gripper) | Gripper | SO-100 | Not listed |
| <a href="#catalog-parallel-gripper-1"><img src="media/parallel_gripper_1.png" alt="ggao50/SO101-Parallel-Gripper" width="150"></a> | [ggao50/SO101-Parallel-Gripper](#catalog-parallel-gripper-1) | Gripper + camera holder | SO-101 | Not listed |
| <a href="#catalog-norma-core-pgripper"><img src="media/norma_core_pgripper.png" alt="norma-core/pgripper" width="150"></a> | [norma-core/pgripper](#catalog-norma-core-pgripper) | Gripper + camera holder | ElRobot; SO-10X may fit | Not listed |
| <a href="#catalog-paraflex-gripper"><img src="media/paraflex-gripper.jpg" alt="ParaFlex Gripper" title="Demo still © 2026 ParaFlex Gripper contributors · Apache-2.0" width="150"></a> | [ParaFlex Gripper](#catalog-paraflex-gripper) | Parallel gripper with flexible fingers | SO-101 | Under $20 for printed parts and M3 hardware |
| <a href="#catalog-compliant-gripper-1"><img src="media/compliant_gripper_1.png" alt="SO-ARM Compliant Gripper" width="150"></a> | [SO-ARM Compliant Gripper](#catalog-compliant-gripper-1) | Flexible gripper | SO-101 | Not listed |
| <a href="#catalog-compliant-gripper-2"><img src="media/compliant_gripper_2.png" alt="XLeRobot Compliant Gripper" width="150"></a> | [XLeRobot Compliant Gripper](#catalog-compliant-gripper-2) | Flexible gripper | XLeRobot | Not listed |
| <a href="#catalog-so-arm-parallel-gripper-robonine"><img src="media/so-arm-parallel-gripper-robonine.png" alt="roboninecom/SO-ARM100-101-Parallel-Gripper" width="150"></a> | [roboninecom/SO-ARM100-101-Parallel-Gripper](#catalog-so-arm-parallel-gripper-robonine) | Parallel gripper | SO-10X | ≈$62, gripper BOM; ≈$83 full packs |
| <a href="#catalog-leflexitac"><img src="media/leflexitac.jpg" alt="TNA001-AI/lerobot_tactile" title="Image from the LeFlexiTac project" width="150"></a> | [TNA001-AI/lerobot_tactile](#catalog-leflexitac) | Tactile gripper | SO-10X | ≈$44, tactile add-on |
| <a href="#catalog-track-axis"><img src="media/track_axis.png" alt="avenhaus/SO-ARM100-Track-Axis" width="150"></a> | [avenhaus/SO-ARM100-Track-Axis](#catalog-track-axis) | Linear axis | SO-100 | Not listed |
| <a href="#catalog-leslider"><img src="media/leslider.jpg" alt="pham-tuan-binh/leslider" title="Frame from the LeSlider demo by pham-tuan-binh · Apache-2.0" width="150"></a> | [pham-tuan-binh/leslider](#catalog-leslider) | Linear axis | SO-101 | ≈$40, main slider hardware |
| <a href="#catalog-so-frame"><img src="media/so-frame.jpg" alt="SO-Frame simulation render showing the SO-101 on its sliding rail" title="Simulation render by LiveKit" width="150"></a> | [SO-Frame](#catalog-so-frame) | Evaluation frame | SO-101 with LeSlider | ≈€208, enclosure extrusion only (excludes LeSlider) |
| <a href="#catalog-so101-toolchanger"><img src="media/so101-toolchanger.png" alt="chaseab/so101-toolchanger" title="Photo by Chase Bonfiglio · CC BY 4.0" width="150"></a> | [chaseab/so101-toolchanger](#catalog-so101-toolchanger) | Tool changer + dock | SO-101 | Not listed |
| <a href="#catalog-so-arm-screwdriver"><img src="media/so-arm_screwdriver.png" alt="jackvial/assembler0" width="150"></a> | [jackvial/assembler0](#catalog-so-arm-screwdriver) | Screwdriver + camera mount | SO-101 | Not listed |
| <a href="#catalog-koch-screwdriver-camera-mount"><img src="media/koch_screwdriver_camera_mount.png" alt="jackvial/koch_robotic_arm_screwdriver" width="150"></a> | [jackvial/koch_robotic_arm_screwdriver](#catalog-koch-screwdriver-camera-mount) | Screwdriver + camera mount | Koch arm | Not listed |
| <a href="#catalog-open-arms-mini"><img src="media/open-arms-mini.jpg" alt="Open Arms Mini" title="Open Arms Mini photo by pkooij" width="150"></a> | [Open Arms Mini](#catalog-open-arms-mini) | 7-DOF leader arm + gripper | OpenArm teleoperation; Feetech STS3215 |
| <a href="#catalog-cambot"><img src="media/cambot.png" alt="open-thought/cambot" width="150"></a> | [open-thought/cambot](#catalog-cambot) | Stereo camera arm (6 DOF) | ZED Mini camera | ≈€110, camera excluded |
| <a href="#catalog-lescan"><img src="media/lescan.jpg" alt="LeScan CAD render" title="CAD render by OctaveKNG" width="150"></a> | [LeScan](#catalog-lescan) | Tilting camera wrist | SO-101 Follower | Not listed |
| <a href="#catalog-encoder-leader-arm"><img src="media/encoder-leader-arm.jpg" alt="Encoder leader arm teleoperating a simulated SO-ARM" title="Frame from the open-source-leader-arm demo by Matheshwaranpitchai" width="150"></a> | [Matheshwaranpitchai/open-source-leader-arm](#catalog-encoder-leader-arm) | Encoder-based leader arm (5 DOF + grip control) | SO-10X | ₹2,619 (≈$27), listed hardware; printing excluded |
| <a href="#catalog-finger-tracker"><img src="media/finger_tracker.png" alt="max-titov/finger-tracker" width="150"></a> | [max-titov/finger-tracker](#catalog-finger-tracker) | Hand tracking | HOPEJr hands | Not listed |
| <a href="#catalog-usb-foot-pedal"><img src="media/usb-foot-pedal.jpg" alt="FS2020 three-pedal USB foot switch" title="FS2020 product photo" width="150"></a> | [USB foot switch FS2020](#catalog-usb-foot-pedal) | Hands-free episode control | LeRobot recording; Flash ALOHA | ≈$37.50 per unit on Amazon |
| <a href="#catalog-task-kit"><img src="media/task_kit.png" alt="cgreer/robot-task-kit" width="150"></a> | [cgreer/robot-task-kit](#catalog-task-kit) | Manipulation task objects | Robot arm practice | Not listed |
| <a href="#catalog-huggingface-rectangular-prism"><img src="media/huggingface_rectangular_prism.jpg" alt="Hugging Face rectangular prism" width="150"></a> | [Hugging Face rectangular prism](#catalog-huggingface-rectangular-prism) | Manipulation task object | Robot arm practice | Not listed |
| <a href="#catalog-silicone-rubber"><img src="media/silicone_rubber.png" alt="Self-Fusing Silicone Rubber" width="150"></a> | [Self-Fusing Silicone Rubber](#catalog-silicone-rubber) | Gripper friction material | Gripper tips | Not listed |
| <a href="#catalog-foam-tape"><img src="media/foam_tape.jpg" alt="Foam Tape" width="150"></a> | [Foam Tape](#catalog-foam-tape) | Gripper friction material | Gripper tips | Not listed |

## Robot arms

<a id="catalog-so-arm100"></a>

### [SO-100 & SO-101 Arms](https://github.com/TheRobotStudio/SO-ARM100)

This **5 DOF arm** is the recommended arm to get started with LeRobot—especially the 7.4V version.

<img src="media/so-arm100.jpg" width="500">

|             Price         | US    | EU    | RMB       |
|---------------------------|-------|-------|-----------|
| Follower and Leader arms  | $230  | €226  | ￥1343 |
| [Follower only](https://github.com/TheRobotStudio/SO-ARM100#sourcing-parts) | $122  | €124  | ￥682  |

#### Accessories <a name="so-arm100-accessories"></a>

For detailed information on the various accessories available for the SO-ARM100, including mounting options and additional components, please refer to the [SO-ARM100 repository’s hardware documentation](https://github.com/TheRobotStudio/SO-ARM100?tab=readme-ov-file#hardware).

##### Wrist Cameras

The SO-ARM100 supports multiple wrist camera options to suit a variety of applications. There are three officially supported options and one community-developed alternative:

| Camera Name            |Reference Link                                                                                                 | Notes |
|------------------------|---------------------------------------------------------------------------------------------------------------|-------|
| [Vinmooog Webcam](https://amzn.eu/d/9nrIy5I)        |[SO-ARM100 Instructions](https://github.com/TheRobotStudio/SO-ARM100/tree/main/Optional/Wrist_Cam_Mount_Vinmooog_Webcam) | |
| 32x32mm UVC Module     |[SO-ARM100 Instructions](https://github.com/TheRobotStudio/SO-ARM100/tree/main/Optional/Wrist_Cam_Mount_32x32_UVC_Module)| |
| [Arducam 5MP Wide Angle](https://a.co/d/dFq7oRB) |[Le Kiwi STL File](https://github.com/SIGRobotics-UIUC/LeKiwi/blob/main/3DPrintMeshes/wrist_camera_mount.stl)| It can also be used with 32x32mm UVC modules, but if you don't use a wide-angle camera, the gripper will not appear in the camera view. |
| [RealSense™ D405](https://www.intelrealsense.com/depth-camera-d405/) |[SO-ARM100 Instructions](https://github.com/TheRobotStudio/SO-ARM100/tree/main/Optional/Wrist_Cam_Mount_RealSense_D405) | |
| [RealSense™ D435](https://www.intelrealsense.com/depth-camera-d435/)  | [SO-ARM100 Instructions](https://github.com/TheRobotStudio/SO-ARM100/tree/main/Optional/Wrist_Cam_Mount_RealSense_D435)                         | You can also use this mount with a Vinmooog camera using the included adapter. |


##### Haptic Sensors

- [WOWROBO Haptic sensor](https://shop.wowrobo.com/products/enhanced-anyskin-premium-crafted-editionwowskin)


##### Others
- [SO-ARM100 electronics mounting cover](https://grabcad.com/library/so100-arm-electronics-mounting-cover-and-stereo-cam-holder-1)
- [Magnetic Encoder Dummy Servo](https://github.com/avenhaus/SO-ARM100-Encoders)

#### Kits

You can find kits for the SO100 arms here:
- [partabot](https://partabot.com): Also include LeKiwi and [Aloha Mini](https://partabot.com/products/aloha-mini).
- [Seeed Studio](https://www.seeedstudio.com/Robot-Kit-c-2476.html): Also include LeKiwi.
- [WOWROBO](https://shop.wowrobo.com/collections/all): Also include Koch V1.1 and XLeRobot.
- [Phospho](https://robots.phospho.ai): Also include Open Duck Mini.
- [Autodiscovery](https://autodiscovery.eu/en/products/so-101-kit)
- [ArmDojo](https://armdojo.com/collections/embodied-ai-robot-arms): Also include LeKiwi. Ships from Singapore; also sells finished 3D-printed part sets for the SO-101 and the LeKiwi base (supports removed, M3 heat-set inserts fitted) for builders who have the servos but no printer.

Both **assembled** and **non-assembled** kits are available, depending on the supplier.

**Buying an SO-101 pair?** Check that the quote covers both the leader and follower. Use the [LeRobot parts guide](https://huggingface.co/docs/lerobot/so101#source-the-parts) to confirm the required hardware. For a motor kit, check which 3D-printed parts, power supplies, cables, and cameras you still need. The free [Modurobot kit comparison and worksheet](https://modurobot.com/so101.html?from=community#kit-options) lets you mark which parts you still need and enter your own shipping and tax costs. The worksheet page contains disclosed supplier affiliate links.

---

<a id="catalog-so-arm102"></a>

### [roboninecom/SO-ARM-102](https://github.com/roboninecom/SO-ARM-102)

3D-printable leader-follower arm with **5 DOF plus an 85 mm parallel gripper** and wrist camera. The repository includes STEP/STL files, 3MF printing projects, assembly instructions, and a URDF/Xacro follower model.

<img src="https://raw.githubusercontent.com/roboninecom/SO-ARM-102/a62866a6d65efa4be7fd421e318ce8e649ac806a/assets/images/photos/so-arm-102-live.jpg" alt="Robonine SO-ARM 102 follower arm" title="Photo by Robonine · CC BY 4.0" width="500">

[Watch the hardware preview video (21.5 s, 1280 × 720)](https://github.com/roboninecom/SO-ARM-102/blob/a62866a6d65efa4be7fd421e318ce8e649ac806a/assets/video/so-arm-102-preview.mp4).

**Reach and payload:** **48.3 cm horizontal radius**, calculated from the model to the gripper tip; the project lists a **300 g rated payload**. Its published load/temperature test used six STS3250 servos, differing from the mixed-servo BOM below. See the [specifications and test conditions](https://github.com/roboninecom/SO-ARM-102/blob/main/docs/specifications.md).

**Build:** the 12 V follower uses 2 × STS3235, 2 × STS3250, and 2 × STS3215; the 5 V leader uses 6 × STS3215. Each arm needs a bus-servo controller. The [printing guide](https://github.com/roboninecom/SO-ARM-102/blob/main/docs/printing.md) recommends PET-CF for the load-bearing parts and PETG or PET-CF for the gripper and covers.

**LeRobot:** uses the SO-101 leader/follower workflow; follow the [software setup](https://github.com/roboninecom/SO-ARM-102#4-set-up-the-software). This is a first public release with [known build issues](https://github.com/roboninecom/SO-ARM-102#-known-issues), including tight gripper fits and a missing camera-holder STEP source.

**Price:** approximately **$404 per leader + follower pair** in components, including a wrist camera, or **$444 with printing material** ([project BOM](https://github.com/roboninecom/SO-ARM-102/blob/main/docs/bom.md#estimated-kit-cost)). Buying full packs and filament spools is about **$504**. These are published DIY estimates; shipping, taxes, tools, computer, printer, electricity, and assembly labour are excluded. A [Robonine kit](https://robonine.com/shop/so-arm102-robotic-arm-kit/) is also available.

Hardware designs: [CERN-OHL-P-2.0](https://github.com/roboninecom/SO-ARM-102/blob/a62866a6d65efa4be7fd421e318ce8e649ac806a/HARDWARE-LICENSE.txt). Control software: external [LeRobot](https://github.com/huggingface/lerobot), Apache-2.0. Simulation files are currently covered by CC-BY-4.0 in the [REUSE map](https://github.com/roboninecom/SO-ARM-102/blob/a62866a6d65efa4be7fd421e318ce8e649ac806a/REUSE.toml).

---

<a id="catalog-am-arm200"></a>

### [liyiteng/AM-ARM200](https://github.com/liyiteng/AM-ARM)

3D-printable leader-follower arm with **6 DOF plus gripper**, adding wrist yaw compared with SO-100/SO-101. The repository includes STL/STEP files, [assembly instructions](https://github.com/liyiteng/AM-ARM/blob/main/am-arm200/hardware_assembly.md), and a wrist camera mount; a gripper opening dimension is not specified in the linked guide.

<img src="media/am-arm200.jpg" alt="AM-ARM200 printed follower arm" title="Banner by Li Yiteng and Wu Zhiyong · Apache-2.0" width="500">

**Reach and payload:** the project advertises **52 cm reach and 1 kg payload**, without specifying the reach measurement reference or the payload test reach, pose, or duration.

**Build:** the 12 V follower uses 4 × STS3215 and 3 × STS3095; the 5 V leader uses 7 × STS3215. Each arm needs a bus-servo controller. The [printing guide](https://github.com/liyiteng/AM-ARM/blob/main/am-arm200/3d-print.md) supports PLA, PETG, or ABS.

**LeRobot:** the documented [lerobot_alohamini fork workflow](https://github.com/liyiteng/lerobot_alohamini/blob/main/docs/alohamini/am-arm200.md) uses AM-ARM200-specific leader/follower profiles for calibration, teleoperation, recording, and training. The [project README](https://github.com/liyiteng/AM-ARM) also provides upstream patch instructions for STS3095 support and the extra joint.

**Price:** approximately **$243 follower / $144 leader / $388 per pair** in priced parts ([project BOM](https://github.com/liyiteng/AM-ARM/blob/main/am-arm200/bom.md)), excluding unpriced fasteners/inserts, printing, optional cameras, shipping, and taxes. These are published DIY estimates, not a complete kit price.

---

<a id="catalog-moss-robot-arm"></a>

### [jess-moss/moss-robot-arms](https://github.com/jess-moss/moss-robot-arms)
This **5 DOF arm** is similar to the SO-ARM100 but uses only the gripper as a 3D printed part. It is recommended to build or purchase the SO100 arm instead. While the Moss v1 robot is still supported, it will be deprecated. Additionally, 3D-printed parts for the SO-ARM100 are now available for purchase if you don't have a printer.

<img src="media/moss-robot-arm.png" width="500">

|        Price              | US    | EU    | RMB       |
|---------------------------|-------|-------|-----------|
| Follower and Leader arms  | $288  | €274  | ￥1631.46 |
| One Arm                   | $159  | €153  | ￥868.13  |

#### Accessories

See [SO-ARM100 Accessories](#so-arm100-accessories) for compatible components and mounts.

---

<a id="catalog-so-arm107"></a>

### [ajinkyagorad/SO-ARM107](https://github.com/ajinkyagorad/Lerobot-SO100-Arm/tree/777a90975373a8f5e9e56d468a24ab3dc5916ea4/hardware)

This is a **6 DOF arm**, based on the SO-ARM100 leader and follower arms, with an additional joint enabled by one more STS3215 servo motor.

<img src="media/so-arm107.jpg" width="500">

#### Price

The price is roughly equivalent to the SO-ARM100, plus the cost of one extra Feetech servo motor—either 7.4V or 12V, depending on your chosen configuration.

#### Accessories

For wrist cameras, haptic sensors, and other modules, see [SO-ARM100 Accessories](#so-arm100-accessories) for compatible components.

---

<a id="catalog-so101-6dof"></a>

### [rabhishek100/SO-101 6-DoF Variant](https://github.com/rabhishek100/so101-6dof-and-extended-versions)

This SO-101 variant adds a powered elbow-roll joint using one additional Feetech servo. The project supplies printable parts and matching LeRobot leader/follower plugins for the extra joint.

<img src="media/so101-6dof.jpg" alt="6-DoF SO-101 arm with its elbow folded and gripper open" title="6-DoF render by rabhishek100 · Apache-2.0" width="500">

---

<a id="catalog-so101-extended"></a>

### [rabhishek100/SO-101 Extended Arm](https://github.com/rabhishek100/so101-6dof-and-extended-versions)

Printable SO-101 variant with upper-arm and forearm links lengthened by **50 mm each** (100 mm more combined link length). It uses the standard SO-101 LeRobot configuration.

<img src="media/so101-extended.jpg" alt="SO-101 with extended upper arm and forearm reaching upwards" title="Extended-arm render by rabhishek100 · Apache-2.0" width="500">

---

<a id="catalog-el-robot"></a>

### [norma-core/ElRobot](https://github.com/norma-core/norma-core/tree/main/hardware/elrobot)

This is a **7 DOF arm**. While it is not officially supported by the LeRobot library, since it uses only STS3215 servo motors, it should be easy to set up with LeRobot.

<img src="media/el_robot.png" width="500">

#### Price

|    Price     | US    |
|--------------|-------|
| Follower arm | ± $220|
| Leader arm   | ± $220|

---

<a id="catalog-sam-arm"></a>

### SAM arm

This is a **6 DOF arm**, developed by the community around the [SimpleAutomation repository](https://github.com/SimpleAutomationOrg/SimpleAutomation). It is a refined version of the SO-ARM100, offering enhanced movement precision and a gripper better optimized for handling small objects.

<img src="media/SAM_arm.png" width="500">

- [Discord Channel](https://t.co/pPVt7dVbnJ)
- [Discord message on Bill Of Materials](https://discord.com/channels/1306427593586901092/1308906584239243274/1324588976312684595)
- [Discord message on Beta v1.1 STEP files](https://discord.com/channels/1306427593586901092/1308906584239243274/1336551154368253972)

|        Price              | US    |
|---------------------------|-------|
| Follower and Leader arms  | Earlier estimate: ~$450; not currently verified |

---

<a id="catalog-pingti-arm"></a>

### [nomorewzx/PingTi-Arm](https://github.com/nomorewzx/PingTi-Arm)

A Low-Cost Robotic Arm with Human Arm Length.

<img src="media/PingTi-Arm.png" width="500">

|        Price              | US    | EU    |
|---------------------------|-------|-------|
| PingTi Follower arm       | ± $261| ± €218|
| SO100 Leader Arm          | ± $127| ± €128|

The [project README](https://github.com/nomorewzx/PingTi-Arm) estimates **~$390 for a PingTi follower + SO-100 leader**. Its [BOM](https://github.com/nomorewzx/PingTi-Arm/blob/main/docs/BOM_List.md) lists $261.09 and $127 respectively; these parts subtotals do not price printing, cameras, or a follower power supply.

---

<a id="catalog-star-arm-102"></a>

### [Fashion Star Star Arm 102](https://github.com/servodevelop/Star-Arm-102)

A 6+1-DOF tabletop arm series with 420 mm of reach and [LeRobot integration](https://github.com/servodevelop/Star-Arm-102/tree/main/lerobot) for teleoperation and demonstration recording. The 102-LD moves freely by hand, the 102-HD holds its pose, and the 102-FL follower is rated for 500 g at 70% of full reach.

<img src="https://fashionstar.com.hk/store/wp-content/uploads/2026/04/102-ld-main-image-01-800x800.webp" alt="Star Arm 102-LD" title="Star Arm 102-LD photo by Fashion Star" width="165"> <img src="https://fashionstar.com.hk/store/wp-content/uploads/2026/06/102-hd-main-image-01.webp" alt="Star Arm 102-HD" title="Star Arm 102-HD photo by Fashion Star" width="165"> <img src="https://fashionstar.com.hk/store/wp-content/uploads/2026/07/102-fl-main-image-01-800x800.webp" alt="Star Arm 102-FL" title="Star Arm 102-FL photo by Fashion Star" width="165">

| Model | Role | Fashion Star UART servos | DIY kit | Assembled |
| --- | --- | --- | --- | --- |
| [102-LD](https://fashionstar.com.hk/store/product/star-arm-102-ld/) | Hand-guided leader | RA8-U01H / U02H / U03H | $159 | $199 |
| [102-HD](https://fashionstar.com.hk/store/product/star-arm-102-hd/) | Pose-holding leader | RP8-U45H series | $259 | $280 |
| [102-FL](https://fashionstar.com.hk/store/product/star-arm-102-fl/) | Gripper-equipped follower | RA8 and brushless RX8 | $315 | $339 |

Fashion Star's listed USD prices are per arm, excluding the power adapter, shipping, and applicable import taxes. The DIY kits include printed structural parts and seven servos. Use the UC-01 interface and a 12 V power adapter sized for the specific model. Check the [hardware resources and BOMs](https://github.com/servodevelop/Star-Arm-102/tree/main/hardware) and the [upstream license scope](https://github.com/servodevelop/Star-Arm-102/blob/main/LICENSE.md) for the applicable terms.

---

<a id="robot-arms-dynamixel"></a>

<a id="catalog-koch-v1-1"></a>

### [jess-moss/koch-v1-1](https://github.com/jess-moss/koch-v1-1)

The Koch-v1-1 is a 5 DOF robotic arm. If you want to familiarise yourself with more industry standard Dynamixel servo motors, this project could be a good starting point. Compared to the SO-ARM100, you will have less torque and a more limited range of movement from its base.

<img src="media/koch-v1-1.png" width="500">


|         Price           | US    | EU    | UK    | RMB   | JPY    |
|-------------------------|-------|-------|-------|-------|--------|
| Follower and Leader arms| $477  | €673  | £507  | ¥3947 | ¥22439 |
| Leader Arm              | $278  | €368  | £285  | ¥2251 | ¥15446 |
| Follower Arm            | $199  | €305  | £222  | ¥1696 | ¥6993  |

#### Accessories

##### Wrist Cameras

The Koch-v1-1 supports 2 wrist camera options:

| Camera Name | Reference Link | Notes |
|-------------|----------------|-------|
| [SVPRO 1080P](https://a.co/d/bbgtN1L)| [Discord Message with STL file](https://discord.com/channels/1216765309076115607/1243077809828790363/1311493401157304350) | |
| N/A | [WOWROBO Gripper-Camera Kit](https://shop.wowrobo.com/products/gripper-camera-kit-for-koch-v1-1) | Kit including the gripper, the camera mount and the camera |

##### Haptic Sensors

- [WOWROBO Haptic sensor](https://shop.wowrobo.com/products/enhanced-anyskin-premium-crafted-editionwowskin)

#### Kits

- [WOWROBO Twinarm](https://shop.wowrobo.com/products/wowrobo-twinarm-robotic-arm-set-inspired-by-koch-v1-1): Robotic arm inspired by Koch V1.1.
- [robotis.us](https://robotis.us/project-bundles/): Include Leader/Follower of Koch V1.1 and the Dynamixel version of LeKiwi.

---

<a id="catalog-omx"></a>

### [robotis/omx](https://huggingface.co/docs/lerobot/main/en/omx)

The OMX is a 5-DOF robotic arm. All motor parameters are preconfigured at the factory, no hardware or software setup is required. Every DYNAMIXEL actuator is factory-calibrated, so users never need to perform calibration themselves. The base motor uses an extended-position design, providing full 360° rotation.

<img src="media/omx.png" width="500">

|         Price                | US    |
|------------------------------|-------|
| Leader + follower motor kit (printed parts excluded) | $250 |
| Leader + follower set with printed parts | $299 |

Prices: [ROBOTIS motor kit](https://en.robotis.com/shop_en/item.php?it_id=905-0048-000) and [OMX-AI set](https://en.robotis.com/shop_en/item.php?it_id=905-0047-000). ROBOTIS confirms that OMX-AI includes both the leader and follower; the $250 motor kit excludes 3D-printed parts. Shipping and import charges are extra.

#### Kits

- [robotis.com](https://en.robotis.com/shop_en/list.php?ca_id=4060)

---

<a id="damiao-can-bus-family"></a>

<a id="catalog-nextis-aira-3d"></a>

### [robertorobotics/Nextis-AIRA-3D](https://github.com/robertorobotics/Nextis-AIRA-3D)

AIRA is a 3D-printable robotic arm with six arm joints and a gripper. Its follower uses Damiao CAN bus motors, while the teleoperation leader uses Dynamixel XL330 servos. The LeRobot plugin supports teleoperation and demonstration recording; the authors mark it as early access. See the [assembly guide](https://github.com/robertorobotics/Nextis-AIRA-3D/blob/main/hardware/ASSEMBLY.md) and [bill of materials](https://github.com/robertorobotics/Nextis-AIRA-3D/blob/main/hardware/BOM.md).

<img src="media/nextis-aira-3d.jpg" alt="Nextis-AIRA-3D arm and gripper mounted on a workbench" title="Frame from the Nextis-AIRA-3D demo by robertorobotics · Apache-2.0" width="500">

#### Price:

The [project BOM](https://github.com/robertorobotics/Nextis-AIRA-3D/blob/main/hardware/BOM.md#cost-summary) estimates **~$1,850 for leader + follower parts**, including filament and screws but excluding the optional camera, shipping, and import duties. Follower-only parts are ~$1,650; the full pair including shipping and duties is estimated at ~$2,200–$2,750 (early-2026 project estimates).

---

<a id="catalog-seeed-rebot"></a>

### [Seeed Studio reBot B601](https://github.com/Seeed-Projects/reBot-DevArm)

Metal-and-3D-printed robot arm with **6 DOF plus a parallel gripper**, available assembled or as a kit. The **B601-DM** uses Damiao motors (24 V), with a published 1.5 kg payload and 767 mm maximum reach; the **B601-RS** uses RobStride motors (48 V), with 2.5 kg payload and 754 mm maximum reach. Seeed recommends working within 70% of reach; these payloads should not be assumed at full extension. See the [DM load tests](https://github.com/Seeed-Projects/reBot-DevArm/blob/main/hardware/reBot_B601_DM/performance_testing/Performance_Testing.md).

<img src="media/rebot-b601-dm.png" alt="Seeed reBot B601-DM" title="B601-DM render by Seeed Studio · CERN-OHL-W-2.0" width="250"> <img src="media/rebot-b601-rs.webp" alt="Seeed reBot B601-RS" title="B601-RS render by Seeed Studio · CERN-OHL-W-2.0" width="250">

**LeRobot:** [upstream support](https://github.com/huggingface/lerobot/blob/main/docs/source/rebot_b601.mdx) covers both motor variants, calibration, teleoperation, and recording, including bimanual setups. The optional Star Arm 102-LD (reBot Arm 102) leader supports teleoperation.

**Follower hardware:** STEP files, printable parts, assembly guides, and BOMs are published for [DM](https://github.com/Seeed-Projects/reBot-DevArm/blob/main/hardware/reBot_B601_DM/readme.md) and [RS](https://github.com/Seeed-Projects/reBot-DevArm/blob/main/hardware/reBot_B601_RS/README.md). Hardware designs use CERN-OHL-W-2.0; the project lists Apache-2.0 for software.

#### Price

- **[B601-DM: $1,499](https://www.seeedstudio.com/reBot-Arm-B601-DM-p-6740.html)** for one assembled follower with gripper.
- **[B601-RS: $1,699](https://www.seeedstudio.com/reBot-Arm-B601-RS-Assembled-Kit-with-Gripper-p-6865.html)** for one assembled follower with gripper.

Power supply, clamps, leader, cameras, and computer are extra for these arm-only listings; shipping and taxes may also apply. DIY sub-kits and bundles have different inclusions.

**Optional leader:** [Star Arm 102-LD](#catalog-star-arm-102) costs **$199 assembled / $159 DIY**, or [**$200 from Seeed**](https://www.seeedstudio.com/Star-Arm-102-p-6765.html); its 12 V power adapter is extra. To build it, see the [BOM and CAD/print files](https://github.com/servodevelop/Star-Arm-102/tree/main/hardware/102-ld) and [assembly guide](https://github.com/servodevelop/Star-Arm-102/blob/main/docs/diy-assembly/README.md). These files are public, but the leader's [hardware license is not yet established](https://github.com/servodevelop/Star-Arm-102/blob/main/LICENSE.md).

---

<a id="bi-manual-arms"></a>

## Dual-arm robots

<a id="catalog-openarm"></a>

### [Enactic OpenArm 2.0](https://github.com/enactic/openarm)

OpenArm is an open-source bimanual robot with two 7-DOF arms, backdrivable Damiao motors, CAN-FD control, and parallel grippers. [LeRobot supports OpenArm follower and leader arms](https://github.com/huggingface/lerobot/blob/main/docs/source/openarm.mdx), including bimanual teleoperation. See the [hardware documentation](https://docs.openarm.dev/hardware/openarm-2.0/general) for the CAD files, bill of materials, and assembly requirements.

<img src="media/openarm-2.0.jpg" alt="OpenArm 2.0 bimanual robot" title="OpenArm 2.0 graphic by Enactic · Apache-2.0" width="500">

#### Estimated price

**≈$6,500 USD for a complete bimanual system**, as estimated by the [OpenArm project](https://github.com/enactic/openarm) and listed as the starting price for [WowRobo's OpenArm 2](https://shop.wowrobo.com/collections/openarm). This is for two arms, not one arm or the separate OpenArm Cell. Configurations, cameras, shipping, and taxes can change the final price.

#### Vendors

| Vendor | OpenArm 2.0 price / scope | Shipping |
| --- | --- | --- |
| [WowRobo](https://shop.wowrobo.com/collections/openarm) | From $6,500, V2 bimanual system | Worldwide |
| [RT Corporation](https://rt-net.jp/service/openarm/) | By quotation, assembled and tested V2 | Primarily Japan |
| [Cereboto](https://cereboto.com/product/openarm-2-robotic-arm-kit/) | $6,280, V2 without camera; $7,080 with camera | Worldwide |
| [Anvil Robotics](https://shop.anvil.bot/collections/all) | $5,600, V2 full devkit | Worldwide |

The [project-maintained manufacturer list](https://docs.openarm.dev/purchase/) includes further sellers and distinguishes evaluated partners from other manufacturers. Prices above are indicative vendor listings; check configuration and availability before ordering.

---

<a id="catalog-ab-so-bot"></a>

### [Mr-C4T/AB-SO-BOT](https://github.com/Mr-C4T/AB-SO-BOT)

AB-SO-BOT is built using a combination of 3D-printed parts and standard 4040 T-slot aluminium extrusions to create a customizable and modular body for the SO-ARM100.

<img src="media/ab-so-bot.png" width="500">

---

<a id="catalog-dual-scorpion"></a>

### [momoiorg-repository/Dual Scorpion](https://github.com/momoiorg-repository/dual_scorpion)

SO-101-derived bimanual robot with two 7 DOF arms and grippers. The project provides 3D-printable parts for the leader and follower, a metal frame, and LeRobot workflows for teleoperation and recording. See the [project overview and video](https://momoi.org/?p=583).

The [project's approximate **$637** price](https://momoi.org/?p=583) is a project estimate for two leaders and two followers: its [parts list](https://github.com/momoiorg-repository/dual_scorpion#parts-for-dual-scorpion-leader-and-follower) specifies two leader arms and two follower arms (32 servos in total). The published BOM focuses on motors, controller boards, and frame parts; cameras and other unpriced build items are extra.

<img src="media/dual-scorpion.jpg" alt="Physical and simulated Dual Scorpion arms side by side" title="Screenshots from the Dual Scorpion project video" width="500">

---

<a id="bi-manual-arms-dynamixel"></a>

<a id="catalog-aloha-2"></a>

### [ALOHA 2](https://aloha-2.github.io)


ALOHA 2 is a bimanual teleoperation system that uses two types of arms—a pair of smaller, ergonomically designed leader arms and two robust follower arms—to support coordinated dual-arm manipulation. Each arm offers **6 degrees of freedom (6 DOF)**, which provides an extensive range of motion for accessing various positions and orientations.

The system is designed for research in fine-grained bimanual manipulation. Its construction includes enhanced gripper mechanisms, a passive gravity compensation system, and a rigid frame that supports precise and repeatable operations for complex tasks. These advanced features and components are reflected in its higher cost compared to more basic robotic arm solutions.

<img src="media/aloha-2.png" width="500">

#### Price

Earlier catalog estimate: ~$27,000; a current price could not be verified. The [Trossen Aloha Stationary kit](https://www.trossenrobotics.com/aloha-stationary) is discontinued. The system uses two leader and two follower arms.

#### Kits

- [Aloha Stationary](https://www.trossenrobotics.com/aloha-stationary) by [Trossen Robotics](https://www.trossenrobotics.com) — discontinued.

<a id="mobile-arms"></a>

## Mobile manipulators

<a id="catalog-lekiwi"></a>

### [SIGRobotics-UIUC/LeKiwi](https://github.com/SIGRobotics-UIUC/LeKiwi)
Mobile version of the SO-ARM100.

<img src="media/LeKiwi.png" width="500">


| Price              | US      | EU      |
|--------------------|---------|---------|
| 12V                | $482 | €545.8 |
| 5V                 | $499 | €526  |
| Base only (5V)     | $248 | €295  |
| Base only (12V)    | $251.5 | €307.8    |
| Base only wired    | $184 | €235  |

The [project BOM](https://github.com/SIGRobotics-UIUC/LeKiwi/blob/main/BOM.md) includes the mobile base, one follower arm, one leader arm, onboard compute, cameras, and battery in the 12 V / 5 V totals. Printing is excluded; shipping and taxes are additional.

---

<a id="mobile-arms-dynamixel"></a>

<a id="catalog-dynamixellekiwi"></a>

### [SIGRobotics-UIUC/LeKiwi](https://github.com/SIGRobotics-UIUC/LeKiwi/tree/main/DynamixelLeKiwi)

Converted version of LeKiwi to use ROBOTIS components by using the Koch v1.1 arm, U2D2 motor controller, and Dynamixel XL430 motors for the mobile base.

<img src="media/DynamixelLeKiwi.png" width="500">

---

<a id="catalog-omnibot"></a>

### [ohho-robotics/OmniBot](https://github.com/ohho-robotics/ohho-omnibot)

Open-source ROS 2 mobile manipulator: a mecanum-wheel base with an SO-101 arm, Gazebo/Nav2 simulation, gamepad, leader-arm and VR teleoperation, and a recorder that writes LeRobot datasets. Apache-2.0.

<img src="media/omnibot.jpg" width="500">

|              Price        | US     |
|---------------------------|--------|
| Robot parts (parts estimate) | ≈$750 |

The project [hardware list](https://github.com/ohho-robotics/ohho-omnibot?tab=readme-ov-file#hardware-bill-of-materials) is not yet priced. This estimate covers a Yahboom 80 mm mecanum chassis and [ROS expansion board](https://www.yahboom.store/products/ros-driver-board) ($79), a [Raspberry Pi 5 8GB](https://www.pishop.us/product/raspberry-pi-5-8gb/) ($175), one [SO-101 follower](https://github.com/TheRobotStudio/SO-ARM100?tab=readme-ov-file#sourcing-parts) ($122), an Orbbec Astra Pro depth camera, a wrist camera, and an Xbox controller. A leader arm, Meta Quest headset, desktop GPU PC, printing, battery, wiring, mounts, shipping, and taxes are extra.

---

<a id="mobile-bi-manual-arms"></a>

<a id="catalog-alohamini"></a>

### [liyiteng/AlohaMini](https://github.com/liyiteng/AlohaMini)

This entry covers **AlohaMini1**, the SO-ARM100-based robot with two arms on a motorized vertical lift. The newer AlohaMini2 has a different BOM.

<img src="media/AlohaMini.png" width="500">

|              Price        | US     |
|---------------------------|--------|
| AlohaMini1 robot parts (project estimate) | ~$600 |

The [AlohaMini1 project estimate](https://github.com/liyiteng/AlohaMini/blob/main/AlohaMini1/README.md) includes the mobile robot, Raspberry Pi, five cameras, and batteries. Leader arms and printing are extra; consult the [detailed BOM](https://github.com/liyiteng/AlohaMini/blob/main/AlohaMini1/docs/BOM.md) before budgeting.

---

<a id="catalog-xlerobot"></a>

### [Vector-Wangel/XLeRobot](https://github.com/Vector-Wangel/XLeRobot)

Practical low-cost **dual-arm mobile home robot**, built on top of the LeKiwi base and SO101 arms.

<img src="media/xlerobot.png" width="500">

| Price (buy parts yourself)                | US     | EU     | RMB        |
|------------------------------------------|--------|--------|------------|
| Basic (use your laptop, single RGB cam)  | ~$660  | ~€680  | ~¥3999     |

The [basic-build estimate](https://xlerobot.readthedocs.io/en/latest/hardware/getting_started/material.html) is for the robot with two follower arms, battery, and cameras, using your laptop. Leader arms, printing, tools, shipping, and taxes are extra.

#### Kits

- Developer assembly kit available via WOWROBO.
- See the project documentation for the latest kit details: https://xlerobot.readthedocs.io/

---

<a id="catalog-bambot"></a>

### [timqian/bambot](https://github.com/timqian/bambot)

Mobile version of the SO-ARM100 with two arms.

<img src="media/bambot.png" width="500">

|              Price        | US     | EU     | RMB       |
|---------------------------|--------|--------|-----------|
| Total                     | ~ $300 | ~ €300 | ~ ￥2000 |

The [project hardware BOM](https://github.com/timqian/bambot/blob/main/hardware/README.md) prices the robot-side parts at ~$300; some cables are unpriced. Leader-arm hardware, a power bank, computer/camera setup, and printing are extra.

---

<a id="catalog-openamrobot"></a>

### [OpenAMRobot 2.0](https://github.com/openAMRobot)

OpenAMRobot mounts two 7-DOF [OpenArm 2.0](#catalog-openarm) arms on a 350 mm lift. The arms use [Damiao motors](https://docs.openarm.dev/hardware/openarm-2.0/motor/) and the wheeled base uses two ZLTECH hub motors.

<img src="media/openamrobot-2.0.jpg" alt="Front and rear views of OpenAMRobot 2.0 showing the arms, lift and mobile base" title="Renders © 2021–2026 OpenAMRobot (Botshare LTD) and contributors · CC BY 4.0" width="500">

| DIY kit | List price |
| --- | ---: |
| Base, lift and two OpenArm 2.0 arms | €15,100 |
| Base and lift for your own OpenArm 2.0 arms | €7,915 |

Both kits are available for [**pre-order**](https://botshare.ai/openamrobot). Prices exclude the battery, VAT and shipping.

OpenAMRobot [licenses](https://github.com/openAMRobot/openamrobot-docs/blob/main/LICENSING.md) its hardware under CERN-OHL-P-2.0, software under MIT and documentation under CC BY 4.0.

## Legged and humanoid robots

Open Duck Mini and Microduck are linked to the Hugging Face robotics community through their creators and offer a hands-on way to explore locomotion RL, although neither has native LeRobot support yet.

<a id="bipedal-robots"></a>

<a id="catalog-open-duck-mini"></a>

### [apirrone/Open_Duck_Mini](https://github.com/apirrone/Open_Duck_Mini)

Miniature version of the BDX Droid by Disney.

Open Duck Mini uses its own [runtime](https://github.com/apirrone/Open_Duck_Mini_Runtime) and [simulation training workflow](https://github.com/apirrone/Open_Duck_Mini/blob/v2/docs/sim2real.md). It is not among LeRobot's [natively supported hardware](https://github.com/huggingface/lerobot#robots--control), so direct LeRobot recording, teleoperation and policy deployment require a separate integration.

<img src="media/open_duck_mini.png" width="500">

#### Price

The [V2 project BOM](https://docs.google.com/spreadsheets/d/1gq4iWWHEJVgAA_eemkTEsshXqrYlFxXAPwO515KpCJc/edit) lists **€398.10 for the base build**, including a €20 PLA allowance, or **€432.34 with the expression package**. These are reference estimates; bulk-pack purchases, shipping, and taxes can increase the amount paid.

---

<a id="catalog-microduck"></a>

### [Pollen Robotics Microduck](https://pollen-robotics.com/microduck/)

The official Microduck is a 25 cm biped with 15 motors, a camera, LiDAR and a grasping beak. Its [software stack](https://github.com/pollen-robotics/microduck) is open source, but Pollen Robotics has **not released its mechanical or electronic design files** as open-source hardware.

Microduck currently uses its own SDK and training stack. [LeRobot lists Microduck support on its roadmap](https://github.com/huggingface/lerobot/issues/3832), but it is not yet among the [documented LeRobot robot implementations](https://github.com/huggingface/lerobot/blob/main/docs/source/api/robots.mdx); direct LeRobot recording, teleoperation and policy deployment should not be assumed to work out of the box.

<img src="media/microduck.jpg" alt="One full-body Pollen Robotics Microduck on a playroom rug" title="Photo by Pollen Robotics" width="500">

**Price:** $399 introductory pre-order for the complete robot, before taxes and shipping ([Pollen Robotics press kit](https://pollen-robotics.com/microduck/press-kit/)).

**DIY alternatives:**

- [Microduck Replica](https://github.com/fanhao375/microduck-replica) offers a printable community build with [CAD files](https://github.com/fanhao375/microduck-replica-cad) for either Robotis XL330 or Feetech HD-1910 servos. The Feetech version needs its own printed parts and control adaptation; policies trained for the XL330 build cannot simply be reused.
- [XGO-Duck hardware](https://github.com/LuwuDynamics/xgoduck_hardware) provides printable parts, electronics files and a bill of materials for a Feetech 1910 build with an Arduino UNO Q. Its [licensing notice](https://github.com/LuwuDynamics/xgoduck_hardware/blob/master/LICENSING.md) says project-wide reuse terms are still being finalized.

---

<a id="humanoid-robots"></a>

<a id="catalog-hopejr"></a>

### [TheRobotStudio/HOPEJr](https://github.com/TheRobotStudio/HOPEJr)
A project for a full body robot—currently featuring the torso and arms.

<img src="media/hopejr.png" width="500">

## Expressive robots

<a id="catalog-lelamp"></a>

### [Human Computer Lab LeLamp](https://github.com/humancomputerlab/LeLamp)

LeLamp is a 3D-printable, five-axis desk robot inspired by [Apple’s ELEGNT prototype](https://machinelearning.apple.com/research/elegnt-expressive-functional-movement). It combines articulated motion with programmable LEDs and audio. The [LeLamp runtime](https://github.com/humancomputerlab/lelamp_runtime) uses LeRobot for Feetech motor control and provides its own motion recording and replay tools.

<img src="media/lelamp.jpg" alt="Blue LeLamp prototype with five articulated joints" title="Photo by Human Computer Lab · GPL-3.0" width="500">

- **Build.** Five Feetech STS3215 servos, a serial servo driver, a Raspberry Pi 4, a ReSpeaker HAT, a speaker, a WS2812B LED matrix, and [3D-printed parts](https://github.com/humancomputerlab/LeLamp/tree/master/3D). Assembly requires soldering and M2/M3 hardware. The [build guide](https://github.com/humancomputerlab/LeLamp/blob/master/docs/0.%20Prerequisites.md) estimates 8–12 hours.
- **Price.** The [project BOM](https://docs.google.com/spreadsheets/d/1C50qqSxJjCHEnh6j_Dcfx8JzyLlGobKSOYA0ePJUDVk/edit?gid=1580017414) estimates **US$310.64** for one DIY lamp, including US$30 for printed parts. A Pi Camera, tools, shipping, and taxes are outside that estimate.
- **License.** The [hardware repository](https://github.com/humancomputerlab/LeLamp/blob/4a0ef2c7fedc1ddf8a1d48dc1dedb184938f2dac/LICENSE) is GPL-3.0 licensed.

---

<a id="grippers--accessories"></a>

## Grippers

<a id="catalog-grip4so101"></a>

### [XiujinLiu/Grip4SO101](https://github.com/XiujinLiu/Grip4SO101)

Modular, 3D-printable gripper for the SO-101 with interchangeable jaws. It replaces the stock end effector while reusing its motor; the repository includes STL and STEP files, assembly instructions, and a parts list.

**Estimated additional cost: about $90–$100** for the gripper hardware (not the SO-101). As a buying-quantity example, [two 150 mm MGN7C rails](https://www.robotdigg.com/skim/index/page/20) are $26, a [10-pack of 12 × 18 × 4 mm bearings](https://vxb.com/products/6701-2rs-12x18x4-sealed-bearing-pack-of-10) is $29.99, a [10-pack of 3 × 10 × 4 mm bearings](https://vxb.com/products/623-2rs-3x10x4-sealed-miniature-bearing-pack-of-10) is $29.99, and [6 mm GT2 belt](https://www.robotdigg.com/product/10/Open-Ended-6mm-Width-GT2-Belt) starts at $1.80/m. Allow a few dollars more for screws and nuts; printing material, shipping, and taxes are excluded. The [project BOM](https://github.com/XiujinLiu/Grip4SO101#recommended-materials) requires only five and four bearings respectively, so buying packs leaves spares. Prices are indicative, not a published project price.

<img src="media/grip4so101.jpg" alt="Line drawing of the Grip4SO101 gripper with two tapered fingers" title="Gripper illustration by Xiujin Liu · MIT" width="500">

---

<a id="catalog-so-arm101-suction-mount"></a>

### [mnaskret/SO-ARM101 Suction Mount](https://github.com/mnaskret/soArm101_suctionMount)

A 3D-printable vacuum end effector for the SO-101. It reuses the stock gripper servo to pivot the suction cup. The project provides STL files, editable part files, and a [URDF with a dedicated suction tool center point](https://github.com/mnaskret/soArm101_suctionMount/blob/main/so_arm101_sp.urdf).

The mount was designed around one [PWM-controlled vacuum pump and suction cup assembly](https://pl.aliexpress.com/item/1005006885601348.html). Different pump or cup variants may require changes to the printed parts. [Pricearchive](https://www.pricearchive.org/aliexpress.com/item/1005006885601348) recorded **US$18.95** for the cheapest option on that listing on November 22, 2026. The project does not specify which option it used, so the exact pump-and-cup price is unverified.

<img src="media/so-arm101-suction-mount.jpg" alt="SO-ARM101 suction cup and printed mount" title="Image by mnaskret · Apache-2.0" width="500">

---

<a id="catalog-pincopen"></a>

### [pollen-robotics/PincOpen](https://github.com/pollen-robotics/PincOpen)

Parallel-finger gripper compatible with SO-ARM.

<img src="media/PincOpen.png" width="500">

#### Price:
~€25

---

<a id="catalog-so-arm-symmetrical-gripper"></a>

### [SiegeLord/Symmetrical Gripper](https://github.com/SiegeLord/Robotics/tree/master/gripper_v2)

Symmetrical gripper compatible with SO-ARM.

<img src="media/so-arm_symmetrical_gripper.png" width="500">

---

<a id="catalog-so-100-chojins-gripper"></a>

### [Chojins/LeRobot-S0-100-Models](https://github.com/Chojins/LeRobot-S0-100-Models)

Precise gripper compatible with SO-ARM.

<img src="media/so-100_chojins_gripper.png" width="500">

---

<a id="catalog-parallel-gripper-1"></a>

### [ggao50/SO101-Parallel-Gripper](https://github.com/ggao50/SO101-Parallel-Gripper)

Parallel Gripper with camera holder compatible with SO-ARM.

<img src="media/parallel_gripper_1.png" width="500">

---

<a id="catalog-norma-core-pgripper"></a>

### [norma-core/pgripper](https://github.com/norma-core/norma-core/tree/main/hardware/pgripper)

Made by the same team behind ElRobot, this parallel gripper with a camera holder is compatible with ElRobot and should also be compatible with other Feedtech SO-ARM models.

<img src="media/norma_core_pgripper.png" width="500">

---

<a id="catalog-paraflex-gripper"></a>

### [ParaFlex Gripper](https://github.com/FrederikHasecke/paraflex-gripper)

3D-printed parallel-jaw gripper for the SO-101 with compliant TPU 95A Fin Ray fingers and a 50 mm opening at the fingertips. It reuses the stock Feetech STS3215 servo and works with LeRobot’s `so101_follower` after recalibration. The [build guide](https://github.com/FrederikHasecke/paraflex-gripper#build-it) specifies PLA or PETG for the rigid parts and four M3 × 30 mm screws with matching nuts for the fingers.

The [project estimates under $20](https://github.com/FrederikHasecke/paraflex-gripper#bill-of-materials) for the printed parts and M3 hardware, assuming you already have the SO-101 and its servo.

<img src="media/paraflex-gripper.jpg" alt="ParaFlex Gripper mounted on an SO-101 with its red Fin Ray fingers open" title="Demo still © 2026 ParaFlex Gripper contributors · Apache-2.0" width="500">

---

<a id="catalog-compliant-gripper-1"></a>

### [SO-ARM Compliant Gripper](https://github.com/TheRobotStudio/SO-ARM100/blob/main/Optional/Compliant_Gripper/README.md)

Compliant gripper printed out of a flexible material (TPU) compatible with SO-ARM.

<img src="media/compliant_gripper_1.png" width="500">

---

<a id="catalog-compliant-gripper-2"></a>

### [XLeRobot Compliant Gripper](https://github.com/Vector-Wangel/XLeRobot/tree/main/hardware)

Printed with TPU 95A for the finger and PLA for the base. Better structure and better grasp (both precision and power). No need to print support for the TPU finger. Requires 2 additional M3 screws, optional 3M gripper tape for higher friction.

<img src="media/compliant_gripper_2.png" width="500">

---

<a id="catalog-so-arm-parallel-gripper-robonine"></a>

### [roboninecom/SO-ARM100-101-Parallel-Gripper](https://github.com/roboninecom/SO-ARM100-101-Parallel-Gripper)

Parallel gripper with camera holder compatible with SO-ARM100/SO-ARM101. 150N gripping force, 76mm stroke, 0.1mm repeatability. Supports RealSense, Orbbec, and USB cameras. [Video demo](https://youtube.com/shorts/eL2W2aHTV8M).

<img src="media/so-arm-parallel-gripper-robonine.png" width="500">

#### Price:

The [project BOM](https://github.com/roboninecom/SO-ARM100-101-Parallel-Gripper/blob/main/docs/bom.md) estimates **~$62** for one follower gripper with bulk-pack parts prorated, or **~$83** when buying the listed full packs. Shipping is excluded.

---

<a id="catalog-leflexitac"></a>

### [TNA001-AI/lerobot_tactile](https://github.com/TNA001-AI/lerobot_tactile)

LeFlexiTac adds FlexiTac tactile sensing to the SO-ARM10X platform. It includes a tactile gripper and extends LeRobot with tactile observations for data collection, dataset handling, and policy training and inference for contact-rich manipulation.

LeFlexiTac reports significant gains on some contact-rich tasks: in-bag pen retrieval improved from 7/30 successful trials with vision-only ACT to 23/30 with tactile input, while peg-alignment and tube-insertion tasks also showed consistent improvements across the tested policy families.

<img src="media/leflexitac.jpg" alt="LeFlexiTac gripper holding a glass tube by its cork" title="Image from the LeFlexiTac project" width="500">

See the [LeFlexiTac documentation](https://tna001-ai.github.io/LeFlexiTac/docs.html) for the hardware setup and reproduction instructions. The [project website](https://tna001-ai.github.io/LeFlexiTac/index.html) includes demonstrations and results.

#### Price:

~$44 for the tactile hardware add-on ([cost breakdown](https://docs.google.com/document/d/1bvz6AL7BUkhj4Dj7n9DFXTjnGIX4-ziN8-smiCKpVZU/edit?tab=t.0#heading=h.kk7d14qme9db)); the SO-ARM10X base setup is not included.

<a id="track-axis"></a>

## Linear axes and tools

<a id="catalog-track-axis"></a>

### [avenhaus/SO-ARM100-Track-Axis](https://github.com/avenhaus/SO-ARM100-Track-Axis)

It provides an additional axis to the SO-ARM100 robot arm.

<img src="media/track_axis.png" width="500">

---

<a id="catalog-leslider"></a>

### [pham-tuan-binh/leslider](https://github.com/pham-tuan-binh/leslider)

LeSlider adds a motorized linear axis to the SO-101 arm using a 20 × 20 mm V-slot aluminum rail, a wheeled carriage, and one additional STS3215 servo. The project provides 3D-printable mounts and LeRobot plugins for teleoperation, dataset recording, and velocity or position control of the slider. See its [bill of materials and build guide](https://github.com/pham-tuan-binh/leslider#1-bill-of-materials).

<img src="media/leslider.jpg" alt="Operator controlling an SO-101 arm on the LeSlider rail" title="Frame from the LeSlider demo by pham-tuan-binh · Apache-2.0" width="500">

#### Price:

Estimated ~$40 for the main slider hardware ([STS3215 servo](https://www.waveshare.com/product/st3215-servo.htm), [500 mm rail](https://www.crcibernetica.com/2020-v-slot-aluminum-extrusion-500mm/), and [wheeled carriage](https://www.zyltech.com/pre-assembled-gantry-carriage-kit-for-2020-v-groove-extrusion/)); fasteners and 3D-printed parts cost extra.

---

<a id="catalog-so-frame"></a>

### [LiveKit SO-Frame](https://github.com/livekit-examples/so-frame)

A benchtop evaluation frame for an SO-101 on a [LeSlider](#catalog-leslider) linear axis, with overhead and wrist cameras. The build uses 9.5 m of 20 × 20 mm T-slot extrusion, brackets, handles, and CNC-cut panels. LiveKit provides [Onshape CAD](https://cad.onshape.com/documents/e30ffd8480ec1a7673eb62f7/w/bb71304b5f8bcda7c376a401/e/bfa112e7dd1062bab3fa5a65), a [bill of materials with panel cutting files](https://github.com/livekit-examples/so-frame#bill-of-materials), plus [URDF, MuJoCo, and USD models](https://github.com/livekit-examples/so-frame#simulation) and [pick-and-place training and deployment tools](https://github.com/livekit-examples/so-frame#reinforcement-learning).

The enclosure extrusion is estimated at **€208**, excluding LeSlider and all other build costs.

<img src="media/so-frame.jpg" alt="SO-Frame simulation render showing the SO-101 on its sliding rail" title="Simulation render by LiveKit" width="500">

[Watch LiveKit’s physical rig demo](https://github.com/livekit-examples/so-frame/blob/main/assets/real.gif).

---

<a id="catalog-so101-toolchanger"></a>

### [chaseab/so101-toolchanger](https://github.com/chaseab/so101-toolchanger)

Passive 3D printed tool changer for the SO-101 follower arm. It has a master on the wrist, a coupler on each tool and a dock on the bench, and it locks with a 45 degree wrist roll. The master replaces the stock gripper body and reuses the gripper servo. One changer (master, one coupler and one dock) is 19 printed parts (22 pieces) plus bought hardware. The repo has the STL and STEP files, [build notes](https://github.com/chaseab/so101-toolchanger/blob/main/docs/BUILD.md), a [bill of materials](https://github.com/chaseab/so101-toolchanger/blob/main/docs/BOM.md) and the [raw test logs](https://github.com/chaseab/so101-toolchanger/tree/main/data).

Two gripper tools have been made for it so far: GT1, the first gripper, and FR1, a fin-ray gripper with printed TPU fingers that bend around whatever it grabs, which sits in its own dock. Every tool uses the same 3 part coupler, so making a new tool is mostly designing the tool body on top of that coupler (the coupler CAD is in the repo as build123d code). On Nov 2 the arm ran 100 scripted pick and put-back cycles with one tool: 100/100.

<img src="media/so101-toolchanger.png" alt="SO-101 arm attached to the FR1 fin-ray gripper in its dock" title="Photo by Chase Bonfiglio · CC BY 4.0" width="500">

#### Price:

No full build cost listed. [BOM.csv](https://github.com/chaseab/so101-toolchanger/blob/main/docs/BOM.csv) has pack prices for some of the bought parts, and the SO-101 arm itself isn't included.

Hardware designs: CERN-OHL-W-2.0. Code: GPL-3.0-or-later. Docs and data: CC BY 4.0.

---

<a id="catalog-so-arm-screwdriver"></a>

### [jackvial/assembler0](https://github.com/jackvial/assembler0/tree/main/packages/assembler0-hardware)

A screwdriver attachment and camera mount for the SO-ARM.

<img src="media/so-arm_screwdriver.png" width="500">

---

<a id="accessories"></a>

<a id="catalog-koch-screwdriver-camera-mount"></a>

### [jackvial/koch_robotic_arm_screwdriver](https://github.com/jackvial/koch_robotic_arm_screwdriver)

A **screwdriver attachment** (mounted on Dynamixel XL330-M288-T) and **camera mount** for the Koch robotic arm.

<img src="media/koch_screwdriver_camera_mount.png" width="500">

<a id="common-accessories--add-ons"></a>

<a id="task-kits"></a>

## Task objects and grip materials

<a id="catalog-task-kit"></a>

### [cgreer/robot-task-kit](https://github.com/cgreer/robot-task-kit)

- "T" for push T task.
- A "toaster" with 2 pieces of "toast".
- A paper towel base & rod + paper towel roll.
- Cube.
- Ring.

<img src="media/task_kit.png" width="500">

---

<a id="catalog-huggingface-rectangular-prism"></a>

### [Hugging Face rectangular prism](https://github.com/jess-moss/koch-v1-1/tree/main/hardware/extras/STL)

<img src="media/huggingface_rectangular_prism.jpg" width="500">

---

<a id="other"></a>

<a id="catalog-silicone-rubber"></a>

### [Self-Fusing Silicone Rubber](https://www.3m.com/3M/en_US/p/d/b00011950/)
To increase friction on gripper.

<img src="media/silicone_rubber.png" width="500">

---

<a id="catalog-foam-tape"></a>

### [Foam Tape](https://www.amazon.com/s?k=Window%2BFoam%2BSeal%2BTape%2B1%2F2Inch%2BWide%2BX%2B1%2F2Inch)
Alternative to silicone rubber for increasing friction. You can add screws to avoid losing the foam tips.

<img src="media/foam_tape.jpg" width="500">

## Vision and teleoperation

<a id="catalog-open-arms-mini"></a>

### [pkooij/Open Arms Mini](https://github.com/pkooij/open-arms-mini)

3D-printable, Feetech-based leader arm with 7 DOF plus a gripper. Supported by LeRobot as `openarm_mini` and used to teleoperate bimanual OpenArm robots in [Hugging Face’s shirt-folding project](https://lerobot-robot-folding.hf.space/).

<img src="media/open-arms-mini.jpg" alt="Open Arms Mini leader arm with wrist strap" title="Open Arms Mini photo by pkooij" width="500">

**Price:** approximately €150 per leader arm / €300 per pair, excluding filament and screws.

See the [BOM and build instructions](https://github.com/pkooij/open-arms-mini#bill-of-materials).

---


<a id="camera-arms"></a>

<a id="catalog-cambot"></a>

### [open-thought/cambot](https://github.com/open-thought/cambot)

6-DOF camera arm for stereo vision, compatible with a ZED Mini stereo camera. Includes a VR teleop system using WebXR for real-time head tracking from any compatible VR headset (tested with Meta Quest 3).

<img src="media/cambot.png" width="500">

#### Price:
~€110 (without camera)

---

<a id="catalog-lescan"></a>

### [OctaveKNG/LeScan](https://github.com/OctaveKNG/LeScan)

LeScan replaces the SO-101 Follower’s gripper with two 3D-printed parts that let the gripper servo tilt a 32 × 32 mm USB camera for 3D object reconstruction.

<img src="media/lescan.jpg" alt="CAD render of the LeScan camera holder and wrist adapter" title="CAD render by OctaveKNG" width="500">

**Price:** Not listed. With an existing arm and camera, you need [two prints](https://github.com/OctaveKNG/LeScan#two-parts-to-print), four M2 × 12 screws, four M2 nuts, four insulating spacers and a cable tie.

---

<a id="teleoperation"></a>

<a id="catalog-encoder-leader-arm"></a>

### [Matheshwaranpitchai/open-source-leader-arm](https://github.com/Matheshwaranpitchai/open-source-leader-arm)

A 3D-printed, six-joint leader arm with AS5600 encoders, an ESP32, and a LeRobot teleoperator plugin. Compatible with SO-10X.

<img src="media/encoder-leader-arm.jpg" alt="Encoder leader arm teleoperating a simulated SO-ARM" title="Frame from the open-source-leader-arm demo by Matheshwaranpitchai" width="500">

The [project BOM](https://github.com/Matheshwaranpitchai/open-source-leader-arm#bill-of-materials) lists **₹2,619 (about $27.45 USD)** in hardware, excluding 3D-printed parts, shipping, and taxes. CAD files, firmware, and assembly instructions are included.

---

<a id="catalog-finger-tracker"></a>

### [max-titov/finger-tracker](https://github.com/max-titov/finger-tracker)

Hardware that attaches to the back of your hand and fingertips that tracks 16 degrees of freedom. Compatible with [HOPEJr hands](#therobotstudiohopejr).


<img src="media/finger_tracker.png" width="500">

---

<a id="catalog-usb-foot-pedal"></a>

### USB foot switch FS2020

<img src="media/usb-foot-pedal.jpg" alt="FS2020 three-pedal USB foot switch and cable" title="FS2020 product photo" width="500">

A programmable USB HID foot switch keeps both hands on the robot or leader arms while controlling demonstration recording. A three-pedal PCsensor switch has been demonstrated with the SO-101 and LeRobot; it behaves as a keyboard and requires no changes to the recorder.

- **LeRobot recording:** map the pedals to Right Arrow (finish the episode), Left Arrow (re-record), and Escape (stop the session). See [George Igwegbe's hands-free episode control guide](https://www.georgeigwegbe.com/things/foot-pedal-for-lerobot/).
- **Linux configuration:** [rgerganov/footswitch](https://github.com/rgerganov/footswitch) can program compatible PCsensor switches. The documented three-pedal mapping is `footswitch -1 -S '4F' -2 -S '50' -3 -k esc`; set all three mappings in one invocation and verify with `footswitch -r`.
- **Flash ALOHA:** the [hand-guided recording workflow](https://github.com/JohnYao93/flash-aloha/blob/main/docs/hand_guided_recording.md) uses a foot switch to start/stop and review demonstrations. The [project hardware tutorial](https://docs.google.com/document/d/1GAxYQq6ppRNMVVDRZRWVP7z5HXIXlONxjdPNFYmqPC0/edit) lists the USB foot switch FS2020. The [Amazon listing](https://a.co/d/0hqOJtW5) is approximately **$37.50** per unit.
- **LeRobot rollout:** the [inference documentation](https://github.com/huggingface/lerobot/blob/main/docs/source/inference.mdx) also describes pedal input for supported rollout strategies via `--strategy.input_device=pedal`. This is separate from the keyboard-mapped recording workflow.

Verify the mappings on your installed software version before operating the robot. A USB foot pedal is not a safety-rated emergency stop.

---

<a id="cameras"></a>

### USB cameras


| Name                     | Price Range      | Link | Resolution | FPS  | Wide Angle                                   | Microphone |
|--------------------------|------------------|------|------------|------|----------------------------------------------|------------|
| Innomaker 1080P USB2.0    | ± $18, €16       | [Innomaker Link](https://www.inno-maker.com/product-category/products/uvc-cameras/low-cost/) | 1920×1080  | 30   | Fov(D) = 130° <br> Fov(H) = 103°              | No         |
| Innomaker 720p USB2.0     | ± $10, €14       | [Innomaker Link](https://www.inno-maker.com/product-category/products/uvc-cameras/low-cost/) | 1280×720   | 30   | FOV (D) = 120° <br> FOV (H) = 102°             | No         |
| Innomaker OV9281 USB 2.0  | ± $36, €42       | [Innomaker Link](https://www.inno-maker.com/product/u20cam-9281m/) | 1280×800   | 120  | FOV Up to 148°                               | No         |
| Vinmooog Webcam          | ± $14, €12       | [Amazon Link](https://www.amazon.nl/-/en/Microphone-Adjustable-Conference-Streaming-Compatible/dp/B0BG1YJWFN/) | 1920×1080  | N/A  | N/A                                          | Yes        |

#### More camera links
- https://www.amazon.co.uk/ELP-Conferencing-Fisheye-0-01Lux-Computer/dp/B08Y1KY5T9?th=1
- https://www.amazon.com/dp/B07CSJN2KH

## Motor guide

<a id="feetech-family"></a>

### Feetech

Hardware in this family uses **Feetech motors**—primarily the STS3215 series (7.4V and 12V variants), plus a higher-torque drop-in option (STS3250). These motors are popular for their balance between performance and cost. *(Note: all listed servos share the same external dimensions.)*

- **[STS3215 (7.4V)](https://www.feetechrc.com/74v-19-kgcm-plastic-case-metal-tooth-magnetic-code-double-axis-ttl-series-steering-gear.html):** Typically offers a stall torque of approximately **16.5 kg·cm at 6V**. This option is often sufficient for basic robotics applications.<br>
  *Est. unit price:* **~$14 / ~€12 / ~¥96 (RMB)**

- **[STS3215 (12V)](https://www.feetechrc.com/12v-30kg-metal-shell-metal-tooth-iron-core-motor-magnetic-coding-double-shaft-ttl-series-steering-gear.html):** Delivers around **30 kg·cm** of stall torque, providing increased power for more demanding tasks.<br>
  *Est. unit price:* **~$16.5 / ~€14 / ~¥110 (RMB)**

- **[STS3250 (12V)](https://www.feetechrc.com/en/562636.html):** Same form factor, but delivers around **50 kg·cm** of stall torque for higher-load joints and heavier end-effectors.<br>
  *Est. unit price:* **~$55 / ~€46.5 / ~¥380 (RMB)**

> _Prices are rough single-unit estimates (excluding shipping/taxes) and may vary by reseller and region._

The shared Feetech form factor can make some accessories and modules reusable across these projects; check each project for electrical and mechanical compatibility.

<a id="dynamixel-family"></a>

### Dynamixel

Hardware in this family uses Dynamixel servo motors, which are considered more of an industry standard than Feetech motors.

## Contributing

Interested in contributing? Please take a moment to review our [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to get started.

## Image credits

| Project | Image source and license |
| --- | --- |
| [Robonine SO-ARM 102](#catalog-so-arm102) | Robonine, [SO-ARM 102 project](https://github.com/roboninecom/SO-ARM-102). Original photo (1600 × 900 px), [CC BY 4.0](https://github.com/roboninecom/SO-ARM-102/blob/a62866a6d65efa4be7fd421e318ce8e649ac806a/DOCS-LICENSE.txt). |
| [AM-ARM200](#catalog-am-arm200) | [Banner](https://github.com/liyiteng/AM-ARM/blob/main/am-arm200/media/am-arm200-banner.png) by Li Yiteng and Wu Zhiyong, cropped and resized under [Apache-2.0](media/am-arm200.LICENSE.txt). |
| [SO-101 6-DoF variant](#catalog-so101-6dof) | [6-DoF render](https://github.com/rabhishek100/so101-6dof-and-extended-versions/blob/main/stl_files/so101_6dof/SO101_dof6_assembled_mod.png) by rabhishek100, [Apache-2.0](https://github.com/rabhishek100/so101-6dof-and-extended-versions/blob/main/LICENSE). |
| [SO-101 extended arm](#catalog-so101-extended) | [Extended-arm render](https://github.com/rabhishek100/so101-6dof-and-extended-versions/blob/main/stl_files/so101_extended/S101_extended_assembled_mod.png) by rabhishek100, [Apache-2.0](https://github.com/rabhishek100/so101-6dof-and-extended-versions/blob/main/LICENSE). |
| [Star Arm 102](#catalog-star-arm-102) | [Fashion Star product photos](https://fashionstar.com.hk/robot-arm/star-arm-102/) (102-LD, 102-HD and 102-FL from left to right). |
| [Nextis-AIRA-3D](#catalog-nextis-aira-3d) | Cropped frame from the [AIRA demo video](https://github.com/robertorobotics/Nextis-AIRA-3D/blob/main/media/aira_demo.mp4) by robertorobotics. The [project uses Apache-2.0](https://github.com/robertorobotics/Nextis-AIRA-3D/blob/main/LICENSE). |
| [Seeed reBot B601](#catalog-seeed-rebot) | Seeed Studio’s [DM](https://github.com/Seeed-Projects/reBot-DevArm/blob/main/media/v1.1.png) and [RS](https://github.com/Seeed-Projects/reBot-DevArm/blob/main/media/RS5_56.webp) renders, reproduced unchanged from the [CERN-OHL-W-2.0 project](media/rebot-b601.LICENSE.txt). |
| [OpenArm 2.0](#catalog-openarm) | Enactic’s [OpenArm 2.0 graphic](https://github.com/enactic/openarm/blob/main/website/static/img/hardware/openarm-2.0/general/openarm-2.0.png), resized and padded. The [source repository uses Apache-2.0](https://github.com/enactic/openarm/blob/main/LICENSE). |
| [Dual Scorpion](#catalog-dual-scorpion) | Screenshots from the [Dual Scorpion project video](https://www.youtube.com/watch?v=a1u_bPGSeXs). |
| [OpenAMRobot 2.0](#catalog-openamrobot) | [Front](https://github.com/openAMRobot/openamrobot-docs/blob/1d0cb43557b8e7a75f4c4971305313f61e151008/docs/assets/robot/openamrobot-2-front-three-quarter.png) and [rear](https://github.com/openAMRobot/openamrobot-docs/blob/1d0cb43557b8e7a75f4c4971305313f61e151008/docs/assets/robot/openamrobot-2-rear-three-quarter.png) renders © 2021–2026 OpenAMRobot (Botshare LTD) and contributors, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Resized and placed side by side. |
| [Microduck](#catalog-microduck) | Pollen Robotics, [Microduck press kit](https://pollen-robotics.com/microduck/press-kit/). The [original photo](https://pollen-robotics.com/assets/microduck/press/photos/microduck-playroom.jpg) was cropped with blurred side fill. |
| [LeLamp](#catalog-lelamp) | [Photo](https://github.com/humancomputerlab/LeLamp/blob/4a0ef2c7fedc1ddf8a1d48dc1dedb184938f2dac/docs/assets/images/README/lelamp_irl.jpg) by Human Computer Lab, resized and padded on 2026-12-01 under [GPL-3.0](media/lelamp.LICENSE). |
| [Grip4SO101](#catalog-grip4so101) | [Gripper illustration](https://github.com/XiujinLiu/Grip4SO101/blob/main/img/gripper_line.jpg) © 2025 Xiujin Liu, [MIT](https://github.com/XiujinLiu/Grip4SO101/blob/main/LICENSE). |
| [SO-ARM101 Suction Mount](#catalog-so-arm101-suction-mount) | [Image by mnaskret](https://github.com/mnaskret/soArm101_suctionMount/blob/main/docs/images/IMG_1895.JPEG), cropped and resized under [Apache-2.0](media/so-arm101-suction-mount.LICENSE.txt). |
| [ParaFlex Gripper](#catalog-paraflex-gripper) | Cropped and resized still from the [ParaFlex demo](https://github.com/FrederikHasecke/paraflex-gripper/blob/1ab50db74763c2b00b6c58332df1f78316a91136/media/images/hero-demo.gif) © 2026 ParaFlex Gripper contributors, [Apache-2.0](media/paraflex-gripper.LICENSE.txt). |
| [LeFlexiTac](#catalog-leflexitac) | [LeFlexiTac project image](https://tna001-ai.github.io/LeFlexiTac/assets/media/hero/leflexitac-cover.jpg). |
| [LeSlider](#catalog-leslider) | Cropped frame from the [LeSlider demo](https://github.com/pham-tuan-binh/leslider/blob/main/demo.gif) by pham-tuan-binh, [Apache-2.0](https://github.com/pham-tuan-binh/leslider/blob/main/LICENSE). |
| [SO-Frame](#catalog-so-frame) | [LiveKit’s simulation render](https://github.com/livekit-examples/so-frame/blob/907bc3182236acd0b815c633fabff25bf2dac138/simulation/assets/setup.png), cropped and resized. |
| [SO-101 tool changer](#catalog-so101-toolchanger) | Photo by Chase Bonfiglio of the docked FR1 fin-ray gripper with the arm attached, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). |
| [Open Arms Mini](#catalog-open-arms-mini) | [Photo by pkooij](https://github.com/pkooij/open-arms-mini/blob/main/images/openarm-mini2.jpg), resized and padded. |
| [LeScan](#catalog-lescan) | [CAD render by OctaveKNG](https://github.com/OctaveKNG/LeScan/blob/84b5b0b6c4dc249fb6e896ffdeb368ea85e6db4f/docs/neutre.jpg), cropped, resized and padded. |
| [Encoder leader arm](#catalog-encoder-leader-arm) | Frame from [Matheshwaranpitchai’s project demo video](https://github.com/user-attachments/assets/977a0b56-c7d2-4a90-b86a-445dd3963871). |
| [FS2020 USB foot switch](#catalog-usb-foot-pedal) | [FS2020 product photo](https://m.media-amazon.com/images/I/512a3fZdrdL.jpg). |
