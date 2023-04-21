<H2> 블루투스를 이용해 LED 빛 점멸시키기 </H2>

![20230416_185509](https://user-images.githubusercontent.com/108172586/232291470-82014c9c-476f-43da-a647-67bb50263180.jpg)

<H3> 코드 작성 </H3>
<HR>

    #include <BluetoothSerial.h>

    int LED = 22; // 핀 번호 22
    BluetoothSerial BT;

    void setup() {
        // 블루투스 통신 준비
        BT.begin("ESP32"); // ()안의 문장은 블루투스 모듈의 이름을 지정하는 것 즉, 블루투스 이름을 "ESP32"로 정한 것이다.
        Serial.begin(115200);
        // GPIO 22 출력모드로 설정
        pinMode(LED, OUTPUT);
    }

    void loop() {
        char message = BT.read(); // 데이터를 읽을 수 있는 함수

        if (message == 'o' || message == '0' || message == 'O') {
            digitalWrite(LED, HIGH); // GPIO 22에 5V 인가

            // 시리얼 모니터 및 블루투스 시리얼 터미널 앱에 값 출력
            Serial.println("LED 빛이 켜졌습니다.");
            BT.println("LED 빛이 켜졌습니다.");
        }

        else if (message == 'x') {
            digitalWrite(LED, LOW); // GPIO 22에 0V 인가 (LED 점멸 종료)

            // 시리얼 모니터 및 블루투스 시리얼 터미널 앱에 값 출력
            Serial.println("LED 빛이 꺼졌습니다.");
            BT.println("LED 빛이 꺼졌습니다.");
        }
    }
<HR>

https://user-images.githubusercontent.com/108172586/232290793-cca8fe42-5f0f-4644-bfa5-c23eede07e8e.mp4

(정상적으로 컴파일이 실행되는 모습)

<H3> LED 회로 설계 </H3>

![20230416_165100](https://user-images.githubusercontent.com/108172586/232291113-70548657-7217-4677-a5bf-8e32e4fa8856.jpg)

(자세한 설계 - https://github.com/EnglishNo/ESP32/wiki/Light-of-LED-is-lighted-to-ESP32 <BR>
혹은 https://github.com/EnglishNo/ESP32/wiki/Lighted-Two-LED)
<P> -저는 GPIO 22에서 시작하기 위해 이런 식으로 회로도를 구성했으니, 하고 싶은 핀을 결정해 위의 출처를 참고하면서 회로도를 구성하시면 됩니다. </P>

<H3> 블루투스 시리얼 터미널 앱 준비 </H3>

![Screenshot_20230413_152313_Google Play Store](https://user-images.githubusercontent.com/108172586/232291624-ae4a2de6-67be-41e4-b6a7-6e79d40735cc.jpg)

(자세한 내용 - https://github.com/EnglishNo/ESP32/wiki/I'm-used-ESP32-Bluetooth#-%EB%B8%94%EB%A3%A8%ED%88%AC%EC%8A%A4-%EC%8B%9C%EB%A6%AC%EC%96%BC-%ED%84%B0%EB%AF%B8%EB%84%90-%EC%84%A4%EC%B9%98-%EB%B0%8F-%EC%8A%A4%EB%A7%88%ED%8A%B8%ED%8F%B0%ED%95%98%EA%B3%A0-esp32-%EC%97%B0%EA%B2%B0%ED%95%98%EB%8A%94-%EB%B2%95-)

<P> -위의 앱을 까셨으면, 위의 출처에 들어가셔서 참고하면서 연결하면 됩니다! </P>

![Screenshot_20230416_182747_Serial Bluetooth Terminal](https://user-images.githubusercontent.com/108172586/232291971-d443e44a-1964-4140-8769-4858a9c26583.jpg)

<P> -이제 블루투스 시리얼 터미널 앱 하단에서 'o', 'O', '0'를 입력하면 LED에 불이 켜질 겁니다! 'x'를 입력하면 그 반대로 불이 꺼지게 되고요! </P>


<H2> 이번 실습에서 새로 알게 된 점 </H2>
<UL>
  <LI type="disk"> <BluetoothSerial.h> 라이브러리의 "read()" 함수는 입력한 값을 읽어오는 함수로, 만약 블루투스 시리얼 앱에서 'o'를 입력하면, 'o'를 넣고자 하는 변수가 있다면, 거기에 그대로 'o' 문자가 넣어진다.
  <LI type="disk"> <BluetoothSerial.h> 라이브러리의 "available()" 함수는 시리얼 포트로부터 읽을 수 있는 바이트 수를 반환하며, 시리얼 포트로부터 데이터가 수신되었는지 확인할 수 있다고 한다.
  <LI type="disk"> "(BluetoothSerial 라이브러리로 만든 객체 이름).begin()"에서 괄호 안에서 문장을 넣으면, 괄호 안의 문장으로 블루투스 모듈의 이름이 정해진다.
</UL>

<H2> 이번 실습에서 어려웠던 점 및 해결 과정 </H2>
<UL>
  <LI type="disk"> 처음에 Chat GPT를 통해 코드를 물어볼 때, 처음 봤던 라이브러리나 함수들이 있어 어려울 줄 알았지만, 저번 실습에서 써던 라이브러리 <BluetoothSerial.h>로도 할 수 있다고 해 <BluetoothSerial.h> 라이브러리를 이용해 코드를 작성했다.
  <LI type="disk"> 근데 컴파일할려고 하면 인식 안되는 함수(오타), 실수로 넣어진 단어, ';' 미 작성, 코드 작성 실수 등으로 인 컴파일이 실패했으나, 순서대로 해결하니 나중에 컴파일이 되었다.
  <LI type="disk"> 컴파일이 완료되고, 블루투스 시리얼 터미널하고 ESP32를 연결하고자 했으나, 연결이 실패했다고 해, "Serial.print()" 함수를 추가하고, 시리얼 모니터를 킬 때 그나마 작동되었다.
  <LI type="disk"> <BluetoothSerial.h> 라이브러리의 "available()" 함수를 이용해 통신 실패하고 완료를 성공할려고 했으나, 같은 값이 여러 번 출력되고, 자꾸 원하는 결과가 나오지 않아 "available()" 함수를 제거했다. 그리고 정상적으로 LED 불이 켜졌다.
</UL>