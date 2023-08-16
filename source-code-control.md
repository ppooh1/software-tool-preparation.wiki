source code control ที่เลือกใช้คือ git <br>
วิธีการติดตั้ง git <br>
1.ไปที่ https://git-scm.com/downloads <br>
2.กด downloads สำหรับ windows <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2021/04/download-git-for-windows.png) <br>
3.เมื่อดาวน์โหลดเสร็จแล้ว ให้ดับเบิ้ลคลิ๊กที่ไฟล์เพื่อทำการเปิดโปรแกรมติดตั้ง <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2021/04/location-git-windows-download.png) <br>
4.อนุญาตให้แอพเปลี่ยนแปลงอุปกรณ์ของคุณโดยคลิก Yes ใน user account control dialog ที่เปิดขึ้น <br> 
![](https://phoenixnap.com/kb/wp-content/uploads/2021/04/start-git-installation-process-windows.png) <br>
5.ตรวจสอบ GNU General Public License และเมื่อคุณพร้อมที่จะติดตั้ง ให้กด Next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2021/04/read-and-accept-git-license-agreement.png) <br>
6.โปรแกรมติดตั้งจะขอตำแหน่งการติดตั้งจากคุณ เมื่อเลือกตำแหน่งที่จะติดตั้งได้แล้วให้กด Next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2021/04/select-git-installation-location.png) <br>
7.หน้าจอการเลือกส่วนประกอบจะปรากฏขึ้น ปล่อยให้เป็นค่าเริ่มต้น เว้นแต่คุณจะมีความจำเป็นเฉพาะในการเปลี่ยนแปลงจากนั้นให้กด Next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2021/04/git-installation-component-selection-screen.png) <br>
8.โปรแกรมติดตั้งจะเสนอให้สร้างโฟลเดอร์เมนูเริ่ม จากนั้นให้กด Next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2021/04/select-git-start-folder-shortcuts.png) <br>
9.เลือกโปรแกรมแก้ไขข้อความที่คุณต้องการใช้กับ Git เลื่อนเมนูลงจากนั้นเลือก Notepad++ (หรือโปรแกรมแก้ไขข้อความใดก็ได้ที่คุณต้องการ) จากนั้นให้กด Next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2021/04/select-text-editor-notepad-windows.png) <br>
10.ขั้นตอนต่อไปให้คุณเลือกชื่ออื่นสำหรับสาขาเริ่มต้นของคุณ ค่าเริ่มต้นคือ 'Master' เว้นแต่ว่าคุณกำลังทำงานในทีมที่ต้องใช้ชื่ออื่น แนะนำให้ปล่อยเป็นเลือกตัวเลือกเริ่มต้นจากนั้นให้กด Next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2020/01/choose-the-initial-branch-name-in-git.jpg) <br>
11.ขั้นตอนการติดตั้งนี้อนุญาตให้คุณเปลี่ยน PATH environment PATH เป็นชุดเริ่มต้นของไดเร็กทอรีที่รวมไว้เมื่อคุณเรียกใช้คำสั่งจากบรรทัดรับคำสั่ง แนะนำให้ปล่อยไว้ตรงกลาง แล้วกด Next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2021/04/adjust-git-path-enviorment.png) <br>
12.โปรแกรมติดตั้งจะถามว่า client SSH ใดที่คุณต้องการให้ Git ใช้ Git มาพร้อมกับ client SSH ของตัวเองอยู่แล้ว ดังนั้นหากคุณไม่ต้องการ client เฉพาะ ให้เลือกอันแรกแล้วกด Next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2020/01/choose-a-git-ssh-client.jpg) <br>
13.ตัวเลือกถัดไปเกี่ยวข้องกับใบรับรองเซิร์ฟเวอร์ ผู้ใช้ส่วนใหญ่ควรใช้ค่าเริ่มต้น หากคุณทำงานใน Active Directory Environment คุณอาจต้องเปลี่ยนไปใช้ใบรับรอง Windows Store จากนั้นให้กด Next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2021/04/use-openssl-library-server-verification-git-windows.png) <br>
14.ตัวเลือกถัดไปจะแปลงการลงท้ายบรรทัด ขอแนะนำให้คุณปล่อยให้เป็นตัวเลือกเริ่มต้น สิ่งนี้เกี่ยวข้องกับวิธีการจัดรูปแบบข้อมูล และการเปลี่ยนแปลงตัวเลือกนี้อาจทำให้เกิดปัญหา จากนั้นให้กด Next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2021/04/configure-line-ending-conversions-git-on-windows.png) <br>
15.เลือกโปรแกรมจำลองเทอร์มินัลที่คุณต้องการใช้ ขอแนะนำให้ใช้ MinTTY เริ่มต้นสำหรับคุณลักษณะต่างๆ จากนั้นให้กด Next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2021/04/configure-terminal-emulator-git-bash.png) <br>
16.โปรแกรมติดตั้งจะถามว่าคำสั่ง git pull ควรทำอย่างไร แนะนำให้ใช้ตัวเลือกเริ่มต้น เว้นแต่คุณจะต้องเปลี่ยนลักษณะการทำงานโดยเฉพาะ จากนั้นให้กด Next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2020/01/choose-pull-behavior-in-git.jpg) <br>
17.ถัดไป คุณควรเลือก credential helpers ที่จะใช้ Git ใช้ credential helpers เพื่อดึงข้อมูลหรือบันทึกข้อมูลประจำตัว แนะนำให้เลือกตัวเลือกเริ่มต้นแล้วกด Next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2020/01/choose-a-credential-manager-for-git.jpg) <br>
18.ตัวเลือกการปรับแต่งเพิ่มเติม แนะนำให้ใช้ตัวเลือกเริ่มต้น อย่างไรก็ตามขั้นตอนนี้จะช่วยให้คุณตัดสินใจได้ว่าต้องการเปิดใช้งานตัวเลือกพิเศษใด หากคุณใช้ลิงก์สัญลักษณ์ ซึ่งเปรียบเสมือนทางลัดสำหรับบรรทัดคำสั่ง ให้ติ๊กถูกในช่อง จากนั้นให้กด Next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2021/09/configure-extra-options-in-git.jpg) <br>
19.Git อาจเสนอให้คุณติดตั้งฟีเจอร์ใหม่ๆ แนะนำให้ปล่อยว่างไว้ แล้วกด next <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2021/09/configure-git-experimental-options.jpg) <br>
20.เมื่อการติดตั้งเสร็จสิ้น ให้ติ๊กถูกเพื่อดู Release Notes หรือ Launch Git Bash จากนั้นกด finish <br>
![](https://phoenixnap.com/kb/wp-content/uploads/2021/04/complete-git-install-windows.png) <br>





