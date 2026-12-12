# 나루역 · Naru Station

[35초 시험 방송](https://naru-station.nothinonthere.chatgpt.site/obs-ko) · [무료판 ZIP 받기](https://github.com/HanSeooooL/naru-station/archive/refs/heads/main.zip) · [웹에서 열기](https://naru-station.nothinonthere.chatgpt.site/ko) · [English](#english)

공부 영상의 챕터를 붙여 넣고, 지금 보는 시각을 입력하면 해당 구간부터 타이머가 시작됩니다. 아래 예시에서 `22:00`으로 이동하면 휴식이 3분 남고, `25:00`부터 40분 동안 초안을 작성합니다.

![22분 지점에서 휴식 3분이 남은 한국어판 화면](preview/ko.png)

### 영상에 맞춰 공부하기

압축을 풀고 `Naru-Station-Free.html`을 Chrome으로 여세요. **챕터 붙여넣기**에 아래 네 줄을 넣고 **영상 시각**에 `22:00`을 입력한 뒤 **여기서 시작**을 누르세요.

```text
00:00 자료 조사
20:00 [휴식] 물 한 잔
25:00 초안 작성
1:05:00 종료
```

동영상 재생 위치는 직접 입력합니다. 탐색하거나 광고가 지나간 뒤에는 새 시각을 넣으세요. 종료 줄이 없으면 영상의 끝 시각을 따로 적습니다. **구간 확인**에서 집중과 휴식이 맞는지 보세요.

### OBS에 올리기

| 파일 | 시작 | 화면 구성 |
| --- | --- | --- |
| [Naru-35s-KO.html](OBS/Naru-35s-KO.html) | 파일을 열 때 | 10초 집중 → 12초 휴식 → 13초 집중 |
| [Naru-55m-KO.html](OBS/Naru-55m-KO.html) | 상호작용에서 클릭 | 25분 집중 → 5분 휴식 → 25분 집중 |

1. OBS Studio의 **소스 목록**에서 **+ → 브라우저**를 누르고 **로컬 파일**을 선택합니다. 압축을 푼 `OBS` 폴더의 35초 파일을 먼저 고르세요.
2. 크기는 **1920 × 1080**으로 지정하고, 소스를 카메라나 화면 캡처보다 위에 놓으세요. 집중 중에는 모서리에 시계가 뜹니다. 10초에 역이 화면을 채우고 22초에 시계로 돌아갑니다.
3. 55분 파일은 소스를 우클릭해 **상호작용**을 열고 화면을 누릅니다. 스페이스바로 정지·재개하고, 좌우 방향키로 구간을 이동합니다. R 키는 처음으로 돌아갑니다. 새로고침하면 초기화되므로 장면 활성화 시 새로고침과 숨길 때 소스 종료를 꺼 두세요.

휴식 화면이 카메라를 가려도 카메라와 마이크는 계속 작동합니다. 민감한 내용은 원본 소스에서 보호하세요. [설정과 실제 OBS 녹화 예시](https://naru-station.nothinonthere.chatgpt.site/obs-ko)

무료판은 브라우저에서 내 시간표를 쓸 수 있습니다. OBS로 저장하는 일정은 25분·5분·25분으로 고정됩니다. 별도 구매 없이 본인 채널의 수익화 방송에도 사용할 수 있습니다. [이용 범위](LICENSE.md)

내 시간표로 OBS 파일과 시청자용 링크를 만들려면 [두 화면을 함께 체험](https://naru-station.nothinonthere.chatgpt.site/demo-ko)하거나 [Pro 기능을 확인](https://175800751603.gumroad.com/l/naru-station-pro)하세요. Pro는 5달러 일회 구매입니다.

---

## English

[Open the free timer](https://naru-station.nothinonthere.chatgpt.site/) · [Download ZIP](https://github.com/HanSeooooL/naru-station/archive/refs/heads/main.zip) · [35-second OBS test](https://naru-station.nothinonthere.chatgpt.site/obs)

**Follow uneven study blocks.** Unzip the download, open `Naru-Station-Free.html` in desktop Chrome and paste [the example](Examples/Chapters-EN.txt) into **Paste chapters**. Enter `22:00` as the video time and start from there. The break has three minutes left. The next focus block lasts 40 minutes. Enter a new position after seeking or watching an ad. If the list has no end marker, enter the end time separately. Review the phases before you start.

![The timer three minutes before the next study block](preview/en.png)

**Put it over your camera.**

1. In OBS Studio, add a **Browser** source, enable **Local file**, and pick `OBS/Naru-35s-EN.html` from the unzipped folder. Set **1920 × 1080** and place it above the camera.
2. The clock sits in a corner during focus. At 10 seconds the station fills the screen. At 22 seconds the camera is visible again. The camera and microphone stay active throughout. Protect sensitive content at its source.
3. To use the full session, choose `OBS/Naru-55m-EN.html`, right-click the source, select **Interact** and click to start. It runs for 25 minutes, breaks for 5, then runs for another 25. Space toggles pause. The arrow keys move between phases. R resets. Turn off automatic refresh on scene activation and shutdown while hidden to keep your place.

The downloaded files work offline. All four local sources are ready to use on your own monetized channels under the [usage terms](LICENSE.md). The editor accepts custom chapters for browser playback. The free OBS export uses the fixed 55-minute plan.

[Try both screens together](https://naru-station.nothinonthere.chatgpt.site/demo) to see how a viewer can join late. Custom OBS schedules and viewer links are in [Naru Station Pro](https://175800751603.gumroad.com/l/naru-station-pro), a separate $5 one-time purchase.

Independent project. Code and procedural pixel art were made with AI assistance. 나루역은 독립 프로젝트이며 코드와 픽셀 그림 제작에 AI를 사용했습니다.
