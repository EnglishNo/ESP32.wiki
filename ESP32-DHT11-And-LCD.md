<H2> ESP32를 통해 DHT11를 사용해 LCD에 온도와 습도 측정한 거 띄우기 </H2>


https://user-images.githubusercontent.com/108172586/229332335-2c4541f5-d536-4eea-bdf9-9067ec9d3b23.mp4

<BR>

<B> <font size="4"> 해야 할 일 </font> </B>
<UL>
<LI type="disk"> ESP32 준비
<LI type="disk"> DHT11하고 ESP32 연결
<LI type="disk"> DHT11 작동 실험
<LI type="disk"> ESP32하고 LCD 연결
<LI type="disk"> LCD 정상적으로 작동하는 지 확인하기
</UL>


<H2> ESP32하고 DHT11 연결하기 </H2>
<B> <font size="4"> DHT11이란? </font> </B> <BR>
<HR width="84">

![20230331_194223](https://user-images.githubusercontent.com/108172586/229099363-f6c4a67b-8885-46e3-af4c-e34186ef5aee.jpg)
<BR>
*<font size="2"> DHT11의 생김새 </font>

DHT11는 온습도센서로, ESP32를 통해 온도나 습도를 체크할 때 쓰는 센서이다. 참고로 DHT22라고 DHT11보다 성능이 더 좋고, 정확한 온도나 습도 체크가 가능한 센서도 있으나, 우리는 더 값싼 DHT11를 통해 실습한다.

<B> <font size="4"> ESP32하고 DHT11를 연결하는 법 </font> </B> <BR>
<HR width="229">

<OL type="i">

![20230331_195035](https://user-images.githubusercontent.com/108172586/229102828-979cb30f-61a2-46df-b253-b602febc13bd.jpg)

<BR>
<LI> ESP32하고 DHT11를 준비한다. <BR>

![20230331_195224](https://user-images.githubusercontent.com/108172586/229102926-a71c7e78-77b2-4ea3-8ba3-f765bd773c19.jpg)

<BR>
<LI> DHT11를 전선을 통해 브레드 판에서 ESP32하고 연결이 되도록 하는데, DHT11에서 전선 꽂는 곳 위를 보면 GND, DATA, VCC이 있는데, GND는 ESP32의 GND핀이 연결된 줄에, DATA는 FLASH같은 특수한 핀을 제외한 모든 핀(GPIO14, GPIO21 등 근데 이상하게도 GPIO12에 꽂으면 컴파일이 실패함), VCC는 3.3V핀이 꽂힌 줄에다가 연결한다.(5V핀이 연결된 라인에 꽂다가 수명이 깍이거나 고장날 수도 있으니 3.3V에 꽂은 것이다.) <BR>

![2023-04-02 (1)](https://user-images.githubusercontent.com/108172586/229333994-34e08f80-ce79-4cba-835f-db0a204f6a32.png)

<LI> 해당 라이브러리를 설치한다. <BR>

<HR>
#include "DHT.h" // DTH.h 라이브러리 추가
DHT dht(13, DHT11); // DHT 설정 dht(핀, DHT 종류)

void setup() { <BR>
  Serial.begin(9600); // 함수 괄호 안의 숫자는 시리얼 통신 속도를 의미, 9600(9600bps (비트/초))는 가장 일반적인 값 <BR>
  dht.begin(); // 센서와 통신하기 전 적절한 대기 시간을 설정하고, 통신 프로토콜을 초기화하는 함수, DHT11와의 통신 초기화하고, 측정을 시작하기 위한 작업을 수행하는 함수 <BR>
} <BR>

void loop() { <BR>
  int tem = dht.readTemperature(); // 온도 값 정수형 변수 tem에 저장 <BR>
  int hum = dht.readHumidity(); // 습도 값 정수형 변수 hum에 저장 <BR>
  Serial.print(F("Hum: ")); // 문장 "Hum: " 시리얼 모니터(Serial Monitor)에 출력 <BR>
  Serial.print(hum); // 습도 값 출력 <BR>
  Serial.print(F(" % ")); // 문장 " % " 시리얼 모니터(Serial Monitor)에 출력 <BR>

  Serial.print(F("Temp: ")); <BR>
  Serial.print(tem); <BR>
  Serial.println(F(" *C ")); <BR>
  delay(1200); <BR>
} <BR>
<HR>
<LI> 위의 코드를 작성해 USB 케이블를 통해 컴퓨터와 연결해 컴파일한다. <BR>

https://user-images.githubusercontent.com/108172586/229109410-e3d71158-739d-4c13-bfdd-26376975782b.mp4

<BR>
*<font size="2"> 코드가 성공적으로 작동하는 모습 </font> <BR>

![2023-03-31](https://user-images.githubusercontent.com/108172586/229113041-93f97f23-f0d4-4f85-b1f8-026eb5b85950.png)

<BR>
<LI> 코드가 정상적으로 작동하면 Serial Monitor(시리얼 모니터)에 온도하고 습도가 정상적으로 뜬다. <BR>
</OL>


<H2> ESP32하고 DHT11, LCD를 연결해 LCD에 온도와 습도 띄우기 </H2>
<B> <font size="4"> LCD이란? </font> </B> <BR>
<HR width="69">

![20230402_135315](https://user-images.githubusercontent.com/108172586/229332213-8bbe5bee-17be-463b-95cd-70c698301f77.jpg)
<BR>
*<font size="2"> LCD의 생김새 </font>
<BR>

<UL>
<LI> LCD는 액정 디스플레이 또는 액정 표시장치를 의미하며, 뒷면에 빛을 내는 백라이트를 배치하고 앞면에 액정을 두어 전기신호에 따라 빛을 차단하거나 통과시키는 방식으로 문자나 숫자 등을 표시하는 장치이다.
<LI> 아두이누 시뮬레이터에서 제공하는 LCD를 1602 LCD라고 하는데, 가로로 16개, 세로로 2줄을 표현할 수 있는 LCD라는 의미이다. (참고로 우리 수업시간에 사용한 LCD도 가로로 16개 문자, 세로로 2줄 표현할 수 있다.)
<LI> 자세한 내용은 https://wikidocs.net/30884
</UL>

<B> <font size="4"> LCD에서 온도와 습도 띄우는 과정 </font> </B> <BR>
<HR width="237">

<OL type="i">

![20230402_105836](https://user-images.githubusercontent.com/108172586/229334620-a5cfd208-130a-4446-8fd3-4ec5bf9fdc8f.jpg)

<BR>
<LI> ESP32하고 DHT11이 연결된 브레드판하고 LCD를 준비한다.

![20230402_114527](https://user-images.githubusercontent.com/108172586/229334581-e9415e4c-a157-45b1-bb74-d0d392c4b486.jpg)

<BR>
<LI> LCD를 브레드판에 연결을 하는데, GND는 ESP32의 GND핀하고 연결된 줄에 전선을 통해 꽂고, VCC는 5V핀이 꽂힌 줄에 연결한다.
<LI> 그 다음에 LCD의 SDA핀하고 SCL핀도 전선을 통해 연결해야 하는데, 주의할 점은 SDA핀은 ESP32의 GPIO21에 꽂고, SCL핀을 GPIO22에 꽂아야 한다. 만약 그렇게 하지 않으면, 나중에 코드가 정상적으로 컴파일 되더라도 LCD에 정상적으로 온도와 습도가 표시되지 않는다.

![2023-04-02](https://user-images.githubusercontent.com/108172586/229333308-780657b8-2ceb-416c-9f1e-c58ed92e8d23.png)
<BR>
<LI> 해당 라이브러리를 설치한다.

<HR>
#include <DHT.h> // DHT11를 작동시키기 위한 라이브러리 가져오기 <BR>
#include <LiquidCrystal_I2C.h> // LCD를 연결시키기 위한 라이브러리 가져오기 <BR>
#include <Wire.h> // I2C(여러 개의 디바이스들이 서로 통신할 수 있도록 하는 통신 프로토콜 중 하나로, I2C는 2개의 선 (SCL, SDA)으로 데이터를 전송) 통신을 사용을 위해 가져올 라이브러리 <BR>

int col = 16; // LCD의 가로의 길이(16개의 문장) <BR>
int row = 2; // LCD의 세로의 길이(2줄) <BR>
LiquidCrystal_I2C lcd(0x27, col, row); // 순서대로 LCD의 주소, 가로의 길이, 세로의 길이 - LCD 작동을 위한 코드 <BR>

DHT dht(13, DHT11); // DHT 설정 dht(핀, DHT 종류) <BR>

void setup() { <BR>
  Serial.begin(9600); <BR>
  lcd.init(); // LCD 모듈 초기화 <BR>
  lcd.backlight(); // 화면 밝기 설정(LCD의 백라이트를 켜줌) <BR>
  dht.begin(); <BR>
} <BR>

void loop() { <BR>
  delay(1000); <BR>
  printValues(); <BR>
} <BR>

// 온도하고 습도를 LCD에 표시해 줄 함수 <BR>
void printValues() { <BR>
  lcd.setCursor(0,0); // LCD의 첫번째 줄에 글씨를 표시하게 해줌 <BR>
  lcd.print(F("Hum: ")); <BR>
  lcd.print(dht.readHumidity()); <BR>
  lcd.print(F(" %")); <BR>

  lcd.setCursor(0,1); // LCD의 두번째 줄에 글씨를 표시하게 해줌 <BR>
  lcd.print(F("Temp: ")); <BR>
  lcd.print(dht.readTemperature()); <BR>
  lcd.print(F(" *C")); <BR>
  delay(2000); <BR>
  lcd.clear(); // LCD에 표시된 글자 지워주는 함수 <BR>
} <BR>
<HR>
<LI> 위의 코드를 작성해 컴파일한다.


https://user-images.githubusercontent.com/108172586/229334164-26534e69-1339-46dc-a66e-496083e4a09d.mp4

<BR>
*<font size="2"> 코드가 성공적으로 작동하는 모습 </font> <BR>

<LI> EN버튼을 누르면 이제 LCD에 온도와 습도가 표시된다.


<H2> 수업을 통해 알게 된 점 </H2>
<UL>
<LI type="disk"> DATA핀이 있을 때, ESP32의 특수 핀을 제외하고 거의 모든 핀에 꽂아도 된다는 것을 알게 됨
<LI type="disk"> DHT11하고 LCD를 동시에 쓸려면 <Wire.h> 라이브러리를 가져와야 한다는 것을 알게 됨
<LI type="disk"> 전선을 통해 ESP32의 GND핀을 -극하고 연결시키면 그 -극은 GND 기능을 가지게 된다는 걸 알게 됨
</UL>


<H2> 문제 및 해결과정 </H2>
<B> <font size="4"> LCD 작동 실험에서... </font> </B> <BR>
<HR width="146">

<UL>
<LI type="disk"> LCD에 "Hello World!"가 나오질 않았음.
<LI type="disk"> 이는 다른 LCD에도 나오질 않아서 chat GPT한테 물어봄.
<LI type="disk"> 그리고 원인 중 하나가 LCD 주소를 잘못 입력 했을 수도 있다고 해서 주소를 0x3f에서 0x27로 바꾸자 정상 작동됨.
</UL>

<B> <font size="4"> LCD에 온도와 습도 띄우기에서... </font> </B> <BR>
<HR width="231">

<UL>
<LI type="disk"> 코드를 동작시킬 때, 오류가 떠서 컴파일이 실패했었음.
<LI type="disk"> 그래서 코드를 살펴봤을 때, 오타가 난 것을 발견함.
<LI type="disk"> 그래도 컴파일이 안되자, 다른 코드를 보면서 비교해 봤는데, 온도나 습도를 알려주는 코드는 F()함수 안에 들어가지 않는 것을 발견함.
<LI type="disk"> F()함수를 제거한 결과, 드디어 정상적으로 작동하기 시작함.
<LI type="disk"> 집에서 LCD하고 DHT11를 다시 연결할 때, 이상하게도 LCD에 온도와 습도가 뜨질 않아 LCD가 또 고장난 게 아닐까 생각 했었는데, LCD의 SDA핀을 GPIO21에 꽂고, SCL핀을 GPIO22에 꽂으면 정상 작동함.
</UL>