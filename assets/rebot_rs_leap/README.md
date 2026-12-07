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


```xml
<joint name="j_hand_mount" type="fixed">
  <origin xyz="0.01172 -0.02518 0.11960" rpy="3.14159 -1.57080 0.00000" />
  <parent link="link6" />
  <child link="palm_lower" />
</joint>
```

## Licenses

- reBot meshes and URDF: CERN-OHL-W v2 (`meshes/LICENSE_reBot_CERN-OHL-W.txt`), © Seeed Studio.
- LEAP Hand meshes and URDF: MIT (`meshes/leap_hand/LICENSE_LEAP_Hand_MIT.txt`), © 2023 Ananye Agarwal (LEAP Hand, Shaw, Agarwal and Pathak, CMU).

Assembled by Matthew Kim, Dec 2026.
