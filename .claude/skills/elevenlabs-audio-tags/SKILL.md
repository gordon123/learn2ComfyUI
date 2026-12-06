---
name: elevenlabs-audio-tags
description: Writing text-to-speech prompts for ElevenLabs Eleven v3/v4 (and v4 Turbo) with audio tags — square-bracket delivery/emotion/sound-effect tags like [excited], [whispers], [mischievously]. Use this BEFORE writing or reviewing any narration script meant for Higgsfield generate_audio (model elevenlabs_v4, param "dialogue") or the ElevenLabs API directly, whenever the script needs emotion/delivery control, not just plain text. Also use when checking whether a tag someone already used (e.g. copied from another project's script) is a real, documented tag or an invented one — several past scripts in this repo's projects used tags that turned out not to be in ElevenLabs' own docs (e.g. [softly], [giggles]).
---

# ElevenLabs audio tags (Eleven v3 / v4 / v4 Turbo)

เขียน prompt สำหรับ text-to-speech ของ ElevenLabs โดยใส่ "audio tag" เป็นวงเล็บเหลี่ยม `[tag]` แทรกในข้อความ ตรงจุดที่อยากให้เสียงเปลี่ยนลีลา — รองรับทั้ง Eleven v3 และ v4 (แท็กเดียวกันใช้ได้ทั้งสองรุ่น), ElevenLabs แนะนำให้ใช้ v4 เพราะ follow tag ได้แม่นกว่า v3

ที่มา: ElevenLabs official docs — "How do audio tags work with Eleven v3 and v4?" + "Prompting Eleven v4" (best-practices guide) — ดึงมาตรงๆจากเพจ official (ผ่าน user paste เพราะ elevenlabs.io ไม่อยู่ใน network allowlist ของ sandbox นี้)

## กฎพื้นฐาน

- วงเล็บเหลี่ยม 1 คำ/วลี ก่อนหรือหลังประโยคที่อยากให้มีอารมณ์นั้น เช่น `[whispers] I never knew it could be this way.`
- **ไม่รองรับ SSML break tag** — ใช้ audio tag + เครื่องหมายวรรคตอน (เช่น `...` ellipsis) + โครงสร้างข้อความแทนการคุมจังหวะ/หยุด
- พิมพ์ตัวใหญ่ (CAPS) เพื่อเน้นเสียงหนักขึ้นได้ (เช่น "It was a VERY long day")
- Ellipsis (`...`) เพิ่ม pause/น้ำหนักให้ประโยค
- เสียงพากย์ (voice) ที่เคยมีดีลิเวอรีแบบนั้นอยู่ใน training data จะ follow tag ได้แม่นกว่า — เสียงที่ไม่เคยกระซิบ/ตะโกน ก็ยัง follow `[whispering]`/`[shouting]` ได้ใน v4 แต่ผลอาจไม่ perfect เท่า ควรทดสอบกับเสียงจริงที่จะใช้ก่อนใช้งานจริงเสมอ
- ระวัง tag ที่คลุมเครือระหว่าง "ดีลิเวอรีเสียง" กับ "sound effect" — เขียนให้ชัดว่าต้องการคุณภาพเสียงพูด (เช่น `[low, gravelly voice]`) ไม่ใช่เสียงประกอบ เพื่อลดโอกาส model ตีความผิด
- แท็ก "unique/special" (accent, [sings], [woo], [fart]) เป็น experimental — ผลลัพธ์ไม่ค่อย consistent ข้ามเสียง ต้องทดสอบก่อนใช้งานจริงจัง

## ลิสต์แท็กที่ยืนยันจาก official doc (ใช้ได้จริง ไม่ต้องเดา)

**Voice-related / emotion-delivery** (ลิสต์หลักของ v4):
`[laughs]` `[laughs harder]` `[starts laughing]` `[wheezing]` `[whispers]` `[sighs]` `[exhales]` `[sarcastic]` `[curious]` `[excited]` `[crying]` `[snorts]` `[mischievously]`

**Non-verbal** (จาก enhancer prompt list ของ ElevenLabs เอง — ใช้ได้เหมือนกัน):
`[chuckles]` `[clears throat]` `[short pause]` `[long pause]` `[exhales sharply]` `[inhales deeply]`

**Sound effects** (เสียงประกอบ ไม่ใช่ลีลาเสียงพูด):
`[gunshot]` `[applause]` `[clapping]` `[explosion]` `[swallows]` `[gulps]`

**Unique/special (experimental — ทดสอบก่อนใช้จริง)**:
`[strong X accent]` (แทน X ด้วยสำเนียงที่ต้องการ) `[sings]` `[woo]` `[fart]`

**เห็นในตัวอย่าง dialogue จริงของเพจ (ไม่อยู่ในลิสต์หลักแต่ใช้ได้)**:
`[giggling]` (ไม่ใช่ `[giggles]`) `[impressed]` `[delighted]` `[amazed]` `[warmly]` `[dramatically]` `[frustrated sigh]` `[happy gasp]`

**Directions เพิ่มเติมจาก enhancer prompt** (non-exhaustive, "infer similar contextually appropriate tags" ได้):
`[happy]` `[sad]` `[angry]` `[whisper]` `[annoyed]` `[appalled]` `[thoughtful]` `[surprised]`

## แท็กที่เคยใช้ผิด — เจอจริงจากการแก้สคริปต์

- `[softly]` — **ไม่มีอ้างอิง official เลยในเพจนี้** เคยถูกใช้ในสคริปต์หนึ่ง (อ้างว่า "เรียนรู้จาก artcraft project") โดยไม่ได้เช็คกับ doc จริง ควรเปลี่ยนเป็น `[thoughtful]` หรือ `[sighs]` แทนถ้าต้องการโทนจริงจัง/ผิดหวังเบาๆ
- `[giggles]` — เพจไม่ได้เขียนรูปนี้ ตัวอย่าง dialogue ของ ElevenLabs เขียน `[giggling]`
- บทเรียน: **อย่าสมมติว่าแท็กที่โปรเจกต์อื่นเคยใช้ (แม้จะ "อนุมัติแล้ว" ในโปรเจกต์นั้น) เป็นแท็ก official จริง** — เช็คกับ doc ก่อนทุกครั้งที่หยิบมาใช้ซ้ำข้ามโปรเจกต์

## วิธีเขียน prompt หลายคน (dialogue)

ใช้ endpoint "Create dialogue" / "Stream dialogue" กำหนด speaker แยกเสียงแต่ละคน ใส่ tag เฉพาะบรรทัดของ speaker นั้น:
```
Speaker 1: [excitedly] Sam! Have you tried the new Eleven v4?
Speaker 2: [curiously] Just got it! The clarity is amazing. I can actually do whispers now—
[whispers] like this!
```

## Model/API

- Model ID: `eleven_v4` (แนะนำ) หรือ `eleven_v3` — ทั้งสอง endpoint Create/Stream speech รองรับ
- Real-time: `eleven_v4_turbo` ก็รองรับ audio tag เหมือนกัน
- ผ่าน Higgsfield MCP: `generate_audio` model `elevenlabs_v4`, param `"dialogue"`, array ของ `{text, voice_id, voice_type}` — ใส่ tag ไว้ในตัว `text` ตรงจุดที่ต้องการ (ดูตัวอย่างการใช้งานจริงใน `projects/camera-angles-42/script_lines_v1.json` ของ repo `gordon123/artcraft_stack_design`, field `text_tagged` vs `text_display`)

## เมื่อเจอแท็กที่ไม่แน่ใจ

ถ้าสคริปต์/โปรเจกต์อื่นมีแท็กที่ไม่อยู่ในลิสต์ข้างบน — ห้ามเดาว่าใช้ได้ ให้:
1. เช็คในลิสต์นี้ก่อน (ครอบคลุม official voice-related + non-verbal + sound-effect + unique tags ที่ยืนยันแล้ว)
2. ถ้าไม่เจอ ให้บอก user ตรงๆว่า "ไม่เจอ official reference" แล้วเสนอแท็กใกล้เคียงที่ยืนยันแล้วแทน (เช่น softly→thoughtful/sighs)
3. ถ้า network allowlist ของ sandbox ไม่มี elevenlabs.io (มักเป็นแบบนี้) ให้ขอให้ user เปิดลิงก์ doc เองแล้วแปะเนื้อหามา หรือขอให้แก้ network policy ของ environment (ไม่ใช่สิ่งที่แก้ได้จากในเซสชัน)
