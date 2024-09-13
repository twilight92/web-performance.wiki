# 검사 시작
![image](https://github.com/user-attachments/assets/9a6d70e7-6add-4cce-804a-29a7ce66b834)

# 진단 결과
## 점수
![image](https://github.com/user-attachments/assets/aa1afc2b-a495-4c36-94d0-57afeb92338a)
<br>

## 검사 지표(Metrics)
![image](https://github.com/user-attachments/assets/1292d9c5-2956-4504-80ad-3b73c541b2e2)
<br>

## 스크린샷
페이지의 로드되는 흐름<br>
![image](https://github.com/user-attachments/assets/71a206c9-ac8a-4b6a-ba22-6b29eb5e06c4)
<br>

## 진단(Diagnostics)
문제점과 해결 가이드<br>
![image](https://github.com/user-attachments/assets/7ed36ff5-b807-40ad-92cf-d19a7aacfb95)
### 지표
- **FCP**(First Contentful Paint) ✅ 로딩 성능
  - 첫 번째 콘텐츠 페인트<br>브라우저가 사용자에게 처음으로 페이지의 콘텐츠(예: 텍스트, 이미지 등)를 그리는 순간
  - FCP는 사용자에게 페이지가 반응하고 있다는 신호를 주기 때문에 페이지 로딩 중 초기 사용자 경험에 큰 영향을 미친다.<br>빠른 FCP는 사용자에게 긍정적인 첫인상을 준다.
- **LCP**(Large Contentful Paint) ✅ 로딩 성능
  - 가장 큰 콘텐츠 페인트<br>페이지에서 가장 큰 이미지나 텍스트 블록이 화면에 렌더링되는 시점을 측정한다.
  - LCP는 페이지의 주요 콘텐츠가 얼마나 빨리 사용자에게 표시되는지를 나타내므로 페이지 로딩의 핵심 지표 중 하나.<br>빠른 LCP는 사용자에게 페이지가 신속하게 로드된다는 느낌을 준다.
- **TBT**(Total Blocking Time) ✅ 로딩 성능
  - 총 차단 시간<br>페이지 로딩 중 주요 스레드가 차단된 시간을 나타낸다.<br>이는 사용자가 페이지와 상호작용할 수 없는 시간을 의미한다.
  - TBT는 페이지가 로딩 중 얼마나 오래 차단되었는지를 평가하므로 사용자 인터렉션이 지연될 가능성을 나타낸다.<br>낮은 TBT는 페이지가 사용자 입력에 빠르게 반응함을 의미한다.
- **CLS**(Cumulative Layout Shift) ✅ 렌더링 성능
  - 누적 레이아웃 이동<br>페이지 로딩 중 예상하지 못한 레이아웃 이동이 발생하는 빈도와 그 크기를 측정한다.
  - CLS는 시각적 안정성을 평가하는 지표로, 예를 들어 사용자가 페이지를 스크롤할 때 버튼이나 이미지가 갑자기 이동하는 문제를 측정한다.<br>낮은 CLS는 사용자가 페이지를 더 쉽게 탐색할 수 있다는 것을 나타낸다.


### 항목
- 리소스 관점 ✅ 로딩 성능
  - 🔺 **Properly size images**<br>적절한 사이즈의 이미지를 사용하시오
  - 🔺 **Serve images in next-gen formats**<br>이미지의 포맷
  - 🔺 **Minify JavaScript**<br>자바스크립트 minify
- 실행 관점 ✅ 렌더링 성능
  - 🟧 **Serve static assets with an efficient cache policy**<br>캐시를 적용하시오
  - ⚪ **Minimizes main-thread work**<br>메인스레드의 일을 최소화하시오
  - ⚪ **JavaScript execution time**<br>JavaScript의 실행 시간


🔺 0–49점&nbsp;&nbsp; 🟧 50–89점&nbsp;&nbsp; ⚪ 문제는 아니지만 살펴볼 필요는 있다
<br><br>

## 이미 잘 적용됨(Passed audits)
![image](https://github.com/user-attachments/assets/c4a45cfd-279f-48c4-ba38-7bbce6967c51)<br>
🟢 90–100
