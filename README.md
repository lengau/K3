# K3

> **Warning:** This work (kernel patches, driver adaptations, Mesa fixes, packaging, and documentation) is largely AI-generated with minimal human oversight. Use at your own risk.

Tracker and documentation for improving Ubuntu Linux support on the SpacemiT K3 (Framework Laptop 13 / FML13V05).

## Installation

### 1. Add the PPA and install kernel, firmware, GPU, and VPU packages

```bash
sudo add-apt-repository ppa:lengau/k3-devel
sudo apt update
sudo apt install linux-k3-lengau linux-firmware-bxm-4-64-mc1 k3x-vpu-firmware mesa-vulkan-drivers-k3-devel qcom-va-driver k3-graphics-env
```

Reboot into the `linux-k3-lengau` kernel. Once booted, `vainfo --display drm` should report H.264, HEVC, and VP9 VA-API profiles via `powervr_drv_video.so` -> `qcom_drv_video.so`.

### 2. Enable hardware graphics and VA-API video decoding in Snaps (e.g. Firefox)

Install the `lengau-mesa-2604-powervr` content snap (which bundles the PowerVR Vulkan/Zink stack and `qcom_drv_video.so`, and sets `LIBVA_DRIVER_NAME=qcom`) and connect it in place of `mesa-2604`:

```bash
sudo snap install --edge lengau-mesa-2604-powervr
sudo snap disconnect firefox:gpu-2604 mesa-2604:gpu-2604 || true
sudo snap connect firefox:gpu-2604 lengau-mesa-2604-powervr:gpu-2604
sudo snap connect firefox:camera
```

(`firefox:camera` is required so the confined snap can open `/dev/video0` for the Linlon V5276 VPU.)

## Development

**Target PPA:** [`~lengau/+archive/ubuntu/k3-devel`](https://launchpad.net/~lengau/+archive/ubuntu/k3-devel)

| Component | GitHub | Launchpad Git | Launchpad Recipe / Snap |
| --- | --- | --- | --- |
| **Linux kernel** (`k3-hmp` / `k3-vpu`, `amvx`) | [`lengau/linux`](https://github.com/lengau/linux) | [`~lengau/+git/linux`](https://code.launchpad.net/~lengau/+git/linux) | [`linux-k3-lengau`](https://code.launchpad.net/~lengau/+recipe/linux-k3-lengau) |
| **Mesa** (PowerVR BXM-4-64 Vulkan + Zink, `toasted-powervr`) | [`LoweRAM/mesa`](https://github.com/LoweRAM/mesa) | [`~lengau/+git/mesa-k3`](https://code.launchpad.net/~lengau/+git/mesa-k3) | [`mesa-k3-daily`](https://code.launchpad.net/~lengau/+recipe/mesa-k3-daily) |
| **Graphics environment** (`k3-graphics-env`, `main`) | — | [`~lengau/+git/k3-graphics-env`](https://code.launchpad.net/~lengau/+git/k3-graphics-env) | — |
| **VA-API driver** (`qcom-va-driver`, `master`) | [`LoweRAM/qcom-va-driver`](https://github.com/LoweRAM/qcom-va-driver) | [`~lengau/mesa/+git/qcom-va-driver`](https://code.launchpad.net/~lengau/mesa/+git/qcom-va-driver) | [`qcom-va-driver`](https://code.launchpad.net/~lengau/+recipe/qcom-va-driver) |
| **GPU firmware** (`bxm-4-64-mc1`) | — | [`~lengau/+git/linux-firmware-bxm-4-64-mc1`](https://code.launchpad.net/~lengau/+git/linux-firmware-bxm-4-64-mc1) | [`linux-firmware-bxm-4-64-mc1`](https://code.launchpad.net/~lengau/+recipe/linux-firmware-bxm-4-64-mc1) |
| **`lengau-mesa-2604-powervr` snap** (`lengau-powervr`) | [`LoweRAM/mesa-2604`](https://github.com/LoweRAM/mesa-2604) | [`~lengau/mesa/+git/mesa-2604`](https://code.launchpad.net/~lengau/mesa/+git/mesa-2604) | [`lengau-mesa-2604-powervr`](https://launchpad.net/~lengau/+snap/lengau-mesa-2604-powervr) |
