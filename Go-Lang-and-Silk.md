###Install Go Lang and Silk

1. ดาว์นโหลด Go Lang ที่ https://golang.org/dl/ 

2. ทำการติดตั้ง Go Lang ที่ดาว์โหลดมา

3. ทำการตั้งค่า git path โดย

    > เปิด cmd พิมพ์ "set path=.;**[path floder ที่ ลง Git]**\bin;%path%

    > หรือ

    > * ไปที่ Control Panel\System and Security\System

    > * click "Advanced system settings"

    > * tab Advanced click "Environment Variables..."

    > * at System variables find "Path" and click edit type ".;**[path floder ที่ ลง Git]**\bin;%path%" at the end 

4. เปิด cmd

5. ทำการตั้งค่า Gopath ไปที่ workspace ที่ใช้ทำงาน พิมพ์ "set gopath=**[path floder workspace]**"

6. ทำการติดตั้ง silk พิมพ์ "go get githup.com/matryer/silk"