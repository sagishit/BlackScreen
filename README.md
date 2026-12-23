# BlackScreen

A tiny native Win32 application that displays an opaque, borderless black window.

## Features
- Native C++ Win32 API. No framework, package manager, network access, service, or third-party runtime.
- Full primary-display coverage, black `#000000`.
- `Esc` or `Alt+F4` closes the application.
- `WM_PAINT` and `WM_ERASEBKGND` maintain the black client area.
- Supports Windows 10 and Windows 11.

## Requirements
- Windows 10/11
- Visual Studio 2022 with **Desktop development with C++**
- MSVC v143 toolset and Windows 10/11 SDK

## Build
Open `BlackScreen.sln` in Visual Studio. Choose **Release** and **x64**, then select **Build > Build Solution**.

Or run from a Developer PowerShell / Developer Command Prompt:

```powershell
msbuild .\BlackScreen.sln /m /p:Configuration=Release /p:Platform=x64
```

Output: `build\x64\Release\BlackScreen.exe`.

## Run
Double-click `BlackScreen.exe`. Press `Esc` or `Alt+F4` to exit. The app does not change Windows display settings.

## Display behavior
The current implementation covers the primary display at its current resolution. It does not span all monitors. For a secondary display, launch a separately configured instance after adapting the target monitor selection to the desired display. It does not change resolution, brightness, sleep policy, or desktop configuration.

## Validation
The GitHub Actions workflow compiles the Release x64 target on a Windows runner. This environment has not been used to run the executable on Windows 10/11, so runtime rendering, resource use, and hardware-specific behavior still require validation on those systems.

## License
MIT. See [LICENSE](LICENSE).
