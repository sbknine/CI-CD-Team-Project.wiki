# ขั้นตอนการ deploy ระบบขึ้น cloud

# edit inbound rule
ทำการเพิ่ม inbound rule โดยเพิ่ม TCP port 3000 เพื่อให้ตรงกับการตั้งค่าของเว็บ และ port 80 ไว้ในกรณีที่จะทำการ redirect port

![inbound rule](https://media.discordapp.net/attachments/820467291393097751/890637887891193856/unknown.png?width=1025&height=426)

ทำการเชื่อมต่อ ssh ec2 แล้วทำการ update ระบบโดยคำสั่ง
```
sudo yum -y update
```
```
sudo amazon-linux-extras install epel -y
```

แล้วทำการติดตั้ง nodejs และ npm
```
sudo yum -y --enablerepo=epel install nodejs npm
```

หลังจากนั้นทำการ update nodejs โดยคำสั่งดังนี้
ติดตั้ง node version manager (nvm)
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
```

ทำการ Activate nvm
```
. ~/.nvm/nvm.sh
```

ใช้คำสั่ง nvm โดยคำสั่งนี้จะเป็นการ update ให้ Node.js เป็น version ล่าสุด
```
nvm install node
```
![install and update nodejs](https://media.discordapp.net/attachments/820467291393097751/890619687346515998/unknown.png?width=918&height=480)

ทำการติดตั้ง git แล้วทำการ clone git repo มายังเครื่อง ec2 โดยคำสั่ง
```
sudo yum install git -y
```
```
git clone https://github.com/sbknine/CS360_TeamProject
```

![git clone](https://media.discordapp.net/attachments/820467291393097751/890621320495243294/unknown.png?width=918&height=480)

# ติดตั้ง mongoDB
หลังจากนั้นทำการติดตั้ง MongoDB โดยทำการสร้างไฟล์ใน directory /etc/yum.repos.d/ โดย
```
cd /etc/yum.repos.d/
```

หลังจากนั้นทำการสร้าง และแก้ไขไฟล์ชื่อ mongodb-org-5.0.repo โดย
```
sudo touch mongodb-org-5.0.repo
```
```
sudo nano mongodb-org-5.0.repo
```

แล้วทำการใส่ข้อมูลไปในไฟล์ ดังนี้
```
[mongodb-org-5.0]

name=MongoDB Repository

baseurl=https://repo.mongodb.org/yum/amazon/2/mongodb-org/5.0/x86_64/

gpgcheck=1

enabled=1

gpgkey=https://www.mongodb.org/static/pgp/server-5.0.asc
```
หลังจากนั้นกลับไปที่ ec2-user โดยคำสั่ง
```
cd /home/ec2-user/
```

แล้วทำการติดตั้ง mongoDB โดย
```
sudo yum install -y mongodb-org
```

แล้ว start mongodb โดย
```
sudo systemctl start mongod
```

หลังจากนั้น cd ไปที่ folder project โดย
```
cd CS360_TeamProject/
```

![start mongodb](https://media.discordapp.net/attachments/820467291393097751/890630747084455986/unknown.png?width=918&height=480)

แล้วทำการลบไฟล์ package-lock.json (จำเป็นต้องลบก่อน npm install เนื่องจากถ้าไม่ลบจะไม่สามารถลง react-scripts ได้) แล้วทำการ npm install โดย
```
sudo rm -rf package-lock.json
```
```
npm install
```

ต่อมาจะทำการเข้าไปแก้ไข script ใน frontend โดยทำการลบไฟล์ package-lock.json แล้ว npm install เหมือนก่อนหน้าโดย
```
cd frontend/
```
```
sudo rm -rf package-lock.json
```
```
npm install
```

แล้วถัดมาจะทำการแก้ไข script ในไฟล์ package.json โดย
```
sudo nano package.json
```

แล้วทำการแก้ script ในหัวข้อ start เป็น 
```
"start": "react-scripts --openssl-legacy-provider start"
```
ดังรูป

![data import ](https://media.discordapp.net/attachments/686248509543809217/922766787215519754/unknown.png?width=912&height=480)

และทำการกลับไปยัง root เพื่อเตรียมตัว import data โดย
```
cd ..
```

# import data ไปยัง database และ run web server
ทำการ import data เข้าไปใน database ก่อนโดยเข้าไปใน folder project 
```
npm run data:import
```

![data import ](https://media.discordapp.net/attachments/820467291393097751/890635243386716191/unknown.png?width=918&height=480)

แล้วเปิด server โดย  (วิธีนี้จะเป็นการเชื่อมต่อโดย port 3000 โดยจะต้องใส่ :3000 ต่อท้าย url ถ้าจะเข้าหน้าเว็บให้เปลี่ยนจาก https:// เป็น http://)
```
npm run dev
```

![run server](https://media.discordapp.net/attachments/820467291393097751/890635447561236490/unknown.png?width=918&height=480)

// มีอีกวิธีที่เราสามารถเข้าเว็บได้โดยไม่ต้องใส่ port :3000 ด้านหลัง โดยจะเป็นการใช้ คำสั่งให้ redirect port ตอนเข้าเว็บ เมื่อเรียกใช้จะ redirect จาก port 80 ไปยัง port 3000 โดย
```
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 3000
```

แล้วจึง `npm run dev` (ถ้าจะเข้าหน้าเว็บให้เปลี่ยนจาก https:// เป็น http://)


***
# ภาพระบบที่ deploy เรียบร้อยแล้ว 

![homepage](https://media.discordapp.net/attachments/820467291393097751/890639543395557406/unknown.png?width=853&height=480)

![loginpage](https://media.discordapp.net/attachments/820467291393097751/890640007935713310/unknown.png?width=853&height=480)
