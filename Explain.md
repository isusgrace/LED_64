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
# ส่วนที่ 1 เรียกใช้งาน Library
```
import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BCM)
```
