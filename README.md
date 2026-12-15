[🇰🇷 한국어](README.md) | [🏴󠁧󠁢󠁥󠁮󠁧󠁿 English](README.en.md)

<p align="center">
  <img src="images/Icon.png" width="112" alt="Dots Only 아이콘">
</p>

# Dots Only

**ChatGPT에서 쓰던 내 Dot과 대화하고, 열어 둔 앱의 내용을 복사·붙여넣기 없이 질문에 담는 가벼운 맥 앱입니다.**

0.1.1부터는 필요할 때 **서브에이전트 위임**도 요청할 수 있습니다. 평소처럼 Dot이 직접 답하게 두거나, Dot에 적절한 모델 선택을 맡기거나, 원하는 모델과 추론 수준을 직접 고를 수 있습니다.

**[다운로드](https://github.com/charliehotel/dots-only/releases)** · macOS 14+

## 0.1.1 데모 (43초)

<p align="center">
  <img src="images/Dots-Only-Promo-KO.gif" width="480" alt="메모 내용을 붙이고 서브에이전트에 작업을 맡기는 Dots Only 0.1.1의 43초 데모">
</p>

## 왜 만들었나요?

ChatGPT Classic 앱에 **2027년 1월 30일 지원 종료** 안내가 떴습니다. 기존 Codex 앱은 업데이트를 통해 Chat, Work, Codex를 한데 모은 [새 ChatGPT 데스크톱 앱](https://help.openai.com/ko-kr/articles/20001276-moving-to-the-new-chatgpt-desktop-app)으로 바뀌었고, Classic 사용자도 새 앱으로 전환하도록 안내받고 있습니다.

<img src="images/ChatGPT%20Classic.png" width="640" alt="ChatGPT Classic 앱의 2027년 1월 30일 지원 종료 안내">

제가 Classic에서 가장 유용하게 쓴 건 [앱과 함께 작업하기(Work with Apps)](https://help.openai.com/ko-kr/articles/10119604-work-with-apps-on-macos)였습니다. 터미널이나 편집기를 연결해 두면, 보고 있던 내용이 질문과 함께 들어왔습니다. “이 오류 왜 나지?”라고 물으려고 출력 내용을 다시 복사할 필요가 없었죠.

새 ChatGPT 앱에서 Dot과 대화할 때는 Classic처럼 앱을 고르고 바로 맥락을 붙이는 흐름이 없었습니다. 캡처를 찍거나, 텍스트를 복사해 붙이거나, Computer Use로 화면을 봐 달라고 해야 했습니다. 그 한 단계가 자주 아쉬워서 Dots Only를 만들었습니다.

저는 Codex로 개발할 때는 여전히 ChatGPT 앱을 씁니다. Dot에게 터미널 출력이나 메모를 보여주며 짧게 물어보고 싶을 때는 Dots Only를 엽니다.

## 처음 실행할 때

현재 빌드는 **임시 서명(ad hoc)**만 적용되어 있습니다. Apple Developer ID 서명과 공증을 받지 않아, 내려받은 앱을 다른 Mac에서 처음 열 때 macOS가 실행을 막을 수 있습니다. 받은 파일의 출처나 무결성을 확인할 수 없다면 실행하지 마세요.

신뢰할 수 있는 출처에서 받았고 파일이 변조되지 않았음을 확인했는데 **개발자를 확인할 수 없다**는 안내가 뜬다면:

1. Finder에서 `Dots Only.app`을 한 번 열어봅니다.
2. **시스템 설정 → 개인정보 보호 및 보안**의 보안 항목에서 Dots Only에 대한 **그래도 열기**를 누릅니다.
3. 확인 창의 앱 이름을 확인한 다음 열기를 승인합니다.

이 방법은 Dots Only에만 예외를 적용합니다. 격리 속성을 삭제하거나 Gatekeeper를 끌 필요는 없습니다. 앱이 손상되었거나 Mac에 피해를 줄 수 있다는 경고가 뜨면 예외를 적용하지 마세요. [Apple의 앱 안전하게 열기 안내](https://support.apple.com/ko-kr/102445)를 참고하세요.

## 어떤 권한이 필요한가요?

- **웹 Dot과 대화:** Dots Only에 ChatGPT 계정으로 로그인하면 됩니다. ChatGPT 데스크톱 앱을 켤 필요는 없습니다.
- **열려 있는 앱의 맥락 붙이기:** Dots Only 자체에 macOS의 기기 제어 및 데이터 접근(또는 손쉬운 사용) 권한이 필요합니다. ChatGPT 데스크톱 앱은 필요하지 않습니다.
- **Dot에게 이 Mac에서 직접 작업시키기:** Mac을 Dot에 연결해 접근을 허용하고, ChatGPT 데스크톱 앱에 로그인한 상태로 앱을 열어 두어야 합니다. Dots Only의 맥락 가져오기 권한과는 별개입니다. [Dot 기기 연결 안내](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot#can-my-dot-use-my-own-computer)

## 사용법

0.1.2부터 빨간 버튼은 창만 닫습니다. Dock 아이콘으로 같은 창을 다시 열고, **⌘Q**로 앱을 종료할 수 있습니다. 상단 **Dots Only → About Dots Only**에서 설치된 버전과 권한 안내를 확인할 수 있습니다. 안내는 macOS 기본 언어가 한국어면 한국어로, 그 외에는 영어로 표시됩니다.

1. **Dot 연결하기.** `Dots Only.app`을 열고 ChatGPT에 로그인합니다. 왼쪽 사이드바에서 사용할 Dot을 고른 다음 **Connect [Dot 이름]**을 누릅니다. 이미 연결된 Dot을 바꾸려면 오른쪽 아래의 에이전트 얼굴 아이콘을 누릅니다.
2. **기기 제어 및 데이터 접근 허용하기.** 다른 앱의 맥락을 가져오려면 Dots Only에 이 권한이 필요합니다. **시스템 설정 → 개인정보 보호 및 보안 → 기기 제어 및 데이터 접근**에서 **Dots Only**를 허용하세요. macOS 버전에 따라 **손쉬운 사용(Accessibility)** 항목에 표시됩니다.
3. **앱 맥락 담기.** 대상 앱에서 문서나 터미널 탭을 열고, 특정 부분만 보내려면 먼저 선택합니다. Dots Only 왼쪽 아래의 **Add App Context** 아이콘을 눌러 앱을 고릅니다. 선택한 텍스트가 있으면 그 부분을, 없으면 현재 편집기의 내용이나 터미널의 최근 출력을 가져옵니다.
4. **확인하고 보내기.** 추가된 앱 이름을 누르면 미리보기가 펼쳐지고, **×**를 누르면 해당 맥락을 뺄 수 있습니다. 여러 앱을 붙여도 됩니다. 질문을 쓴 뒤 **Enter** 또는 보내기 버튼을 누르면, 질문 아래 하나의 코드 블록에 앱별 출처와 맥락이 함께 전송됩니다. 앱을 고르는 것만으로는 전송되지 않습니다.

**맥락 계속 공유하기 (0.1.3).** **Add App Context**에서 앱 옆의 **Keep Attached**를 체크하고 앱을 추가하면, 전송 후에도 해당 칩이 남습니다. 다음 메시지를 보낼 때만 다시 읽으며, 문서는 본문이 바뀌었을 때만 다시 붙이고 Terminal과 iTerm2는 새 출력만 붙입니다. 계속 공유를 끝내려면 칩의 **×**를 누르세요.

Obsidian에서 편집기의 선택 범위를 안전하게 복원할 수 없으면 앱이 전체 노트를 강제로 선택하지 않습니다. 그럴 때는 보낼 범위를 직접 선택하고 가져온 내용을 미리보기에서 확인하세요.

Obsidian과 Zed는 선택한 텍스트를 우선 가져오고, 선택이 없으면 현재 편집기 전체를 복사합니다. 복사한 텍스트가 12,000자를 넘으면 붙이지 않고 파일 첨부를 안내합니다.

### 사용 예시: 메모 가져오기

**1. 앱 고르기.** 메모를 열고 **Add App Context** 메뉴에서 **Notes · Add**를 누릅니다.

<img src="images/app-context-picker.png" width="330" alt="앱 맥락 메뉴에 Notes · Add가 표시된 화면">

**2. 맥락 확인하기.** 입력창 아래에 생긴 **Notes** 칩을 누르면 가져온 내용을 미리 볼 수 있습니다. 칩 위에 마우스를 올리면 출처와 가져온 범위가 표시됩니다.

<img src="images/notes-context-chip.png" width="760" alt="Dots Only 전체 화면. 왼쪽 아래 Notes 칩과 마우스를 올렸을 때 나오는 맥락 정보">

질문을 보내면 아래처럼 앱 이름과 맥락이 질문 밑에 붙습니다.

```text
[Notes]
메모에 작성된 글 가져오기
```

### 서브에이전트에 작업 맡기기 (0.1.1)

서브에이전트는 선택 기능입니다. **Off** 상태에서는 위임 요청이 붙지 않으므로 평소처럼 Dot에게 물어보면 됩니다.

1. 닷 교체 버튼 왼쪽에 있는 **Off**를 눌러 **Use a Subagent** 메뉴를 엽니다.
2. **Auto**를 선택해 일에 맞는 설정을 Dot에게 맡기거나, 모델을 고른 다음 추론 수준까지 선택합니다.
3. 질문을 보내면 본문 아래에 위임 요청이 붙습니다. 앱 맥락을 추가했다면 같은 메시지에 함께 전송됩니다. 전송을 확인하면 버튼은 **Off**로 돌아옵니다.

Dots Only가 서브에이전트를 직접 실행하는 것은 아닙니다. 실제 위임과 사용 가능한 모델은 연결된 Dot에 따라 달라집니다. **Refresh Models**는 Dot이 이 Mac에 접근할 수 있을 때 모델 목록을 로컬에 갱신합니다.

## 맥락을 가져올 수 있는 앱 (11개)

| 종류 | 앱 |
| --- | --- |
| 터미널 | Terminal, iTerm2 |
| 글쓰기·문서 | TextEdit, Obsidian, Notion, Apple Notes, Microsoft Word |
| 개발 | Xcode, Zed, Android Studio, Script Editor |

이 목록에는 실제 macOS 앱에서 맥락 가져오기를 확인한 앱만 포함했습니다. 설치된 앱만 선택 메뉴에 표시됩니다. 앱과 편집 모드에 따라 가져올 수 있는 범위가 달라서, 일부 앱에서는 화면에 보이는 부분만 들어올 수 있습니다. 원하는 내용이 맞는지 보내기 전에 미리보기에서 확인하세요.

앞으로 맥락을 가져올 수 있는 앱을 더 늘려보려고 합니다. 추가했으면 하는 앱이나 잘 안 되는 사례가 있다면 [GitHub Issues](https://github.com/charliehotel/dots-only/issues)에 남겨주세요. 앱 이름과 함께 어떤 화면이나 텍스트를 가져오고 싶었는지 알려주시면 도움이 됩니다.

## 실행 환경

macOS 14 이상이 필요합니다. 소스 코드와 빌드 스크립트는 배포에 포함하지 않습니다.

Dots Only는 기존 ChatGPT 계정의 Dot을 사용하는 비공식 macOS 앱입니다.
