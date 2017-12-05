# รายละเอียดของ Project
## Features
* สามารถ Login โดยใช้ Facebook ได้ และ นำรูปโปรไฟล์และชื่อ มาแสดงใน หน้าโปรไฟล์
* สามารถ นับก้าวการวิ่งจากSensor ได้
* มีการจับเวลา วัดระยะทาง ความเร็ว โดยประมาณ ได้
* มีหน้าสรุปผลจากการวิ่ง และ คำนวนณแคลลอรี่โดยประมาณ
* มีการแชร์ แคลลอรี่และเวลาในการวิ่งแต่ละรอบได้โดยเลือกรูปมาใส่พื้นหลังได้ และทำการแชร์สกรีนช้อต
* มีหน้าโปรไฟล์สำหรับเลือก น้ำหนัก และ เพศ โดยถ้าไม่กรอกน้ำหนัก น้ำหนักที่ใช้ในการคำนวณแคลจะเป็น 55 kg.
* มีการเก็บประวัติ และ สามารถกดย้อนประวัติเพื่อดูหน้าสรุปแต่ละประวัติ ได้
## User Interface
* หน้า Login <br>
![](https://www.img.in.th/images/14adb4bf76d1e126a23feacb611dfbf1.jpg)<br>
* หน้าก่อนเริ่มวิ่ง<br>
![](https://www.img.in.th/images/2b2eb0b380dcaf51d89cb8ee83777713.jpg)<br>
* หน้าหลัก<br>
![](https://www.img.in.th/images/39aecc4cd3b63dfcc2e7fa6d80224112.jpg)<br>
* หน้าวิ่ง<br>
![](https://www.img.in.th/images/c8aa08a9e2d2398235b8ec6532d6913d.jpg)<br>
* หน้าสรุปผล<br>
![](https://www.img.in.th/images/8e6cc6322da4f73bbea741b0f3d73413.jpg)<br>
* หน้าแชร์<br>
![](https://www.img.in.th/images/ca730ee6c2fbcb2f39d4b520e74aadb6.jpg)<br>
* หน้าโปรไฟล์<br>
![](https://www.img.in.th/images/1eb8ac5ad35467d52d715145d6da0805.jpg)<br>
* หน้าประวัติ<br>
![](https://www.img.in.th/images/4ea4b0605fa01e48d41a2f437b28adcf.jpg)<br>
## APIs
### API Firebase Database
* URL<br>
https://runranrun-a104c.firebaseio.com
* SEND <br>
```
private Firebase mFirebase;
Map<String, Object> profile = new HashMap<String, Object>();
            profile.put(uid+"/gender", gendername);
            profile.put(uid+"/weight", num_weight);
            ProfileInfo.gender = gendername;
            ProfileInfo.weight = num_weight;
        mFirebase.updateChildren(profile);
```
* GET<br>
https://runranrun-a104c.firebaseio.com/.json
### API Firebase Authentication
* GET<br>
```
 firebaseAuth = FirebaseAuth.getInstance();
        firebaseAuthListener = new FirebaseAuth.AuthStateListener() {
            @Override
            public void onAuthStateChanged(@NonNull FirebaseAuth firebaseAuth) {
                FirebaseUser user = firebaseAuth.getCurrentUser();
                if(user != null){
                    goMainScreen();
                }
            }
        };
```
### API Facebook Login
```
 private CallbackManager callbackManager;
callbackManager = CallbackManager.Factory.create();
        loginButton = findViewById(R.id.logintButton);
        loginButton.setReadPermissions(Arrays.asList("public_profile"));
        loginButton.registerCallback(callbackManager, new FacebookCallback<LoginResult>() {
            @Override
            public void onSuccess(LoginResult loginResult) {
                handleFacebookAccessToken(loginResult.getAccessToken());
            }

            @Override
            public void onCancel() {
                Toast.makeText(getApplicationContext(), R.string.cancel_login, Toast.LENGTH_SHORT).show();
            }

            @Override
            public void onError(FacebookException error) {
                Toast.makeText(getApplicationContext(), R.string.error_login, Toast.LENGTH_SHORT).show();
            }
        });
```
## Link VDO
[YOUTUBE](https://youtu.be/vH0zsY6aa_c)
## Link APK
[APK](https://drive.google.com/file/d/191C3HREKQGsqFq1L6qmUehNC_JqBB3Lv/view)
## Test
![](https://www.img.in.th/images/32dea7dfb4f18b137afac34462bf9fbb.jpg)
## Play Store
ชื่อแอพในPlay Store เปลี่ยนเป็น Another Step Runner
[Play Store](https://play.google.com/store/apps/details?id=kmitl.project.bosstanayot.runranrun)