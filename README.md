# Dear ImGui with DirectX 12 (Static SDL3 + Clang/LLD)

Minimal **Dear ImGui 1.93.1** (`imgui_impl_dx12` + `imgui_impl_sdl3`) and **DirectX 12** example in C++20 using static **SDL3 3.4.22** (SDL3 callbacks and native Win32 `HWND` via `SDL_GetWindowProperties()`), double-buffered flip-model swap chain, High-DPI scaling, and Clang/LLD (`clang-cl` / `lld-link`, MSVC, static `/MT` runtime with zero external DLL dependencies) in VSCodium (CMake Presets + Ninja + clangd + CodeLLDB) on Windows.

Step-by-step [Guide](https://ivan-enzhaev.github.io/tutorials/sdl3-dx12/windows/imgui-dx12-sdl3-static-clang-msvc-cpp-vscodium).

![Screenshot](screenshots/imgui-dx12-sdl3-static-clang-msvc-cpp-vscodium.png)
