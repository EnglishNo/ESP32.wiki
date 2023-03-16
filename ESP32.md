<H2 ALIGN="left"> 아두이누 개발 환경 설치하는 법 </H2>

1. https://www.arduino.cc/en/software 사이트에 접속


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

