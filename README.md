# iRacing 한국어 스포터 팩 · Anna Kim

iRacing 내장 스포터의 무전과 자막을 한국어로 바꿉니다. 짧고 차분한 반말로 상황을 알려 주며, 설치 후에는 별도 앱이나 ElevenLabs 계정이 필요 없습니다.

**[최신 스포터 팩 다운로드 · ZIP](https://github.com/coolofficials/iracing-korean-spotter/releases/latest/download/iracing-korean-spotter.zip)**　·　[21.5초 미리 듣기 · MP3](https://github.com/coolofficials/iracing-korean-spotter/releases/latest/download/preview.mp3)　·　[이전 버전과 변경 내역](https://github.com/coolofficials/iracing-korean-spotter/releases)

현재 버전 **3.1.1**　·　음성 812개　·　한글 자막　·　약 58 MB

> GitHub의 **Code → Download ZIP**이나 **Source code (zip)**에는 음성이 들어 있지 않습니다. 위의 다운로드 링크 또는 Releases의 **iracing-korean-spotter.zip**을 이용하세요.

## 이런 무전이 나옵니다

| 상황 | 예시 |
| --- | --- |
| 옆 차가 접근할 때 | 왼쪽에 차 있어. 투 와이드. |
| 추월을 마쳤을 때 | 왼쪽 클리어. |
| 뒤차가 따라붙을 때 | 뒤차가 따라붙고 있어. 간격은 0.5초. |
| 대열을 맞출 때 | 따라갈 차량, 111 |
| 양보할 때 | 먼저 보내 줄 차량, 52 |
| 피트 박스에 접근할 때 | 3, 2, 1, 브레이크! |

대열 무전은 행동을 먼저 말한 뒤 지정된 차량 번호로 끝납니다. 이 숫자는 차량의 순위와 다릅니다. 미리 듣기는 실제 팩의 무전을 이어 붙인 예시입니다. 게임에서는 상황에 따라 재생 간격과 음향 효과가 달라질 수 있습니다.

## 설치하기

1. 시뮬레이터를 종료하고 **iracing-korean-spotter.zip**의 압축을 풉니다.
2. 압축을 풀면 나오는 **KoreanAnnaKimV4311** 폴더를 iRacing 설치 폴더의 **sound\spcc** 아래에 넣습니다. 기존 음성 팩은 그대로 두셔도 됩니다.
3. 시뮬레이터의 오디오 설정에서 스포터를 켜고 **Voice Pack → KoreanAnnaKimV4311**을 선택합니다. 자막도 보려면 스포터 텍스트 표시를 켭니다.
4. 시뮬레이터를 재시작합니다.

기본 설치 위치에서는 아래 경로에 파일이 보이면 됩니다. 다른 드라이브에 설치했다면 해당 iRacing 설치 폴더를 기준으로 확인하세요.

~~~text
C:\Program Files (x86)\iRacing\sound\spcc\KoreanAnnaKimV4311\spmsg.txt
~~~

- **목록에 팩이 없어요.** 폴더가 두 겹으로 만들어졌는지 확인하세요. KoreanAnnaKimV4311 폴더를 열면 spmsg.txt와 WAV 파일들이 바로 보여야 합니다.
- **이전 목소리가 들려요.** 새 팩을 선택한 뒤 시뮬레이터를 완전히 종료하고 다시 실행하세요.
- **기존 팩으로 돌아가려면** 원래 쓰던 Voice Pack을 선택하고 시뮬레이터를 재시작하세요.

[iRacing 공식 설치 안내](https://support.iracing.com/support/solutions/articles/31000133521-using-third-party-spotter-packs)

## 선택 사항 · 알림 두 가지 줄이기

ZIP에는 개인 설정이 들어 있지 않습니다. 선두 변경과 클래스 최고 기록 안내를 끄고 싶을 때만 아래 값을 변경하세요.

시뮬레이터를 종료하고 문서 폴더의 **iRacing\app.ini**를 백업합니다. 기존 **[SPCC]** 섹션에서 원하는 항목의 값을 0으로 바꿉니다.

| 항목 | 끄는 값 |
| --- | --- |
| 선두 변경 | `reportNewLeaderEnabled=0` |
| 같은 클래스의 새 세션 최고 기록 | `reportLapsNewBestEnabled=0` |

내 개인 최고 기록과 매 랩 기록은 별도 설정입니다. 여기서 변경한 설정은 다른 팩을 선택해도 유지됩니다. 복원할 때는 백업해 둔 원래 값을 사용하세요.

## 검증과 피드백

3.1.1에서는 자막 41곳을 교정했습니다. 파일 구성과 음원 조합을 오프라인에서 확인했습니다. 이 공개판의 실주행과 게임 화면에서의 자릿수 및 공백 표시는 아직 검증하지 않았습니다. 게임이 숫자 조각을 조합하는 과정에서 일부 음절 경계가 들릴 수 있습니다.

[무전·자막 문제 제보하기](https://github.com/coolofficials/iracing-korean-spotter/issues/new)에서 **팩 버전, 발생 상황, 화면에 나온 숫자나 자막, 실제 들린 말**을 알려 주세요. 예를 들어 “3.1.1에서 대열에 합류할 때 차량 번호 111의 끝 음절이 잘 안 들려요”처럼 적어 주시면 도움이 됩니다.

## 제작 및 이용 안내

ElevenLabs의 Anna Kim 음성으로 대사를 합성해 편집한 비공식 커뮤니티 팩입니다. iRacing 및 ElevenLabs의 공식 제작물이나 후원 제품이 아닙니다.

개인이 iRacing에서 사용할 수 있도록 무료로 제공합니다. 공유할 때는 최신 버전을 받을 수 있는 이 페이지를 링크해 주세요. 음원 별도 판매, 음성 복제, AI 학습용 데이터셋으로의 이용은 허용하지 않습니다.

[iRacing 제작 가이드](https://support.iracing.com/support/solutions/articles/31000157884-creating-custom-spotter-packs) · [ElevenLabs 이용 정책](https://elevenlabs.io/use-policy)
