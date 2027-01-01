```
import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BCM)

# กำหนดขา LED
l00=2; l01=3; l02=4; l03=17
l10=27; l11=22; l12=10; l13=9
l20=11; l21=5; l22=6; l23=13
l30=19; l31=26; l32=20; l33=21

lay0=25
lay1=8
lay2=7
lay3=1

led = [l00,l01,l02,l03,
       l10,l11,l12,l13,
       l20,l21,l22,l23,
       l30,l31,l32,l33]

layer = [lay0,lay1,lay2,lay3]

for p in led + layer:
    GPIO.setup(p, GPIO.OUT)

LED_ON = 0
LED_OFF = 1

LAYER_ON = 1
LAYER_OFF = 0

# ปิด LED และ Layer ทั้งหมด
def clear_led():
    for ly in layer:
        GPIO.output(ly, LAYER_OFF)

    for lp in led:
        GPIO.output(lp, LED_OFF)


def show_led(led_list, hold_time=0.35):
    end_time = time.time() + hold_time

    while time.time() < end_time:
        for z in range(4):
            GPIO.output(layer[z], LAYER_ON)

            for pin in led_list:
                GPIO.output(pin, LED_ON)

            time.sleep(0.002)

            for pin in led_list:
                GPIO.output(pin, LED_OFF)

            GPIO.output(layer[z], LAYER_OFF)

set1 = [l00, l03, l30, l33]

set2 = [l11, l12, l21, l22,
        l31, l32, l01, l02]

try:
    clear_led()

    while True:
        show_led(set1, 0.4)
        clear_led()
        time.sleep(0.1)

        show_led(set2, 0.4)
        clear_led()
        time.sleep(0.1)

except KeyboardInterrupt:
    pass

finally:
    clear_led()
    GPIO.cleanup()
```

🤔 สิ่งที่ควรรู้ก่อน คือ
1. LED ทั้งหมด 64 ดวง
2. แบ่งเป็น 4 ชั้น (Layer 0–3)
3. แต่ละชั้นมี LED 16 ดวง จัดเรียงเป็นเมทริกซ์ 4×4
4. ใช้ขา GPIO สำหรับควบคุม LED 16 เส้น และ GPIO อีก 4 เส้นสำหรับเลือกชั้น

<img width="3060" height="4080" alt="01" src="https://github.com/user-attachments/assets/c197ac8a-099f-4c08-8071-a492a221ff7f" />

🧠 ทำความเข้าใจกับตำแหน่งของหลอด LED แบบเมทริกซ์
จากภาพ จะเห็นว่ามีตัวเลข 0–3 ทั้งแนวนอนและแนวตั้ง
เราจะใช้ตัวเลขสองหลักในการระบุตำแหน่งหลอดไฟ
ตัวเลขหลักแรก = แถว (Row)
ตัวเลขหลักที่สอง = หลัก (Column)
โดย Set 1 คือ l00, l03, l30, l33
    Set 2 คือ l11, l12, l21, l22, l31, l32, l01, l02
ตัวอย่างเช่น l00 คือแถว 0 หลัก 0
         l03 คือแถว 0 หลัก 3
         l21 คือแถว 2 หลัก 1
         l33 คือแถว 3 หลัก 3
แต่ ๆ ข้อสำคัญคือ ผังนี้เป็นแค่ตำแหน่ง LED ในหนึ่งชั้น ส่วน Layer เป็นตัวกำหนดว่าเรากำลังเปิดชั้นไหน

<img width="4172" height="3556" alt="1000206525" src="https://github.com/user-attachments/assets/1fdd024c-5ab2-48ef-b373-e4a52354178b" />

🧠 หลอดไฟแต่ละดวงต่อกับ GPIO ส่วนไหนของบอร์ด ? ...
```
GPIO.setmode(GPIO.BCM)
```
หมายความว่าใช้หมายเลข GPIO แบบ BCM ไม่ใช่หมายเลขขาแบบ Physical Pin

เอ๊ะ! เดี๋ยวนะ แล้ว BCM กับ Physical Pin คืออะไร ? ...

• BCM คือ เลขช่องสัญญาณ GPIO ภายในชิป เช่น GPIO17, GPIO27 ใช้ได้เฉพาะขาที่เป็น GPIO จริงๆ ส่วนขาไฟ 3.3V, 5V และ GND ไม่มีเลข BCM

• Physical Pin คือ ลำดับขาจริงบนแถวพินของบอร์ด เช่น ขาที่ 1 ถึง 40 นับเรียงตามตำแหน่ง

อะ มาต่อ ๆ

ตัวอย่าง l00=2 หมายถึง LED ตำแหน่ง l00 เชื่อมต่อกับ GPIO2 ของ Raspberry Pi ผ่าน GPIO Extension Board

<img width="426" height="511" alt="image" src="https://github.com/user-attachments/assets/e951da4b-324e-441b-9a5b-c3bc62fcea90" />

ตารางนี้เป็นการจับคู่ตามตัวแปรที่กำหนดในโค้ด ไม่ได้หมายความว่า LED ทุกดวงมีขา GPIO ของตัวเองในทั้ง 4 ชั้น เพราะ LED ที่อยู่ตำแหน่งเดียวกันของแต่ละชั้นใช้สายคอลัมน์ร่วมกัน และเลือกชั้นด้วย Layer

<img width="427" height="175" alt="image" src="https://github.com/user-attachments/assets/c51bcf60-ab7e-4179-b2ec-bdb6d84daa19" />

ตัวอย่างเช่น เมื่อต้องการให้ LED l00 ติดในชั้น 0 จะเปิด GPIO25 และสั่ง GPIO2 ให้เป็น LOW

# อธิบายโค้ด
## ส่วนที่ 1 เรียกใช้งาน Library
```
import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BCM)
```
### บรรทัดที่ 1
```
import RPi.GPIO as GPIO
```
นำเข้า Library RPi.GPIO เพื่อใช้ควบคุมขา GPIO ของ Raspberry Pi
### บรรทัดที่ 2
```
import time
```
นำเข้า Library time เพื่อใช้ควบคุมเวลา เช่น การหน่วงเวลา
### บรรทัดที่ 3
```
GPIO.setmode(GPIO.BCM)
```
กำหนดให้โปรแกรมอ้างอิงหมายเลขขาแบบ BCM

## ส่วนที่ 2 กำหนดขา LED
```
l00=2; l01=3; l02=4; l03=17
l10=27; l11=22; l12=10; l13=9
l20=11; l21=5; l22=6; l23=13
l30=19; l31=26; l32=20; l33=21
```
ส่วนนี้ใช้กำหนดว่าตัวแปรของ LED แต่ละตำแหน่งจะเชื่อมต่อกับ GPIO หมายเลขใด ตัวแปรทั้งหมดมี 16 ตัว เพราะในหนึ่งชั้นมี LED 16 ดวง

ตัวอย่างเช่น l00=2 ก็คือ LED ตำแหน่ง l00 ใช้ GPIO2, l11=22 ก็คือ LED ตำแหน่ง l11 ใช้ GPIO22, l33=21 ก็คือ LED ตำแหน่ง l33 ใช้ GPIO21

❗ระวังสับสน ว่าทำไมมีแค่ 16 ตัว ทั้งที่ LED มี 64 ดวง ?

เพราะ LED ในตำแหน่งเดียวกันของทั้ง 4 ชั้นใช้สายควบคุม LED ร่วมกัน

เช่น

- l00 ในชั้น 0 ใช้สาย GPIO2
- l00 ในชั้น 1 ใช้สาย GPIO2
- l00 ในชั้น 2 ใช้สาย GPIO2
- l00 ในชั้น 3 ใช้สาย GPIO2

แต่จะเลือกให้ชั้นไหนทำงานผ่านสาย Layer อีกทีหนึ่ง (ถ้ารู้สึกงง ๆ ตรงนี้มองเป็นแนวตั้งขึ้นไป)

## ส่วนที่ 3 กำหนดขา Layer
```
lay0=25
lay1=8
lay2=7
lay3=1
```
ส่วนนี้กำหนด GPIO สำหรับควบคุมการเปิดและปิดแต่ละชั้น

ตัวอย่างเช่น
```
GPIO.output(layer[0], 1)
```
ตรงนี้ให้เปิด เปิด Layer 0

```
GPIO.output(layer[1], 1)
```
ตรงนี้ให้เปิด เปิด Layer 1

เปรียบเทียบกับตัวแปรที่กำหนดไว้
- layer[0] คือ lay0 (GPIO25)
- layer[1] คือ lay1 (GPIO8)
- layer[2] คือ lay2 (GPIO7)
- layer[3] คือ lay3 (GPIO1)

## ส่วนที่ 4 สร้าง List ของ LED
```
led = [l00,l01,l02,l03,
       l10,l11,l12,l13,
       l20,l21,l22,l23,
       l30,l31,l32,l33]
```
ส่วนนี้นำตัวแปร LED ทั้ง 16 ตัวมารวมไว้ใน List ชื่อ led เหตุผลที่ทำแบบนี้เพื่อให้สามารถเรียกใช้ LED ทั้งหมดด้วยคำสั่งวนซ้ำได้

ตัวอย่างเช่น

```
led[0]
```
จะได้ค่า GPIO2 ซึ่งเป็นขาของ l00

```
led[1]
```
จะได้ค่า GPIO3 ซึ่งเป็นขาของ l01

```
led[15]
```
จะได้ค่า GPIO21 ซึ่งเป็นขาของ l33

ส่วน List ของ Layer คือ
```
layer = [lay0,lay1,lay2,lay3]
```
ตรงนี้คือ เรียกใช้แต่ละชั้นผ่าน layer[0] ถึง layer[3]

## ส่วนที่ 5 ตั้งค่าขา GPIO
```
for p in led + layer:
    GPIO.setup(p, GPIO.OUT)
```

### บรรทัดที่ 1
```
for p in led + layer:
```
เครื่องหมาย + ในที่นี้ใช้รวม List ทั้งสองเข้าด้วยกัน ก็คือ รวม GPIO ของ LED 16 ขา และ GPIO ของ Layer 4 ขา เป็นทั้งหมด 20 ขา ตัวแปร p จะรับค่าหมายเลข GPIO ทีละตัวจนครบ 20 ตัว

### บรรทัดที่ 2
```
GPIO.setup(p, GPIO.OUT)
```
กำหนดให้ GPIO ที่อยู่ในตัวแปร p ทำงานเป็น Output หรือขาส่งสัญญาณออก พูดง่าย ๆ คือเตรียมขา GPIO ทั้ง 20 ขาให้พร้อมสำหรับสั่งเปิดและปิดไฟ

## ส่วนที่ 6 กำหนดสถานะเปิดและปิด
```
LED_ON = 0
LED_OFF = 1

LAYER_ON = 1
LAYER_OFF = 0
```
ส่วนนี้กำหนดค่าที่ใช้แทนการเปิดและปิด

<img width="334" height="141" alt="image" src="https://github.com/user-attachments/assets/b3a96390-5e84-4b78-8a3d-965faa056a7e" />

# อธิบายฟังก์ชันที่ใช้ควบคุมไฟ

## ส่วนที่ 1 ฟังก์ชัน clear_led()
```
def clear_led():
    for ly in layer:
        GPIO.output(ly, LAYER_OFF)

    for lp in led:
        GPIO.output(lp, LED_OFF)
```
ฟังก์ชันนี้มีหน้าที่ปิดไฟทั้งหมด

### คำสั่งส่วนแรก
```
for ly in layer:
    GPIO.output(ly, LAYER_OFF)
```
วนทำงานกับ Layer ทั้ง 4 ชั้น การทำงานก็คือ ปิด Layer 0, ปิด Layer 1, ปิด Layer 2 และปิด Layer 3 โดยใช้ค่า LAYER_OFF = 0

### คำสั่งส่วนที่สอง
```
for lp in led:
    GPIO.output(lp, LED_OFF)
```
วนปิด LED ทั้ง 16 เส้น โดยส่งค่า 1 (LED_OFF = ปิด LED) เหตุผลที่ปิด Layer ก่อนคือป้องกันการแสดงผลโดยไม่ตั้งใจระหว่างเปลี่ยนสถานะของสาย LED สรุปคือฟังก์ชันนี้ทำให้ LED Cube อยู่ในสถานะดับทั้งหมด

## ส่วนที่ 2 ฟังก์ชัน show_led()
```
def show_led(led_list, hold_time=0.35):
    end_time = time.time() + hold_time

    while time.time() < end_time:
        for z in range(4):
            GPIO.output(layer[z], LAYER_ON)

            for pin in led_list:
                GPIO.output(pin, LED_ON)

            time.sleep(0.002)

            for pin in led_list:
                GPIO.output(pin, LED_OFF)

            GPIO.output(layer[z], LAYER_OFF)
```
ก่อนอื่นต้องรู้ว่า show_led() รับข้อมูล 2 อย่าง

led_list ความหมายคือ รายชื่อ LED ที่ต้องการให้ติด

hold_time ความหมายคือ ระยะเวลาที่ต้องการแสดงรูปแบบไฟ

ตัวอย่างเช่น
```
show_led(set1, 0.4)
```
หมายความว่า ให้แสดงไฟตามตำแหน่งใน set1 เป็นเวลาประมาณ 0.4 วินาที

### บรรทัดที่ 1 กำหนดเวลาสิ้นสุด
```
end_time = time.time() + hold_time
```
- time.time() คืออ่านเวลาปัจจุบัน
- hold_time คือเวลาที่ต้องการแสดงไฟ
- end_time คือเวลาที่จะหยุดแสดงรูปแบบนี้

ตัวอย่างเช่น ถ้ากำหนด hold_time = 0.4 ก็จะทำงานจนเวลาผ่านไปประมาณ 0.4 วินาที

### บรรทัดที่ 2 ตรวจสอบเวลา
```
while time.time() < end_time:
```
หมายถึงทำคำสั่งด้านในซ้ำไปเรื่อย ๆ ตราบใดที่เวลาปัจจุบันยังไม่ถึงเวลาสิ้นสุด

### บรรทัดที่ 3 วนเลือก Layer
```
for z in range(4):
```
คำสั่งนี้จะทำให้ตัวแปร z มีค่า 0, 1, 2, 3 ตามลำดับ หมายถึงเลือกทำงานกับ Layer 0 ก่อน แล้วจึง Layer 1, Layer 2 และ Layer 3

### บรรทัดที่ 4 เปิด Layer ที่กำลังเลือก
```
GPIO.output(layer[z], LAYER_ON)
```
ตัวอย่างเช่น สมมติว่า z = 0
```
GPIO.output(layer[0], 1)
```
ก็คือเปิด Layer 0 (GPIO25)

### บรรทัดที่ 5 เปิด LED ตามตำแหน่งที่กำหนด
```
for pin in led_list:
    GPIO.output(pin, LED_ON)
```
คำสั่งนี้จะวนเปิด LED ทุกตำแหน่งที่อยู่ใน led_list

ตัวอย่างเช่น led_list เป็น set1
```
set1 = [l00, l03, l30, l33]
```
จะเปิด LED ทั้ง 4 ตำแหน่งพร้อมกันในชั้นที่กำลังเลือกอยู่

### บรรทัดที่ 6 หน่วงเวลา
```
time.sleep(0.002)
```
ให้ LED ติดค้างไว้ 0.002 วินาที หรือ 2 มิลลิวินาที

### บรรทัดที่ ปิด LED
```
for pin in led_list:
    GPIO.output(pin, LED_OFF)
```
เมื่อครบเวลาแล้ว จะปิด LED ทุกตำแหน่งที่เปิดไว้ โดยส่งค่า 1 (LED_OFF = ปิด LED)

### บรรทัดที่ 8 ปิด Layer
```
GPIO.output(layer[z], LAYER_OFF)
```
ปิดชั้นที่กำลังทำงานอยู่ เพื่อเตรียมเปลี่ยนไปเปิดชั้นถัดไป

จากนั้นกลับไปทำตรงบรรทัดที่ 3 ใหม่ จนครบทั้ง 4 ชั้น แล้ววนซ้ำอีกครั้งตราบใดที่ยังไม่หมดเวลา hold_time

# กำหนดรูปแบบไฟ LED ทั้ง 2 ชุด
## รูปแบบที่ 1 set1
```
set1 = [l00, l03, l30, l33]
```
เป็นการกำหนดให้ LED ทั้ง 4 ตำแหน่งติดพร้อมกัน

<img width="408" height="287" alt="image" src="https://github.com/user-attachments/assets/bdd29b66-9db5-48e5-96a2-9dd2b9b5b2c6" />

```
show_led(set1, 0.4)
```
จะส่งผลให้โปรแกรมทำงานแบบนี้

<img width="234" height="140" alt="image" src="https://github.com/user-attachments/assets/bf02f8df-e710-41c9-b045-4145e8e2b6af" />

จากนั้นวนกลับไปเริ่ม Layer 0 ใหม่ สิ่งที่เราเห็นคือ จะเห็นไฟตำแหน่งมุมทั้ง 4 มุมติดเหมือนกันทุกชั้น รวมเป็น LED 16 ดวงทั้งคิวบ์

## รูปแบบที่ 2 set2
```
set2 = [l11, l12, l21, l22,
        l31, l32, l01, l02]
```
เป็นการกำหนด LED จำนวน 8 ตำแหน่งให้ติดพร้อมกัน

<img width="411" height="288" alt="image" src="https://github.com/user-attachments/assets/23109d9b-adfe-446c-be5f-71581413777e" />

```
show_led(set2, 0.4)
```
จะส่งผลให้โปรแกรมทำงานแบบนี้

<img width="241" height="144" alt="image" src="https://github.com/user-attachments/assets/19ceb86f-219c-47d1-8ee7-df55cd820033" />

8 ตำแหน่งตาม set2 คือ l11, l12, l21, l22, l31, l32, l01 และ l02

ผลที่เห็นคือ LED ทั้ง 4 ชั้นติดตามรูปแบบเดียวกัน รวมเป็น LED 32 ดวงทั้งคิวบ์

# อธิบายส่วน Main ของโปรแกรม
```
try:
    clear_led()

    while True:
        show_led(set1, 0.4)
        clear_led()
        time.sleep(0.1)

        show_led(set2, 0.4)
        clear_led()
        time.sleep(0.1)

except KeyboardInterrupt:
    pass

finally:
    clear_led()
    GPIO.cleanup()
```

### บรรทัดที่ 1 try
```
try:
    clear_led()
```
เริ่มต้นโปรแกรมด้วยการปิดไฟทั้งหมดก่อน เพื่อให้ LED Cube อยู่ในสถานะพร้อมทำงาน

### บรรทัดที่ 2 while True
```
while True:
```
หมายถึงวนทำงานซ้ำอย่างไม่มีที่สิ้นสุด จนกว่าจะมีการหยุดโปรแกรม

### บรรทัดที่ 3 เรียกใช้รูปแบบที่ 1
```
show_led(set1, 0.4)
```
สั่งให้แสดงไฟตามรูปแบบ set1 เป็นเวลาประมาณ 0.4 วินาที

### บรรทัดที่ 4 ปิดไฟทั้งหมด
```
clear_led()
time.sleep(0.1)
```
ปิด LED และทุกชั้น จากนั้นรอ 0.1 วินาที

### บรรทัดที่ 5 เรียกใช้รูปแบบที่ 2
```
show_led(set2, 0.4)
```
สั่งให้แสดงไฟตามรูปแบบ set2 เป็นเวลาประมาณ 0.4 วินาที

### บรรทัดที่ 6 ปิดไฟทั้งหมดอีกครั้ง
```
clear_led()
time.sleep(0.1)
```
ปิดไฟทั้งหมดและเว้นระยะเวลา 0.1 วินาที จากนั้นกลับไปเริ่มที่บรรทัดที่ 3 ใหม่

### บรรทัดที่ 7 หยุดโปรแกรม
```
except KeyboardInterrupt:
    pass
```
เมื่อกด Ctrl+C โปรแกรมจะหยุดการวนซ้ำ

### บรรทัดที่ 8 คืนค่าขา GPIO
```
finally:
    clear_led()
    GPIO.cleanup()
```
ไม่ว่าจะหยุดโปรแกรมด้วย Ctrl+C หรือออกจากส่วน try โปรแกรมจะพยายามปิดไฟทั้งหมดก่อนคืนค่าขา GPIO

GPIO.cleanup() ทำหน้าที่คืนค่าการตั้งค่าขา GPIO ที่โปรแกรมใช้งาน

# ภาพประกอบเพิ่มเติม

<img width="1318" height="1373" alt="1000206528" src="https://github.com/user-attachments/assets/00d8b01a-43bb-45e3-994e-ce2f43620081" />

แผนผังเมทริกซ์ของ LED

<img width="1367" height="1749" alt="1000206527" src="https://github.com/user-attachments/assets/1983f156-5f37-42a3-8892-efeaeed3ac51" />

Raspberry Pi 40 Pin T-Type GPIO Expansion Board Blue PCB T-Cobbler Breakout Adapter
