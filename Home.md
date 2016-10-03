![쑥쑥수학 타이틀](https://raw.github.com/ShinJaehun/SukSuk/master/타이틀.png)

## 개발배경

이미 플레이스토어에는 훌륭한 수학 학습용 소프트웨어들이 올라와있습니다. 보충 지도를 위해 기초 연산 과정을 익힐 수 있는 앱을 찾아보았지만 필요로 하는 기능을 기준으로 거르니 만족할만한 결과를 얻지 못했습니다. 

곱셈, 나눗셈을 어려워하는 학생에게 필요로 하는 수학 학습 앱은 최소한 다음 조건을 갖춰야 합니다.

* 학생 혼자서 두 자리 수 이상의 곱셈, 나눗셈 문제를 연습해볼 수 있고(플레이스토어에는 미취학 및 초등학교 저학년 수준의 앱이 압도적으로 많았습니다.),
* 답만 구하는 게 아니라 계산 순서에 따라 풀이 과정을 익힐 수 있고(곱셈, 나눗셈 연습을 위한 앱 대부분이 답만 입력하는 식으로 진행됩니다.),
* 받아 올림과 받아 내림 과정을 생략해서는 안 되고(곱셈, 나눗셈 연습을 위한 앱 중에서 받아 올림, 받아 내림 과정을 익힐 수 있는 앱은 전무했습니다.),
* 계산 순서를 잊었을 때, 선생님의 설명을 다시 듣고 생각해낼 수 있어야 하고(영상으로 녹화해둔 설명을 반복해서 보면 계산 순서를 기억하기 쉬울 것입니다.),
* 마지막으로 오늘 하루 동안 어떤 종류의 문제를 얼마나 풀었는지 확인 가능해야 합니다(이왕이면 그래프를 통해 시각적으로 보여주면 더 좋겠죠?).

어째서 이런 조건을 갖춘 수학 학습 앱을 찾지 못한 것일까요? 직접 제작하면서 내린 결론은 “이런 앱은 만들기 너무 너무 귀찮고 까다로우며 만들어 봤자 돈도 안 되겠다.”입니다.

## 계산 순서와 풀이 과정

세 자리 수 나누기 두 자리 수 문제를 생각해봅시다. 나누는 수와 나뉘는 수는 임의로 생성되므로 경우에 따라 나누기 결과는 몫이 하나이거나 둘이 됩니다.

![몫이 한 자리인 세 자리 수 나누기 두 자리 수](https://raw.github.com/ShinJaehun/SukSuk/master/images/doc01.bmp)
![몫이 두 자리인 세 자리 수 나누기 두 자리 수](https://raw.github.com/ShinJaehun/SukSuk/master/images/doc02.bmp)

<세 자리 수 나누기 두 자리 수에서 몫이 한 자리인 경우와 두 자리인 경우>

곱셈 결과를 빼는 과정에서 받아 내림이 발생하는지 여부도 다릅니다.

![직접 빼기](https://raw.github.com/ShinJaehun/SukSuk/master/images/doc03.bmp)
![받아 내림 하기](https://raw.github.com/ShinJaehun/SukSuk/master/images/doc04.bmp)

<직접 빼는 경우와 받아 내림해야 하는 경우>

받아 내림을 두 번 연속으로 해야 하는 경우도 있습니다.

![받아 내림 연속으로 하기](https://raw.github.com/ShinJaehun/SukSuk/master/images/doc05.bmp)

<받아 내림을 두 번 해야 하는 경우>

이렇게 두 자리 수 이상의 곱셈과 나눗셈 계산 과정은 생각보다 복잡하고 경우에 따라 다양한 양상으로 전개됩니다. 수학 학습 앱 대부분이 단순하게 답만 입력하는 형태로 미취학 및 저학년 수준인 이유도 여기에 있습니다. 계산 순서와 풀이 과정을 익힐 수 있게 하려면 결국 여러 가지 다양한 경우의 수를 모두 포함해야 했습니다. 그래서 풀이 과정을 단계별로 나누고 발생할 수 있는 여러 조건을 고려했습니다.

![노트1](https://raw.github.com/ShinJaehun/SukSuk/master/images/doc06.jpg)

![노트2](https://raw.github.com/ShinJaehun/SukSuk/master/images/doc07.jpg)
![노트3](https://raw.github.com/ShinJaehun/SukSuk/master/images/doc08.jpg)

<풀이 과정을 단계별로 나누고 발생할 수 있는 다양한 조건 고려하기>

## 반복 학습을 위한 영상자료

수학을 어려워하는 초등학교 학생들이 저지르는 실수들은 대개 계산 순서를 잊어버리거나 받아 올림 또는 받아 올림 처리를 못하는 데서 비롯됩니다. 이런 문제는 반복 연습으로 어느 정도 극복 가능한데 학생들이 익숙해질 때까지 선생님이 인내심을 갖고 다시 설명해 줘야 합니다. 쑥쑥수학은 이 과정을 영상으로 녹화해서 제공함으로서 학생은 스스로 학습이 가능하고 선생님의 수고를 덜도록 했습니다. 문제를 풀다가 모르면 화면 상단의 ‘?’ 버튼을 눌러 영상을 통해 실수를 바로잡고 풀이 과정을 익히게 됩니다. 영상 컨텐츠는 camtasia studio로 녹화해서 Youtube에 올려놨으며 쑥쑥수학은 HelpActivity에서 Webview로 해당 영상을 embedding하고 있습니다.

## 계산 결과를 저장하는 Record 모델과 그래프 출력을 위한 ChartActivity

곱하기 나누기 과정이 익숙해질 때까지 반복 연습이 필요하므로 하루에 어떤 유형의 문제를 얼마나 풀었는지 확인할 수 있어야 합니다. 문제 풀이가 끝날 때마다 그 결과는 DB에 저장됩니다. 계산 결과를 저장하는 Record 모델은 Record.java로 구현했습니다. DB를 초기화하고 반환하는 SQLiteOpenHelper는 DBhelper.java로, 자료를 처리하는 DAO는 RecordDAO.java로 구현했습니다. DB에 저장된 결과는 DrawingChartTask.java를 통해 비동기로 불려와 ChartActivity에 선그래프로 그려집니다. 그래프를 그리는데 Philipp Jahoda의 MPAndroidChart 라이브러리(https://github.com/PhilJay/MPAndroidChart)를 사용하고 있습니다.

## 태블릿 장치 지원을 위한 레이아웃 지원

일반적인 휴대전화 외에 10.1인치 태블릿 화면을 지원할 수 있도록 레이아웃 화면을 추가로 제공하고 있습니다. 

## 클래스 다이어그램

쑥쑥수학의 클래스 다이어그램입니다.

![클래스다이어그램](https://raw.github.com/ShinJaehun/SukSuk/master/images/doc09.png)

Activity는 크게 메인 화면에 해당하는 MainActivity, 문제 풀이 화면을 처리하는 ProblemActivity, 그래프를 보여줄 ChartActivity, Youtube 영상을 보여줄 HelpActivity로 구성됩니다. 각 문제는 Fragment로 ProblemActivity에 포함되어 화면에 표시됩니다. Fragment는 다시 공통된 부분을 처리하는ProblemFragment와 각 연산에 해당하는 Divide21Fragment(두 자리 수 나누기 두 자리 수), Divide22Fragment(두 자리 수 나누기 두 자리 수), Divide32Fragment(세 자리 수 나누기 두 자리 수), Multiply22Fragment(두 자리 수 곱하기 두 자리 수), Multiply32Fragment(세 자리 수 곱하기 두 자리 수)가 상속 관계로 구현되어 있습니다. 사용자가 입력하는 버튼은 NumberpadFragment로 표시하고 ProblemFragment에 ClickListener를 달아 버튼 입력을 처리합니다. 

## 스크린샷

![ss01](https://raw.github.com/ShinJaehun/SukSuk/master/images/ss01.png)
![ss02](https://raw.github.com/ShinJaehun/SukSuk/master/images/ss02.png)

![ss03](https://raw.github.com/ShinJaehun/SukSuk/master/images/ss03.png)
![ss04](https://raw.github.com/ShinJaehun/SukSuk/master/images/ss04.png)

![ss05](https://raw.github.com/ShinJaehun/SukSuk/master/images/ss05.png)
![ss06](https://raw.github.com/ShinJaehun/SukSuk/master/images/ss06.png)

