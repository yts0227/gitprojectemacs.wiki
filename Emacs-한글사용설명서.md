![](http://editorconfig.org/logos/emacs.png)
# Emacs 개요
# Emacs의 사용법과 기본 설정 설명
# Emacs 자주 쓰는 패키지
# Emacs Tour 한글화
## Emacs?
GNU Emacs Manual에서는 Emacs를 확장과 커스터마이징이 가능한 자체 문서화 실시간 편집기라고 부릅니다.
단지 일반 텍스트 파일을 편집 할 수 있는 것 외에도 Emacs는 프로그램 작성, 실행 및 테스트 도구 뿐만 아니라 다양한 다른 언어 및 프로그래밍/마크 업 언어로 작성하는 데 도움이되는 특수 기능을 가지고 있습니다.

## 특징
* 다양한 파일 형식의 구문 색상을 포함하는 내용 인식 편집 모드.
* 새로운 사용자를 위한 튜토리얼을 포함하여 내장 된 완벽한 설명서 제공.
* 거의 모든 언어에 대한 완벽한 유니 코드 지원.
* Emacs Lisp 코드 또는 그래픽 인터페이스를 사용하여 고도의 사용자 정의가 가능.
* 프로젝트 계획자, 메일 및 뉴스 리더, 디버거 인터페이스, 달력 등을 비롯하여 텍스트 편집 이상의 다양한 기능 제공.
* 확장 기능을 다운로드하고 설치하기 위한 패키징 시스템.

## 설치법
* Linux 설치법:
     1. GNU Emacs 홈페이지 [Emacs](https://www.gnu.org/software/emacs/)에서 GNU/Linux 버튼 클릭 후 최신버전의 tar.gz 파일 다운로드
     2. ~~~
* Windows 설치법:
     1. GNU Emacs 홈페이지 [Emacs](https://www.gnu.org/software/emacs/)에서 Windows 버튼 클릭 후 최신버전의 zip 파일 다운로드
     2. 바탕화면에 압축을 푼 후, bin 폴더 안의 runemacs.exe 실행 

* Mac 설치법:
     1. Homebrew 실행
     1. `$ brew install emacs --with-cocoa`

# 실행화면
![](http://cfile206.uf.daum.net/original/21310137596C6839243B51)
* 빨간 네모박스는 윈도우(window)라고 한다.
* 파란 네모박스는 상태표시줄(mode-line)이라고 한다.
* 상태표시줄 아래 빈칸은 미니버퍼(mini buffer)라고 한다.
### 윈도우 인터페이스
* Emacs Tutorial: 클릭을 하면 기본적으로 한글로 되어있는 튜토리얼이 나온다. 어색하게 번역이 돼있지만 이해하는데 어렵지 않다. 만약 영어나 다른 언어로 된 튜토리얼을 읽고 싶다면 메뉴의 Help에서 Emacs Tutorial (Choose language)를 클릭 후 원하는 언어 클릭을 하면 된다. 
튜토리얼에는 Emacs를 사용하는데 있어서 필요한 기본적인 단축키들을 설명한다. 튜토리얼답게 중간중간 단축키를 연습을 시키는 문장들이 있다.

* Emacs Guided Tour: GNU 홈페이지에서 Emacs의 특징에 관한 투어(설명)를 시켜준다. 사실 튜토리얼과 비슷하게 기본적인 단축키를 설명해주는데, 시각적으로 더 잘 되어있다. 

* View Emacs Manual: Emacs에 대한 모든 것.

* Absence of Warranty: GNU GPL을 쓴다.

# A Guided Tour of Emacs

[Tour](https://www.gnu.org/software/emacs/tour/index.html)- 영문버전


![](https://www.gnu.org/software/emacs/tour/images/splash.png)

GNU Emacs Manual에서는 Emacs를 확장과 커스터마이징이 가능한 자체 문서화 실시간 편집기라고 부릅니다. 그러나 매뉴얼은 초보자들에게 Emacs가 할 수있는 것에 대해 거의 알려주지 않습니다. 여기, Emacs로 할 수 있는 것들을 설명하겠습니다


단지 일반 텍스트 파일을 편집 할 수 있는 것 외에도 Emacs는 프로그램 작성, 실행 및 테스트 도구 뿐만 아니라 다양한 다른 언어 및 프로그래밍/마크 업 언어로 작성하는 데 도움이되는 특수 기능을 가지고 있습니다. ![](https://www.gnu.org/software/emacs/tour/images/hello.png)![](https://www.gnu.org/software/emacs/tour/images/latex.png)![](https://www.gnu.org/software/emacs/tour/images/code.png)

Emacs는 GDB와 통합되어 IDE를 제공합니다. (M-x gdb)
![](https://www.gnu.org/software/emacs/tour/images/gdb.png)

Emacs는 두 파일을 비교하여 차이점을 강조 표시 할 수 있습니다. (M-x ediff)
![](https://www.gnu.org/software/emacs/tour/images/ediff.png)

Emacs는 파일 관리자입니다. (M-x dired)
![](https://www.gnu.org/software/emacs/tour/images/dired.png)

Emacs로 뉴스, 메일, RSS 피드를 읽을 수 있습니다. (M-x gnus)
![](https://www.gnu.org/software/emacs/tour/images/gnus.png)

Emacs에서 테트리스도 할 수 있습니다. (M-x tetris)
![](https://www.gnu.org/software/emacs/tour/images/tetris.png)

왜 어떤 사람들은 Emacs가 단지 텍스트 편집기가 아니라 거의 완전한 운영체제라고 생각하는지 보실 수 있습니다. 일부 사용자는 Emacs 내에서 거의 모든 작업을 수행 할 수 있다고 합니다.

## 왜 Emacs를 사용하는가


