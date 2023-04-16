<H2> 블루투스를 이용해 LED 빛 점멸시키기 </H2>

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