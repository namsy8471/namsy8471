# Siyoung Nam | C++ Engine / Core Systems / Rendering Pipeline

안녕하세요. C++ 기반 엔진 코어 시스템, 렌더링 파이프라인, 성능 최적화에 관심을 가지고 있는 남시영입니다.  
Hello, I am Siyoung Nam. I am interested in C++ engine core systems, rendering pipelines, and performance optimization.

---

## Core Interests

| KR | EN |
|---|---|
| C++ 엔진 프로그래밍 | C++ Engine Programming |
| 코어 시스템 / 런타임 구조 | Core Systems / Runtime Architecture |
| 객체 생명주기와 리소스 소유권 | Object Lifetime & Resource Ownership |
| 메모리 할당 및 재사용 | Memory Allocation & Reuse |
| 멀티스레딩 / 작업 분배 | Multithreading / Task Scheduling |
| CPU/GPU 성능 측정 | CPU/GPU Performance Measurement |
| 렌더링 파이프라인 내부 구조 | Rendering Pipeline Internals |
| Compute Shader / Native Graphics API | Compute Shader / Native Graphics API |

---

# Development Projects / 개발 프로젝트

| Priority | Project | KR Summary | EN Summary | Tech Stack | Key Result |
|---|---|---|---|---|---|
| 1 | [SoftwareRendererProject](https://github.com/namsy8471/SoftwareRendererProject) | C++17과 WinAPI 기반으로 직접 구현한 CPU Software Renderer입니다. Rasterization, Clipping, Z-Buffering, Phong Illumination, FXAA 등을 직접 구현했고, SSE 기반 자체 수학 라이브러리와 Intel TBB 기반 타일 렌더링, 메모리 재사용 구조를 적용했습니다. | A CPU-based software renderer implemented from scratch using C++17 and WinAPI. It includes rasterization, clipping, Z-buffering, Phong illumination, and FXAA, with SSE-based math optimization, Intel TBB tile rendering, and memory reuse strategies. | C++17, WinAPI, SSE, Intel TBB | 5~8 FPS → approx. 58 FPS |
| 2 | [DirectX11DemoForPortfolio_NSY](https://github.com/namsy8471/DirectX11DemoForPortfolio_NSY) | DirectX11과 HLSL을 활용해 그래픽스 파이프라인의 주요 기능을 구현한 렌더링 데모입니다. Phong Illumination, PCF Soft Shadow, Height Map Terrain, Hardware Instancing, Billboarding, Picking, Render Texture 기반 후처리 등을 구현했습니다. | A DirectX11 rendering demo implemented with C++ and HLSL. It includes Phong illumination, PCF soft shadows, height map terrain, hardware instancing, billboarding, picking, and render texture-based post-processing. | C++, DirectX11, HLSL | Native graphics API experience |
| 3 | [Unity_Portfolio](https://github.com/namsy8471/Unity_Portfolio) | Unity와 C#을 활용해 제작한 게임 포트폴리오 프로젝트입니다. 게임 오브젝트 구조, 캐릭터 제어, 게임 로직, UI 등 Unity 기반 게임 제작의 기본 흐름을 경험했습니다. | A game portfolio project developed using Unity and C#. Through this project, I experienced the basic workflow of Unity-based game development, including game object structures, character control, gameplay logic, and UI. | Unity, C# | Unity game development portfolio |
| 4 | [PuzzleSolvingAlgorithm_UnityProject](https://github.com/namsy8471/PuzzleSolvingAlgorithm_UnityProject) | Unity 환경에서 경로 탐색 및 퍼즐 해결 알고리즘을 구현한 프로젝트입니다. 게임 로직 안에서 알고리즘을 적용하고 시각적으로 검증하는 데 초점을 두었습니다. | A Unity project focused on pathfinding and puzzle-solving algorithms. The goal was to apply algorithmic logic inside a game environment and visually verify the results. | Unity, C# | Pathfinding / algorithm implementation |

---

# Research Projects / 연구 프로젝트

| Priority | Project | KR Summary | EN Summary | Tech Stack | Result / Publication |
|---|---|---|---|---|---|
| 1 | [OpenGL_Watermark](https://github.com/namsy8471/OpenGL_Watermark) | Unity Compute Shader 워터마킹 연구를 확장한 후속 연구입니다. C++20과 OpenGL 4.3 Compute Shader 기반으로 네이티브 벤치마크 프레임워크를 구축하고, GPU 시간 측정, ImGui 실험 UI, CSV 로깅, PSNR/SSIM/BER 평가 구조를 직접 구성했습니다. | Follow-up research extending my previous Unity Compute Shader watermarking study. I built a native benchmark framework using C++20 and OpenGL 4.3 Compute Shader, including GPU timing, ImGui-based experiment UI, CSV logging, and PSNR/SSIM/BER evaluation. | C++20, OpenGL 4.3, GLSL Compute Shader, ImGui | Published in JDCS |
| 2 | [DCTShaderWatermarking](https://github.com/namsy8471/DCTShaderWatermarking) | Unity URP 환경에서 Compute Shader를 활용해 실시간 워터마킹 파이프라인을 구현한 선행 연구입니다. LSB, DCT, DWT 워터마킹을 구현하고, Unity Profiler와 Python 자동화 스크립트를 통해 렌더링 부하와 화질 지표를 분석했습니다. | Initial real-time watermarking research using Compute Shader in Unity URP. I implemented LSB, DCT, and DWT watermarking methods and analyzed rendering overhead and image quality using Unity Profiler and Python automation scripts. | Unity URP, C#, HLSL Compute Shader, Python | Published in JDCS |

---

# Portfolio Flow / 포트폴리오 흐름

| Step | Project | KR | EN |
|---|---|---|---|
| 1 | Unity_Portfolio | Unity 기반 게임 제작 경험을 통해 게임 개발의 기본 흐름을 학습했습니다. | Learned the basic workflow of Unity-based game development. |
| 2 | DirectX11DemoForPortfolio_NSY | DirectX11을 통해 그래픽스 파이프라인과 네이티브 그래픽 API를 직접 다뤘습니다. | Worked with the graphics pipeline and native graphics API through DirectX11. |
| 3 | DCTShaderWatermarking | Unity URP Compute Shader를 활용해 실시간 렌더링 환경에서 워터마킹과 성능 측정을 연구했습니다. | Researched real-time watermarking and performance measurement in Unity URP using Compute Shader. |
| 4 | SoftwareRendererProject | 엔진 추상화 없이 렌더링 파이프라인과 CPU 최적화 구조를 직접 구현했습니다. | Implemented the rendering pipeline and CPU-side optimization without engine abstraction. |
| 5 | OpenGL_Watermark | Unity 연구를 OpenGL 4.3 Compute Shader 기반 네이티브 프레임워크로 확장했습니다. | Extended the Unity research into a native OpenGL 4.3 Compute Shader framework. |

---

# Repository Priority / 대표 레포지토리 우선순위

## Projects / 프로젝트

| Rank | Repository | Reason |
|---|---|---|
| 1 | [SoftwareRendererProject](https://github.com/namsy8471/SoftwareRendererProject) | C++17, WinAPI, SSE, TBB를 활용한 코어 시스템 / CPU 최적화 중심 프로젝트입니다. |
| 2 | [DirectX11DemoForPortfolio_NSY](https://github.com/namsy8471/DirectX11DemoForPortfolio_NSY) | DirectX11과 HLSL 기반 그래픽스 파이프라인 구현 경험을 보여줍니다. |
| 3 | [Unity_Portfolio](https://github.com/namsy8471/Unity_Portfolio) | Unity 기반 게임 제작 경험을 보여주는 게임 포트폴리오입니다. |
| 4 | [PuzzleSolvingAlgorithm_UnityProject](https://github.com/namsy8471/PuzzleSolvingAlgorithm_UnityProject) | Unity 환경에서 경로 탐색과 퍼즐 해결 알고리즘을 구현한 보조 프로젝트입니다. |

## Research / 연구

| Rank | Repository | Reason |
|---|---|---|
| 1 | [OpenGL_Watermark](https://github.com/namsy8471/OpenGL_Watermark) | Unity Compute Shader 연구의 후속 연구이며, C++20/OpenGL 4.3 기반 네이티브 프레임워크 경험을 보여줍니다. |
| 2 | [DCTShaderWatermarking](https://github.com/namsy8471/DCTShaderWatermarking) | Unity URP Compute Shader 기반 실시간 워터마킹 선행 연구이며, OpenGL 후속 연구의 기반입니다. |

---

# Summary / 요약

| KR | EN |
|---|---|
| 저는 렌더링 결과물 자체보다, 그 결과를 만들어내는 엔진 내부 구조와 코어 시스템에 더 큰 흥미를 느낍니다. | I am more interested in the internal engine systems that produce rendering results than in the visual output alone. |
| C++ 객체 생명주기, 메모리 재사용, 멀티스레딩, CPU/GPU 성능 측정, 네이티브 그래픽 API를 중심으로 엔진 코어 시스템 개발 역량을 쌓고 있습니다. | My main focus is building experience in C++ object lifetime management, memory reuse, multithreading, CPU/GPU performance measurement, and native graphics APIs for engine core system development. |
