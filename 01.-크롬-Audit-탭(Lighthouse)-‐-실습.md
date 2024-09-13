# Audit 탭 이슈
![image](https://github.com/user-attachments/assets/f9ea108e-07d0-4aeb-9cc7-ac2e28f8ec70)
![image](https://github.com/user-attachments/assets/b2947f29-2325-4796-846f-c8702361af4d)<br>
<br><br>

## ❓ 사이즈는 몇이 되어야할까?
2배<br><br>
화면에 표시되는 120 X 120으로 생각하기 쉽지만(틀린 것은 아니다)<br>
요즘 많이 쓰는 레티나 디스플레이는 같은 공간에 더 많은 픽셀을 그릴 수 있기 때문에 (너비 X 2배)의 이미지를 사용하는 것이 적절하다.
<br><br>

## ✔️ 해결 방법1 - 이미지 CDN 솔루션 사용
### CDN?
Contents Delivery Network<br>
물리적 거리의 한계를 극복하기 위해 사용자와 가까운 곳에 컨텐츠 서버를 두는 기술<br>
<img src="https://github.com/user-attachments/assets/ae8b7c4f-23eb-49a8-b8f0-7d86c6e2eb4b" width=500>
<br><br>

### Image CDN?
image processing CDN<br>
원본 이미지를 가공해서(사이즈를 줄이거나 이미지 포맷을 변경) 사용자에게 이미지 전달<br>
<img src="https://github.com/user-attachments/assets/a5dcade9-49ce-431c-9b19-338beeebb658" width=500>
<img src="https://github.com/user-attachments/assets/b9e97f30-790c-480e-a6de-44f086c42beb" width=500>


### [브런치](https://brunch.co.kr/)에서 확인해보기
<img src="https://github.com/user-attachments/assets/bef7b28e-8159-41d8-b41c-65f3f302229b" width=500>
<img src="https://github.com/user-attachments/assets/e36a4723-a5b2-4be5-a0fb-ab60ef9a5d7f" width=500><br>

**이미지 경로:**
 //img1.daumcdn.net/thumb/C240x0.fjpg/?fname=http://t1.daumcdn.net/brunch/service/user/fLnu/image/9yHl7K4xsReR8CY0nNZZytrvfsk.JPG<br>
**원본 이미지:**
 https://t1.daumcdn.net/brunch/service/user/fLnu/image/9yHl7K4xsReR8CY0nNZZytrvfsk.JPG ※ 원래는 큰 사이즈의 이미지
<br><br>

### 솔루션
[imgix](https://www.imgix.com/)<br>
브런치는 이미지 cdn을 직접 구축해서 사용했지만 이미지 cdn 솔루션을 사용할 수 있다.
<br><br>

## ✔️ 해결 방법2 - 실습
![image](https://github.com/user-attachments/assets/88419b1c-9af1-490d-a610-b47f5ca09400)<br>
![image](https://github.com/user-attachments/assets/f9838fac-3180-4bb3-b49e-9bc86abb25cc)<br>
언스플래시에서 제공하는 이미지를 프로세싱하는 파라미터<br>
→ 언스플래시가 이미지 cdn의 역할을 해준 것<br>
[파라미터 참고](https://unsplash.com/documentation#supported-parameters)

