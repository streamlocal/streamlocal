![Interwoven strands of blue, coral and violet light](./assets/silk.svg)

### Selected projects

<table>
  <tr>
    <td align="center"><img src="./assets/play.svg" width="30" alt=""></td>
    <td><a href="https://streamlocal.github.io"><strong>StreamLocal</strong></a><br>Ad-free streaming in the browser.</td>
  </tr>
  <tr>
    <td align="center"><img src="./assets/chart.svg" width="30" alt=""></td>
    <td><a href="https://github.com/streamlocal/grade-analytics"><strong>Grade Analytics</strong></a><br>Track grades and see what changed between updates.</td>
  </tr>
  <tr>
    <td align="center"><img src="./assets/bolt.svg" width="30" alt=""></td>
    <td><a href="https://github.com/streamlocal/Ampere"><strong>Ampere</strong></a><br>Monitor power use and process temperatures. <a href="https://github.com/streamlocal/homebrew-tap">Homebrew</a></td>
  </tr>
  <tr>
    <td align="center"><img src="./assets/download.svg" width="30" alt=""></td>
    <td><a href="https://github.com/streamlocal/youtube-downloader"><strong>YouTube Downloader</strong></a><br>Native video downloader for macOS and Windows.</td>
  </tr>
</table>

### Open source

- [**sleepytoken**](https://github.com/erkamyaman/sleepytoken) — [4 merged](https://github.com/erkamyaman/sleepytoken/pulls?q=is%3Apr+author%3Astreamlocal) · Rust agent scheduler
  - Denied `npm publish` and `cargo publish` for the built-in Copilot runner, matching Claude Code and agy ([#543](https://github.com/erkamyaman/sleepytoken/pull/543))
  - Aligned `--until` summary spans with the displayed start and wake clock times ([#546](https://github.com/erkamyaman/sleepytoken/pull/546))
  - Added out-folder fallback lookup when `report` or `replay` receives a bare night name ([#545](https://github.com/erkamyaman/sleepytoken/pull/545))
  - Normalized pin text (case and repeated whitespace) during deduplication while keeping the original spelling in `queue.md` ([#544](https://github.com/erkamyaman/sleepytoken/pull/544))

- [**Freefall**](https://github.com/walidboulanouar/freefall) — [3 open · 1 superseded](https://github.com/walidboulanouar/freefall/pulls?q=is%3Apr+author%3Astreamlocal) · Voice and screen agent
  - Tried all resolved loopback addresses in `WsTransport::connect` so `localhost` connects cleanly across IPv6/IPv4 on Windows and macOS ([#804](https://github.com/walidboulanouar/freefall/pull/804))
  - Closed lifecycle and fail-safe gaps in the Rust Windows input monitor, including unexpected `WM_QUIT` disarming the Esc-twice kill switch ([#803](https://github.com/walidboulanouar/freefall/pull/803))
  - Fixed Windows Background mode mouse and wheel routing when foreground windows occlude the target ([#795](https://github.com/walidboulanouar/freefall/pull/795))
  - Proposed running MSI-bundled brain Python in isolated mode (`-I -B`) to match macOS and Linux ([#811](https://github.com/walidboulanouar/freefall/pull/811), superseded)

- [**Cinetic**](https://github.com/Leonxlnx/cinetic) — [4 open](https://github.com/Leonxlnx/cinetic/pulls?q=is%3Apr+author%3Astreamlocal) · Code-driven motion design and launch films
  - Added `new-film.mjs <project> --upgrade` (preview and `--apply`) to bring kit additions, changes, and removals into existing projects ([#38](https://github.com/Leonxlnx/cinetic/pull/38))
  - Lowered contact-sheet sampling rate automatically when an interval exceeds the 36-frame grid so trailing footage is kept ([#37](https://github.com/Leonxlnx/cinetic/pull/37))
  - Switched `review.py --at` to match frames by packet presentation time for variable-frame-rate clips ([#36](https://github.com/Leonxlnx/cinetic/pull/36))
  - Selected the default audio track during FFmpeg review (with `--audio-track` override) instead of hardcoding `0:a:0` ([#35](https://github.com/Leonxlnx/cinetic/pull/35))
