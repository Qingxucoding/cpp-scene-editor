# C++ 场景编辑器

在 Windows 上运行的交互式三维场景编辑器。C++11 软件光栅化流水线负责裁剪、三角形光栅化、深度测试和片元着色，SDL2 负责窗口、输入和帧缓冲显示，GLM 用于矩阵与向量运算。

## 演示

| 高度图地形与天空盒 | 鼠标拾取地形 |
| --- | --- |
| ![旋转视角观察高度图地形和天空盒](docs/demos/terrain.gif) | ![用鼠标与地形交互](docs/demos/terrain-picking.gif) |

| 加载与拖拽 OBJ 模型 | 角色沿地形移动 |
| --- | --- |
| ![加载并拖拽 OBJ 模型](docs/demos/model-placement.gif) | ![角色沿地形移动](docs/demos/character-movement.gif) |

动图由旧 `exercise` 仓库的录屏裁剪压缩而来。[完整演示视频](docs/demos/full-demo.mp4)

<details>
<summary>查看当前仓库样例的单帧截图</summary>

![软件光栅化渲染的样例场景](docs/demo.png)

</details>

## 我的贡献

- **天空盒渲染**。加载带六面纹理的环境网格，使用独立视图矩阵保留摄像机朝向，将天空盒片元置于远处深度。摄像机移动时背景保持稳定，场景物体可正常遮挡背景。
- **Blinn–Phong 局部光照**。在软件片元着色器中计算环境光、漫反射和半程向量镜面项，叠加带距离衰减的点光源，并将高动态范围颜色映射到显示范围。

项目起源于本科图形学团队作业，在 TinyRenderer 教学框架上扩展。完整编辑器还包括团队实现的高度图地形、射线与地形求交、OBJ 放置与拖拽、相机交互及角色地形跟随。历史材料使用过「OpenGL 场景编辑器」这一名称，本仓库的实现由 CPU 完成光栅化。

## 构建与运行

已用 Windows x64、Visual Studio 2022 的 C++ 工具、CMake 3.31 和 SDL2 2.30.12 开发包验证。解压 SDL2 的 VC 开发包，将下例的 `SDL2_DIR` 指向包含 `sdl2-config.cmake` 的目录。

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DSDL2_DIR=C:/deps/SDL2-2.30.12/cmake
cmake --build build --config Release
Set-Location build/Release
.\scene-editor.exe
```

构建后，SDL2 动态库和 `model/` 样例资源会复制到可执行文件旁。

| 操作 | 功能 |
| --- | --- |
| 右键拖动、滚轮 | 转动相机、缩放视图 |
| `F`，随后点击地形 | 选择 OBJ 文件并放置模型 |
| 左键拖动 | 拾取并移动已放置的模型 |
| `W` `A` `S` `D` | 移动角色 |
| `Esc` | 退出 |

模型文件及其材质、纹理应放在纯 ASCII 路径下，以兼容归档中的模型加载器。仓库内的 `model/light_blue.obj` 可作为导入样例。

### 单帧验证

在可执行文件目录运行以下命令。程序会渲染默认场景，写出 `666 × 500` 的 BMP 并退出。

```powershell
$env:SDL_VIDEODRIVER = 'dummy'
.\scene-editor.exe --render-frame demo.bmp
Remove-Item Env:SDL_VIDEODRIVER
```

## 源码与许可

| 路径 | 内容 |
| --- | --- |
| [`src/skyMesh.h`](src/skyMesh.h)、[`src/TRRenderer.cpp`](src/TRRenderer.cpp) | 天空盒、独立视图矩阵和深度处理 |
| [`src/TRShadingPipeline.cpp`](src/TRShadingPipeline.cpp) | 光栅化和 Blinn–Phong 片元着色 |
| [`src/mapMesh.h`](src/mapMesh.h)、[`src/main.cpp`](src/main.cpp) | 高度图地形、输入处理和编辑循环 |
| [`model/`](model/) | 随仓库提供的合成演示资产 |
| [`CMakeLists.txt`](CMakeLists.txt) | 构建和运行资源配置 |

教学框架的 MIT 许可见 [`LICENSE.txt`](LICENSE.txt)，GLM 的许可见 [`include/glm/copying.txt`](include/glm/copying.txt)。stb_image 与 tinyobjloader 的许可保留在各自头文件中，SDL2 由开发包提供。
