### Hi, I'm Dmitriy Dobrovolskiy

I build things. Born to one of the Soviet Union’s first software developers, I grew up surrounded by big, bulky Soviet and IBM computers.

### Eight AI agents draw a villa in AutoCAD

[![Floor plan from the AutoGAD villa demo](https://raw.githubusercontent.com/dvdobrovolskiy/AutoGAD/main/docs/demo/lebanon-02-still.webp)](https://github.com/dvdobrovolskiy/AutoGAD#eight-agents-draw-a-villa-in-autocad)

[Watch the 37-second demo](https://github.com/dvdobrovolskiy/AutoGAD#eight-agents-draw-a-villa-in-autocad) · [Set up AutoGAD for AutoCAD 2025 or 2026](https://dobrovolskiy.com/autogad?utm_source=github&utm_medium=profile&utm_campaign=villa37&utm_content=setup#install)

**Can your agent spot the drafting error?** [Download the test drawing (DXF, 18 KB)](https://raw.githubusercontent.com/dvdobrovolskiy/dvdobrovolskiy/main/room-check-01.dxf). Open a copy in AutoCAD and ask your connected agent to check the brief.

> The room should measure 4,000 × 5,000 mm with a 900 mm opening centred on the south wall. Measure the drawing first. Report any discrepancies, fix only the opening and save a new DWG.

<details>
<summary>Check the result</summary>

The opening starts at 1,500 mm and ends at 2,300 mm. It is 800 mm wide and its centre is 100 mm too far left. The corrected endpoints should be (1550, 0) and (2450, 0). Both wall segments should measure 1,550 mm. Check the geometry with DIST.

</details>

[Попробовать AutoGAD на русском](https://dobrovolskiy.com/ru/autogad?utm_source=github&utm_medium=profile&utm_campaign=villa37&utm_content=ru#install) · Скачайте DXF выше и попросите агента проверить ширину проёма и его положение относительно центра стены.

**What I'm building**

| Project | What it does |
|---|---|
| [**AutoGAD**](https://github.com/dvdobrovolskiy/AutoGAD) | Claude (or any OpenAI-compatible model) inside AutoCAD 2025/2026. It reads the live drawing, checks and edits it after you confirm, and draws from a description or an image. Free, AGPL. [Download for Windows](https://dobrovolskiy.com/go/autogad-win?src=ghprofile) |
| [**FreeGAD**](https://github.com/dvdobrovolskiy/FreeGAD) | The same idea for FreeCAD 1.0/1.1: an AI agent that reads your model, measures, and edits after you confirm. Free, AGPL. [Download](https://dobrovolskiy.com/go/freegad-win?src=ghprofile) |
| [**ArchiGAD**](https://github.com/dvdobrovolskiy/ArchiGAD) | Measure selected elements and read their properties in Archicad 30. |
| [**RevitGAD**](https://github.com/dvdobrovolskiy/RevitGAD) | Inspect a Revit 2026 project and create levels, walls or floors with your approval. |
| [**KiGAD**](https://github.com/dvdobrovolskiy/KiGAD) | Inspect a KiCad 10 board, route tracks and run design-rule checks. |
| [**SVGViewer**](https://github.com/dvdobrovolskiy/SVGViewer) | A tiny, fast SVG viewer for Windows in pure C and Win32, with no dependencies. |
| [**CSV-viewer**](https://github.com/dvdobrovolskiy/CSV-viewer) | A very fast CSV viewer for Windows in pure C. It opens large files instantly. |
| [**diswitcher**](https://github.com/dvdobrovolskiy/diswitcher) | Automatic EN/RU keyboard layout switcher. |

**Work with me.** I sell hourly live-coding sessions: you bring the problem, we solve it together on a shared screen (CAD automation, C/C++, Python, .NET, FastAPI, Android). Details are at **[dobrovolskiy.com](https://dobrovolskiy.com/?utm_source=github&utm_medium=profile)** ([по-русски](https://dobrovolskiy.com/ru/?utm_source=github&utm_medium=profile)).
