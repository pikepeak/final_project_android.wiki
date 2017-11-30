# ความสามารถต่าง ๆ
1. สามารถlogin ได้ด้วย facebook เเละ login ค้างไว้ได้
2. สามารถสร้างกลุ่ม เข้าร่วมกลุ่มได้ เชิญเพื่อน เเละ เเตะคนออกจากกลุ่มได้ หรือ ออก รวมถึงเเก้ไขข้อมูลกลู่มได้
3. สามารถสร้าง event เเละ news ซึ่งเป็นรูปแบบเเสดงผล ซึ่งสามารถดึงlist เกมประจำกลุ่มได้ listgame จะสามารถเพิ่มได้
4. สามารถเเก้ไขข้อมูลตนเองได้ ดูข้อมูลสมาชิกได้
# หน้าต่างโปรเเกรม 
<img src="https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24174695_1575781075804826_3747533127583613621_n.jpg?oh=02bb4fdcfdf264bd7b99d9e16d72d002&oe=5AA0AD4A" width="300"><img src="https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24174531_1575781142471486_1789824708960757527_n.jpg?oh=197ac88576677c53de648fe95b8481f8&oe=5AD0650E" width="300">
<img src="https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24174531_1575781142471486_1789824708960757527_n.jpg?oh=197ac88576677c53de648fe95b8481f8&oe=5AD0650E" width="300">
<img src="https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24068350_1575780989138168_8033888900882376208_n.jpg?oh=91fb7c81748660ef89e05089df1c8c84&oe=5A994E4F" width="300">
<img src="https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24232433_1575780985804835_306641231081801690_n.jpg?oh=e58dc221a7d34b7fa3d5f4ce52fe4493&oe=5A947ECD" width="300">
<img src="https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24177068_1575780979138169_6230240832390362009_n.jpg?oh=9680a1c3fdd1e68a0e3544fa205c007a&oe=5A974B65" width="300">
<img src="https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24131325_1575781079138159_7526355694072761327_n.jpg?oh=51bd35886248bf23a6ccd36f47ae127e&oe=5A944CD8" width="300">
<img src="https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24130004_1575781019138165_6470865824415349362_n.jpg?oh=c5133898f1162c2345c99ba1279c4027&oe=5A992C57" width="300">
<img src="https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24232020_1575781082471492_5424752628378977423_n.jpg?oh=509ff5487844b6d1edbc4e861536f7c5&oe=5AD2FBCA" width="300">
<img src="https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24131535_1575781135804820_974408766499031566_n.jpg?oh=5babcb4027be35dadefc78fef6a8b308&oe=5ACC6C5A" width="300">
<img src="https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24131308_1575781022471498_5237798011536461877_n.jpg?oh=0dae661f7938f3d17dc288e46325a016&oe=5A8A086E" width="300">
<img src="https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24067998_1575781025804831_7897480411962328598_n.jpg?oh=3f0436298abecd70493fb6cdf085c81b&oe=5A8AE59A" width="300">
<img src="https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24176689_1575781162471484_7222506418740977092_n.jpg?oh=0a15077fc66b8fb53dc08834b277edf8&oe=5ACE541B" width="300">

# APIs ที่ใช้งาน
ใช้API firebase ในการเป็นตัวกลางเก็บข้อมูล
URL: https://finalprojectgamer.firebaseio.com/

เรียกข้อมูลผู้ใช้
```
Parameter: get/users
```
```
Response: {  
   "37Ec0ICrqiSTBA89Em2O2dauWLM2":{  
      "appname":"\\k@pikepeak",
      "desc":"zrim/n*w",
      "email":"khunach@msn.com",
      "favgame":"overwatch",
      "favgroup":"peakteam",
      "name":"Khunach Lertjindasub",
      "pic":"1559629684086632"
   },
   "kZaYaFqdssTAhk9kVLSaajv24uF2":{  
      "email":"oat_taweewong@hotmail.com",
      "name":"Oat'Tawee Tocharoen",
      "pic":"1386257898149780"
   },
   "qjQ13ZdhwGQQbwmrY1DddqSfNz83":{  
      "appname":"Mastersa Lnwth",
      "desc":"aaaaaaaaaaaaaaaaaaaaaa\naaaaaaaaaaaa\naaaaa",
      "email":"58070011@it.kmitl.ac.th",
      "favgame":"overwatch",
      "favgroup":"hello",
      "name":"Mastersa Lnwth",
      "pic":"105358780247520"
   }
}
```
# Unit Testing
เป็นการทำtest การไม่ใส่ค่าเข้ามาใน input ที่กำหนด เพื่อป้องกัน null
![](https://scontent.fbkk5-4.fna.fbcdn.net/v/t31.0-8/24210521_1575796375803296_8151351276482030579_o.jpg?oh=ed3b6a8dd0c4b63324e4627e65d7d108&oe=5A8DBFEF)

# Downloads
https://drive.google.com/file/d/14--jlT5bIJCU2nA9q3KJY2tYhUCof0Dt/view?usp=sharing
