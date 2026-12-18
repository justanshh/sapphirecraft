<p align="center">
  <img src="media/banner.webp" alt="SapphireCraft — 261 个模块，268 个特效，12 个分类，约 1,500 个预设，65 个转场">
</p>

# SapphireCraft

**面向 [EffectCraft](https://effectcraft.studio) 的洁净室（clean-room）、纯 CPU 电影级特效套件。**

261 个发布模块 · 268 个特效 · 12 个分类 · 约 1,500 个命名预设 · 65 个转场

[**下载最新版本**](https://github.com/justanshh/sapphirecraft/releases/latest) · [安装指南](INSTALL.md) · [全部特效](docs/effects.md) · [更新日志](CHANGELOG.md)

[English](README.md) · **简体中文** · [हिन्दी](README.hi.md) · [Español](README.es.md) · [日本語](README.ja.md) · [العربية](README.ar.md)

---

SapphireCraft 把剪辑师常用的电影质感带进 EffectCraft：辉光、光束、极光、闪光、胶片损伤、颗粒、划像等，全部以独立的 WebAssembly 模块提供。它在你现有的 CPU 上运行，一步安装，每个特效都有命名预设和完全可编辑的 **Custom** 模式。

无需 GPU。无需脚本。无需外部素材。不含 Boris FX 的代码、预设或素材。

## 包含内容

| | |
| ---: | --- |
| **261** | 发布模块 |
| **268** | 特效（12 个分类） |
| **约 1,500** | 命名预设 |
| **65** | 转场 |
| **0** | 需要 GPU |

- 每个特效都是独立的 `.wasm` 模块（WebAssembly ABI 2），带命名预设和完整的滑块参数。
- 名称以 `S_` 开头，整套特效在菜单中按字母顺序归在一起。
- 特效以 **Custom** 模式添加，从各自的中性默认值开始，而不是第一个命名外观。
- 随时间变化的特效（抖动、闪烁、胶片损伤、光扫）在拖动时间轴时会动起来。
- 保守的内存占用和降分辨率处理让 CPU 上的预览保持流畅。

本版本包含 268 个特效中的 261 个。其余 7 个是需要宿主导入的时间类特效，详见[已知限制](#已知限制)。

## 分类

| 分类 | 特效数 |
| --- | ---: |
| Adjust（调整） | 8 |
| Blur & Sharpen（模糊与锐化） | 19 |
| Color Correction（色彩校正） | 15 |
| Composite（合成） | 1 |
| Distort（变形） | 38 |
| Generate（生成） | 27 |
| Keying（抠像） | 4 |
| Light（光照） | 25 |
| Render（渲染） | 3 |
| Stylize（风格化） | 53 |
| Time（时间） | 10 |
| Transition（转场） | 65 |
| **总计** | **268** |

每个特效的说明见 **[docs/effects.md](docs/effects.md)**（英文）。

## 安装

1. 从 [Releases](https://github.com/justanshh/sapphirecraft/releases/latest) 下载 **`SapphireCraft-1.4.3.zip`**。
2. 解压。
3. 在 EffectCraft 中选择 **Effect ▸ Install Effect Plug-in Bundle (Folder)…**
4. 选择 **`Prism Suite Bundle`** 文件夹，即直接包含 `.wasm` 文件的那一层。

特效会以 `S_…` 出现在特效菜单中。升级、卸载和疑难解答见 **[INSTALL.md](INSTALL.md)**（英文）。

## 预设与 Custom

每个特效附带 5 到 8 个命名外观，以及可完整控制所有参数的 **Custom** 模式。

选择预设会在渲染时应用其数值。当前的 EffectCraft 宿主在选择预设时不会移动滑块，这是宿主限制，不是缺少控件。若要给控件打关键帧，请使用 **Custom**；命名预设拥有它所涉及的控件。

## 运行要求

- **EffectCraft 0.26 或更新版本**，支持 WebAssembly ABI 2。
- **仅需 CPU**，不需要 GPU、CUDA 或 Metal。
- 在 Windows 上测试；模块本身是可移植的 WebAssembly。

### 已知限制

- 7 个时间类特效需要宿主的 `ec.source_at` 导入，本版本未包含：`S_FreezeFrame`、`S_TimeDisplace`、`S_TimeAverage`、`S_TimeSlice`、`S_TimeWarpRGB`、`S_Trails`、`S_TrailsDiffuse`。
- 需要第二个图像输入（Z 深度、图层合成、遮罩匹配）或 Mocha 式跟踪的特效不包括在内。
- 选择预设暂时不会移动滑块（宿主限制）。
- 这些是基于公开行为描述做出的洁净室近似实现，不是任何商业产品的复制品。

## 洁净室说明

SapphireCraft 是独立实现。它不包含 Boris FX / Sapphire 的代码、预设、参数值、素材、缩略图或反编译二进制。它基于公开的行为描述和原创代码构建。

**SapphireCraft 与 Boris FX 没有隶属关系，也未获其背书或赞助。**

## 反馈

请提交 [issue](https://github.com/justanshh/sapphirecraft/issues)，并附上：

- 你的 EffectCraft 版本和操作系统，
- 特效名称和预设（或 Custom 设置），
- 你的预期和实际结果；如有可能，再附一帧画面或短视频。

## 许可

SapphireCraft 是**免费软件**：可免费下载并用于个人和商业项目。不得销售、更名或再分发修改后的构建。详见 [LICENSE](LICENSE)。

---

由 **Prism Studio** 制作。
