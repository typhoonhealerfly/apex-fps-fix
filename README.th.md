<div align="center">

<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Apex FPS Fix — โปรแกรมฟรีสำหรับเพิ่ม FPS และปรับตั้งค่า Apex Legends บน Windows">
</a>

<h1>Apex FPS Fix — โปรแกรมฟรีสำหรับเพิ่ม FPS และปรับตั้งค่า Apex Legends</h1>

<p>
<b>Apex FPS Fix</b> คือ<b>โปรแกรมเพิ่ม FPS และปรับตั้งค่า Apex Legends</b> สำหรับ Windows 10 และ 11 ที่ใช้ได้ฟรีและเป็นโอเพนซอร์ส โปรแกรมช่วย<b>แก้ปัญหา FPS ตกและอาการกระตุก</b>ด้วยการปรับ <b>videoconfig.txt</b>, <b>launch options</b> และการตั้งค่าของ Windows ไม่กี่รายการ<br>
จากนั้นจะ<b>ล็อกไฟล์ config ไม่ให้อัปเดตซีซันมารีเซ็ตค่าอีก</b> ทุกการเปลี่ยนแปลงจะแสดงให้เห็นก่อนปรับ ถูกสำรองไว้ และคืนค่าได้ในคลิกเดียว ใช้สัญญาอนุญาต MIT ไม่ต้องสมัครบัญชี ไม่มีโฆษณา
</p>

<p>
<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases"><img src="https://img.shields.io/github/downloads/typhoonhealerfly/apex-fps-fix/total?style=flat-square&labelColor=171717&color=262626&label=downloads" alt="ยอดดาวน์โหลดทั้งหมดของ Apex FPS Fix"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-262626?style=flat-square&labelColor=171717" alt="สัญญาอนุญาต MIT"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-262626?style=flat-square&labelColor=171717" alt="Windows 10 และ Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <b>ไทย</b> &nbsp;·&nbsp;
<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest">เวอร์ชันล่าสุด</a> ·
<a href="#features">ฟีเจอร์</a> ·
<a href="#download-and-install">ติดตั้ง</a> ·
<a href="#anti-cheat-and-safety">Anti-cheat</a> ·
<a href="#faq">คำถามที่พบบ่อย</a>
</p>

<img src="assets/gifs/apply-fps-fixes.gif" width="92%" alt="ตัวอย่างการใช้ Apex FPS Fix: กด Apply 9 fixes แล้วการแก้ไขของ Apex Legends ถูกปรับทีละรายการ จากนั้นกด Undo เพื่อคืนการตั้งค่าเดิม">

</div>

---

<a id="at-a-glance"></a>
## ภาพรวม

| | |
|---|---|
| **คืออะไร** | โปรแกรมเพิ่ม FPS และปรับตั้งค่าที่ทำมาเพื่อ Apex Legends โดยเฉพาะ |
| **ราคา** | ฟรี ไม่มีเวอร์ชันเสียเงิน ไม่ต้องสมัครบัญชี ไม่มีโฆษณา |
| **สัญญาอนุญาต** | MIT โอเพนซอร์ส |
| **แพลตฟอร์ม** | Windows 10 และ 11 (64-bit) ใช้กับ Apex Legends จาก EA app หรือ Steam |
| **ข้อมูล** | ไม่เก็บข้อมูลการใช้งาน (telemetry) การเชื่อมต่อเครือข่ายอย่างเดียวที่มีคือการตรวจอัปเดตจาก GitHub Releases ซึ่งปิดได้ |
| **ฟีเจอร์หลัก** | การแก้ไข 9 รายการในคลิกเดียวพร้อมค่าประมาณก่อน/หลัง, ตัวแก้ไข `videoconfig.txt` ที่ล็อกเป็น read-only ได้, launch options ตาม refresh rate ของคุณ, benchmark ใน Firing Range ที่วัด 1% low, สำรองข้อมูลและคืนค่าในคลิกเดียว |
| **สิ่งที่เปลี่ยน / สิ่งที่ไม่แตะต้องเลย** | เปลี่ยน `videoconfig.txt`, launch options ที่คุณนำไปวางเอง, power plan ของ Windows, การบันทึกของ Game Bar, GPU scheduling และ DirectX shader cache ไม่ inject โค้ด ไม่อ่านหน่วยความจำของเกม ไม่ hook DirectX และไม่แก้ไขไฟล์เกม |
| **Anti-cheat** | Apex Legends ใช้ Easy Anti-Cheat และไม่มีส่วนไหนของโปรแกรมนี้แตะต้องโปรเซสของเกม ไม่มีเครื่องมือ third-party ตัวไหนรับปากอะไรแทน EA หรือ Respawn ได้ |
| **เป็นทางเลือกแทน** | ไกด์บน YouTube / Reddit ที่ต้องทำตามเอง, Razer Cortex, Hone |

<a id="contents"></a>
## สารบัญ

- [โปรแกรมนี้ทำอะไร](#what-it-does)
- [ฟีเจอร์](#features)
- [ดาวน์โหลดและติดตั้ง](#download-and-install)
- [เริ่มต้นใช้งานอย่างรวดเร็ว](#quick-start)
- [เปรียบเทียบกับไกด์และ booster ตัวอื่น](#comparison-with-guides-and-other-boosters)
- [ตัวอย่างการใช้งาน](#use-cases)
- [Anti-cheat และความปลอดภัย](#anti-cheat-and-safety)
- [การสำรองข้อมูลและการคืนค่า](#backup-and-restore)
- [คำถามที่พบบ่อย](#faq)
- [แผนการพัฒนา](#roadmap)
- [ร่วมพัฒนา](#contributing)
- [สัญญาอนุญาตและข้อจำกัดความรับผิดชอบ](#license-and-disclaimer)

<a id="what-it-does"></a>
## โปรแกรมนี้ทำอะไร

ไกด์เพิ่ม FPS ใน Apex Legends ส่วนใหญ่สรุปได้เป็นขั้นตอนเดิม ๆ ไม่กี่ข้อ: แก้ `videoconfig.txt` ใส่ launch options สองสามตัว เปลี่ยนการตั้งค่าของ Windows ไม่กี่อย่าง แล้วทำใหม่ทั้งหมดหลังแพตช์ซีซันถัดไป ส่วน Apex FPS Fix ทำขั้นตอนเหล่านี้ให้คุณ และแสดงให้เห็นชัดเจนว่าเปลี่ยนอะไรไปบ้าง

- **ทำมาเพื่อ Apex Legends โดยเฉพาะ** โปรแกรมอ่าน `videoconfig.txt` ปัจจุบันของคุณ รวมถึง GPU, VRAM และจอ แล้วแนะนำค่าที่เหมาะกับเครื่องของคุณ ไม่ใช่ preset กลาง ๆ ที่ใช้กับทุกเครื่อง
- **โปร่งใส** ทุกค่าจะแสดงในรูปแบบ *ค่าปัจจุบัน → ค่าที่แนะนำ* ก่อนจะเขียนอะไรลงไป ไม่มีอะไรซ่อนอยู่หลังปุ่ม "boost"
- **ย้อนกลับได้** มีการสำรองไว้ก่อนการเปลี่ยนแปลงทุกครั้ง และการตั้งค่าดั้งเดิมจากการใช้งานครั้งแรกจะไม่ถูกลบ
- **ฟรีและโอเพนซอร์ส** ใช้สัญญาอนุญาต MIT ไม่ต้องสมัครบัญชี ไม่มีโฆษณา และไม่เก็บข้อมูลการใช้งาน (telemetry)

บนเครื่องทดสอบที่ใช้ในภาพหน้าจอ (RTX 3070, Ryzen 7 5800X3D, จอ 240 Hz, 1080p, Firing Range) ค่าเฉลี่ยเพิ่มจาก **162 เป็น 214 FPS** และ 1% low เพิ่มจาก **88 เป็น 139 FPS** ผลของคุณขึ้นอยู่กับฮาร์ดแวร์และการตั้งค่าเดิมของคุณ

<a id="features"></a>
## ฟีเจอร์

<table>
<tr>
<td width="50%" valign="top">

### แก้ไขในคลิกเดียว พร้อมค่าประมาณก่อนและหลัง
หน้า Fixes แสดงการแก้ไข 9 รายการ เรียงตามผลที่ได้: เรนเดอร์ด้วย CPU ทุกคอร์ (`mat_queue_mode 2`), ปิด adaptive resolution, ลดเงาและ volumetric light, ตั้ง texture budget ให้พอดีกับ VRAM, ล้าง DirectX shader cache ให้ใหม่, ล็อก FPS ตาม refresh rate และการตั้งค่าของ Windows อีก 3 รายการ รายการไหนอยากคงไว้ตามเดิมก็เอาเครื่องหมายถูกออก แล้วกด **Apply**

</td>
<td width="50%"><img src="assets/screenshots/apex-fps-fixes.png" width="100%" alt="หน้า Fixes ของ Apex FPS Fix: การแก้ไข 9 รายการเพิ่มได้ 52 FPS ค่าเฉลี่ยจาก 162 เป็น 214 FPS และ 1% low จาก 88 เป็น 139 FPS ใน Apex Legends"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/apex-videoconfig-settings.png" width="100%" alt="ตัวแก้ไข videoconfig.txt ของ Apex แสดงค่าปัจจุบันและค่าที่แนะนำ พร้อมการล็อกแบบ read-only เพื่อไม่ให้อัปเดตรีเซ็ตการตั้งค่า"></td>
<td width="50%" valign="top">

### ตัวแก้ไข videoconfig.txt ที่ล็อกเป็น read-only ได้
ดูทุกบรรทัดที่เปลี่ยนใน `videoconfig.txt` แบบเทียบข้างกัน: ค่าปัจจุบัน ค่าที่แนะนำ และคำอธิบายแบบเข้าใจง่ายว่าค่านั้นทำอะไร ปุ่ม **Lock file** จะตั้งไฟล์เป็น read-only เพื่อไม่ให้แพตช์ซีซันเขียนทับได้ เพราะการเขียนทับนี้คือสาเหตุที่การตั้งค่า Apex มักถูกรีเซ็ตหลังอัปเดต อย่าลืมปลดล็อกก่อนจะเปลี่ยนกราฟิกในเกม

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Launch options ที่เหมาะกับจอของคุณ
Apex FPS Fix ตรวจ refresh rate ของคุณแล้วสร้าง launch options ให้: `+fps_max 237 -novid` บนจอ 240 Hz (refresh rate ลบ 3 ซึ่งเข้ากันได้ดีกับ NVIDIA Reflex) ตัวเลือกเสริมอย่าง `-fullscreen` หรือ `-preload` มีคำอธิบายกำกับ ส่วน `-high` ถูกระบุว่าไม่แนะนำ คัดลอกบรรทัดนี้แล้วนำไปวางใน EA app หรือ Steam ได้เลย

</td>
<td width="50%"><img src="assets/screenshots/apex-launch-options.png" width="100%" alt="launch options ที่ดีที่สุดสำหรับ Apex Legends: +fps_max 237 และ -novid สำหรับจอ 240 Hz พร้อมบอกตำแหน่งที่ต้องวางใน EA app และ Steam"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/fps-benchmark.gif" width="100%" alt="Benchmark FPS ของ Apex Legends ใน Firing Range: เส้น FPS หลังแก้ไขถูกวาดตลอด 60 วินาที และ FPS เฉลี่ยเปลี่ยนจาก 162 เป็น 214"></td>
<td width="50%" valign="top">

### Benchmark ในตัว
รันใน Firing Range 60 วินาทีทั้งก่อนและหลังปรับ โดย Apex FPS Fix จะบันทึก frame time จาก Windows ด้วย PresentMon แล้วแสดง FPS เฉลี่ย, 1% low และ frame time ในกราฟเดียว คุณจึงเห็นได้ว่าการเปลี่ยนแปลงช่วยบนเครื่องของคุณจริงหรือไม่ โดยไม่ต้องเชื่อตามคลิปวิดีโอ

</td>
</tr>
<tr>
<td width="50%" valign="top">

### สำรองข้อมูลและคืนค่าในคลิกเดียว
โปรแกรมสำรอง config, launch options และการตั้งค่าของ Windows ไว้ก่อนการเปลี่ยนแปลงทุกครั้ง พร้อม backup รายสัปดาห์ และการตั้งค่าดั้งเดิมจากการใช้งานครั้งแรก เลือก backup ดูว่าอะไรจะถูกเปลี่ยนกลับ แล้วกด **Restore**

</td>
<td width="50%"><img src="assets/screenshots/apex-settings-backup-restore.png" width="100%" alt="Backup ของ Apex FPS Fix: คืนค่าการตั้งค่า Apex Legends, videoconfig.txt และ launch options จาก backup"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/apex-fps-fix-settings.png" width="100%" alt="การตั้งค่าของ Apex FPS Fix: โฟลเดอร์เกม, จอ, GPU และ CPU ที่ตรวจพบ การเตือนเมื่อแพตช์รีเซ็ตค่า และการล็อก config"></td>
<td width="50%" valign="top">

### การตั้งค่า
โปรแกรมตรวจหาโฟลเดอร์เกม, launcher, จอ, GPU และ CPU ให้อัตโนมัติ คุณเลือกเปิดได้ทั้งการเตือนเมื่อแพตช์รีเซ็ตการตั้งค่า การล็อก config ค้างไว้ การทำ backup รายสัปดาห์ และการคืนค่าการตั้งค่าดั้งเดิมตอนถอนการติดตั้ง

</td>
</tr>
</table>

<a id="download-and-install"></a>
## ดาวน์โหลดและติดตั้ง

| | แพ็กเกจ | ลิงก์ / คำสั่ง |
|---|---|---|
| **Windows 10 / 11** (64-bit) | ตัวติดตั้ง `.exe` | [ApexFPSFix-Setup-1.0.0-x64.exe](https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest/download/ApexFPSFix-Setup-1.0.0-x64.exe) |
| | Portable `.zip` | [ApexFPSFix-1.0.0-portable-x64.zip](https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest/download/ApexFPSFix-1.0.0-portable-x64.zip) |
| | winget | `winget install ApexFPSFix.ApexFPSFix` |
| | Scoop | `scoop bucket add extras && scoop install apex-fps-fix` |

**ความต้องการของระบบ:** Windows 10 หรือ 11 (64-bit) และ Apex Legends ที่ติดตั้งผ่าน EA app หรือ Steam ตัวโปรแกรมมีขนาดประมาณ 9 MB และจะขอสิทธิ์ admin เพียงครั้งเดียว เฉพาะสำหรับการตั้งค่า GPU scheduling เท่านั้น (มีผลหลังรีสตาร์ตเครื่อง)

> ทุก release มีลายเซ็นดิจิทัลและมาพร้อม checksum แบบ SHA-256 ดาวน์โหลดจาก [GitHub Releases](https://github.com/typhoonhealerfly/apex-fps-fix/releases) เท่านั้น

<a id="quick-start"></a>
## เริ่มต้นใช้งานอย่างรวดเร็ว

1. **ปิด Apex Legends** แล้วเปิด Apex FPS Fix โปรแกรมจะหาตัวเกมและไฟล์ config ของคุณให้เอง
2. **ตรวจรายการแก้ไข**ในหน้า Fixes แล้วกด **Apply 9 fixes** โปรแกรมจะสำรองข้อมูลไว้ก่อน
3. **วาง launch options** จากหน้า Launch options ลงใน EA app หรือ Steam แล้วเปิดเกม

ไม่บังคับ: รัน benchmark ใน Firing Range ก่อนขั้นตอนที่ 2 และรันอีกรอบหลังขั้นตอนที่ 3 เพื่อดูความต่างบนเครื่องของคุณ

<a id="comparison-with-guides-and-other-boosters"></a>
## เปรียบเทียบกับไกด์และ booster ตัวอื่น

| | **Apex FPS Fix** | ไกด์ที่ทำตามเอง (YouTube, Reddit) | "FPS booster" แบบเสียเงิน | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| ราคา | **ฟรี (MIT)** | ฟรี | จ่ายครั้งเดียวหรือสมัครสมาชิก | ฟรี | มีแบบฟรีและแพ็กเกจเสียเงิน |
| ทำมาเพื่อ Apex Legends | ใช่ | ใช่ | ส่วนใหญ่ใช้ได้ทั่วไป ไม่เจาะจงเกม | ไม่ใช่ เป็น game booster ทั่วไป | มี preset สำหรับบางเกม |
| แก้ไข `videoconfig.txt` | ได้ ทีละค่า | ต้องแก้เอง | แล้วแต่โปรแกรม | ไม่ได้ | แล้วแต่กรณี |
| แสดงทุกการเปลี่ยนแปลงก่อนปรับ | แสดง | คุณเปลี่ยนเองทีละอย่าง | ไม่ค่อยมี | บางส่วน | บางส่วน |
| สำรองข้อมูลและคืนค่าในคลิกเดียว | มี | ต้องคัดลอกไฟล์เอง | แล้วแต่โปรแกรม | บางส่วน | บางส่วน |
| ล็อก read-only กันแพตช์รีเซ็ตค่า | มี | ต้องทำเอง | ไม่ค่อยมี | ไม่มี | เท่าที่เราทราบ ไม่มี |
| Benchmark ก่อนและหลัง | มี | ไม่มี | แล้วแต่โปรแกรม | ตัวนับ FPS | บางส่วน |
| โอเพนซอร์ส | ใช่ | ไม่เกี่ยวข้อง | ไม่ค่อยมี | ไม่ใช่ | ไม่ใช่ |

ไกด์ที่ทำตามเองเป็นวิธีที่ดีในการเรียนรู้ว่าแต่ละการตั้งค่าทำอะไร และ Apex FPS Fix ก็ทำตามคำแนะนำเดียวกัน เพียงแต่ช่วยประหยัดเวลาและเก็บ backup ไว้ให้ด้วย ส่วน Razer Cortex และ Hone เป็นเครื่องมือที่กว้างกว่า ครอบคลุมหลายเกมและ Windows โดยรวม ขณะที่ Apex FPS Fix ดูแลเกมเดียวแต่ละเอียดกว่า

<sub>อ้างอิงจากข้อมูลที่เปิดเผยต่อสาธารณะ ณ v1.0.0 และยินดีรับการแก้ไข ผลิตภัณฑ์เปลี่ยนแปลงบ่อย หากข้อมูลตรงไหนผิด โปรด [เปิด issue](https://github.com/typhoonhealerfly/apex-fps-fix/issues) แจ้งเรา เครื่องหมายการค้าเป็นของเจ้าของแต่ละราย</sub>

<a id="use-cases"></a>
## ตัวอย่างการใช้งาน

### แก้ FPS ตกใน Apex Legends ตอนไฟต์
FPS ตกตอนไฟต์มักมาจากเงา, volumetric light และ adaptive resolution โดยหน้า Fixes จะลดรายการที่กินทรัพยากร และคงการตั้งค่าที่เหลือของคุณไว้ ส่วนค่า 1% low ใน benchmark จะบอกว่าอาการตกลดลงหรือไม่

### แก้กระตุกใน Apex
อาการกระตุกตอนโหลดพื้นที่ใหม่ มักเกิดจาก texture budget ที่ใหญ่เกิน VRAM ของคุณ หรือ shader cache เก่า โดย Apex FPS Fix จะตั้ง `stream_memory` ให้พอดีกับการ์ดจอ และล้าง DirectX shader cache ให้ แมตช์แรกหลังจากนั้นจะสะดุดกว่าปกติเล็กน้อยระหว่างที่ shader ถูกสร้างใหม่

### การตั้งค่า Apex ถูกรีเซ็ตหลังอัปเดตทุกครั้ง
แพตช์ซีซันมักเขียนทับ `videoconfig.txt` วิธีแก้คือล็อกไฟล์ (read-only) และเปิด *Warn me when a patch resets my settings* ไว้ ถ้ายังถูกรีเซ็ตอีก ก็คืนค่าจาก backup ล่าสุดได้ในคลิกเดียว

### Apex Legends บนคอมสเปคต่ำหรือโน้ตบุ๊ก
บน GPU ที่มี VRAM 4 GB หรือบนโน้ตบุ๊ก การแก้ไขเรื่อง texture budget และเงามีผลมากที่สุด โปรแกรมเลือกค่าให้เหมาะกับ VRAM ของคุณ และ benchmark จะบอกว่าการเปลี่ยนแปลงช่วยได้หรือไม่ โปรแกรมทำให้ GPU เร็วเกินตัวไม่ได้ แต่จะตัดการตั้งค่าที่กินทรัพยากรมากโดยที่ภาพแทบไม่ต่างออกไป

### Launch options ที่ดีที่สุดของ Apex สำหรับจอ 144 Hz และ 240 Hz
ใช้ `+fps_max` โดยตั้งเป็น refresh rate ลบ 3 (`141` บน 144 Hz, `162` บน 165 Hz, `237` บน 240 Hz) คู่กับ `-novid` ส่วน launch options อื่น ๆ ในไกด์เก่าส่วนใหญ่ไม่มีผลกับเกมเวอร์ชันปัจจุบัน หรืออาจทำให้เกิดปัญหาได้

<a id="anti-cheat-and-safety"></a>
## Anti-cheat และความปลอดภัย

Apex Legends ใช้ Easy Anti-Cheat เป็นระบบกันโกง (anti-cheat) ส่วน Apex FPS Fix ทำเฉพาะสิ่งที่คุณทำเองได้ในเมนูของเกม ในไฟล์ config และในการตั้งค่าของ Windows:

| สิ่งที่โปรแกรมทำ | สิ่งที่โปรแกรมไม่ทำเด็ดขาด |
|---|---|
| แก้ไข `videoconfig.txt` ไฟล์เดียวกับที่เมนูวิดีโอในเกมเขียน | Inject โค้ดหรือโหลด DLL เข้าไปในเกม |
| ตั้งไฟล์นั้นเป็น read-only | อ่านหรือเขียนหน่วยความจำของเกม |
| ให้ launch options สำหรับนำไปวางใน EA app หรือ Steam | Hook DirectX หรือวาด overlay ทับเกม |
| เปลี่ยน power plan ของ Windows, การบันทึกของ Game Bar และ GPU scheduling | แก้ไขไฟล์เกม โปรเซสของเกม หรือ Easy Anti-Cheat |
| ล้าง DirectX shader cache | ส่ง input เข้าเกม หรือทำอะไรอัตโนมัติในแมตช์ |
| อ่าน frame time จาก Windows (PresentMon) ระหว่าง benchmark | ทำงานระหว่างที่คุณเล่น เว้นแต่คุณจะสั่งเริ่ม benchmark เอง |

ไม่มีอะไรแตะต้องโปรเซสของเกม อย่างไรก็ตาม ไม่มีเครื่องมือ third-party ตัวไหนรับปากอะไรแทน EA หรือ Respawn ได้ และโปรแกรมนี้ก็ไม่รับปากเช่นกัน หากกฎของทั้งสองบริษัทเปลี่ยนไป ให้ยึดตามกฎนั้น

<a id="backup-and-restore"></a>
## การสำรองข้อมูลและการคืนค่า

<img src="assets/gifs/restore-backup.gif" width="92%" alt="การคืนค่าการตั้งค่า Apex Legends จาก backup: ค่าใน videoconfig.txt, launch options และการตั้งค่าของ Windows กลับสู่สถานะที่บันทึกไว้">

- โปรแกรมสำรองข้อมูล**ก่อนการเปลี่ยนแปลงทุกครั้ง**: ไฟล์ config, launch options และการตั้งค่าของ Windows ที่โปรแกรมแตะ
- **Backup รายสัปดาห์**จะถูกเก็บไว้ 8 สัปดาห์ ส่วน**การตั้งค่าดั้งเดิม**จากการใช้งานครั้งแรกจะไม่ถูกลบ
- ก่อนคืนค่า โปรแกรมจะบันทึกสถานะปัจจุบันเป็น backup ชุดใหม่ การคืนค่าจึงย้อนกลับได้เช่นกัน
- Backup เป็นไฟล์ธรรมดาใน `%LOCALAPPDATA%\ApexFPSFix\backups` ถ้าสะดวกกว่า คุณจะคัดลอก `videoconfig.txt` กลับเองด้วยมือก็ได้
- ถ้าเปิด *Restore original settings on uninstall* ไว้ การถอนการติดตั้งจะคืนทุกอย่างกลับเป็นเหมือนเดิม

<a id="faq"></a>
## คำถามที่พบบ่อย

<details>
<summary><b>Apex FPS Fix ฟรีไหม?</b></summary>

ฟรี โปรแกรมนี้ฟรีและเป็นโอเพนซอร์สภายใต้สัญญาอนุญาต MIT ไม่มีเวอร์ชันเสียเงิน ไม่ต้องสมัครบัญชี และไม่มีโฆษณา
</details>

<details>
<summary><b>ใช้ Apex FPS Fix แล้วจะโดนแบนไหม?</b></summary>

ไม่มีเครื่องมือไหนรับปากเรื่องนี้แทน EA หรือ Respawn ได้ แต่ Apex FPS Fix ทำเฉพาะสิ่งที่คุณทำเองได้ คือเปลี่ยนไฟล์ตั้งค่าของเกมเอง ให้ launch options แก่คุณ และเปลี่ยนการตั้งค่าบางอย่างของ Windows ไม่มีอะไรแตะต้องโปรเซสของเกม ไม่มีการ inject และไม่เข้าถึงหน่วยความจำ ดูรายละเอียดที่ [Anti-cheat และความปลอดภัย](#anti-cheat-and-safety)
</details>

<details>
<summary><b>ทำไม Apex Legends ถึงรีเซ็ตการตั้งค่าหลังอัปเดต?</b></summary>

แพตช์ซีซันบางครั้งแทนที่ `videoconfig.txt` ด้วยค่าเริ่มต้น ให้เปิด **Lock file** เพื่อตั้งไฟล์เป็น read-only แพตช์จะได้เขียนทับไม่ได้ และอย่าลืมปลดล็อกก่อนเปลี่ยนกราฟิกในเกม ไม่อย่างนั้นค่าที่เปลี่ยนจะไม่ถูกบันทึก
</details>

<details>
<summary><b>ไฟล์ videoconfig.txt ของ Apex Legends อยู่ที่ไหน?</b></summary>

อยู่ที่ `%USERPROFILE%\Saved Games\Respawn\Apex\local\videoconfig.txt` ตำแหน่งเดียวกันทั้ง EA app และ Steam โดย Apex FPS Fix จะหาไฟล์ให้อัตโนมัติและเปิดให้คุณได้
</details>

<details>
<summary><b>launch options ที่ดีที่สุดของ Apex Legends คืออะไร?</b></summary>

ใช้ `+fps_max` โดยตั้งเป็น refresh rate ลบ 3 (เช่น `+fps_max 237` บนจอ 240 Hz) และ `-novid` เพื่อข้ามวิดีโอ intro ส่วน `-fullscreen`, `-refresh` และ `-preload` ช่วยได้เฉพาะบางกรณี และ `-high` แทบไม่ช่วยอะไร ทั้งยังอาจทำให้กระตุกได้
</details>

<details>
<summary><b>โปรแกรมแก้อาการกระตุกและ FPS ตกได้ไหม?</b></summary>

ได้ ถ้าสาเหตุมาจากการตั้งค่า: โปรแกรมแก้เรื่องเงา, volumetric light, adaptive resolution, texture budget, shader cache และ power plan แต่แก้แลคจากเซิร์ฟเวอร์ เครื่องร้อนเกิน ดิสก์เต็ม หรือไดรเวอร์ที่มีปัญหาไม่ได้ ลองรัน benchmark ก่อนและหลังเพื่อดูว่าบนเครื่องของคุณมีอะไรเปลี่ยนไป
</details>

<details>
<summary><b>ช่วยได้ไหมบนคอมสเปคต่ำหรือโน้ตบุ๊ก?</b></summary>

ช่วยได้ และมักเห็นผลมากกว่าบนคอมแรง ๆ เพราะ texture budget และการตั้งค่าเงากินทรัพยากรมากกว่าบน GPU ตัวเล็ก ถ้าใช้โน้ตบุ๊กให้เสียบสายชาร์จ เพราะตอนใช้แบตเตอรี่ Windows จะจำกัด GPU ไม่ว่าคุณจะตั้งค่าแบบไหน
</details>

<details>
<summary><b>จะย้อนกลับทุกอย่างได้ยังไง?</b></summary>

เปิด **Backups** เลือก *Original settings* แล้วกด **Restore** หรือถอนการติดตั้งโดยเปิด *Restore original settings on uninstall* ไว้ ดูรายละเอียดที่ [การสำรองข้อมูลและการคืนค่า](#backup-and-restore)
</details>

<details>
<summary><b>ใช้กับ Steam และ EA app ได้ไหม?</b></summary>

ได้ ไฟล์ config เป็นไฟล์เดียวกันทั้งสองแบบ ส่วน launch options จะแสดงเป็นข้อความให้นำไปวางใน launcher ที่คุณใช้
</details>

<details>
<summary><b>Apex FPS Fix ส่งข้อมูลอะไรออกไปไหม?</b></summary>

ไม่ส่ง ไม่มีการเก็บข้อมูลการใช้งาน (telemetry) การเชื่อมต่อเครือข่ายอย่างเดียวที่มีคือการตรวจอัปเดตจาก GitHub Releases ซึ่งปิดได้ใน Settings
</details>

<a id="roadmap"></a>
## แผนการพัฒนา

- [x] หน้า Fixes พร้อมค่าประมาณก่อนและหลัง
- [x] ตัวแก้ไข `videoconfig.txt` ที่ล็อกเป็น read-only ได้
- [x] Launch options ตาม refresh rate ของคุณ
- [x] Benchmark ใน Firing Range (PresentMon)
- [x] Backup, backup รายสัปดาห์ และคืนค่าในคลิกเดียว
- [ ] โปรไฟล์สำหรับโน้ตบุ๊กตอนใช้แบตเตอรี่และตอนเสียบสายชาร์จ
- [ ] เขียน launch options ของ Steam ให้โดยตรงตอนที่ Steam ปิดอยู่
- [ ] คำแปลภาษาสเปน โปรตุเกส และเยอรมัน

เสนอไอเดียและโหวตได้ที่ [Discussions](https://github.com/typhoonhealerfly/apex-fps-fix/discussions)

<a id="built-with"></a>
## พัฒนาด้วย

<p>
<img src="https://img.shields.io/badge/Rust-core-262626?style=flat-square&labelColor=171717&logo=rust&logoColor=f0f0f0" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-262626?style=flat-square&labelColor=171717&logo=tauri&logoColor=f0f0f0" alt="Tauri">
<img src="https://img.shields.io/badge/TypeScript-UI-262626?style=flat-square&labelColor=171717&logo=typescript&logoColor=f0f0f0" alt="TypeScript">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-262626?style=flat-square&labelColor=171717" alt="PresentMon">
</p>

ไฟล์ต้นฉบับของ UI อยู่ใน [`design/`](design/DESIGN.md) ภาพหน้าจอและ GIF ทุกภาพใน README นี้เรนเดอร์มาจากไฟล์ชุดนี้

<a id="contributing"></a>
## ร่วมพัฒนา



<a href="https://github.com/typhoonhealerfly/apex-fps-fix/graphs/contributors"><img src="https://contrib.rocks/image?repo=typhoonhealerfly/apex-fps-fix" alt="ผู้ร่วมพัฒนา Apex FPS Fix"></a>

### ประวัติจำนวนดาว

<a href="https://star-history.com/#typhoonhealerfly/apex-fps-fix&Date">
  <img src="https://api.star-history.com/svg?repos=typhoonhealerfly/apex-fps-fix&type=Date&theme=dark" alt="กราฟประวัติจำนวนดาวของ Apex FPS Fix" width="600">
</a>

<a id="license-and-disclaimer"></a>
## สัญญาอนุญาตและข้อจำกัดความรับผิดชอบ

Apex FPS Fix เผยแพร่ภายใต้ [สัญญาอนุญาต MIT](LICENSE) โปรแกรมให้ใช้ตามสภาพที่เป็นอยู่ (as is) และผู้ใช้ต้องรับความเสี่ยงในการใช้งานเอง โปรดสำรองทุกอย่างที่สำคัญกับคุณ และปฏิบัติตามข้อกำหนดการให้บริการของเกม

โปรเจกต์นี้ไม่มีส่วนเกี่ยวข้องกับ Electronic Arts Inc. หรือ Respawn Entertainment และไม่ได้รับการรับรองจากทั้งสองบริษัท ทั้งนี้ Apex Legends เป็นเครื่องหมายการค้าของ Electronic Arts Inc.

---

<div align="center">

**ถ้า Apex FPS Fix ช่วยคุณได้ ฝากกดดาว (Star) ให้ repo นี้ด้วย เพื่อให้ผู้เล่นคนอื่นหาเจอ**

<sub>คีย์เวิร์ด: เพิ่ม FPS Apex Legends · แก้ FPS ตก Apex · Apex เฟรมตก · แก้กระตุก Apex · แก้แลค Apex Legends · Apex videoconfig.txt · แก้การตั้งค่า Apex รีเซ็ต · launch options Apex · Apex Legends คอมสเปคต่ำ · โปรแกรมฟรีปรับตั้งค่า Apex บน Windows · Apex Legends FPS boost</sub>

</div>
