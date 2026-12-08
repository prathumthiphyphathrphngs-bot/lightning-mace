# LightningMace (Paper 1.21.x)
Build: `mvn clean package` -> target/LightningMace.jar -> วางใน plugins/
Requires Java 21 + Paper 1.21.4+ (แก้เวอร์ชัน paper-api ใน pom.xml ได้)
Command: /lightningmace give [player] | reset [player]   (perm: lightningmace.admin)

คราฟได้ 1 อันต่อเซิร์ฟเวอร์ (เก็บใน plugins/LightningMace/data.yml) | /lmace resetcraft เพื่อปลดล็อกให้คราฟใหม่ | /lmace status

หลังคราฟ: Mace ลอยเหนือโต๊ะคราฟ 5 นาที (ceremony.seconds) พร้อมประกาศ+bossbar แล้วดรอปพร้อมแสงเหลือง
