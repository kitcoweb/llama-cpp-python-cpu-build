# Local AI Lab: Windows CPU Build of llama-cpp-python

An unofficial, reproducible guide to setting up a CPU-based local AI environment on Windows, building `llama-cpp-python` from source, packaging a wheel, and publishing it as a GitHub Release.

> \*\*Unofficial community build.\*\* This repository is not affiliated with or endorsed by the upstream `llama-cpp-python` maintainers. The wheel is provided as-is. Review upstream licenses before redistribution.

## Published build

|Component|Value|
|-|-|
|Package|`llama-cpp-python`|
|Package version|`0.3.38`|
|Operating system|Windows x64|
|Wheel asset|`llama\_cpp\_python-0.3.38-py3-none-win\_amd64.whl`|
|Tested Python|CPython 3.11.9|
|Tested PyTorch|`2.16.0+cpu`|
|Backend|CPU|
|CMake flags|`GGML\_NATIVE=OFF`, `GGML\_AVX=ON`, `GGML\_AVX2=OFF`, `GGML\_FMA=OFF`, `GGML\_F16C=OFF`|
|Release|[v0.3.38-cpu-win64](https://github.com/kitcoweb/-llama-cpp-python-cpu-build/releases/tag/v0.3.38-cpu-win64)|

The original test system was a Windows x64 laptop with an Intel Core i5-5300U and 16 GB RAM. The wheel may run on other x64 CPUs that support the instructions used by this build. **AVX support is required by the selected build configuration.** A wheel filename alone cannot guarantee compatibility with every Python 3 version or CPU.

## 1\. Prerequisites

* Windows x64 and CPython 3.11 (3.11.9 was tested).
* Microsoft Visual C++ Redistributable x64: https://aka.ms/vc14/vc\_redist.x64.exe
* For building from source: Microsoft Visual Studio Build Tools with **Desktop development with C++**, MSVC x64 compiler and Windows SDK: https://visualstudio.microsoft.com/visual-cpp-build-tools/
* CMake and Ninja.
* A terminal using **Command Prompt (CMD)** syntax. Do not paste these commands into PowerShell unchanged.

**Note:** Commands below use `%USERPROFILE%` to refer to the current Windows user. They do not require a particular Windows account name. If your Desktop is redirected to OneDrive, choose another writable project directory and adjust the paths.

## 2\. Create a Python environment

Open CMD and run:

```cmd
if not exist "%USERPROFILE%\\Desktop\\AI-projects" mkdir "%USERPROFILE%\\Desktop\\AI-projects"
cd /d "%USERPROFILE%\\Desktop\\AI-projects"
py -3.11 -m venv .env
.env\\Scripts\\activate
python -m pip install --upgrade pip setuptools wheel
python --version
```

If `.env` already exists, do not recreate it; simply activate it.

## 3\. Install and test PyTorch CPU

```cmd
python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
python -c "import torch; print('Torch:', torch.\_\_version\_\_); print(torch.rand(2,2))"
```

On the original test environment, the command printed `Torch: 2.16.0+cpu` and a valid tensor.

### Troubleshooting: `DLL load failed while importing \_C`

The original installation initially reported:

```text
Microsoft Visual C++ Redistributable is not installed
ImportError: DLL load failed while importing \_C
```

Installing or repairing the official Microsoft Visual C++ Redistributable x64, then restarting Windows, resolved the issue in the tested environment. If the problem persists, inspect the specific missing DLL rather than repeatedly reinstalling Python or PyTorch.

## 4\. Why rebuild llama-cpp-python?

Importing `llama\_cpp` succeeded, but querying the native backend initially raised:

```text
OSError: \[WinError -1073741795] Windows Error 0xc000001d
```

`0xC000001D` indicates an illegal instruction. One possible cause is a native binary built with CPU instructions unavailable on the target machine. Rebuilding with conservative CPU flags was used to address this.

## 5\. Install build tools

Inside the active Python environment:

```cmd
python -m pip install cmake ninja
cmake --version
ninja --version
```

Install Visual Studio Build Tools with the **Desktop development with C++** workload. Then open **x64 Native Tools Command Prompt for VS** and check:

```cmd
cl
```

The compiler must be available in this prompt. Activate your existing Python environment in the same prompt:

```cmd
cd /d "%USERPROFILE%\\Desktop\\AI-projects"
.env\\Scripts\\activate
```

## 6\. Fix Windows long-path extraction failures

During source installation, pip encountered a deeply nested file path under `vendor\\llama.cpp\\ui\\...` and reported a possible Windows long-path limitation.

In an **Administrator CMD**, enable long paths:

```cmd
reg add "HKLM\\SYSTEM\\CurrentControlSet\\Control\\FileSystem" /v LongPathsEnabled /t REG\_DWORD /d 1 /f
reg query "HKLM\\SYSTEM\\CurrentControlSet\\Control\\FileSystem" /v LongPathsEnabled
```

Restart Windows. Then, in the build CMD session, use a shorter temporary directory:

```cmd
if not exist C:\\tmp mkdir C:\\tmp
set TEMP=C:\\tmp
set TMP=C:\\tmp
```

The `TEMP` and `TMP` changes affect only the current CMD session. Long-path support also depends on the application.

## 7\. Build llama-cpp-python for CPU

In **x64 Native Tools Command Prompt**, with `.env` activated:

```cmd
set CMAKE\_ARGS=-DGGML\_NATIVE=OFF -DGGML\_AVX=ON -DGGML\_AVX2=OFF -DGGML\_FMA=OFF -DGGML\_F16C=OFF
python -m pip install --no-cache-dir --no-binary=llama-cpp-python llama-cpp-python==0.3.38
```

The flags deliberately disable native CPU auto-optimisation, AVX2, FMA and F16C while retaining AVX. This is a compatibility-oriented build, not necessarily the fastest configuration.

### Verify the native backend

```cmd
python -c "from llama\_cpp import llama\_cpp; print(llama\_cpp.llama\_print\_system\_info().decode())"
```

The successful output on the original machine was:

```text
CPU : SSE3 = 1 | SSSE3 = 1 | AVX = 1 | BMI2 = 1 | LLAMAFILE = 1 | OPENMP = 1 | REPACK = 1 |
```

This confirms that the backend information call worked. It **does not** prove that a GGUF model can be loaded and used for generation; see the inference test below.

## 8\. Build a distributable wheel

Building a wheel **compiles from source again**; it does not export an already installed package. In the same build prompt:

```cmd
cd /d "%USERPROFILE%\\Desktop\\AI-projects"
.env\\Scripts\\activate
if not exist wheels mkdir wheels
if not exist C:\\tmp mkdir C:\\tmp
set TEMP=C:\\tmp
set TMP=C:\\tmp
set CMAKE\_ARGS=-DGGML\_NATIVE=OFF -DGGML\_AVX=ON -DGGML\_AVX2=OFF -DGGML\_FMA=OFF -DGGML\_F16C=OFF
python -m pip wheel --no-cache-dir --no-deps --no-binary=llama-cpp-python --wheel-dir wheels llama-cpp-python==0.3.38
dir wheels\\\*.whl
```

The actual published artifact is named:

```text
llama\_cpp\_python-0.3.38-py3-none-win\_amd64.whl
```

Always use the **actual** wheel filename from `dir`, rather than assuming the tag will be `cp311`.

## 9\. Test the wheel in a clean environment

```cmd
cd /d "%USERPROFILE%\\Desktop\\AI-projects"
py -3.11 -m venv wheel\_test
wheel\_test\\Scripts\\python -m pip install --upgrade pip
wheel\_test\\Scripts\\python -m pip install "wheels\\llama\_cpp\_python-0.3.38-py3-none-win\_amd64.whl"
wheel\_test\\Scripts\\python -c "from llama\_cpp import llama\_cpp; print(llama\_cpp.llama\_print\_system\_info().decode())"
```

If your locally built wheel has a different filename, substitute that filename. Test on each intended target machine before relying on the build.

## 10\. Install the published wheel on another Windows machine

Download the wheel from the [GitHub Release](https://github.com/kitcoweb/-llama-cpp-python-cpu-build/releases/tag/v0.3.38-cpu-win64). In CMD, navigate to the directory containing the downloaded file:

```cmd
py -3.11 -m venv ai\_env
ai\_env\\Scripts\\activate
python -m pip install "llama\_cpp\_python-0.3.38-py3-none-win\_amd64.whl"
python -c "from llama\_cpp import llama\_cpp; print(llama\_cpp.llama\_print\_system\_info().decode())"
```

The wheel targets Windows x64. Its `py3-none` tag does **not** guarantee that the native DLL will run on every Python version or processor. CPython 3.11.9 was the tested Python version. Other Windows x64 CPUs require compatible instruction support, including AVX for this configuration. Install the appropriate Visual C++ runtime on the target machine.

## 11\. Test actual GGUF inference

After downloading a small, compatible GGUF model, replace the example path below with the actual model path:

```cmd
python -c "from llama\_cpp import Llama; m=Llama(model\_path=r'C:\\models\\model.gguf', n\_ctx=1024, n\_threads=4, n\_gpu\_layers=0); print(m('Hello', max\_tokens=32)\['choices']\[0]\['text'])"
```

This test was **not confirmed** in the original setup. Successful model loading and generation should be verified separately before claiming full inference compatibility.

## 12\. Save a reproducible environment manifest

```cmd
python -m pip freeze > requirements-working.txt
python -m pip show torch llama-cpp-python
python --version
```

Record the wheel filename, compiler version, build flags, Windows version, and successful tests. Do not publish secrets, personal files, virtual environments, or proprietary models.

## 13\. Publish documentation and a wheel on GitHub

Install Git and [GitHub CLI](https://cli.github.com/), then authenticate:

```cmd
gh auth login
gh auth status
```

Inside a **clean repository directory containing this README.md**:

```cmd
git init
git add README.md
git commit -m "Document Windows CPU build"
```

Set your Git author name and email first if Git reports `Author identity unknown`. To create a new remote repository (only if it does not already exist):

```cmd
gh repo create llama-cpp-python-cpu-build --public --source . --remote origin --push
```

For an existing repository, configure the correct remote and push normally. **Never use `git push --force` just to bypass an unexpected error.**

To upload the wheel as a Release asset from a directory containing the wheel:

```cmd
gh release create v0.3.38-cpu-win64 "llama\_cpp\_python-0.3.38-py3-none-win\_amd64.whl" --repo kitcoweb/-llama-cpp-python-cpu-build --title "llama-cpp-python 0.3.38 CPU Windows x64" --notes "Unofficial Windows x64 CPU build; tested with Python 3.11.9; AVX enabled and AVX2 disabled."
```

**This release already exists** in the linked repository. Do not run `gh release create` again for the same tag. Use `gh release view` to inspect it, or `gh release upload` when adding a new asset to an existing release.

## Troubleshooting summary

|Symptom|Likely issue / next step|
|-|-|
|`torch.\_C` DLL load failure|Install or repair the Microsoft Visual C++ Redistributable x64; check missing dependencies.|
|`0xc000001d` when calling llama.cpp|Check CPU instruction compatibility; consider a conservative source build.|
|`cmake` not recognised|Install CMake and verify PATH / active environment.|
|`cl` not recognised|Use the x64 Native Tools Command Prompt with MSVC installed.|
|pip `No such file or directory` in nested source paths|Enable Windows long paths and shorten `TEMP` / `TMP`.|
|`README.md` missing from Git|Save the file in the repository root before `git add`.|
|Git author identity unknown|Configure `user.name` and `user.email`.|
|GitHub CLI not authenticated|Run `gh auth login`.|

## References

* [Python downloads](https://www.python.org/downloads/)
* [PyTorch installation](https://pytorch.org/get-started/locally/)
* [llama-cpp-python upstream](https://github.com/abetlen/llama-cpp-python)
* [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)
* [Visual Studio C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
* [Windows long path limitations](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation)
* [GitHub CLI](https://cli.github.com/manual/)
* [GitHub Releases documentation](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)

## Project status

|Item|Status|
|-|-|
|Python 3.11.9 environment|Verified|
|PyTorch 2.16.0+cpu import and tensor|Verified|
|llama.cpp backend information|Verified|
|Wheel published to GitHub Release|Verified|
|Clean-environment wheel installation|Not yet confirmed|
|GGUF model inference|Not yet confirmed|

Maintained by the community repository owner. All trademarks and upstream project names belong to their respective owners.

