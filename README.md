# 中国旅游景区 · 3D 模型

用于「中国旅游景区 3D 导览」项目的地图投影渲染。

## 模型清单

| 文件 | 景区 | 面数 | 体积 | 贴图 | 说明 |
|---|---|---|---|---|---|
| `models/dayanta.glb` | 大雁塔（陕西·西安） | 30,147 | 2.38 MB | 3 张 2K | 完整模型 |
| `models/yueyanglou.glb` | 岳阳楼（湖南·岳阳） | 20,675 | 2.79 MB | 3 张 2K | 已裁掉底部红墙与底板，保留石砌台基 |
| `models/pearl.glb` | 东方明珠（上海·浦东） | 21,005 | 2.73 MB | 3 张 2K | 完整模型，含三条支撑腿；地图中按 `modelScale: 2` 放大显示 |

## 使用方式

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
new GLTFLoader().load('models/dayanta.glb', (gltf) => scene.add(gltf.scene));
```

模型为 **非 Draco** 压缩的标准 GLB，glTF 2.0，Y 轴朝上，底部对齐 y=0。

## 已知限制

1. **模型是薄壳**，背面可能缺失或法线翻转。渲染时请设置 `material.side = THREE.DoubleSide`，否则会看穿模型看到背景。
2. **为示意模型，不是实景测绘**。比例、细节均不作为任何形式的实物依据。
3. 岳阳楼的裁切是后处理结果：按 Y 轴质心裁掉了底部 13%（红墙 + 底板），切割面为开口。
4. 东方明珠高宽比约 8:1，是塔本身的比例；缩放时注意不要按宽度归一化，否则会变成针。

## 授权与合规提示

- 参考照片来自 Wikimedia Commons（CC BY-SA / CC BY 等开放许可），**本仓库不包含**这些原始照片，仅包含由它们生成的 3D 模型。
- 本项目地图使用的手绘省界数据不含审图号，公开部署需另行处理。
