P2 纸桥・下弦节点（静态模型）
=====================================
单位：模型以米（m）建模，1 m = 真实 1 m。

几何参数（与设计方案 P2 一致）：
  管外径 D      = 9.55 mm（展开宽 30 mm 卷成，双层壁厚 0.2 mm）
  弦管伸出     = 48 mm（每侧，实际为 100 mm 整管）
  斜杆长     = 130 mm，与弦管夹角 67.4°
  横梁伸出     = 45 mm（实际为跨 100 mm 的横梁）
  缠带         = 环形，大半径 9.2 mm，截面 1.5 mm

建模做法：
  1) 弦管、斜杆、横梁都是圆柱（bmesh create_cone, 48 边）。
  2) 斜杆端头用一个略大于弦管的圆柱做 BOOLEAN DIFFERENCE，
     得到贴合弦管外壁的鱼口（马鞍口）。
  3) 两根斜杆互相做一次 DIFFERENCE，切出中缝，避免穿模。
  4) 灯光：Sun 2.4 + Key 26W + Fill 10W；EEVEE，AgX，曝光 -1.25。

文件：node.blend / node.glb / node_iso|front|side|joint|exploded.png
注：.glb 里已含材质；Wrap_Band 是单独对象，不需要缠带时直接删掉即可。
