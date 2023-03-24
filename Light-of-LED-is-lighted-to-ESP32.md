<H2 ALIGN="center"> ESP32 핀 맵 </H2>

![1679039428677](https://user-images.githubusercontent.com/108172586/227430575-351046fe-38ce-4438-a87f-2983cee9ff75.jpg)


<H2 ALIGN="center"> ESP32를 이용해 외부 LED전등 키기 </H2>

<UL>
<LI> <FONT size="6"> ESP32를 사용한 전기회로 세팅 </FONT> <BR>
 
![20230317_163657](https://user-images.githubusercontent.com/108172586/225884331-e3e753e6-e1ab-46b6-88ab-28b70dba53fb.jpg) <BR>
1.GPIO22 옆에 저항 전선을 꽂는다.

2.저항 전선 옆 쪽에 LED 전등(+가 아래, -극이 위)을 꽂는다.

3.LED 전등 -쪽(짧은 다리 쪽)옆에 전선을 꽂아 -극 선까지 연결한다.

4.그 후 또 다른 전선을 -극에서 꽂아 GND(위에서 7번째)하고 연결되도록 꽂는다.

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



