1. โหลด zip จาก [Prometheus](https://github.com/prometheus/prometheus/releases/download/v1.6.0/prometheus-1.6.0.windows-amd64.tar.gz) แล้วแตกไฟล์

2. ใส่ code dependency ไว่ที่ pom.xml

>     > <dependency>
>         <groupId>com.moelholm</groupId>
>         <artifactId>prometheus-spring-boot-starter</artifactId>
>         <version>1.0.1</version>
>     </dependency>


   ![capture](https://cloud.githubusercontent.com/assets/25024434/25098374/7c63d976-23d2-11e7-9a96-960e562bde99.PNG)

3. เปิดไฟล์ prometheus.yml ในโฟลเดอร์ที่แตกไว้ แล้วใส่ code นี้ไป (เว้นวรรคตามจุดให้เป๊ะ)

> scrape_configs:  
>    \- job_name: 'product-service'  
>     scrape_interval: 5s  
>     metrics_path: '/prometheus'  
>     static_configs:  
>      \- targets: ['localhost:9004']

   ![capture](https://cloud.githubusercontent.com/assets/25024434/25098174/c16b0414-23d1-11e7-9ebd-9430d68042f1.PNG)


4. โหลด [Grafana](https://s3-us-west-2.amazonaws.com/grafana-releases/release/grafana-4.2.0.windows-x64.zip) แล้วแตกไฟล์

5. เปิดไฟล์ grafana --> bin แล้วรันไฟล์ grafana-server.exe

6.เข้า http://localhost:3000/  ใส่ user: admin      password:  admin

![capture](https://cloud.githubusercontent.com/assets/25024434/25099190/76f3cbf6-23d5-11e7-9dbe-338da05ccfbc.PNG)

7. กด add data source

![capture](https://cloud.githubusercontent.com/assets/25024434/25099085/295de5f2-23d5-11e7-8f59-fc706c3d804f.PNG)

8 ใส่ข้อมูลกันไป แล้วกด save

![capture](https://cloud.githubusercontent.com/assets/25024434/25099466/90ccae02-23d6-11e7-96ff-b977a66008d3.PNG)

9. กลับไปที่หน้า Home Dashboard แล้วเลือก new dashboard

![capture](https://cloud.githubusercontent.com/assets/25024434/25099944/7ec40b7c-23d8-11e7-95aa-a49738bb1a36.PNG)

10. กดที่ Graph

![capture](https://cloud.githubusercontent.com/assets/25024434/25100025/cd5d8876-23d8-11e7-9746-defc81e69b98.PNG)

11.กดที่ Panel Title แล้วเลือก edit

![capture](https://cloud.githubusercontent.com/assets/25024434/25100069/fd915298-23d8-11e7-92fc-6caea58beb06.PNG)

12.ในช่อง metrixs ก้ให้ไปเลือก data panel source ให้เลือกเป็นตัวที่เราสร้างไว้ ส่วนในช่อง Qeury ก็คือ ช่องที่เราดูจะค่ากราฟ ที่เลือกมากจาก prometheus

![capture](https://cloud.githubusercontent.com/assets/25024434/25100257/9b05db48-23d9-11e7-8b17-7207c4255fac.PNG)
