<H2 ALIGN="left"> 아두이누 개발 환경 설치하는 법 </H2>

<OL>
  <LI> https://www.arduino.cc/en/software 이 링크를 통해 사이트에 들어간다.
  <LI> 컴퓨터 OS나 버전에 따라 네모 칸의 문장 클릭한다.

![Software _ Arduino 외 페이지 1개 - 개인 - Microsoft​ Edge 2023-03-17 오전 8_52_41](https://user-images.githubusercontent.com/108172586/225777697-337d44a1-7eec-405f-b095-549d39388288.png)

  <LI> 그러면 이 페이지가 뜨는데, 이때 밑줄 친 것만 클릭한다.

![Support the Arduino IDE _ Arduino 외 페이지 1개 - 개인 - Microsoft​ Edge 2023-03-17 오전 8_54_34](https://user-images.githubusercontent.com/108172586/225777761-be9335ff-99bf-4ff5-8f4e-ac7ba44372e3.png)

  <LI> 설치 받은 것을 압축 해제하면 끝
</OL>

<H2 ALIGN="left"> ESP32가 작동되도록 설정하기 </H2>

<OL> 
  <LI> 해당 프로그램에 들어간다.

![2023-03-24](https://user-images.githubusercontent.com/108172586/227435463-6e2178d2-0d48-4abb-8997-b54b62bf0051.png) <BR>

  <LI> 프로그램에 들어가게 되면 상단 위에서 "File"탭에 있는 "Preferences"창에 들어간다.

![2023-03-24 (2)](https://user-images.githubusercontent.com/108172586/227436429-d841045b-72d6-4093-918b-c649db3f9a55.png) <BR>

  <LI> 그 후 맨 밑으로 내려가 해당 버튼을 클릭한다.

![LED _ Arduino IDE 2 0 4 2023-03-24 오후 2_59_31](https://user-images.githubusercontent.com/108172586/227437841-a742a6f7-d234-4110-a645-89811d321a9f.png) <BR>

  <LI> 버튼을 클릭할 시 이런 창이 뜨는데, 이 창에 "https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json"을 해당 사진처럼 넣는다.

![LED _ Arduino IDE 2 0 4 2023-03-24 오후 2_59_40](https://user-images.githubusercontent.com/108172586/227437733-24634055-e22c-4580-a026-4767a9ea6c6d.png)

  <LI> 그리고 상단에 있는 "Tools"탭에 마우스를 대 사진 속에 있는 형광펜으로 칠해진 데를 왼쪽에서 오른쪽 순으로 순서대로 마우스를 갖다 대 Board를 설정한다.

![2023-03-24 (4)](https://user-images.githubusercontent.com/108172586/227441224-ef8b643a-2039-452b-bf39-ddc1a641d7be.png)

  <LI>마지막으로 ESP32하고 컴퓨터 사이를 USB 케이블을 통해 연결시키면 끝!

  <LI> 근데 만약 연결이 되지 않는다면, <BR>
       https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads#software <BR>
       이 사이트에 들어가서 드라이버를 설치하면 될 것이다. (근데 내가 설치한 곳이랑 다른 곳 같아서 안 될 수도..?)

<H2 ALIGN="left"> ESP32에 있는 LED 전등 키는 법 </H2>

![20230310_160359](https://user-images.githubusercontent.com/108172586/224247087-e2818273-e878-4c95-aa16-9f7155075c3d.jpg)

-ESP32 내부에 내장된 전등이 켜진 모습

<H3 ALIGN="left"> ESP32에 있는 LED 전등 점멸을 위한 코드 및 성공적인 컴파일 모습 </H3>
<HR>

    int LED_BUILTIN = 2;

    void setup() {
        pinMode(LED_BUILTIN, OUTPUT);
    }

    void loop() {
        digitalWrite(LED_BUILTIN, HIGH); <BR> // LED 전등이 켜지도록 해주는 함수
        delay(1000); <BR> // 1초 동안 대기 시켜주는 함수
        digitalWrite(LED_BUILTIN, LOW); <BR> // LED 전등이 꺼지도록 해주는 함수
        delay(1000); <BR>
    }
<HR>

https://user-images.githubusercontent.com/108172586/224247797-78aa3339-2ea3-4d89-9edd-422731ffcd07.mp4

-코드를 성공적으로 작성해 컴파일이 정상적으로 작동하는 모습

<H3 ALIGN="left"> ESP32의 LED 전등이 성공적으로 커졌다가 꺼지는 모습 </H3>

https://user-images.githubusercontent.com/108172586/224248205-fec0f049-50dd-48e8-903b-5ad9ca7b584a.mp4

-ESP32 전등이 점멸하는 모습



<H2> 이번 수업에서 어려웠던 점 및 해결 방식 </H2>
<UL>
  <LI type="disk"> 아두이누 개발 환경 및 다른 과정이 성공적으로 따라했는데도 불구하고, 컴퓨터와 ESP32 연결이 성공적이지 못했던 적이 있었다.
  <LI type="disk"> 그래서 드라이버를 설치하고 성공적으로 연결이 되었다.
  <LI type="disk"> 그리고 이때는 "digitalWrite()" 함수를 잘 몰랐는데, LED 전등 점멸에 필요하다는 함수이라는 것을 지금은 알고 있다.
</UL>



<H2> 이번 수업에서 알게 된 점 </H2>
<UL>
  <LI type="disk"> ESP32 내부의 LED 전등을 점멸할려면 핀 번호를 "2"로 설정해야 한다.
  <LI type="disk"> "digitalWrite(LED_BUILTIN, HIGH)"는 핀 번호 2번에 전류를 5V 흘려주는 함수이다.
  <LI type="disk"> "digitalWrite(LED_BUILTIN, LOW)"는 핀 번호 2번에 흐르는 전류를 0v로, 즉 전류 흐름을 멈추려면 쓰는 함수이다.
</UL>