# Browser-Local Layered `.PSD` Auto-Rigging Spec & EN/JA/ZH Layer Mapping Dictionary (2026)

Open technical reference for **0-byte browser-local 2D VTuber `.PSD` auto-rigging** — mapping **Photoshop / Clip Studio Paint / Cubism** layers (English, Japanese, and Chinese names, including split Left/Right eyes & brows) into a real-time **120fps WebGL2 rig** with 12 live parameter sliders, MediaPipe browser webcam tracking, OBS `#00FF00` chroma key, and standalone offline `.HTML` export.

- **Try the Free Browser PSD Auto-Rigger (EN)**: [VtuSnap AI VTuber Rigging Online ($0 Local .PSD Auto-Rig)](https://2dvtubermaker.com/vtuber-rigging-ai?utm_source=github.com)
- **無料ブラウザPSD自動リギング（日本語・クリスタ対応）**: [VtuSnap Live2D AI 自動モデリング・リギング（¥0・送信なし）](https://2dvtubermaker.com/ja/vtuber-rigging-ai?utm_source=github.com)
- **Interactive Spec Page (GitHub Pages)**: https://lihong397.github.io/browser-psd-auto-rig-spec/
- **Machine-Readable Dictionary**: [`psd-layer-role-dictionary.json`](./psd-layer-role-dictionary.json)

---

## 1. EN / JA / ZH Layer Name Auto-Mapping Table (13 Rig Slots)

Drop a Clip Studio Paint or Photoshop `.PSD` (up to 300 MB) without renaming layers — split Left/Right layers (`Eye White Left/Right`, `左目/右目`, `左眉/右眉`) are automatically merged per role in painter order while preserving pixel-aligned coordinates:

| Rig Slot (`role`) | Z-Order | English Patterns | Japanese Patterns (`クリスタ` / Cubism) | Chinese Patterns |
| :--- | :---: | :--- | :--- | :--- |
| `front_hair` | 60 | Front Hair, Bangs, Fringe, Side Hair | 前髪, 横髪, サイド髪 | 前发, 刘海, 侧发 |
| `back_hair` | 10 | Back Hair, Rear Hair, Long Hair | 後ろ髪, 後髪 | 后发 |
| `hair_tail` | 14 | Hair Tail, Twintail, Ponytail, Ahoge | ツインテ, ポニー, アホ毛 | 双马尾, 马尾, 呆毛 |
| `head_base` | 30 | Head Base, Face Base, Face Skin | 顔ベース, 顔, 輪郭 | 脸底, 脸部, 头底 |
| `eye_white` | 40 | Eye White, Sclera, Eyelash | 白目, まつげ, 開目 | 眼白, 睫毛 |
| `iris` | 44 | Iris, Pupil, Eyeball | 瞳, 黒目, ハイライト | 瞳孔, 虹膜 |
| `eyes_closed` | 46 | Eyes Closed, Blink, Smile Eye | 閉じ目, 閉目, まばたき | 闭眼, 眨眼 |
| `brows` | 56 | Eyebrow, Brows, Brow L/R | 眉, 眉毛, 左眉, 右眉 | 眉毛, 左眉, 右眉 |
| `mouth_closed` | 50 | Mouth Closed, Lip Line | 閉じ口, 口閉, 口元 | 闭嘴 |
| `mouth_open` | 52 | Mouth Open, Mouth Inside | 開き口, 口開, 口内 | 张嘴, 口内 |
| `body` | 20 | Body, Torso, Outfit, Neck | 体, 胴体, 衣装, 服 | 躯干, 身体, 服饰 |
| `accessory_head` | 70 | Cat Ear, Hat, Glasses, Ribbon | 猫耳, 帽子, 眼鏡, リボン | 猫耳, 帽子, 眼镜, 头饰 |
| `accessory_body` | 24 | Wing, Tail, Cape, Scarf | 羽, 尻尾, マント, マフラー | 翅膀, 尾巴, 披风, 围巾 |

---

## 2. Testing `.PSD` Layers Before Buying Live2D Cubism Pro (0-Byte Local Privacy)

1. **Zero cloud upload for unreleased debut art**: `ag-psd` parses the binary `.PSD` strictly inside browser memory (0 bytes leave the device — verifiable offline).
2. **Instant landmark calibration**: Alpha bounding boxes automatically locate `headCenter`, `headPivot`, `eyeL/R`, `irisL/R`, `browL/R`, `mouth`, and `mouthOpen`.
3. **12 live rigging & physics sliders**: Test Head Yaw (`ax`), Pitch (`ay`), Roll (`az`), Body Sway (`bx`), Eye L/R open, Gaze X/Y, Brow Height, Mouth Open/Form, Cheek Blush, Hair Spring Physics, Mesh Wireframe, and Exploded Layers before paying for Cubism Pro.
4. **Honest format note (`.HTML` + `.PSD` vs `.moc3`)**: Browser riggers do not export proprietary Live2D binary `.moc3` files. Instead, export a **permanent standalone offline `.HTML`** (0.3–0.6 MB, works in OBS Browser Source without internet or subscriptions) or use our Mode B AI splitter to export a **14–16 layer Cubism-ready `.PSD`**.

---

## 3. 2026 Browser & Auto-Rigging Tool Comparison

| Tool | Free Local `.PSD` Auto-Rig | 0-Byte Privacy | JA Layer Names | Chromebook / OBS Webcam | Offline `.HTML` | Pricing |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **[VtuSnap AI VTuber Rigging](https://2dvtubermaker.com/vtuber-rigging-ai?utm_source=github.com)** | **✅ Yes ($0)** | **✅ Local** | **✅ EN/JA/ZH** | **✅ Yes** | **✅ Yes (Free)** | **$0 PSD / ~$1.60–$2.81 flat PNG** |
| **Live2D Cubism 5 PRO** | ❌ Manual | ✅ Desktop | ✅ | ❌ Desktop | ❌ `.moc3` | Free capped / PRO ~$17–$19/mo |
| **Iki (Open-Source)** | ✅ | ✅ | ⚠️ Manual | ✅ | ❌ `.iki` | $0 MIT (CLI/MCP for flat image) |
| **Inochi2D** | ❌ Manual | ✅ Desktop | ✅ | ❌ Desktop | ❌ | $0 BSD-2 |
| **MyVTuber** | ❌ Cloud only | ❌ Cloud | ❌ | ✅ | ❌ | $19/mo (locks on cancel) |
| **Sumus / Berryon AI** | ❌ Cloud only | ❌ Cloud | ⚠️ Partial | ✅ | ⚠️ Berryon only | Credits / subscription |

---

## 4. Related Free VTuber Browser Tools (VtuSnap)

- [AI VTuber Rigging Online (EN)](https://2dvtubermaker.com/vtuber-rigging-ai?utm_source=github.com) / [Live2D AI 自動モデリング・リギング (JA)](https://2dvtubermaker.com/ja/vtuber-rigging-ai?utm_source=github.com)
- [Free Browser-Local Live2D PSD Checker (3-Level Audit + Free 16L Sample)](https://2dvtubermaker.com/tools/live2d-psd-viewer?utm_source=github.com)
- [AI Live2D Layer Splitter (14–16 Occlusion-Filled .PSD Layers)](https://2dvtubermaker.com/live2d-layer-splitter?utm_source=github.com)
- [Free VTuber Model Cost Calculator (2026 USD/JPY)](https://2dvtubermaker.com/tools/vtuber-model-cost-calculator?utm_source=github.com)
- [VtuSnap Official Site — 2D VTuber Model Maker](https://2dvtubermaker.com/?utm_source=github.com)
