# Git Commands Cheat Sheet (restore, push --force, commit -v)

## 1) `git restore`

คำสั่งสำหรับ *กู้ไฟล์กลับไปสภาพก่อนหน้า* ตาม commit ที่ต้องการ

### ✅ กู้ไฟล์ทั้งหมดกลับไปตาม commit

```
git restore --source=<commit_hash> .
```

### ✅ กู้เฉพาะไฟล์

```
git restore --source=<commit_hash> path/to/file
```

### ใช้เมื่อไหร่?

* แก้ไฟล์พลาด
* อยากย้อนเฉพาะไฟล์ แต่ไม่แตะต้องประวัติ commit

---

## 2) `git push --force`

ใช้เพื่อ "บังคับ" ส่งประวัติใหม่ขึ้น GitHub หลังจากมีการ rewrite history

### ✅ ใช้หลังจากคำสั่งพวกนี้:

* `git reset --soft`
* `git reset --hard`
* `git rebase -i`

### ✅ คำสั่ง

```
git push --force
```

### ⚠️ ข้อควรระวัง

* จะเขียนทับประวัติบน remote
* เพื่อนร่วมงานที่ดึง branch นี้อยู่ อาจเจอ conflict

---

## 3) `git commit -v`

เปิดโหมด verbose ตอน commit เพื่อให้เห็น diff ของไฟล์ที่เปลี่ยนใน editor

### ✅ ใช้แบบนี้

```
git commit -v
```

### ประโยชน์

* เห็นว่ากำลัง commit อะไรอยู่
* เขียน commit message ได้แม่นกว่า

### หมายเหตุ

* ถ้าใช้ VS Code: กด **Ctrl+S** เพื่อ save แล้วปิดแท็บ → commit จะเสร็จ
* ถ้าใช้ `-m` จะไม่แสดง diff

---

## สรุปสั้น ๆ

| คำสั่ง             | ใช้ทำอะไร                           |
| ------------------ | ----------------------------------- |
| `git restore`      | กู้ไฟล์ ไม่แก้ประวัติ commit        |
| `git push --force` | อัปโหลดประวัติใหม่หลัง reset/rebase |
| `git commit -v`    | แสดง diff ตอนเขียน commit message   |

ถ้าต้องการเพิ่มตัวอย่างขั้นสูง เช่น restore เฉพาะ hunk, force-with-lease หรือ commit template บอกได้เลย!

---

# Full List of Commit Types

## feat

เพิ่มฟีเจอร์ใหม่ให้ระบบ

**ตัวอย่าง:**

```
feat: add system-log filtering by device type
```

## fix

แก้บั๊กหรือปัญหาที่เกิดขึ้นในระบบ

**ตัวอย่าง:**

```
fix: resolve crash when system-log query returns empty
```

## docs

แก้ไขเอกสาร เช่น README, wiki

**ตัวอย่าง:**

```
docs: update usage instructions for git commands
```

## style

แก้ไขโค้ดที่ไม่กระทบ logic เช่น spacing, semicolon, formatting

**ตัวอย่าง:**

```
style: format dashboard components for readability
```

## refactor

ปรับโครงสร้างโค้ด ไม่กระทบการทำงาน

**ตัวอย่าง:**

```
refactor: extract parseDate utility for reuse
```

## perf

ปรับปรุงประสิทธิภาพให้เร็วขึ้น

**ตัวอย่าง:**

```
perf: optimize system-log SQL query with proper indexing
```

## test

เพิ่มหรือแก้ชุดทดสอบ

**ตัวอย่าง:**

```
test: add test cases for device-detail API
```

## build

แก้ระบบ build เช่น Vite, Webpack, Turbo

**ตัวอย่าง:**

```
build: adjust Vite config for production chunk splitting
```

## ci

ปรับ workflow CI/CD เช่น GitHub Actions

**ตัวอย่าง:**

```
ci: fix node version matrix in workflow
```

## chore

งานจุกจิก ไม่กระทบฟีเจอร์

**ตัวอย่าง:**

```
chore: update dependencies and clean scripts
```

## revert

ย้อน commit ก่อนหน้า

**ตัวอย่าง:**

```
revert: undo incorrect system-log filter implementation
```

## merge

commit ที่เกิดจาก merge branch

**ตัวอย่าง:**

```
merge: merge feature/dashboard into main
```

## init

ใช้ครั้งแรกตอนตั้งโปรเจกต์

**ตัวอย่าง:**

```
init: project structure setup
```

## hotfix

แก้บั๊กด่วนใน production

**ตัวอย่าง:**

```
hotfix: fix runtime crash on device-detail endpoint
```

## release

ใช้ตอนตัดเวอร์ชันใหม่

**ตัวอย่าง:**

```
release: v1.3.0
```

## config

แก้หรือเพิ่ม configuration ของโปรเจกต์

**ตัวอย่าง:**

```
config: update eslint and prettier shared config
```

## security

อุดช่องโหว่หรือเพิ่มความปลอดภัย

**ตัวอย่าง:**

```
security: sanitize system-log inputs to prevent injection
```

## types

แก้ TypeScript types, interface, schema

**ตัวอย่าง:**

```
types: update DeviceDetailResponse interface
```

## assets

เพิ่ม/ลบ/แก้ไขไฟล์ static เช่น รูป, icon

**ตัวอย่าง:**

```
assets: remove unused dashboard icon set
```

---

# ✅ ตัวอย่าง Commit Message ระดับโปร (สวย ใช้งานจริงในโปรเจกต์ใหญ่)

```
feat: add advanced system-log filtering by device

- support filtering by deviceId and date range
- add server-side validation for empty inputs
- improve query speed by optimizing index
```

```
refactor: restructure device-detail component for reuse

- extract DeviceCard component
- remove duplicated API calls
- clean unused props and state
```

```
perf: optimize dashboard overview rendering

- memoize heavy components
- reduce unnecessary re-renders by 40%
```

```
chore: remove unused legacy folders
```

```
security: validate auth token before accessing device-detail API
```

```
types: update SystemLog schema for new fields
```
