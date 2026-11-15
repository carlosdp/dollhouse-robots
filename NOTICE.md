# Third-party notices

The Unitree G1 model geometry and portions of the MJCF definitions are derived
from assets published by Unitree Robotics and the MuJoCo Menagerie under the
BSD 3-Clause License:

- Copyright 2016-2023 HangZhou YuShu TECHNOLOGY CO.,LTD. ("Unitree Robotics")
- https://github.com/google-deepmind/mujoco_menagerie/tree/main/unitree_g1
- https://github.com/unitreerobotics/unitree_ros

The canonical Dollhouse variants add custom head joints, custom head and hand
geometry, collision definitions, actuator metadata, and retargeting metadata.
Those additions are covered by this repository's LICENSE.

The fixed dual-camera variant includes unchanged STL exports from
https://github.com/DollhouseRobotics/hardware:

- `parts/head-module/dual-camera-neck-mount.stl`, v4 derived from native
  `neck-adapter` object 422 in the September 25, 2026 head-module STEP export.
- `parts/head-module/camera-cover.stl`, exported from the user-supplied
  `neck-v2-camera-cover.step` without geometry edits.

`g1_body25_head2` includes `mask-head-no-neck.stl`, derived from the mask head v1
STL `parts/head-module/mask-head.stl` at hardware commit
`c56a2ba05b0a41ea1923626b20e339d2bd316706` (SHA-256
`08f24fb291cb858964d634333fa66ad0bd981ee902c4757e377be94bdc67a133`), itself
derived from the same head-module STEP's `neck-adapter` object 422. The neck root
and foot were removed with a planar cut at native Z=-123.0 mm, 0.34 mm above the
chin floor's underside, and the cut was capped flat with trimesh. The result is one
watertight body with SHA-256
`9acc0d4a342fe829f460513ee249faa495d1cfee39e98e368dda2d73b27e0d14`.

The original head-module CAD is from
https://cad.onshape.com/documents/bef14ae1bcdcb17e3ad8d1d6/w/94ac311f8769171e80bc9526/e/7203dcc260522014059f75d3.
The source paths and SHA-256 hashes are recorded in
`src/dollhouse_robots/unitree_g1/dual-camera-mount.json`. Mesh coordinates remain
in the native millimeter frame; MJCF applies the scale and assembly transforms.
