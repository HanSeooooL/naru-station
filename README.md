# 나루역 · Naru Station

[무료판 ZIP 받기](https://github.com/HanSeooooL/naru-station/archive/refs/heads/main.zip) · [35초 OBS 시험](https://naru-station.nothinonthere.chatgpt.site/obs-ko) · [유튜브 사용법](https://youtu.be/N57Y7SUGaA4) · [웹에서 열기](https://naru-station.nothinonthere.chatgpt.site/ko) · [English](#english)

OBS 브라우저 소스 하나로 공부할 때는 책상 위에 시계를, 쉴 때는 기차역을 띄웁니다. 시청자는 영상의 챕터를 붙여 넣고 현재 재생 위치에 맞춰 공부할 수 있습니다.

**[다운로드 없이 예시 MP4 검사하기](https://naru-station.nothinonthere.chatgpt.site/obs-ko#scan)** · 원본과 휴식을 2초 또는 4초 잘라낸 OBS 녹화본 중 하나를 고르세요. 브라우저가 전광판을 읽어 다음 집중 시작을 찾습니다. 세 영상을 차례로 검사하면 `00:22`, `00:20`, `00:18`로 바뀝니다. 결과를 누르면 그 장면이 열립니다.

**시계에는 8초가 남았는데 왜 6초 뒤에 집중이 시작될까요?** ‘2초 삭제’에서 **00:14부터 재생**을 누르면 15초에 시계가 건너뜁니다. **시계 수정본**을 누르면 같은 14초 장면에서 전광판이 `00:08`에서 `00:06`으로 바뀝니다. **시청자 시계로 00:14 열기**로 남은 시간도 확인하세요. 제목은 원래 일정에서 가져왔고 수정본과 시청자 링크는 같은 영상을 Pro로 처리해 미리 만들었습니다.

오프라인에서는 무료 ZIP을 풀고 데스크톱 Chrome에서 `Naru-35s-Check.html`을 열어 **예시 검사**를 누르세요. 2초 편집본이 들어 있어 OBS 설치 없이도 확인할 수 있습니다.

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

### 내 녹화본에서 시작 시각 찾기

1. 시험용 장면에서 녹화를 시작한 뒤 `OBS/Naru-35s-KO.html` 브라우저 소스를 새로 고치세요. 처음부터 두 번째 집중까지 녹화합니다.
2. 휴식 중간을 몇 초 잘라 보세요. 세 구간이 모두 보이도록 16:9, 가로 960픽셀 이상의 H.264 MP4로 저장하세요.
3. `Naru-35s-Check.html`에서 **내 MP4 열기**를 누르세요. 검사는 파일을 전송하지 않고 기기 안에서 진행됩니다. 35초 시험용 배치를 5~90초 길이로 녹화한 영상만 지원합니다. 55분 파일과 다른 시계는 지원하지 않습니다.

짧은 구간이나 가려진 시계는 놓칠 수 있습니다. 시각은 초 단위로 반올림합니다. 결과를 누르면 더 정확한 시각과 실제 화면을 확인할 수 있습니다.

[원본과 편집본을 같은 재생 위치에서 비교하세요.](https://naru-station.nothinonthere.chatgpt.site/obs-ko#replay) 직접 OBS로 녹화한 사례입니다. 양쪽 모두 휴식은 10초에 시작합니다. 다음 집중은 22초에서 20초로 당겨집니다.

[![원본은 20초에 휴식 2초 남음, 편집본은 두 번째 집중 13초 남음](preview/cut-ko.jpg)](https://naru-station.nothinonthere.chatgpt.site/obs-ko#replay)

무료 편집기에 [원본 시간표](Examples/35s-KO.txt)와 [편집 후 시간표](Examples/33s-KO.txt)를 차례로 붙여 넣고 각각 `00:20`에서 시작하세요. 시간을 바꾸려면 먼저 처음으로 되돌리세요. 이 저장소에는 비교용 시간표가 들어 있습니다.

[나루역 Pro](https://175800751603.gumroad.com/l/naru-station-pro?utm_campaign=naru&utm_medium=free&utm_source=github)는 5달러 일회 구매입니다. 내 시간표로 OBS 파일과 [시청자용 링크](https://naru-station.nothinonthere.chatgpt.site/demo-ko)를 만들 수 있습니다. 함께 제공하는 [Replay 사용법](https://youtu.be/N57Y7SUGaA4?t=116)에서는 편집을 끝낸 MP4에서 나루역 전광판을 읽어 유튜브 챕터 시각을 다시 찾습니다.

[55분 녹화 실험](https://naru-station.nothinonthere.chatgpt.site/obs-ko#longrun)에서는 첫 휴식을 37초 줄여 두 번째 집중이 `21:30`에서 `20:53`으로 당겨졌습니다. 그 뒤 73초를 더 덜어내 전체 일정은 `53:10`에 끝났습니다. Replay는 같은 구간 안에서 2초 이상 건너뛴 흔적을 확인하면 새 시청자 링크에 반영합니다. 예전에 공유한 링크는 그대로 유지됩니다.

나루역 ‘자동 전환’이나 ‘역 전체’로 녹화한 16:9 H.264 MP4가 필요합니다. 다른 타이머, 잘린 전광판과 ‘시계만’ 모드는 지원하지 않습니다. 짧은 전환이나 연달아 편집한 부분은 놓칠 수 있으니 편집본에서 직접 확인하세요. 광고나 탐색 후에는 재생 위치를 다시 맞추세요.

**영상 속 시계 고치기** · Pro의 Replay 1.2에서 확인된 구간의 숫자와 진행 막대를 고쳐 새 MP4로 저장할 수 있습니다. 두 ZIP을 모두 풀고 Replay의 `Engine` 폴더를 HTML 옆에 두세요. 데스크톱 Chrome에서 가로 960~1920픽셀, 최대 60fps의 16:9 SDR H.264 MP4를 사용하세요. 무음 또는 AAC 한 트랙을 지원합니다. 전체를 다시 인코딩해 화질과 용량이 달라질 수 있으니 원본을 보관하세요. 수정본에는 저장 완료 화면에서 받은 시청자 링크를 쓰세요.

---

## English

[Download ZIP](https://github.com/HanSeooooL/naru-station/archive/refs/heads/main.zip) · [Open the free timer](https://naru-station.nothinonthere.chatgpt.site/) · [35-second OBS test](https://naru-station.nothinonthere.chatgpt.site/obs) · [YouTube tutorial with English CC](https://youtu.be/N57Y7SUGaA4)

**[Scan an actual OBS recording in your browser](https://naru-station.nothinonthere.chatgpt.site/obs#scan)** · Choose the original or cut two or four seconds from the break. The scanner reads the sign in each MP4. The next focus block moves from `00:22` to `00:20` to `00:18`. Click a row to see the frame.

**Why does an eight-second countdown end in six seconds?** Choose **Cut 2s** and **Play from 00:14**. The clock jumps at 00:15. Click **After repair** to compare the same frame at 00:14. The sign changes from `00:08` to `00:06`. Click **Open viewer clock at 00:14** to check the time left. Labels come from the schedule. Pro generated the corrected clips and viewer links in advance from the same edits.

To check a clip offline, unzip the free download, open `Naru-35s-Check.html` in desktop Chrome and click **Scan example**. The two-second edit is included. You can try it without installing OBS.

**Follow uneven study blocks.** Unzip the download, open `Naru-Station-Free.html` in desktop Chrome and paste [the example](Examples/Chapters-EN.txt) into **Paste chapters**. Enter `22:00` as the video time and start from there. The break has three minutes left. The next focus block lasts 40 minutes. Enter a new position after seeking or watching an ad. If the list has no end marker, enter the end time separately. Review the phases before you start.

![The timer three minutes before the next study block](preview/en.png)

**Put it over your camera.**

1. In OBS Studio, add a **Browser** source, enable **Local file**, and pick `OBS/Naru-35s-EN.html` from the unzipped folder. Set **1920 × 1080** and place it above the camera.
2. The clock sits in a corner during focus. At 10 seconds the station fills the screen. At 22 seconds the camera is visible again. The camera and microphone stay active throughout. Protect sensitive content at its source.
3. To use the full session, choose `OBS/Naru-55m-EN.html`, right-click the source, select **Interact** and click to start. It runs for 25 minutes, breaks for 5, then runs for another 25. Space toggles pause. The arrow keys move between phases. R resets. Turn off automatic refresh on scene activation and shutdown while hidden to keep your place.

The downloaded files work offline. All four local sources are ready to use on your own monetized channels under the [usage terms](LICENSE.md). The editor accepts custom chapters for browser playback. The free OBS export uses the fixed 55-minute plan.

### Check your own recording

1. Start recording a test scene and refresh the `OBS/Naru-35s-EN.html` source. Record both focus blocks and the break.
2. Try trimming a few seconds from the middle of the break. Keep the entire 16:9 frame and export an H.264 MP4 at least 960 pixels wide.
3. Click **Open my MP4** in `Naru-35s-Check.html`. The tool reads local frames without uploading them. It checks 5–90 second recordings of the 35s test layout only. The 55-minute file and other timers are unsupported.

Very short blocks or a covered clock can be missed. Times are rounded to the nearest second. Click any match to see the precise position in the recording.

[Compare both clocks at 00:20](https://naru-station.nothinonthere.chatgpt.site/obs#replay) in the recording from the tutorial. The break starts at 00:10 in both versions. Cutting two seconds from the middle of that break moves the next focus block from 00:22 to 00:20.

[![At 00:20 the original is on break and the edit has started the next focus block](preview/cut-en.jpg)](https://naru-station.nothinonthere.chatgpt.site/obs#replay)

Try the [original](Examples/35s-EN.txt) and [edited](Examples/33s-EN.txt) timetables in the free editor. Paste one at a time, enter `00:20` and press **Start here**. Reset between tests. The free download includes both sample timetables.

[Naru Station Pro](https://175800751603.gumroad.com/l/naru-station-pro?utm_campaign=naru&utm_medium=free&utm_source=github) is a separate $5 one-time purchase. It exports custom schedules and [viewer links](https://naru-station.nothinonthere.chatgpt.site/demo). The included [Replay tool](https://youtu.be/N57Y7SUGaA4?t=116) reads the sign in your finished edit to find chapter starts.

In a [55-minute recording test](https://naru-station.nothinonthere.chatgpt.site/obs#longrun), trimming 37 seconds from the first break moved the second focus block from `21:30` to `20:53`. A later 73-second cut brought the end time to `53:10`. When Replay can verify a jump of at least two seconds within a block, it accounts for that jump in new viewer links. Links you already shared stay unchanged.

Use a full-frame 16:9 H.264 MP4 recorded with Naru in Auto switch or Station mode. Other clocks, cropped signs and Clock only mode are unsupported. Check short blocks and closely spaced edits manually. Reset the viewer position after ads or seeks.

**Repair the visible countdown** · Replay 1.2 in Pro can redraw the digits and progress bar in confirmed blocks and save a new MP4. Extract both ZIPs and keep the `Engine` folder beside the Replay HTML file. Use desktop Chrome and a full-frame 16:9 SDR H.264 MP4, 960–1920 pixels wide at up to 60 fps, silent or with one AAC track. Keep the original. Re-encoding can change quality and size. Use the viewer link from the finished export with this copy.

Independent project. Code and procedural pixel art were made with AI assistance. 나루역은 독립 프로젝트이며 코드와 픽셀 그림 제작에 AI를 사용했습니다.
