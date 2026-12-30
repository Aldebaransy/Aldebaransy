![Aldebaran — Forensics. A fingerprint on the glass of an opened phone.](assets/aldebaran.png)

I’m **Aldebaran**, a **forensic science student**. On the side, I explore digital forensics and build tools for things I enjoy, like reading manga in translation.

[GitHub](https://github.com/Aldebaransy) &nbsp; / &nbsp; [Repositories](https://github.com/Aldebaransy?tab=repositories) &nbsp; / &nbsp; [Followers](https://github.com/Aldebaransy?tab=followers)

## Inside the banner &nbsp; / &nbsp; 01

These are the first 24 bytes of the image at the top of this page. Each bar below represents one bit.

<picture>
  <source media="(max-width: 640px)" srcset="assets/mobile.svg">
  <img src="assets/header.svg" width="100%" alt="First 24 bytes of the banner, grouped by PNG signature, chunk length, type, width and height">
</picture>

**Can you tell how wide this banner is without displaying it?** The answer is in four bytes, starting at offset `0x10`.

<details>
<summary>Read the bytes and verify the file</summary>

The first eight bytes identify the PNG format. The first chunk, `IHDR`, stores the width and height as two big-endian integers.

| Offset | Hex | Value |
| --- | --- | --- |
| `0x10` | `00 00 08 7C` | 2172 px |
| `0x14` | `00 00 02 D4` | 724 px |

From the root of [this repository](https://github.com/Aldebaransy/Aldebaransy), inspect the original file with Python 3.

```python
from pathlib import Path
from hashlib import sha256

data = Path("assets/aldebaran.png").read_bytes()
print(data[:24].hex(" "))
print(sha256(data).hexdigest())
```

Expected SHA-256 for the original PNG

```text
b83b5ae3d1992ee94bde81ce3d7ec8abb5803c579d10ba38f88108a723f1adfc
```

A matching hash checks file integrity. It tells you nothing about whether the scene was real. This banner was generated with AI.

</details>

## Open source &nbsp; / &nbsp; 02

**[Sefirah Translate](https://github.com/KyokaCW/Sefirah-Translate)** &nbsp; · &nbsp; Chrome extension

I worked on detecting missed text in speech bubbles and preloading translations as you read. [Merged contribution · v0.7.1](https://github.com/KyokaCW/Sefirah-Translate/pull/1).

`JavaScript` &nbsp; `TypeScript` &nbsp; `React` &nbsp; `Next.js`

---

**Open to collaboration** &nbsp; / &nbsp; [@Aldebaransy](https://github.com/Aldebaransy)
