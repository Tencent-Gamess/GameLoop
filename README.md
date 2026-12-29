# GameLoop `5.1.153.90` — 64-Bit Android Emulator Preflight Suite

**GameLoop** (`v5.1.153.90`, 64-bit AOW engine) pairs Tencent's desktop Android gaming environment with a read-only **PowerShell** diagnostics helper that audits host virtualization, memory headroom, DirectX+/OpenGL+ render modes, and DPI presets.

<img width="1440" height="900" alt="images1" src="https://github.com/user-attachments/assets/ebba1abf-adaa-444f-b844-51147bb59c51" />
<img width="1440" height="900" alt="images2" src="https://github.com/user-attachments/assets/7532e93f-86eb-44b2-9fa8-4b0b955e77dc" />

## 64-Bit AOW Engine & Smart Keymapping

- **Virtualization Check**: Inspects logical CPU cores and host RAM before selecting 4-core / 8-core engine allocations for 90/120 FPS mobile titles.
- **DirectX+ & OpenGL+ Tuning**: Recommends discrete-GPU rendering modes, anti-aliasing caps, and clean 1080p/1440p virtual display DPI profiles.
- **Zero-Touch Diagnostics**: Runs completely read-only and prints a structured JSON profile suitable for configuring GameLoop Engine Settings manually.
<img width="1440" height="900" alt="images3" src="https://github.com/user-attachments/assets/1e68c253-9389-412c-bbe0-207afaf017b4" />
<img width="1440" height="900" alt="images4" src="https://github.com/user-attachments/assets/47d1df6d-a5ac-4d5c-b3a3-36f5b00a4202" />

## PowerShell Preflight Script Usage

```powershell
powershell -NoProfile -File scripts/Test-GameLoopHost.ps1 -Renderer DirectXPlus -TargetFps 90
```
<img width="1440" height="900" alt="images5" src="https://github.com/user-attachments/assets/164cd3f4-bb13-48aa-bdfc-6852063e6491" />
