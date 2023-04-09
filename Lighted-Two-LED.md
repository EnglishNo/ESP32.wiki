<H2> 두 개의 LED 전등 ESP32를 이용해 점멸시키기 </H2>

https://user-images.githubusercontent.com/108172586/227453088-c9fab39c-d384-4968-b04d-f92d22657cb0.mp4

<BR>

<H3> 준비물 </H3>
<HR width="200">
<OL>
<LI> 브레드판 1개
<LI> ESP32 1개
<LI> LED 전등 2개
<LI> 저항 2개
<LI> 전선 3개
</OL>
<HR width="200">

<H2> ESP32 회로도 </H2>
<H3> ESP32로 두 개의 LED 전등을 점멸시키기 위한 회로 구성하는 법 </H3>
<OL>

![20230409_174641](https://user-images.githubusercontent.com/108172586/230764915-eecaba41-ba60-47de-892d-8478bad134c9.jpg)

 <LI> 전선 2개를 브레드판에 꽂는다.

![20230409_180036](https://user-images.githubusercontent.com/108172586/230764926-b9488dfa-2121-4621-b7c7-ddae9eed03ef.jpg)

 <LI> 그리고 전선 2개가 연결된 줄에 저항을 꽂는다.

![20230409_180156](https://user-images.githubusercontent.com/108172586/230764936-4ed1d22f-7546-4d21-a6eb-a4ba9ee06d03.jpg)

 <LI> 그리고 LED도 연결해 짧은 쪽 다리가 -극 표시가 있는 줄에 있도록 한다.

![20230409_180312](https://user-images.githubusercontent.com/108172586/230764942-11e8d85e-081b-4c61-83f4-a621ceece3ec.jpg)

 <LI> 마지막으로 ESP32의 GND 핀이 꽂힌 줄하고 LED 짧은 다리가 꽂힌 줄을 전선을 통해 연결시키면 끝이다.

<H3> 간단하게 묘사한 ESP32 회로도 </H3>

![마트 디바이스 회로도2_1679721571335](https://user-images.githubusercontent.com/108172586/227697966-f0db8991-90f9-48ca-ae94-89664197865a.png) <BR>

(참고로 저는 ESP32 회로도 시뮬레이션 프로그램을 깔 시 이 수업이 종강되면 잘 쓰지 않을까봐 대신 그림판으로 그림을 그려 회로도를 간단하게 묘사했습니다.)


<H2> 두 개의 LED 전등 점멸을 위한 코드 </H2>

    int LED1 = 21; // GPIO 21번에 연결된 전등 활성화를 위해 작성한 변수 <BR>
    int LED2 = 22; // GPIO 22번에 연결된 전등 활성화를 위해 작성한 변수 <BR> <BR>

    void setup() {
        pinMode(LED1, OUTPUT); // LED1을 출력모드로 설정(GPIO21에 꽂힌 전등을 점멸시키기 위한 준비 과정)

        pinMode(LED2, OUTPUT); LED2을 출력모드로 설정(GPIO22에 꽂힌 전등을 점멸시키기 위한 준비 과정)
    }

    void loop() {
        // ESP32에서 21번 Pin에 꽂힌 LED 전등이 켜졌다가 꺼지게 하도록 하는 코드
        digitalWrite(LED1, HIGH);
        delay(1000);
        digitalWrite(LED1, LOW);
        delay(1000);

        // ESP32에서 22번 Pin에 꽂힌 LED 전등이 켜졌다가 꺼지게 하도록 하는 코드
        digitalWrite(LED2, HIGH);
        delay(1000);
        digitalWrite(LED2, LOW);
        delay(1000);
    }

-코드가 성공적으로 작동된 모습 <BR>

https://user-images.githubusercontent.com/108172586/227456501-dc4b3d28-fc00-4601-b217-bed11cc200e2.mp4

<H2> 옴의 법칙, 저항 읽는 법 </H2>
<H3> 저항을 쓰는 이유 </H3>

<UL>
<LI> 보다시피 LED 등을 사용할려면 전류를 흘려보내야 한다.
<LI> 그러나 5V 전압을 이용해 전류를 흘려보낸다면 LED의 수명이 점점 깍일 수도 있다.
<LI> 몰론 ESP32를 사용한다면 저항을 쓰지 않더라도 문제는 생기지는 않으나, 저항을 쓰지 않으면 수명이 깍여 금방 고장이 날 수도 있다.
<LI> 이는 다른 전자제품에도 마찬가지이다. 저항을 쓰지 않아 제품이 금방 고장이 나 A/S가 많이 일어나면, 회사에 큰 손해가 날 수도 있다.
</UL>

<H3> 옴의 법칙 계산하는 법 </H3>

![1679974936329](https://user-images.githubusercontent.com/108172586/228759633-d43862e6-f075-455a-9a4a-233d22a044fc.png)
<BR>
<P> V = 전압(단위-V) / I = 전류(단위-A) / R = 저항(단위-Ω) </P>
예) 저항이 5Ω인 회로에서 전압 10V가 있을 때, 흐르는 전류의 양은? <BR>
10 = 5 x A 즉 흐르는 전류의 양은 약 2A이다. <BR>
(자세한 내용은 https://blog.naver.com/dreamxpeed/222802493062) <BR>

<H3> 저항 읽는 법 </H3>

![1679974831499](https://user-images.githubusercontent.com/108172586/228761705-57ae65ce-ba3d-42c3-96ef-6ceb919a4bd4.png)
![1679974834551](https://user-images.githubusercontent.com/108172586/228761714-1bea1b7c-82a7-4205-b41e-8db8ae44dca9.png)
<BR>

예) <BR>
![20230330_163040](https://user-images.githubusercontent.com/108172586/228762524-6e6b5f5b-20b6-4b7a-9548-0874b5ecb35d.jpg)
<BR>

왼쪽부터 순서대로 보면 "빨, 보, 검, 검, 갈"로 보이는 데, 표에 나오는 대로 계산을 해보면... <BR>
"2 7 0 x1 ±1%" 270 x 1 = 270Ω의 저항이라는 것을 계산해 볼 수 있으며, 오차범위는 ±1%라고 보면 된다. <BR>
(자세한 내용은 https://blog.naver.com/jamduino/220911262663) <BR>


<H2> 4주차 수업에서 문제 및 해결 과정 </H2>

<UL>
<LI type="disk"> 회로 구성을 완료하고 코드도 다 완성해서 ESP32에 해당 코드를 USB 케이블를 통해 삽입할려고 했다.
<LI type="disk"> 그러나 아무리 작동시켜도 불이 켜지지가 않자 교수님한테 질문을 하고 새 부품을 받아 바꿔 끼워도 불이 켜지지가 않았다.
<LI type="disk"> 그래서 어디선가 잘못된 줄 알았으나, 알고보니 Upload를 누르질 않아서 불이 켜지지가 않는 거였다.
</UL>

<H2> 4주차 수업을 위해 알게 된 것 </H2>

<OL Type="I">
<LI> 변수를 작성하고 출력모드나 5V를 인가할 때, 2개 이상의 변수에도 한꺼번에 할 수 있다.
<LI> ESP32 회로도를 구성할 때 내가 원하는 대로 해도 된다는 것을 알게 되었다.
<LI> 옴의 법칙에 대한 정보를 얻었다.
<LI> 저항을 읽는 법이 있다는 걸 알게 되었다.
</OL>