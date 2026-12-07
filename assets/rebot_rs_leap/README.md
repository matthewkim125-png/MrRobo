# reBot B601-RS + LEAP Hand (robot description)

A combined URDF of Seeed's **reBot Arm B601-RS** with the stock parallel gripper removed and a **LEAP Hand (v1)** mounted on the J6 wrist flange. This is a first step toward a dexterous embodiment for EHSBench: the stock gripper can't uncap a tube or turn it to read a label.

![arm + LEAP hand in MuJoCo](media/hand_mounted.png)

## Contents

```
urdf/ReBot_Arm_RS_leap.urdf   6 arm joints + 16 hand joints (22 DOF), root = base_link
meshes/shared, meshes/visual  reBot RS meshes (from Seeed)
meshes/leap_hand              LEAP Hand meshes (from LEAP_Hand_Sim)
media/hand_mounted.png        render: reaching pose, open and curled fingers
```

## How it was built

1. Started from `Rebot_Arm_description/RS/urdf/ReBot_Arm_RS.urdf` in [Seeed-Projects/reBot-DevArm](https://github.com/Seeed-Projects/reBot-DevArm).
2. Removed the gripper: links `gripper_end`, `gripper_left`, `gripper_right` and joints `j_gripper_end`, `gripper_joint1`, `gripper_joint2`. J6 (`link6`) is now the last arm link.
3. Added the LEAP Hand from `assets/leap_hand/robot.urdf` in [leap-hand/LEAP_Hand_Sim](https://github.com/leap-hand/LEAP_Hand_Sim). Its root link is `palm_lower`, and its joints are named `"0"`–`"15"`. No names clash with the arm.
4. Joined them with a fixed joint:

```xml
<joint name="j_hand_mount" type="fixed">
  <origin xyz="0.01172 -0.02518 0.11960" rpy="3.14159 -1.57080 0.00000" />
  <parent link="link6" />
  <child link="palm_lower" />
</joint>
```

The palm's wrist-end face sits on the J6 flange plus a 10.5 mm adapter plate. The fingers point along `link6` +z. The palm faces down in a forward reach, which is the same rotation Seeed uses for its own gripper.

## Checks done (MuJoCo 3, CPU)

- It loads with 22 DOF and one root link, with no duplicate or dangling names.
- There's no arm–hand interpenetration in the reach pose.
- The fingers flex toward the palm.

## Not done yet / known issues

- **Not yet loaded in Isaac Lab / Isaac Lab-Arena.** Next step: on an RTX machine, convert it with Isaac Lab's URDF converter (`scripts/tools/convert_urdf.py`) and register it as an embodiment next to `franka_abs_ik`.
- **Which palm face bolts to the arm is an assumption.** LEAP's real arm mount is the per-arm "Palm Upper" part. If it attaches to a different face, only the `j_hand_mount` origin changes.
- **Mass:** LEAP's URDF sums to about 0.75 kg for the hand, while the real v1 hand is about 0.6 kg.
- **Collisions** use the full meshes. For stable physics in Isaac, swap them for simple primitives (capsules or cylinders).

## Licenses

- reBot meshes and URDF: CERN-OHL-W v2 (`meshes/LICENSE_reBot_CERN-OHL-W.txt`), © Seeed Studio.
- LEAP Hand meshes and URDF: MIT (`meshes/leap_hand/LICENSE_LEAP_Hand_MIT.txt`), © 2023 Ananye Agarwal (LEAP Hand, Shaw, Agarwal and Pathak, CMU).

Assembled by Matthew Kim, Dec 2026.
