# Lab 6.1: Makefile, GitHub and Gist

## 1. วัตถุประสงค์
เพื่อศึกษาและทดลองใช้งาน Makefile สำหรับจัดการคำสั่งในการคอมไพล์โปรแกรมภาษา C และจัดการขั้นตอนการทำงานของโปรแกรมภาษา Python รวมถึงเรียนรู้การใช้งาน GitHub Repository, GitHub Actions และ GitHub Gist

## 2. Checkpoint 1.1: Makefile with C
ทดลองสร้างและใช้งาน Makefile สำหรับโปรแกรมภาษา C โดยมีไฟล์ประกอบ ได้แก่
- `hellomake.c`
- `hellofunc.c`
- `hellofunc.h`

สิ่งที่ได้ทดลอง:
- สร้างและปรับปรุง Makefile
- ใช้ตัวแปร `CFLAGS` ในการกำหนดค่าการคอมไพล์
- ทดลองคำสั่ง `make` และ `make clean`
- คอมไพล์และเรียกใช้งานโปรแกรมด้วย `./hellomake`

**ผลการทดลอง:** สามารถคอมไพล์โปรแกรมและแสดงผล `Hello makefiles!` ได้สำเร็จ

## 3. Checkpoint 1.2: Makefile with Python
ทดลองสร้าง Makefile เพื่อจัดการคำสั่งสำหรับโปรแกรมภาษา Python โดยใช้เครื่องมือ Black, Pylint และ Pytest

คำสั่งที่ทดลอง:
- `make format` จัดรูปแบบโค้ดด้วย Black
- `make lint` ตรวจสอบคุณภาพของโค้ดด้วย Pylint
- `make test` ทดสอบการทำงานของโปรแกรมด้วย Pytest
- `make all` เรียกใช้งานคำสั่งทั้งหมดตามที่กำหนดใน Makefile

**ผลการทดลอง:** สามารถเรียกใช้งานคำสั่งต่าง ๆ ได้สำเร็จ โดยผลการตรวจสอบโค้ดได้คะแนน Pylint 10/10 และการทดสอบด้วย Pytest ผ่าน

## 4. Checkpoint 2: GitHub and Gist
ทดลองใช้งาน GitHub เพื่อจัดเก็บและจัดการ Source Code รวมถึงสร้าง Workflow สำหรับการทำงานอัตโนมัติ

สิ่งที่ได้ดำเนินการ:
- สร้าง GitHub Repository สำหรับจัดเก็บไฟล์ Lab 6.1
- สร้าง GitHub Actions Workflow และตรวจสอบผลการทำงาน
- สร้าง GitHub Gist สำหรับจัดเก็บโค้ด Python

**ผลการทดลอง:** สามารถสร้าง Repository และ Gist ได้สำเร็จ รวมถึง GitHub Actions Workflow ทำงานด้วยสถานะ Success

## 5. Links
- **GitHub Repository:** https://github.com/psu6810110648/lab6-1-6810110648
- **GitHub Gist:** https://gist.github.com/psu6810110648/e43777f3b3f166a25664ae25df129dec

## 6. สรุปผลการทดลอง
จากการทดลองทำให้เข้าใจการใช้งาน Makefile เพื่อช่วยลดขั้นตอนในการคอมไพล์และจัดการคำสั่งต่าง ๆ ทั้งภาษา C และ Python รวมถึงได้เรียนรู้การใช้ GitHub ในการจัดเก็บ Source Code การสร้าง GitHub Actions เพื่อทำงานอัตโนมัติ และการใช้ GitHub Gist สำหรับเผยแพร่โค้ด ทำให้สามารถนำเครื่องมือเหล่านี้ไปประยุกต์ใช้ในการพัฒนาโปรแกรมได้
