# shadertoy-cxx

A small, **platform-agnostic** C++17 library that renders
[Shadertoy](https://www.shadertoy.com) "Image" shaders. It carries no
windowing dependency of its own — the host project provides the surface
(Wayland, DRM/KMS, …) and a current context, and shadertoy-cxx does the rest.

It ships two interchangeable rendering back-ends, **gated independently** at
build time:

- **OpenGL ES 3.0** (`shadertoy::GlRenderer`) — for EGL hosts.
- **Vulkan** (`shadertoy::VkRenderer`) — renders into a swapchain; GLSL is
  compiled to SPIR-V at runtime so any shader loads without an offline step.

You can build with the GL back-end only, the Vulkan back-end only, both, or
neither (just the agnostic core).

## What it does

A Shadertoy Image shader is a single function:

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord) { /* ... */ }
```

shadertoy-cxx wraps that snippet into a complete fragment shader for the chosen
back-end, declaring the standard uniforms (`iResolution`, `iTime`, `iTimeDelta`,
`iFrame`, `iMouse`, `iDate`, `iSampleRate`, `iFrameRate`, `iChannelResolution`)
and the `iChannel0..3` samplers. A full-screen triangle is drawn and the shader
does all the work.

### Multi-pass programs

Real Shadertoy shaders can have a **Common** tab, up to four **Buffer** passes
(A–D, each double-buffered so it can read its own and other buffers' previous
frame — feedback), and an **Image** pass, each binding up to four channels. The
`ShaderProgram` model (`program.hpp`) captures this, and the JSON loader
(`loader.hpp`) builds one straight from a Shadertoy API/export `.json`:

```cpp
shadertoy::ShaderProgram prog;
shadertoy::LoadShadertoyJsonFile("shader.json", prog);
glRenderer.SetProgram(prog);   // buffers + common + texture channels
```

Channel support: **buffer** and **texture** (image files, via stb_image) are
rendered. **audio** channels (`mic`/`musicstream`) feed a live 512×2 FFT +
waveform texture when an audio back-end is compiled in (see below); without one
they — like **keyboard** channels — fall back to a black/zero texture (shaders
still compile and run, just without that input). Cubemap and volume channels
render (six-face cubemaps from the media dir; a procedural noise volume);
video/webcam inputs are unsupported.

Two mic-capture back-ends are available, each gated like the renderers:

| Back-end | Dependency | Meson | CMake | `config.hpp` |
|----------|------------|-------|-------|--------------|
| PipeWire | `libpipewire-0.3` | `-Dpipewire=enabled\|disabled` | `-DSHADERTOY_PIPEWIRE=ON\|OFF` | `SHADERTOY_HAVE_PIPEWIRE` |
| ALSA     | `libasound` (`alsa`) | `-Dalsa=enabled\|disabled` | `-DSHADERTOY_ALSA=ON\|OFF` | `SHADERTOY_HAVE_ALSA` |

The GL renderer lazily opens the default microphone the first time a shader
samples an audio channel. When both back-ends are compiled in, PipeWire is used
by default; set `SHADERTOY_AUDIO_BACKEND=pipewire|alsa|none` to choose (handy on
headless systems with no running PipeWire daemon, where ALSA is the working
path). ALSA opens the `default` capture device, overridable with
`SHADERTOY_ALSA_DEVICE` (e.g. `plughw:CARD=CODEC,DEV=0`). Hosts can override the
device entirely with `GlRenderer::SetAudioSource()` or suppress capture with
`GlRenderer::SetAudioEnabled(false)`.

`SetAudioSource()` takes a `shared_ptr`, so one capture can be fanned out to
several renderers — pass the same source to each and they share a single capture
and a single FFT (the analysis is computed once per capture batch and copied to
every consumer; `AudioSource::Fill()` is thread-safe). The caller owns an
injected source's lifecycle (`Start()` before rendering, `Stop()` when done); the
renderer only reads it. The lazily created default microphone is instead started
and stopped by the renderer.

By default each PipeWire mic source opens its own connection (context, core, and
thread loop). An app that already runs a PipeWire thread loop — typically because
it also drives video (camera/screen) streams — can instead create the source on
its own loop and core via `<shadertoy/audio_pipewire.hpp>`:

```cpp
#include <shadertoy/audio_pipewire.hpp>
// app owns `loop` (started) and `core`; the source makes a pw_stream on them
auto mic = shadertoy::MakePipeWireMicSource(loop, core);
```

so every audio and video stream in the process rides a single daemon connection
and a single thread, instead of one connection per source.

> The Vulkan back-end currently renders single-pass Image shaders; multi-pass on
> Vulkan is in progress. The OpenGL ES 3 back-end is fully multi-pass. Live audio
> capture is wired into the GL back-end (the real-time path); the Vulkan back-end
> still stubs audio channels.

## Layout

```
include/shadertoy/
  inputs.hpp         ShaderInputs, PushConstants, source wrapping (no GPU dep)
  gl_renderer.hpp    GlRenderer            (needs GLES3 at compile time)
  spirv_compile.hpp  CompileToSpirv()      (Vulkan back-end)
  vk_renderer.hpp    VkRenderer            (needs vulkan)
  config.hpp         generated: SHADERTOY_HAVE_GL / SHADERTOY_HAVE_VULKAN
```

## Build & install

### Meson

```sh
meson setup build              # auto-detects glesv2 / vulkan
meson setup build -Dvulkan=disabled    # GL-only
meson setup build -Dgl=disabled        # Vulkan-only
meson install -C build
```

### CMake

```sh
cmake -S . -B build            # SHADERTOY_GL / SHADERTOY_VULKAN default AUTO
cmake -S . -B build -DSHADERTOY_VULKAN=OFF
cmake --build build
cmake --install build
```

Both installs provide headers, a versioned shared library, a `shadertoy-cxx.pc`
pkg-config file, and CMake package config (`shadertoy-cxx::shadertoy`).

## Using it

### Meson consumer

```meson
shadertoy_dep = dependency('shadertoy-cxx',
    fallback: ['shadertoy-cxx', 'shadertoy_dep'])
```

### CMake consumer

```cmake
find_package(shadertoy-cxx REQUIRED)
target_link_libraries(my_app PRIVATE shadertoy-cxx::shadertoy)
```

### Sketch (EGL host)

```cpp
#include <shadertoy/gl_renderer.hpp>

shadertoy::GlRenderer renderer;
renderer.Init(shadertoy::DefaultImageShader());   // or LoadShaderFile(path)

// per frame, with a current GL ES 3 context:
shadertoy::ShaderInputs in;
in.res_x = width; in.res_y = height; in.time = seconds;
renderer.Render(in);
// host swaps buffers
```

The Vulkan path is symmetric via `shadertoy::VkRenderer::Create()`, where the
host supplies the instance extensions and a `create_surface` callback for its
window system.

## Runtime requirement (Vulkan back-end)

SPIR-V is produced at runtime by invoking `glslangValidator` or `glslc` (Vulkan
SDK / mesa tools). Override the binary with `SHADERTOY_GLSLANG` if needed.

## License

MIT — see [LICENSE](LICENSE).

The vendored nlohmann/json and stb_image, and glslang and SPIRV-Tools when they
are linked, are under their own licenses; their texts are in
[licenses/](licenses).  An install puts `LICENSE` and the texts that apply to
the build in `share/doc/shadertoy-cxx/`.  The bundled shaders are credited in
[shaders/CREDITS.md](shaders/CREDITS.md).
