<H2> LCD 주소 구하는 방법 </H2>

![LCD_Address _ Arduino IDE 2 0 4 2023-04-07 오후 3_27_34](https://user-images.githubusercontent.com/108172586/230555110-d2d06385-b1df-4f63-aa16-20b2b70be8c9.png)
<BR>

<H3> LCD 주소 구할 때 쓰는 코드 </H3>
<HR>

    #include <Wire.h> // Wire 라이브러리 포함 <BR>
    
    void setup() {
        Serial.begin(9600); // Serial 통신 시작
        while (!Serial); // Serial 통신 초기화 (Serial 통신이 시작될 때까지 대기)
  
        Wire.begin(); // I2C 인터페이스 초기화
        Serial.println("Scanning I2C devices..."); // "Scanning I2C devices..." 출력
 
        byte count = 0; // 발견된 장치 수를 저장할 변수 count 선언 및 초기화
        for (byte i = 8; i < 120; i++) { // I2C 장치의 주소는 8~119 사이의 값
            Wire.beginTransmission(i); // i 주소에 대한 I2C 전송 시작, i 변수가 LCD의 주소를 인수로 받음

            if (Wire.endTransmission() == 0) { // 전송이 성공하면 (0 반환)
                Serial.print("Found I2C device at address 0x"); // "Found I2C device at address 0x" 출력

                if (i < 16) { // i가 16보다 작으면 (1자리 수)
                    Serial.print("0"); // "0" 출력
                }

            Serial.println(i, HEX); // i를 16진수로 출력
            count++; // 발견된 장치 수 증가
            }
        }
  
        if (count == 0) { // 발견된 장치가 없으면
            Serial.println("No I2C devices found"); // "No I2C devices found" 출력
        }
  
        else { // 발견된 장치가 있으면
            Serial.println("done"); // "done" 출력
        }
    }
 
    void loop() {
        // 아무 작업도 하지 않음
    }
<HR>
<H3> LCD하고 ESP32 연결 </H3>

![다운로드](https://user-images.githubusercontent.com/108172586/230755372-77a1e915-6cbe-41fb-9b81-59ddd69ca101.jpeg)

(자세한 내용 - https://makernambo.com/m/82) <BR>
*주의 - 이 사진에 나오는 핀맵 위치는 저희가 쓰고 있는 ESP32하고 다르므로 ESP32 핀 사용 용도 참고용으로만 봐주시길 바랍니다.

![20230409_142037](https://user-images.githubusercontent.com/108172586/230755898-304dbb5d-c5d2-40b0-9768-2989ba5c02f3.jpg)

(자세한 연결법 - https://github.com/EnglishNo/ESP32/wiki/ESP32-DHT11-And-LCD)

<H3> 코드 컴파일 및 주소 출력하는 모습 </H3>

https://user-images.githubusercontent.com/108172586/230756200-12fe5735-01b0-4a85-a453-c0755a22dbfb.mp4

<BR>
(성공적으로 코드 컴파일을 끝낸 영상)

![LCD_Address _ Arduino IDE 2 0 4 2023-04-09 오후 2_33_37](https://user-images.githubusercontent.com/108172586/230756286-a4fdb047-6e8c-4bf3-b11b-307145b249b3.png)

-ESP32에 있는 "EN"버튼을 두 번 클릭했을 때 문장이 세 번 출력된 모습으로, 여기서 제가 가지고 있는 LCD의 주소는 "0x27"이라는 것을 알 수 있습니다.

![LCD_Address _ Arduino IDE 2 0 4 2023-04-09 오후 2_37_55](https://user-images.githubusercontent.com/108172586/230756408-726632b9-6b6c-4cf4-a8ce-dd49d885b34e.png)

-LCD와의 연결을 없애고, "EN"버튼을 네 번 눌렸을 때의 출력 모습!


<H2> 이번 실습을 통해 어려웠던 점, 그리고 해결방식 </H2>
<UL>
  <LI type="disk"> Chat GPT를 통해 코드를 발견했을 때, 처음보는 함수들이 많아 이해하는 데 어려웠다.
  <LI type="disk"> 그래서 GPT한테 해당 코드에 대해 질문을 하고, 교수님한테도 질문을 하면서 이해를 하고자 했다.
</UL>



<H2> 이번 실습을 통해 알게된 점 </H2>
<UL>
  <LI type="disk"> while (!Serial);는 통신이 될때까지 기다리는 코드로, 즉 "!Serial"는 통신 상태가 아니라는 점을 의미하는 함수인데 이 함수가 거짓일 때까지 기다리는 코드이다.
  <LI type="disk"> Wire.beginTransmission(i);는 i한테 연결된 기기의 주소 인수를 주는 함수인데, 여러 번 작동하더라도 i의 값이 증가하면 주소의 값도 변한다.
</UL>