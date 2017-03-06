
1. Clone or download user-service from soa_group3

2. Create file hello.js and index.html in folder public

    ![js-html](https://github.com/up1/soa_group3/blob/master/image/file-js-html.png)

3. Build and Run service with [Maven build and run service](Maven Build)

4. Open other cmd at ../user-service/ and type "mvn spring-boot:run -Dserver.port=9000"

5. Open URL "localhost:9000" in Web Browser

    - Fail

    ![fail](https://github.com/up1/soa_group3/blob/master/image/local9000err1.png)

    - Edit ../src/main/java/UserController.java add "@CrossOrigin(origin=_**"*" or "http://localhost:9000/")"**_, Do 3. and Refresh Web Browser

    ![add crossorigin](https://github.com/up1/soa_group3/blob/master/image/Crossorigin.png)

    - Pass

    ![Pass](https://github.com/up1/soa_group3/blob/master/image/local9000fix1.png)

