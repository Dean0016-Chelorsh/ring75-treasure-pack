# RING75 魔法书店 · 财宝模型候选包

来源：`stylized_library.unitypackage`（7 件）与 `goldenmaskpackfreeversion_2026_25_5_04_04_00.unitypackage`（鹿王金面）。
仅作内部试玩/评审素材使用；原始授权（Unity Asset Store 作者条款）待核，**请勿公开再分发**。

## 内容

- `ring75-treasure-models/` — 每件一个文件夹：`Model/`（FBX + meta）、`Materials/`（URP 与 Built-In 两套 .mat）、`Prefabs/`（URP 与 Built-In 两套 .prefab）、`Textures/`；根目录 `清单.txt`。
- `ring75-treasure-renders/` — Blender Cycles 逐件渲染图（900×900），`00_全部八件_总览.png` 为 4×2 拼图。

## 八件一览（实测包围盒 = Blender 按 1 单位 = 1 米导入）

| 件 | 文件 | 材质 | 贴图 | 包围盒（米） |
|---|---|---|---|---|
| 01 古卷轴 | SM_Scroll_06.fbx | M_PropsSetE | T_PropsSetE | 0.75 × 0.23 × 0.24 |
| 02 黄铜罗盘 | SM_Compass.fbx | M_PropsSetD | T_PropsSetD | 0.25 × 0.23 × 0.08 |
| 03 精装古书 | SM_Book_05.fbx | M_PropsSetP | T_PropsSetP | 0.34 × 0.39 × 0.17 |
| 04 古董相机 | SM_Camera.fbx | M_PropsSetD | T_PropsSetD（与罗盘共用） | 0.41 × 0.31 × 0.38 |
| 05 鹿王金面 | Mask_Deer01.fbx | M_Golden Mask | T_GoldenMask_Color + T_GoldenMask_MetalicRoughness | 0.34 × 0.23 × 0.43 |
| 06 午夜留声机 | SM_Gramophone.fbx | M_Gramophone | T_Gramophone | 0.66 × 0.72 × 1.15 |
| 07 观星长镜 | SM_Telescope.fbx | M_Telescope | T_Telescope | 0.38 × 0.85 × 1.46 |
| 08 倒走的座钟 | SM_Clock.fbx | M_Clock | T_Clock | 0.72 × 0.71 × 1.23 |

## 已知问题

- 金面包内 `M_Golden Mask.mat` 的 `_MetallicGlossMap` 指向的 GUID `7918010c…` 在免费包里缺失（断链）。包内实际给的是 `T_GoldenMask_MetalicRoughness.png`（RGB 全白、Alpha 有灰度）。预览时按 金属度=1、粗糙度=该 Alpha 反相 处理。
- stylized_library 的 7 件各带 3 张贴图：AlbedoTransparency / Normal / MetallicSmoothness；材质分 URP 与 Built-In 两套。
