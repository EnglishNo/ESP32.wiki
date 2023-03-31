<H2> ESP32를 통해 DHT11를 사용해 LCD에 온도와 습도 측정한 거 띄우기 </H2>

https://user-images.githubusercontent.com/108172586/229052682-08aa4dd9-2143-4a09-b3d2-b3a9d94ce1ca.mp4

<BR>

<B> <font size="4"> 해야 할 일 </font> </B>
<UL>
<LI type="disk"> ESP32 준비
<LI type="disk"> DHT11하고 ESP32 연결
<LI type="disk"> DHT11 작동 실험
<LI type="disk"> ESP32하고 LCD 연결
<LI type="disk"> LCD 정상적으로 작동하는 지 확인하기
</UL>

<H2> 문제 및 해결과정 </H2>
<B> <font size="4"> LCD 작동 실험에서... </font> </B> <BR>
<HR width="146">

<UL>
<LI type="disk"> LCD에 "Hello World!"가 나오질 않았음.
<LI type="disk"> 이는 다른 LCD에도 나오질 않아서 chat GPT한테 물어봄.
<LI type="disk"> 그리고 원인 중 하나가 LCD 주소를 잘못 입력 했을 수도 있다고 해서 주소를 0x3f에서 0x27로 바꾸자 정상 작동됨.
</UL>

<B> <font size="4"> LCD에 온도와 습도 띄우기에서... </font> </B> <BR>
<HR width="200">