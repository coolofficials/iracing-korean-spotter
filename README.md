# iRacing 한국어 스포터 팩 · Anna Kim

iRacing 내장 스포터의 무전과 자막을 한국어로 바꿉니다. 짧고 차분한 반말로 상황을 알려 주며, 설치 후에는 별도 앱이나 ElevenLabs 계정이 필요 없습니다.

**[최신 스포터 팩 다운로드 · ZIP](https://github.com/coolofficials/iracing-korean-spotter/releases/latest/download/iracing-korean-spotter.zip)**　·　[27초 미리 듣기 · MP3](https://github.com/coolofficials/iracing-korean-spotter/releases/latest/download/preview.mp3)　·　[이전 버전과 변경 내역](https://github.com/coolofficials/iracing-korean-spotter/releases)

현재 버전 **3.2**　·　음성 784개　·　한글 자막　·　약 56 MB

> GitHub의 **Code → Download ZIP**이나 **Source code (zip)**에는 음성이 들어 있지 않습니다. 위의 다운로드 링크 또는 Releases의 **iracing-korean-spotter.zip**을 이용하세요.

## 3.2에서 달라진 점

몬자 롤링 스타트에서 출발선 통과 시점과 실제 그린 신호가 달라질 수 있어, 초기 예고를 **“출발 준비해.”**로 줄였습니다. 그린 신호와 출발 보류, 선두가 가속할 때 따라가야 하는 상황은 각각 구분합니다.

무전 21종의 음성과 자막을 다듬었습니다. 8종은 새로 합성하고 13종은 상황에 맞지 않을 수 있는 대사를 덜어냈습니다. 694개 메시지 ID는 모두 유지했습니다.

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
2. 압축을 풀면 나오는 **KoreanAnnaKimV432** 폴더를 iRacing 설치 폴더의 **sound\spcc** 아래에 넣습니다. 기존 음성 팩은 그대로 두셔도 됩니다.
3. 시뮬레이터의 오디오 설정에서 스포터를 켜고 **Voice Pack → KoreanAnnaKimV432**를 선택합니다. 자막도 보려면 스포터 텍스트 표시를 켭니다.
4. 시뮬레이터를 재시작합니다.

기본 설치 위치에서는 아래 경로에 파일이 보이면 됩니다. 다른 드라이브에 설치했다면 해당 iRacing 설치 폴더를 기준으로 확인하세요.

~~~text
C:\Program Files (x86)\iRacing\sound\spcc\KoreanAnnaKimV432\spmsg.txt
~~~

- **목록에 팩이 없어요.** 폴더가 두 겹으로 만들어졌는지 확인하세요. KoreanAnnaKimV432 폴더를 열면 spmsg.txt와 WAV 파일들이 바로 보여야 합니다.
- **이전 목소리가 들려요.** 새 팩을 선택한 뒤 시뮬레이터를 완전히 종료하고 다시 실행하세요.
- **기존 팩으로 돌아가려면** 원래 쓰던 Voice Pack을 선택하고 시뮬레이터를 재시작하세요.

[iRacing 공식 설치 안내](https://support.iracing.com/support/solutions/articles/31000133521-using-third-party-spotter-packs)

## 게임에서 스포터만 지지직거릴 때

미리 듣기와 WAV 파일은 깨끗한데 게임에서 스포터만 지지직거릴 때 시도해 볼 수 있는 장치 호환 설정입니다. 정상적으로 들리면 변경할 필요가 없습니다.

1. 시뮬레이터를 종료하고 **문서\iRacing\app.ini** 파일을 백업합니다.
2. 메모장에서 기존 **[Audio]** 섹션의 `overrideSpccRate`를 찾아 값이 `0`이면 `overrideSpccRate=1`로 바꿉니다.
3. 저장 후 시뮬레이터를 재시작합니다. 효과가 없거나 음질이 나빠지면 원래 값으로 되돌립니다.

이 설정은 스포터 소리를 게임의 일반 오디오 샘플레이트에 맞춰 재생합니다. 다른 음성 팩에도 적용되며, iRacing은 이 옵션을 재생 주파수가 제한된 장치용으로 안내합니다.

## 선택 사항 · 알림 두 가지 줄이기

ZIP에는 개인 설정이 들어 있지 않습니다. 선두 변경과 클래스 최고 기록 안내를 끄고 싶을 때만 아래 값을 변경하세요.

시뮬레이터를 종료하고 문서 폴더의 **iRacing\app.ini**를 백업합니다. 기존 **[SPCC]** 섹션에서 원하는 항목의 값을 0으로 바꿉니다.

| 항목 | 끄는 값 |
| --- | --- |
| 선두 변경 | `reportNewLeaderEnabled=0` |
| 같은 클래스의 새 세션 최고 기록 | `reportLapsNewBestEnabled=0` |

내 개인 최고 기록과 매 랩 기록은 별도 설정입니다. 여기서 변경한 설정은 다른 팩을 선택해도 유지됩니다. 복원할 때는 백업해 둔 원래 값을 사용하세요.

## 검증과 피드백

3.2는 오프라인에서 파일 구성과 자막을 점검하고 차량 번호 조합 8,040건을 확인했습니다. 이 공개판의 실주행과 게임 화면에서의 자릿수 및 공백 표시는 아직 검증하지 않았습니다. 게임이 숫자 조각을 조합하는 과정에서 일부 음절 경계가 들릴 수 있습니다.

[무전·자막 문제 제보하기](https://github.com/coolofficials/iracing-korean-spotter/issues/new)에서 **팩 버전, 발생 상황, 화면에 나온 숫자나 자막, 실제 들린 말**을 알려 주세요. 예를 들어 “3.2에서 대열에 합류할 때 차량 번호 111의 끝 음절이 잘 안 들려요”처럼 적어 주시면 도움이 됩니다.

## 제작 및 이용 안내

ElevenLabs의 유료 Starter 플랜에서 Eleven v4와 Anna Kim 음성을 사용해 한국어 대사를 합성하고 편집한 비공식 커뮤니티 팩입니다. iRacing 및 ElevenLabs의 공식 제작물이나 후원 제품이 아닙니다.

개인이 iRacing에서 사용할 수 있도록 무료로 제공합니다. 공유할 때는 최신 버전을 받을 수 있는 이 페이지를 링크해 주세요. 음원 별도 판매, 음성 복제, AI 학습용 데이터셋으로의 이용은 허용하지 않습니다.

[iRacing 제작 가이드](https://support.iracing.com/support/solutions/articles/31000157884-creating-custom-spotter-packs) · [ElevenLabs 콘텐츠 게시 및 상업적 이용 조건](https://elevenlabs.io/docs/help-center/legal/can-i-publish-the-content-i-generate-on-the-platform) · [ElevenLabs 이용 정책](https://elevenlabs.io/use-policy)

## English summary

This community-made Korean spotter pack for iRacing includes 784 mono WAV files and Korean captions. It uses iRacing’s message IDs for race calls, side-by-side warnings, pit instructions and spoken numbers. Version 3.2 shortens the rolling-start reminder and keeps the green flag, held start and acceleration instructions distinct.

The clips were synthesized with ElevenLabs’ Anna Kim voice on a paid Starter plan. The [publishing terms](https://elevenlabs.io/docs/help-center/legal/can-i-publish-the-content-i-generate-on-the-platform) cover commercial use of eligible output. Please contact the maintainer through [Issues](https://github.com/coolofficials/iracing-korean-spotter/issues) to discuss integration or redistribution.
