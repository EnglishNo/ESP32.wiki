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

![rawingPicture_1679049021962](https://user-images.githubusercontent.com/108172586/225883515-b221d43d-5970-4c15-bd36-afeffa592b9a.png) <BR>
(쉬운 이해를 위한 전기 회로를 간단하게 표현한 그림이다.)

<LI> <FONT size="6"> 아두이누 개발 환경 실행 </FONT>

int LED_BUILTIN = 22; // GPIO22에 시작하기 때문에 22로 작성 <BR>

void setup() { <BR>
  pinMode(LED_BUILTIN, OUTPUT); // LED_BUILTIN을 출력모드로 설정 <BR>
} <BR>

void loop() { <BR>
  digitalWrite(LED_BUILTIN, HIGH); // LED_BUILTIN(22번 Pin)에 5V 인가 <BR>
  delay(1000); // 1000ms 대기 (1초) <BR>
  digitalWrite(LED_BUILTIN , LOW);// LED_BUILTIN(22번 Pin)에 0V 인가 <BR>
  delay(1000); // 1000ms 대기 (1초) <BR>
} <BR> <BR>
이런 식으로 아두이누 개발 환경에서 코드를 작성한다. <BR>


https://user-images.githubusercontent.com/108172586/225888371-164bf800-f565-483b-9b43-b7c2b8cde34f.mp4

(코드가 성공적으로 작동한 모습)

<LI> <FONT size="6"> 성공적으로 외부의 LED 전등에 불이 켜지는 모습 </FONT> <BR>

https://user-images.githubusercontent.com/108172586/225889007-869fd71b-9809-4b38-aada-96e89a573a62.mp4



