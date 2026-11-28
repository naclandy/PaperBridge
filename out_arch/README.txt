弓弦拱纸桥（拱形方案 P-ARCH-1）
================================
几何：跨 500 mm，矢高 120 mm（h/L=0.24），10 节间（节间 50 mm），
      两片拱肋间距 100 mm，9 榀竖吊杆，系杆（拉杆）直连两端支座。
构件：86 根 —— 拱肋 20、系杆 20、吊杆 18、横梁 11、横撑 9、侧斜撑 8。
      拱肋 3 层（W=38 mm，φ12.10 mm），吊杆/横梁单层。
质量：55.0 g（≈11.0 张 A4）
理论承重：297 N = 30.3 kg（强度控制）
承重比：η = 552（理想铰接口径 1080）

对照（同一套材料/判据/桥面模型）：
  Warren 桁架 P2 ：40.8 g / 393 N / 30 kg → η 981
  弓弦拱 P-ARCH-1：55.0 g / 297 N / 30 kg → η 552

结论：拱形在本项目里比桁架低约 44%。原因不是"拱不好"，
而是拱把全部荷载转成轴力后，轴力必须逐段穿过胶接节点；
纸管胶接只有 0.5 MPa，而纸本身抗拉 35 MPa —— 差 70 倍。
桁架下弦是整根受拉，力走纸不走胶；拱肋每 50 mm 一个胶接面，力必须走胶。

文件：arch_iso/front/side/crown.png、arch.blend、arch.glb
生成：python arch_scene.py  →  blender -b -P bl_arch.py -- arch_geo.json out_arch 1280
数值：python -c "import topo; topo.solve(dict(L=.5,width=.1,ov=.018,K=1,gusset=.1,deck_top=2,deck_bot=1,spacer=.01,defl_ratio=50,n_floor=1,n_strut=1,h=.12,panels=10,W=.038,n_chord=3,n_diag=2),'bow',verbose=True)"
