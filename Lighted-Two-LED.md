<H2> 두 개의 LED 전등 ESP32를 이용해 점멸시키기 </H2>

https://user-images.githubusercontent.com/108172586/227453088-c9fab39c-d384-4968-b04d-f92d22657cb0.mp4

<BR>

<font size="3"> 준비물 </font>
<HR width="200">
<OL>
<LI> 브레드판 1개
<LI> ESP32 1개
<LI> LED 전등 2개
<LI> 저항 2개
<LI> 전선 3개
</OL>
<HR width="200">

<H2> 간단한 ESP32 회로도 </H2>

![마트 디바이스 회로도2_1679656716173](https://user-images.githubusercontent.com/108172586/227507799-7ead48f5-e0d4-4847-bd65-b1498ebc071b.png) <BR>

*저는 ESP32 회로도 시뮬레이션 프로그램을 깔 시 이 수업이 종강되면 잘 쓰지 않을까봐 대신 그림판으로 그림을 그려 회로도를 간단하게 묘사했습니다.


<H2> 두 개의 LED 전등 점멸을 위한 코드 </H2>

int LED1 = 21; // GPIO 21번에 연결된 전등 활성화를 위해 작성한 변수 <BR>
int LED2 = 22; // GPIO 22번에 연결된 전등 활성화를 위해 작성한 변수 <BR> <BR>

void setup() { <BR>
  // put your setup code here, to run once: <BR>
  pinMode(LED1, OUTPUT); // LED1을 출력모드로 설정(GPIO21에 꽂힌 전등을 점멸시키기 위한 준비 과정) <BR>
  pinMode(LED2, OUTPUT); LED2을 출력모드로 설정(GPIO22에 꽂힌 전등을 점멸시키기 위한 준비 과정) <BR>
} <BR>

void loop() { <BR>
  // put your main code here, to run repeatedly: <BR>
  digitalWrite(LED1, HIGH); // LED1(21번 Pin)에 5V 인가 <BR>
  delay(1000); // 1000ms 대기 (1초) <BR>
  digitalWrite(LED1, LOW); // LED1(21번 Pin)에 0V 인가 <BR>
  delay(1000); // 1000ms 대기 (1초) <BR>
  digitalWrite(LED2, HIGH); // LED2(22번 Pin)에 5V 인가 <BR>
  delay(1000); // 1000ms 대기 (1초) <BR>
  digitalWrite(LED2, LOW); // LED2(22번 Pin)에 0V 인가 <BR>
  delay(1000); // 1000ms 대기 (1초) <BR>
} <BR>

-코드가 성공적으로 작동된 모습 <BR>

https://user-images.githubusercontent.com/108172586/227456501-dc4b3d28-fc00-4601-b217-bed11cc200e2.mp4


<H2> 4주차 수업을 위해 알게 된 것 </H2>

<OL Type="I">
<LI> 변수를 작성하고 출력모드나 5V를 인가할 때, 2개 이상의 변수에도 한꺼번에 할 수 있다.
<LI> ESP32 회로도를 구성할 때 내가 원하는 대로 해도 된다는 것을 알게 되었다.
</OL>