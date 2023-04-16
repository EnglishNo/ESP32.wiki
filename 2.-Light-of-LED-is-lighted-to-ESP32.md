<H2> ESP32 핀 맵 및 브레드판 구조 </H2>
<H3> ESP32 핀 맵 </H3>

![1679039428677](https://user-images.githubusercontent.com/108172586/227430575-351046fe-38ce-4438-a87f-2983cee9ff75.jpg)

-핀 맵 (회로도 구성할 때 이 사진을 참고하면서 하면 좋다!)

<H3> 브레드판 모습 및 구조 </H3>

![image](https://user-images.githubusercontent.com/108172586/230758872-20837fce-0883-4e6c-bca8-b10994370f03.png)

*주의 - 브레드판에서 회로 연결할 때, 한 부품을 같은 줄에 연결하고 전류를 흘려보낸다면, 고장이 발생할 수도 있다! <BR>
(자세한 내용 - https://binworld.kr/13)

<H2> ESP32를 이용해 외부 LED전등 키기 </H2>
<H3> ESP32를 사용한 전기회로 세팅 </H3>
<OL>

![20230409_160049](https://user-images.githubusercontent.com/108172586/230761853-f4ccb597-2eda-459a-9731-5d74cb92c4d4.jpg)

  <LI> GPIO22 옆에 저항 전선을 꽂는다. (전류가 흐르는 곳이라면 아무 데나 상관없음!)

![20230409_160246](https://user-images.githubusercontent.com/108172586/230761859-cde50095-2fee-42ac-85aa-e0a7ab688edf.jpg)

  <LI> 저항 전선 옆 쪽에 LED 전등을 꽂는다. (이 때, LED 두 다리 중 긴 쪽이 +극을 향해 꽂아야 하는데, 저항과 같은 줄에 긴 다리를 꽂아야 한다.)

![20230409_160659](https://user-images.githubusercontent.com/108172586/230761878-ff7d5242-343b-4406-b03c-ac435c53eda5.jpg)

  <LI> 그리고 LED 짧은 다리가 꽂혀 있는 줄하고 -극 표시가 있는 줄을 전선 한 개로 연결한다.

![20230409_160903](https://user-images.githubusercontent.com/108172586/230761883-c76263a4-3fa6-401f-bb12-d86dfc1006f7.jpg)

  <LI> 마지막으로 ESP32의 GND 핀이 연결된 줄을 전선을 통해 -극 표시가 있는 줄하고 연결 시키면 끝이다.

<H3> 외부 LED 점멸을 위한 코드 및 컴파일 </H3>
<HR>

    int LED_BUILTIN = 22; // GPIO22에 시작하기 때문에 22로 작성 <BR>

    void setup() {
        pinMode(LED_BUILTIN, OUTPUT); // LED_BUILTIN을 출력모드로 설정
    }

    void loop() {
        digitalWrite(LED_BUILTIN, HIGH); // LED_BUILTIN(22번 Pin)에 5V 인가
        delay(1000); // 1000ms 대기 (1초)
        digitalWrite(LED_BUILTIN , LOW);// LED_BUILTIN(22번 Pin)에 0V 인가
        delay(1000); // 1000ms 대기 (1초) 
    }
<HR>


https://user-images.githubusercontent.com/108172586/230762359-0cdac47b-6f8f-4b5e-b192-40e9a58949f1.mp4

-코드가 성공적으로 작동한 모습

<H3> 성공적으로 외부의 LED 전등에 불이 켜지는 모습 </H3>

https://user-images.githubusercontent.com/108172586/230762512-fa258fd5-6822-4170-9902-e25681c4db81.mp4



<H2> 이번 수업에서 어려웠던 점 그리고 해결 방식 </H2>
<UL>
 <LI type="disk"> LED를 오랜만에 봐서 어느 쪽 다리가 +극이고 -극인지 까먹었으나, 나중에 긴 쪽이 +극이라는 것을 깨달았습니다.
 <LI type="disk"> LED를 브레드판에 꽂을 때, 긴 쪽을 어느 방향으로 꽂아야 할지 몰랐으나, 핀에서 전류가 처음으로 흐르는 곳에 +극, GND핀이 꽂힌 줄이 -극에 꽂아야 한다는 것을 알게 되었습니다.
</UL>

<H2> 이번 수업에서 알게 된 점 </H2>
<UL>
 <LI type="disk"> LED 전등에는 두 개의 다리가 있는데, 긴 쪽이 +극, 짧은 쪽이 -극에 꽂아야 한다.
 <LI type="disk"> 브레드판의 구조에 대해 알게 되었다.
 <LI type="disk"> "digitalWrite(LED_BUILTIN, HIGH)"이 5V 전류를 흐르게 하는 함수, "digitalWrite(LED_BUILTIN , LOW)"이 0V 즉, 전류가 그만 흐르게 하는 함수임을 알게 되었다.
 <LI type="disk"> ESP32를 통해 전류가 흐르게 만들 때, GPIO22, GPIO21와 같이 처음으로 전류가 흐르는 곳이 +극, GND이 -극(전류가 도착하는 곳으로 생각하면 될 듯?)이랑 비슷하다.
</UL>