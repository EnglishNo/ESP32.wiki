<H2 ALIGN="left"> 아두이누 개발 환경 설치하는 법 </H2>

<OL>
  <LI> https://www.arduino.cc/en/software 사이트에 접속

  <LI> 

![Software _ Arduino 외 페이지 1개 - 개인 - Microsoft​ Edge 2023-03-17 오전 8_52_41](https://user-images.githubusercontent.com/108172586/225777697-337d44a1-7eec-405f-b095-549d39388288.png)

  <LI>

![Software _ Arduino 외 페이지 1개 - 개인 - Microsoft​ Edge 2023-03-17 오전 8_52_41](https://user-images.githubusercontent.com/108172586/225777697-337d44a1-7eec-405f-b095-549d39388288.png)

컴퓨터 OS나 버전에 따라 네모 칸의 문장 클릭

  <LI>

![Support the Arduino IDE _ Arduino 외 페이지 1개 - 개인 - Microsoft​ Edge 2023-03-17 오전 8_54_34](https://user-images.githubusercontent.com/108172586/225777761-be9335ff-99bf-4ff5-8f4e-ac7ba44372e3.png)

  <BR> 그러면 이 페이지가 뜨는데, 이때 밑줄 친 것만 클릭

  <LI> 설치 받은 것을 압축 해제하면 끝
</OL>

<H2 ALIGN="left"> ESP-32이 작동되도록 설정하기 </H2>

1.
![2023-03-24](https://user-images.githubusercontent.com/108172586/227435463-6e2178d2-0d48-4abb-8997-b54b62bf0051.png) <BR>

해당 프로그램에 들어간다.

2.
![2023-03-24 (2)](https://user-images.githubusercontent.com/108172586/227436429-d841045b-72d6-4093-918b-c649db3f9a55.png) <BR>

프로그램에 들어가게 되면 상단 위에서 "File"탭에 있는 "Preferences"창에 들어간다.

3.
![LED _ Arduino IDE 2 0 4 2023-03-24 오후 2_59_31](https://user-images.githubusercontent.com/108172586/227437841-a742a6f7-d234-4110-a645-89811d321a9f.png) <BR>
그 후 맨 밑으로 내려가 해당 버튼을 클릭하고, <BR>
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json <BR>
라는 문장을 해당 사진처럼 넣는다.
![LED _ Arduino IDE 2 0 4 2023-03-24 오후 2_59_40](https://user-images.githubusercontent.com/108172586/227437733-24634055-e22c-4580-a026-4767a9ea6c6d.png)

4.
![2023-03-24 (4)](https://user-images.githubusercontent.com/108172586/227441224-ef8b643a-2039-452b-bf39-ddc1a641d7be.png) <BR>

그리고 상단에 있는 "Tools"탭에 마우스를 대 사진 속에 있는 형광펜으로 칠해진 데를 왼쪽에서 오른쪽 순으로 순서대로 마우스를 갖다 대 Board를 설정한다.

5.마지막으로 ESP32하고 컴퓨터 사이를 USB 케이블을 통해 연결시키면 끝인데 만약 Port에 변화가 생기지 않는다면, <BR>

이 사이트에 들어가 자신의 버전에 맞는 드라이브를 설치한다. <BR>


<H2 ALIGN="left"> ESP-32에 있는 LED 전등 키는 법 </H2>

* 
![20230310_160359](https://user-images.githubusercontent.com/108172586/224247087-e2818273-e878-4c95-aa16-9f7155075c3d.jpg)


https://user-images.githubusercontent.com/108172586/224247797-78aa3339-2ea3-4d89-9edd-422731ffcd07.mp4



-ESP32 LED 전등 키는 코드-

int LED_BUILTIN = 2;

void setup() { <BR>
 pinMode(LED_BUILTIN, OUTPUT); <BR>
}

void loop() { <BR>
 digitalWrite(LED_BUILTIN, HIGH); <BR>
 delay(1000); <BR>
 digitalWrite(LED_BUILTIN, LOW); <BR>
 delay(1000); <BR>
}

https://user-images.githubusercontent.com/108172586/224248205-fec0f049-50dd-48e8-903b-5ad9ca7b584a.mp4

<BR>

*처음 써보는 깃허브 글이라 보기 어렵거나 미숙할 수 있으니 양해 부탁드립니다...

