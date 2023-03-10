* 
![20230310_160359](https://user-images.githubusercontent.com/108172586/224247087-e2818273-e878-4c95-aa16-9f7155075c3d.jpg)

Uploading LED _ Arduino IDE 2.0.4 2023-03-10 16-08-08.mp4…

-ESP32 LED 전등 키는 코드-

int LED_BUILTIN = 2;

void setup() {
 pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
 digitalWrite(LED_BUILTIN, HIGH);
 delay(1000);
 digitalWrite(LED_BUILTIN, LOW);
 delay(1000);
}