# Windows ARM64 / CUDA 13.5 Support Spike

**Status:** blocked at the CTranslate2 CUDA toolchain boundary; no CUDA-enabled Windows ARM64 artifact is claimed.

**Target branch:** `spike/windows-arm64-cuda135`  
**Baseline:** `main` at `62104884d8553be1c30bc88c157d82b2b8d0792b`

## Findings (checked 2026-12-31)

### 1. This repository's current Windows build is x64-only

- `.github/workflows/build-windows.yml` uses `runs-on: windows-latest`, Python 3.10 and the existing CUDA 11.8 / 12.2 / 12.8 matrix.
- The CUDA 12.8 environment installs the normal `ctranslate2>=4.5.0` package. It does not build CTranslate2 from source.
- The workflow's PyInstaller packaging therefore inherits the architecture and capabilities of the runner and installed CTranslate2 wheel.
- Keep this workflow and its current CUDA 12.8 artifact path unchanged while investigating ARM64.

### 2. CTranslate2 has experimental Windows ARM64 CPU support, not documented Windows ARM64 CUDA support

- CTranslate2 v4.9.3 introduced experimental Windows ARM64 build/CI support. The initial Windows ARM64 configuration uses OpenBLAS; INT8 compute types are not supported in that configuration.
- The upstream CTranslate2 Windows ARM64 CI job uses a native `windows-11-arm` runner and builds OpenBLAS + CTranslate2. It does not enable CUDA.
- Current CTranslate2 installation documentation lists Windows wheels as x86-64. It documents CUDA 12.x GPU execution for its Linux/Windows wheels, and separately documents CUDA source builds for Linux NVIDIA Jetson (AArch64). Jetson Linux instructions must not be treated as Windows ARM64 instructions.
- The latest checked CTranslate2 release is v4.9.5. The release history does not establish Windows ARM64 CUDA support.

### 3. CUDA 13.5's Windows compiler support table does not list native ARM64

NVIDIA's CUDA 13.5 Windows installation guide lists MSVC 195x / Visual Studio 2026, MSVC 193x / Visual Studio 2022 and MSVC 192x / Visual Studio 2019 as supported for **native x86_64**. It does not list native Windows ARM64 as a supported compiler target.

This is a concrete toolchain gap for building CTranslate2's CUDA C++ backend on Windows ARM64. It is not proof that no private/preview toolchain can ever work, but the public documentation currently does not provide a supported route.

### 4. PyTorch RTX Spark support does not prove CTranslate2 support

The PyTorch Windows-on-Arm page documents native Windows ARM64 CUDA wheels for RTX Spark, Windows 11 24H2+, NVIDIA driver R615+ and CUDA 13.5 runtime libraries. Faster-Whisper uses CTranslate2 as its inference engine, so those PyTorch wheels do not supply a CUDA-enabled CTranslate2 binary.

## Decision

Do **not** add an ARM64/CUDA 13.5 entry to the existing release matrix yet. CUDA 13.5 does list Windows ARM64 components, but the actual native MSVC + NVCC integration and CTranslate2 CUDA backend build/runtime remain unverified. A release target should wait until those are compiled, imported and exercised on native Windows ARM64.

Keep the x64 CUDA 12.8 build untouched.

## Spike plan

1. **Native platform inventory:** On the actual RTX Spark, confirm Windows 11 ARM64, native ARM64 Python, Visual Studio/MSVC target architecture, CUDA Toolkit 13.5 compiler availability and NVIDIA driver/runtime.
2. **CTranslate2 CPU baseline:** Build the upstream-supported Windows ARM64 CPU configuration (OpenBLAS/Ruy as appropriate) and verify the Python extension imports. This is a diagnostic baseline only, not the desired GPU deliverable.
3. **CUDA compiler probe:** Install/locate the CUDA 13.5 Windows ARM64 components and determine whether NVCC can compile a minimal native ARM64 `.cu` program using the native MSVC ARM64 host toolchain. Record exact component versions, commands and compiler errors.
4. **CTranslate2 CUDA spike:** Only if step 3 succeeds, attempt a minimal CTranslate2 source build with CUDA enabled and ARM64-compatible CPU backend options. Do not assume Linux Jetson flags or binaries are portable to Windows.
5. **Runtime proof on RTX Spark:** Verify `ctranslate2.get_supported_compute_types("cuda")`, instantiate a Faster-Whisper model with `device="cuda"`, transcribe a small known audio sample, check output correctness and confirm actual GPU utilisation.
6. **Packaging:** Only after runtime proof, create a separate ARM64 environment/workflow and artifact suffix (proposed: `windows_arm64_cu135`). Keep it isolated from the existing x64 CUDA 12.8 environment.

## Acceptance criteria for a CUDA-enabled release

- Native Windows ARM64 executable and Python extension (not x64 emulation).
- CTranslate2 reports CUDA compute types and successfully creates a CUDA translator.
- End-to-end Faster-Whisper inference produces valid subtitle output on RTX Spark.
- GPU utilisation is observed during inference; import-only or CPU fallback tests do not pass.
- PyInstaller output starts on a clean Windows ARM64 environment with documented runtime dependencies.
- Existing x64 CUDA 12.8 build remains unchanged and passes its current CI checks.

## References

- CTranslate2 releases: https://github.com/OpenNMT/CTranslate2/releases
- CTranslate2 installation/build documentation: https://opennmt.net/CTranslate2/installation
- CTranslate2 upstream CI (native Windows ARM64 CPU job): https://github.com/OpenNMT/CTranslate2/blob/master/.github/workflows/ci.yml
- NVIDIA CUDA 13.5 Windows installation guide/compiler support: https://docs.nvidia.com/cuda/cuda-installation-guide-microsoft-windows/
- NVIDIA CUDA 13.5 Update 1 component architecture matrix: https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/
- PyTorch Windows on Arm / RTX Spark support: https://pytorch.org/get-started/additional-platforms/

---
This document records a feasibility gate. It does not claim that Windows ARM64 CUDA 13.5 support has been implemented.
