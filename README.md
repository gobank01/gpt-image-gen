# gpt-image-gen

![gpt-image-gen — generate images from Claude Code via the Codex CLI](assets/hero.png)

A [Claude Code](https://claude.com/claude-code) skill that generates images from a
text prompt using the **Codex CLI's built-in `imagegen` tool** — it runs under your
logged-in ChatGPT account, so there is **no API key, no OpenAI Images API, and no
per-image billing**. It draws on your existing ChatGPT/Codex usage, exactly as if you
typed the prompt into the Codex TUI yourself.

Ships with a **34-category prompt gallery** (posters, UI mockups, anime, data-viz,
product/food, typography, Chinese text, and more) so the skill can adapt a proven
prompt pattern instead of guessing.

---

## 🇹🇭 สกิลนี้คืออะไร (ภาษาไทย)

**ปัญหา:** Claude Code สร้างรูปเองไม่ได้ อยากได้รูปทีต้องออกไปทำที่อื่นแล้วเอากลับมาแปะเอง

**สกิลนี้แก้ให้:** พิมพ์ภาษาไทยบอก Claude ว่าอยากได้รูปแบบไหน → Claude ไปสั่ง **Codex CLI** ทำรูปให้ → ได้ไฟล์กลับมาในโปรเจคเลย ไม่ต้องออกไปไหน

```
พี่: ทำรูปเยาวราชตอนกลางคืน แสงนีออน แนวหนัง 16:9
```

### ดีตรงไหน

| | |
|---|---|
| **ไม่ต้องมี API key** | ใช้บัญชี ChatGPT ที่ล็อกอิน Codex ไว้อยู่แล้ว |
| **ไม่เสียเงินต่อรูป** | ไม่ได้ยิงผ่าน OpenAI Images API เลย |
| **มีคลังพรอมต์ 34 หมวด** | โปสเตอร์ · UI mockup · อนิเมะ · กราฟข้อมูล · สินค้า/อาหาร · ตัวหนังสือ ฯลฯ |
| **สั่งเป็นภาษาพูด** | บอกขนาด สี อารมณ์ อัตราส่วน ได้เลย ไม่ต้องท่องคำสั่ง |

### ต้องมีอะไรก่อน

1. [Codex CLI](https://github.com/openai/codex) ติดตั้งแล้ว และ **ล็อกอินบัญชี ChatGPT** ที่สร้างรูปได้ (Plus/Pro)
2. Python 3.9 ขึ้นไป
3. Claude Code

### ติดตั้ง

```bash
git clone https://github.com/gobank01/gpt-image-gen.git ~/.claude/skills/gpt-image-gen
```

รีสตาร์ท Claude Code แล้วใช้ได้เลย — ขอรูปเมื่อไหร่มันเรียกเอง หรือพิมพ์ `/gpt-image-gen` ตรง ๆ ก็ได้

### ใช้ไม่ได้กับอะไร

แก้ไขรูปที่มีอยู่แล้ว · ลบพื้นหลัง · เรนเดอร์ตัวหนังสือ/หน้าจอเป็นรูป (ใช้ HTML→screenshot แทน)

📖 **คู่มือเต็มภาษาไทย → [USAGE.md](USAGE.md)** — ทุกแฟล็ก ตัวอย่างจริง เทคนิคเขียนพรอมต์ และวิธีแก้ปัญหา

---

## Requirements

- [Codex CLI](https://github.com/openai/codex) installed and **logged in** to a
  ChatGPT account with image generation (Plus/Pro).
- Python 3.9+
- Claude Code

## Install

Clone straight into your Claude Code skills directory:

```bash
git clone https://github.com/gobank01/gpt-image-gen.git ~/.claude/skills/gpt-image-gen
```

Restart Claude Code. The skill auto-triggers on any image-generation request, or
call it explicitly with `/gpt-image-gen`.

## Usage

Just ask in plain language:

```
generate an image of Yaowarat street at night, cinematic, neon reflections, 16:9
```

Or run the script directly:

```bash
python3 ~/.claude/skills/gpt-image-gen/scripts/gen_image.py "<prompt>" --out ~/Desktop/out.png
```

Useful flags: `--out <path>` (save location), `--ref <file-or-url>` (reference /
mockup image), `--verbatim` (use the prompt exactly, no auto-enrichment),
`--prompt-file <path>` (long prompts).

📖 **[USAGE.md](USAGE.md) — full guide (ภาษาไทย):** prerequisites, all flags,
real examples, prompt-writing tips, using the gallery, and troubleshooting.
See [SKILL.md](SKILL.md) for the agent-facing reference.

## How it works

```
your prompt  →  codex exec "<instruction + prompt>"
             →  codex's imagegen tool (model from ~/.codex/config.toml)
             →  PNG in ~/.codex/generated_images/  (copied to --out if given)
```

No seed, model-chosen dimensions — output isn't reproducible. If a result is
unusable, just rerun; it's cheap.

## Credits

The `references/` prompt gallery is adapted from
[wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) (MIT).

## License

MIT — see [LICENSE](LICENSE).
