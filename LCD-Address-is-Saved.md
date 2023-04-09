<H2> LCD 주소 구하는 방법 </H2>

![LCD_Address _ Arduino IDE 2 0 4 2023-04-07 오후 3_27_34](https://user-images.githubusercontent.com/108172586/230555110-d2d06385-b1df-4f63-aa16-20b2b70be8c9.png)
<BR>

<H3> LCD 주소 구할 때 쓰는 코드 </H3>
<HR>
            #include <Wire.h> // Wire 라이브러리 포함 <BR>
 
    void setup() { <BR>
        Serial.begin(9600); // Serial 통신 시작 <BR>
        while (!Serial); // Serial 통신 초기화 (Serial 통신이 시작될 때까지 대기) <BR>
  
        Wire.begin(); // I2C 인터페이스 초기화 <BR>
        Serial.println("Scanning I2C devices..."); // "Scanning I2C devices..." 출력 <BR>
 
        byte count = 0; // 발견된 장치 수를 저장할 변수 count 선언 및 초기화 <BR>
        for (byte i = 8; i < 120; i++) { // I2C 장치의 주소는 8~119 사이의 값 <BR>
            Wire.beginTransmission(i); // i 주소에 대한 I2C 전송 시작 <BR>

            if (Wire.endTransmission() == 0) { // 전송이 성공하면 (0 반환) <BR>
                Serial.print("Found I2C device at address 0x"); // "Found I2C device at address 0x" 출력 <BR>

                if (i < 16) { // i가 16보다 작으면 (1자리 수) <BR>
                    Serial.print("0"); // "0" 출력 <BR>
                } <BR>

            Serial.println(i, HEX); // i를 16진수로 출력 <BR>
            count++; // 발견된 장치 수 증가 <BR>
            } <BR>
        } <BR>
  
        if (count == 0) { // 발견된 장치가 없으면 <BR>
            Serial.println("No I2C devices found"); // "No I2C devices found" 출력 <BR>
        } <BR>
  
        else { // 발견된 장치가 있으면 <BR>
            Serial.println("done"); // "done" 출력 <BR>
        } <BR>
    } <BR>
 
    void loop() { <BR>
        // 아무 작업도 하지 않음 <BR>
    } <BR>
<HR>