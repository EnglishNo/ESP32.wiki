<H2> ESP32 블루투스를 이용해 핸드폰으로 온도와 습도 체크하기! </H2>

![Screenshot_20230413_145853_Serial Bluetooth Terminal](https://user-images.githubusercontent.com/108172586/231667534-859b4f1f-c9a5-463c-8dca-57ad44852f7b.jpg)

<H3> ESP32, DHT11 준비 및 연결 </H3>
<OL>

![20230413_154059](https://user-images.githubusercontent.com/108172586/231676767-fa98aae1-8ab9-402c-b5fb-c8502b03c129.jpg)

  <LI> ESP32하고 DHT11를 준비한다.

![20230413_154227](https://user-images.githubusercontent.com/108172586/231676797-00e40477-d658-4b8d-b3a0-8a0605c2684c.jpg)

  <LI> 그리고 이 두 개를 연결하면 끝! <BR> (자세한 연결 방법 - https://github.com/EnglishNo/ESP32/wiki/ESP32-DHT11-And-LCD)
</OL>

<H3> ESP32 블루투스를 이용하는 방식 </H3>

<H4> 코드 작성 </H4>
<HR>

    #include <BluetoothSerial.h>
    #include <DHT.h>

    #define DHTPIN 22 // DHT11 데이터 핀을 GPIO 22에 연결
    #define DHTTYPE DHT11 // DHT11 센서 사용

    BluetoothSerial SerialBT; // ESP32 블루투스 통신에 사용할 객체 형성

    DHT dht(DHTPIN, DHTTYPE);

    void setup() {
        Serial.begin(115200); // 시리얼 통신 시작
        SerialBT.begin("ESP32"); // ESP32의 블루투스 초기화
        dht.begin(); // DHT11 센서 초기화
    }

    void loop() {
        delay(2000); // 2초 간격으로 측정

        // 온도와 습도 값을 읽어옴
        float temperature = dht.readTemperature();
        float humidity = dht.readHumidity();

        // 값이 올바르게 읽혔는지 확인
        if (isnan(temperature) || isnan(humidity)) { // isnan()함수는 괄호 안에 있는 변수 NAN(Not A Number), 즉 정상적으로 숫자를 받아들었는지 확인하는 함수.
            Serial.println("Failed to read from DHT sensor!");
            return;
        }

        // 시리얼 모니터에 값 출력 (참고로 이 부분을 지웠더니... 블루투스 시리얼 앱에서 온도와 습도가 출력이 안됨!)
        Serial.print("Temperature: ");
        Serial.print(temperature);
        Serial.print(" *C\t");
        Serial.print("Humidity: ");
        Serial.print(humidity);
        Serial.println(" %");

        // 블루투스로 값을 전송
        SerialBT.print("현재 온도: ");
        SerialBT.print(temperature);
        SerialBT.print("*C, ");
        SerialBT.print("현재 습도: ");
        SerialBT.print(humidity);
        SerialBT.println("% ");
    }
<HR>

https://user-images.githubusercontent.com/108172586/231670787-341ad45b-2306-454c-8576-c500e70007b0.mp4

(정상적으로 컴파일이 된 모습)

<H4> "블루투스 시리얼 터미널" 설치 및 스마트폰하고 ESP32 연결하는 법 </H4>
<OL>

![Screenshot_20230413_152313_Google Play Store](https://user-images.githubusercontent.com/108172586/231674380-eac00918-76f1-4296-aff7-1909a8c81d62.jpg)

  <LI> 구글 "play 스토어" 앱에 들어가서 해당 앱을 설치한다.

![Screenshot_20230413_152527_Settings](https://user-images.githubusercontent.com/108172586/231674453-269ab347-ab56-4e63-9534-d910590f481c.jpg)

  <LI> 스마트폰의 블루투스 창에 들어가서 해당 기기를 등록한다. (만약 정상적으로 컴파일이 되면, 정상적으로 ESP32라고 뜰 것이다.)

![20230413_153216](https://user-images.githubusercontent.com/108172586/231674680-79600451-4f97-494f-acdd-da6425d191f5.jpg)

  <LI> 등록한 다음, 아까 깔았던 "블루투스 시리얼 터미널" 앱에 들어가 순서대로 버튼을 누른다.

![Screenshot_20230413_153259_Serial Bluetooth Terminal](https://user-images.githubusercontent.com/108172586/231674715-bbd91db7-d410-492e-90dc-d588d79c22da.jpg)

  <LI> 그러면 여기에 들어가지는데... 여기에서 "ESP32"을 클릭하면 끝!
</OL>

![Screenshot_20230413_153523_Serial Bluetooth Terminal](https://user-images.githubusercontent.com/108172586/231677035-de580f43-e8cf-43bb-b24a-0dcbd85c7f09.jpg)

(온도와 습도가 정상적으로 출력하는 모습)



<H2> 이번 실습을 통해 알게 된 점 </H2>
<UL>
  <LI> ESP32를 사용할려면, "BluetoothSerial.h"이라는 라이브러리를 사용해야 한다는 것을 알게 되었다.
  <LI> "BluetoothSerial.h"이라는 라이브러리를 사용할려면, 아두이누 개발 환경에서 "Sketch -> Include Library -> BluetoothSerial" 순서대로 들어가야 한다는 것을 알게 되었다.
  <LI> "isnan()"이라는 함수도 알게 되었다.
</UL>

<H2> 이번 실습에서 어려웠던 점 및 해결 방식 </H2>
<UL>
  <LI> 챗 GPT를 통해 블루투스 통신 코드를 물어봐서 복사해도 코드가 작동을 안했다. (특히 SerialBT)
  <LI> 그래서 좀 더 물어봤는데, "#include<BluetoothSerial.h>를 따로 해야 한다는 것을 알게 되었고, "BluetoothSerial SerialBT;"이런 식으로 객체를 만들어야 한다는 것도 알게 되고, 라이브러리를 추가하고, 객체를 만들었더니 작동이 되었다.
  <LI> 블루투스를 통해 스마트폰에 온도와 습도가 출력되다가 EN버튼을 누르니 온도와 습도 출력이 멈추는데, EN버튼을 다시 눌려도 온도와 습도 출력이 일어나지 않았다.
  <LI> 알고보니 "블루투스 시리얼 터미널"에서 메뉴창에 들어가, "devices" 버튼을 눌려, "ESP32"를 클릭해야 온도와 습도가 다시 출력한다는 것을 알게 되었다.
</UL>