<b>Steps:</b><br><br>
Add `version` to libraries in winecfg and install `d3dcompiler_47` & `vcrun2022` via either protontricks or stl

[Cyber Engine Steps](https://wiki.redmodding.org/cyber-engine-tweaks/getting-started/installing/linux-proton)
<br><br>
<b>Steam Arguments:</b> 
```bash
WINEDLLOVERRIDES="winmm,version=n,b" PROTON_HIDE_NVIDIA_GPU=0 PROTON_ENABLE_NVAPI=1 __NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia %command% --launcher-skip -skipStartScreen -modded
```
<br>
Current - Mostly unmodded

```bash
WINEDLLOVERRIDES="winmm" PROTON_HIDE_NVIDIA_GPU=0 PROTON_ENABLE_NVAPI=1 __NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia %command% --launcher-skip -skipStartScreen -modded
```