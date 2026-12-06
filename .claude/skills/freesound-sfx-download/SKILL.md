---
name: freesound-sfx-download
description: Download real sound effects / background audio from FreeSound (CC0-licensed) for use in video clips — no MCP server, no package install, just curl + the FREESOUND_API_KEY environment secret. Use whenever a clip needs SFX/bg audio gimmicks (pops, whooshes, ambience, foley) and Epidemic Sound or another paid catalog isn't reachable from this sandbox's network allowlist. Also use when the user mentions "sfx-mcp", "sandraschi/sfx-mcp", or asks to search/download sound effects, even if no MCP tool for it is loaded in this session — that repo's server is NOT required for this.
---

# FreeSound SFX download (no MCP server needed)

ไม่ต้องรัน `sandraschi/sfx-mcp` server เลย — `freesound.org` และ `cdn.freesound.org` อยู่ใน network allowlist ของ sandbox นี้อยู่แล้ว (ต่างจาก `epidemicsound.com` ที่โดนบล็อก 403) ใช้ `curl` + env var `FREESOUND_API_KEY` ยิงตรง API ได้เลย 2 ขั้นตอน:

## ขั้นตอน

1. **เช็คก่อนว่ามี key ไหม**: `env | grep FREESOUND_API_KEY` — ถ้าไม่มี ให้บอก user ตรงๆ ว่า session/environment นี้ไม่มี `FREESOUND_API_KEY` ตั้งไว้ อย่าเดาหรือลองหาทางอื่น ขอให้ user เพิ่ม env var นี้เข้า environment configuration ของ session ก่อน (ดู apply ที่ https://freesound.org/apiv2/apply ถ้ายังไม่มี key เลย)

2. **ค้นหา**: 
```bash
curl -s "https://freesound.org/apiv2/search/text/?query=<คำค้น>&page_size=5&fields=id,name,duration,previews,license,tags&token=${FREESOUND_API_KEY}"
```
กรอง `license` ให้เป็น `http://creativecommons.org/publicdomain/zero/1.0/` (CC0) เพื่อใช้ซ้ำได้โดยไม่ต้อง attribution — ปลอดภัยสุดสำหรับงานโปรดักชัน

3. **ดาวน์โหลด**: หยิบ URL จาก `previews.preview-hq-mp3` (หรือ `preview-hq-ogg`) ในผลลัพธ์ แล้ว curl ตรงจาก CDN — **ไม่ต้องใช้ token ตรงนี้**:
```bash
curl -s -o out.mp3 "https://cdn.freesound.org/previews/<prefix>/<id>_<user>-hq.mp3"
```
นี่คือไฟล์ preview คุณภาพสูง (ไม่ใช่ original lossless ที่ต้อง OAuth2) แต่เพียงพอสำหรับ SFX/bg ในคลิปส่วนใหญ่

## ข้อจำกัด

- Preview ที่ดาวน์โหลดได้แบบนี้เป็น mp3/ogg คุณภาพ preview ไม่ใช่ไฟล์ original (WAV/FLAC คุณภาพเต็ม) — ถ้าต้องการไฟล์ original ต้องทำ OAuth2 flow เต็มรูปแบบ (ซับซ้อนกว่านี้มาก ปกติไม่จำเป็นสำหรับ SFX สั้นๆ)
- เช็ค `license` field ทุกครั้งก่อนใช้งานจริง — ไม่ใช่ทุกไฟล์ใน FreeSound เป็น CC0 บางไฟล์ต้องใส่ attribution (CC-BY) หรือห้ามใช้เชิงพาณิชย์

## เมื่อ FREESOUND_API_KEY ไม่มีใน session/chat ใหม่

ถ้าเจอว่า session ปัจจุบันไม่มี key นี้ตั้งไว้ (ต่างจาก session ที่เคยมี) — **บอก user ตรงๆ ว่าไม่มี อย่าบอกว่า "ใช้ไม่ได้" เฉยๆ** ให้บอกว่าต้องเพิ่ม `FREESOUND_API_KEY` เข้า environment variables ของ session/environment นี้ก่อน (user เป็นคนตั้งค่านี้เองจาก claude.ai/code environment settings ไม่ใช่สิ่งที่ตั้งจากในแชทได้)

## อ้างอิง

- Key นี้เดิมทำไว้คู่กับ repo `sandraschi/sfx-mcp` (FastMCP server เต็มรูปแบบ มี search/download/tag/list_local/describe/play + webapp) — repo นั้นมีประโยชน์ถ้าต้องการ cache ไฟล์ลง SQLite/จัดการ library ถาวร แต่สำหรับงาน "ดึง sfx มาใช้ในคลิปด่วนๆ" วิธี curl ตรงด้านบนเร็วกว่าและไม่ต้องติดตั้งอะไรเลย
