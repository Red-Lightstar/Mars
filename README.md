# 赤霄 · 火星冰穹生态基地
### ARSIA — MARS ICE-DOME OUTPOST ｜ 参赛主题：探秘火星 逐梦太空

一个可离线运行的实时三维交互场景 + 可编辑的 OBJ 模型文件。
打开即看：火星车自动巡线、星际飞船起飞—再入—着陆循环、风机与天线持续运转、
五套昼夜氛围、13 个可点击的系统介绍；着陆场的星际飞船每 5 分钟完成一次
「点火 → 起飞 → 飞离 → 返回 → 着陆」循环，浮空母舰每 2.7 分钟完成一次
「下降 → 开舱 → 放管道 → 电梯往返 → 收管道 → 爬升」循环。

---

## 一、怎么打开

| 文件 | 说明 |
|---|---|
| **index.html** | 双击用浏览器打开即可（Chrome / Edge / Firefox 均可）。**已经内联全部代码，不需要联网、不需要本地服务器**。 |
| **mars-base.obj** + **mars-base.mtl** | 三维模型文件（单位：米，Y 轴向上），可导入 3ds Max / Blender / C4D / SketchUp / Rhino 继续编辑。 |
| **src/** | 可编辑源代码（参数化建模 + 交互层）。 |
| **tools/** | 构建与导出脚本：重新生成网页、重新导出 OBJ、自检。 |

> 如果浏览器提示"已阻止本地文件"，把整个文件夹解压后用 Chrome 打开 index.html 即可；也可用 `python -m http.server` 起一个本地服务再访问。

---

## 二、操作说明

### 鼠标
- **左键拖动**：旋转视角
- **滚轮**：缩放
- **右键拖动**：平移
- **单击模型或标签**：弹出该系统的设计说明（数据 + 文字）
- **点击空白**：关闭说明卡片

### 右侧面板
**VIEW / 视角**（键盘 1–0）
1. 全景总览　2. 鸟瞰布局　3. 冰穹居住舱　4. 环形温室
5. **跟随火星车**（镜头跟着车走）　6. 着陆场　7. 能源塔　8. 监测站
9. 电梯井　0. **浮空母舰**（镜头跟随舰体升降）

**ATMOSPHERE / 环境**：黎明 · 正午 · 黄昏 · 夜幕 · 沙尘暴
切换的同时会改变太阳高度角、天空渐变、雾浓度、星空与基地灯光。

**DISPLAY / 显示**
- **结构透视 X**：隐藏冰壳与玻璃，只看骨架结构
- **热点标签 L**：显示/隐藏模型上的彩色标签
- **自动环绕 R**：镜头绕基地缓慢旋转

### 漫游（WASD）
- `W` / `S`：沿视线水平方向前进 / 后退
- `A` / `D`：左右平移
- `Q` / `E`：下降 / 上升
- `Shift`：加速 2.6 倍
- 手机：屏幕下方会出现方向键（触屏设备自动显示）
- **移动限制**：水平半径 ≤ 235 m、相机高度 6–150 m、视线目标高度 3–60 m，且不会穿到地面以下

### 快捷键
`1`–`8` 切换视角　`X` 结构透视　`L` 标签　`R` 自动环绕　`空格` 暂停动画　`Esc` 关闭说明

### 直接进入某个状态（便于演示 / 截图）
在地址栏后面加参数即可：

```
index.html#atmos=night&view=ship
index.html#view=top&atmos=noon
index.html#view=dome&xray
index.html#hotspot=rover
```

支持：`atmos = dawn|noon|dusk|night|storm`，`view = hero|top|dome|ring|rover|ship|energy|monitor`，
`xray`，`hotspot = dome|berm|ring|corridor|gate|energy|comm|icewell|rover|ship|pad|monitor`。

---

## 三、场景里有什么（12 个子系统，每个都可点击查看）

| 系统 | 关键设计 |
|---|---|
| 冰穹居住舱 | φ36 m 三角网壳 + 双层冰壳辐射屏蔽，55 kPa 类地大气，6 人 / 500 天 |
| 浮空母舰 | 118 × 34 m 双层装甲舰体，五台卧式推进舱；停泊 72 m，可下放三级伸缩管道 |
| 封闭电梯井 | 6.4 × 6.4 m 井筒，贯通罩顶平台与居住舱；轿厢行程 15 → 46 m |
| 环形温室 | r40 m 环形气密温室，1,260 m² 种植面积，36 组旋转种植床，食物自给率 68% |
| 加压连接廊 | 5 条独立气密廊道，可隔离失压 |
| 主气闸 | 双门互锁，4 min 泄压 + 风淋除尘 |
| 混合能源塔 | 86 kWp 光伏 + 3 台垂直轴风机 + 420 kWh 储能，12 kW 连续负载 |
| 深空通讯站 | 7 m Ka 波段抛物面，2 Mbps，地火单程时延 3–22 min |
| 冰矿钻探井 | 120 m 深取水，日产 240 L，水回收率 98.6% |
| 「祝融」巡视车 | 六轮独立驱动，2 m 岩芯钻取，续航 180 km（会沿路径自动巡线） |
| 星际运输飞船 | 30 m 可重复使用箭体，100 t 运力，26 个月窗口（会起飞—再入—着陆） |
| 着陆与加注场 | φ34 m 烧结场坪 + 4 座导流墙，CH₄/LOX 原位加注 |
| 地震与气象监测站 | 宽频带三分量地震计 + 气象桅杆，记录火星震与尘暴 |

---

## 四、源代码结构（可编辑）

```
src/
  world.js        参数化几何建模（~1000 行）：地形、穹顶、温室环、飞船、火星车……
  ui.js           交互层：渲染器、镜头、氛围、热点拾取、HUD
  index.html      页面结构与样式（内联后即为根目录的 index.html）
  three.min.js    three.js r128（离线副本）
  OrbitControls.js
tools/
  build.cjs       把 src 打包成单文件 index.html
  export_obj.cjs  导出 mars-base.obj + mars-base.mtl
  test_world.cjs  几何自检（网格数/三角面数/包围盒/120 秒动画）
  test_ui.cjs     交互层冒烟测试（DOM 桩件里跑 300 帧）
  render.cjs      CPU 光栅化预览器（无显卡环境出图用）
```

### 改尺寸 / 改布局
所有关键尺寸集中在 `src/world.js` 顶部的 `PARAMS`：

```js
var PARAMS = {
  dome:   { radius: 18, rings: 6, seg: 24 },   // 穹顶半径 / 环数 / 分段
  ring:   { radius: 32, tube: 4.4 },           // 温室环半径 / 管径
  pad:    { x: 6, z: 54, radius: 13 },         // 着陆场位置与大小
  ship:   { height: 30, radius: 4.2 },         // 飞船尺寸
  ...
};
```

改完执行：

```bash
node tools/build.cjs        # 重新生成单文件 index.html
node tools/export_obj.cjs   # 重新导出 OBJ
```

### 算法说明（对应评分中的"计算思维"）
- **重复循环**：穹顶三角网壳由经纬环带双重循环生成，并做边去重（`edgeKey` 集合）避免重复杆件
- **参数化函数**：`addStrut / addTube / triGeo / insetTri / m4` 统一处理"两点成杆""三角形向内收缩"等重复构造
- **数学指令**：`Math.sqrt`（抛物面方程 `y = r²/1.65D`）、`Math.pow`（起飞高度曲线 `210·u^1.9`）、`Math.sin/cos`（风成沙纹、台地噪声）、`Math.round`（轮辐阵列）
- **判断语句**：`heightField()` 按陨坑距离分段叠加碗形与坑缘；`smoothstep` 生成基地平台的平滑过渡
- **可复现随机**：`rng(seed)`（mulberry32）保证碎石分布每次重建完全一致
- **Catmull-Rom 样条**：火星车沿闭合曲线巡线，到站点自动减速（高斯权重）
- **几何合并**：同材质三角面合并为单个 BufferGeometry，draw call 从 ~700 降到 ~150

---

## 五、重新生成全部产物

```bash
node tools/test_world.cjs     # 几何自检
node tools/test_ui.cjs        # 交互层自检
node tools/build.cjs          # 生成 index.html
node tools/export_obj.cjs     # 生成 OBJ / MTL
```

---

*作品以"未来航天工程师与科学家"的视角设计：所有数字（人数、面积、功率、时延、回收率）都按可查证的工程量级设定，可在此基础上继续扩展。*

---

## 六、单体档案页（新增）

`units.html` 是独立的**单体展示页**（棚拍模式）：

- **「祝融」巡视车**：六轮独立驱动、摇臂-转向架悬架、24 条履齿、同位素电源 RTG、桅杆双目相机、五自由度机械臂与钻头、线缆
- **「赤霄」星际飞船**：46 m 不锈钢箭体、17 道环焊缝、背风面隔热瓦、4 片栅格舵、4 片襟翼、3 台真空版 + 6 台海平面版发动机
- **「赤霄」浮空母舰**：118 m 双层装甲舰体、四层阶梯尾楼与翼板、五台卧式推进舱（内壁导流叶片）、舰腹对接舱口、三级伸缩管道与对接卡箍

页面功能：转台旋转、部件标注（可点击看说明）、线框模式、尺寸标注、自动取景；右侧面板分组可点击折叠。
快捷键：`1` 巡视车 / `2` 飞船 / `3` 母舰 / `W` 线框 / `L` 标注 / `空格` 暂停旋转。

对应的模型文件：`rover.obj`+`rover.mtl`、`ship.obj`+`ship.mtl`。

---

## 七、参数化 CAD 源码（CadQuery）

`cad/arsia.py` 是同一件作品的**代码版**，可用 CadQuery 2.8 直接运行并导出 STEP：

```bash
pip install cadquery
cd cad
python arsia.py --out build --assembly
```

输出：

- `build/*.step` —— 12 个部件（terrain / dome / berm / ring / corridor_45·135·225·315 / gate / pad / ship / rover）
- `build/arsia_assembly.step` —— 总装（单实体，已验证 `isValid() == True`，总体积 58,267 m³）

代码组织：

| 函数 | 作用 |
|---|---|
| `terrain_disc` | 地基圆盘 |
| `ice_dome` | 半圆剖面旋转成壳 + `shell()` 抽壳 |
| `radiation_berm` | 梯形断面旋转成整圈，再按通道方位 `cut()` 出缺口 |
| `greenhouse_ring` | 圆截面 `revolve()` 成环 |
| `corridor` | 圆管 + 两端法兰，旋转到指定方位 |
| `airlock` | 气闸舱体 + 顶盖 |
| `landing_pad` | 场坪 + 导流凹槽 |
| `starship` | 等直段 + `spline()` 卵形船头，`revolve()` |
| `rover` | 切角车体（`fillet`）+ 6 轮 + 摇臂连杆 |

参数全部集中在 `PARAMS` 字典，改一处即可联动重建。
