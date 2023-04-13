<H2> ESP32 블루투스를 이용해 핸드폰으로 온도와 습도 체크하기! </H2>

![Screenshot_20230413_145853_Serial Bluetooth Terminal](https://user-images.githubusercontent.com/108172586/231667534-859b4f1f-c9a5-463c-8dca-57ad44852f7b.jpg)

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
        if (isnan(temperature) || isnan(humidity)) { // isnan()함수는 괄호 안에 있는 변수 NAN(Not A Number), 즉 정상적으로 숫자를 받아들었는 지 확인하는 함수.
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