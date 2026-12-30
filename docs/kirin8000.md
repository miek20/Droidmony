# Kirin 8000 (Mali-G610, CSF) — notes (draft)

State 2026-12-30: **diagnosis only**, no build yet. For a test fork of Droidmony.

## Device

- HUAWEI nova 14, model `TLR-LX9`, product `TLR-L49`, EMUI 14.2 (`EmotionUI_14.2.0`, Android 12 / SDK 31), kernel `5.10.43` (BiSheng).
- GPU: ARM **Mali-G610**, `arch v10` (Valhall CSF), `gpu_id 0xa8670000`, vendor driver `r42p0-01eac0`, node `/dev/mali0`, module `mali_kbase` (built-in).
- Vendor Vulkan is only `1.1.231` (too old for HarmonyOS) — irrelevant: Droidmony uses its own ICD (`vulkan.msh.so`, api_version `1.3.231`, PanVK).

## Symptom

- The container stops at **99 %, step 18/19 "Starting the GPU"**.
- Guest side: `render_service/mshvk: import of N bytes: -1000072003`, `NativeBufferUtils: vkAllocateMemory Fail`.
- `mesa.log` (`/data/log/mesa.log`), 28 179 lines, almost all of them:
  - `kbase: CSF driver, uAPI version 1.18, page_size=4096`
  - `panvk: gpu_id 0xa8670000 variant 0 arch v10 model Mali-G610 texture_features 0xc1ffff9e`
  - `kbase: KBASE_IOCTL_MEM_IMPORT failed: Not a tty; trying the MTK SLC layout` (14 055 ×)
  - `kbase: KBASE_IOCTL_MEM_IMPORT failed: Not a tty` (14 055 ×)

## Root cause

`_IOWR` encodes the **struct size** inside the ioctl command word. A vendor kbase that grows
`union kbase_ioctl_mem_import` makes Arm's 24-byte request match **no `case`** in `kbase_ioctl()`,
so the kernel returns **ENOTTY** ("Not a tty" is just `strerror(ENOTTY)`). This is the same class
of failure that `panvk-kbase-android` documented for MediaTek
(`worklogs/g615-dxvk/PROGRESS.md`: "the ioctl numbers are unchanged; the vendor grew the structs").

Measured on this device: Huawei's own `libGLES_mali.so` calls MEM_IMPORT with

```
0xC0208016  =  _IOWR(KBASE_IOCTL_TYPE=0x80, nr=22, size=32)
```

found at `.text` offset `0x92b720`:

```
92b720: mov  w1, #0x8016
92b730: movk w1, #0xc020, lsl #16
92b738: bl   ioctl@plt
```

Mesa/Arm sends `0xC0188016` (size **24**). Size differs → ENOTTY → no buffer imports → the
guest gets no memory → the boot never reaches step 19.

## Fix (in this branch)

`drivers/mali/kirin8000-mem-import.patch` extends the retry chain in Mesa
`src/panfrost/lib/kmod/kbase_kmod.c` : `kbase_kmod_import_dmabuf()` with a **third layout** —
Huawei's **32-byte** one — applied after `panvk-kbase-android`'s MTK (40-byte) retry (patch 186):

- 0 unknown · 1 Arm (24) · 2 MTK (40) · **3 Huawei (32)**.
- On failure it retries `nr 22` with a zeroed 32-byte struct; because the command is built with
  `_IOWR(KBASE_IOCTL_TYPE, 22, __typeof__(hreq))`, the word becomes `0xC0208016` — the vendor's own.
- It is wired into `drivers/mali/mali.sh`, applied right after `mali.patch`, exactly as
  `kirin990.patch` is wired into `kirin.sh`.

`static_assert(sizeof(hreq) == 32)` keeps the layout honest at compile time. The patch does not
touch Arm/MTK kernels: their first (or second) ioctl already succeeds.

Known-good precedent: issue #27 of `zenithblue-oss/panvk-kbase-android` (vivo X300, Mali-G1-Ultra,
v14): "24 bytes first, then 40 bytes with zeroed extras on ENOTTY".

## Test plan

1. Build `build/vulkan.mali.so` with `sh drivers/mali/mali.sh` plus this patch.
2. Put it into a container, run until the `"Starting the GPU"` step, read `/data/log/mesa.log`.
3. Pass = the log shows the **32-byte** import succeeding and the boot clears **step 18/19**.
