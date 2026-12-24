# Platform verification

App::Pmux targets Windows with native Strawberry Perl, Linux, OpenBSD
and FreeBSD. macOS uses the Unix backend. Record the exact Perl, compiler
and terminal when confirming a platform. XS should be built with the
same GCC toolchain that built the target Perl. Strawberry includes its
matching toolchain. A BSD host whose Perl was built with Clang needs a
separate GCC-built Perl for this project build policy.

| Target | Development status |
| --- | --- |
| Linux x64 | 44 checks passed with Perl 5.38.2 and GCC 13.3.0. Includes real Pvim editing, detach and reattach, a pipeline into Pvim and Ctrl-Z followed by `fg`. The Perl 5.10.1 job also passed the command startup and core parser checks. |
| Strawberry Perl x64 | 34 checks passed on Windows Server 2022 with stock Strawberry Perl 5.42.3.1 x64 and its GCC 13.2.0. The native console test launched unmodified Pvim from a pane shell, typed into it, detached, reattached and saved the expected file. Windows 10/11 desktop mouse wheel, drag selection and system clipboard checks remain pending. |
| OpenBSD 8.0 amd64 | 44 checks passed. Perl 5.42.0 and IO::Pty were built with the same OpenBSD GCC 16.1.0 toolchain. |
| FreeBSD 15.1-RELEASE-p6 amd64 | 44 checks passed, including the interactive PTY and Pvim suite. Perl 5.42.0 and IO::Pty were built with the same GCC 14.2.0 toolchain. |
| macOS | Targeted by the IO::Pty backend. Native App::Pmux tests are pending. |

The [verification run](https://github.com/oodler577/p5-App-Pmux/actions/runs/48848980268) includes the compiler records, test logs, and source distribution.

For a desktop verification, start from CMD, open Pvim in the left pane,
split twice, and generate numbered lines on the right. Leave unsaved
text in Pvim. Detach, close the first terminal, and reconnect from
PowerShell. Verify the live processes and editor state. In both classic
Console Host and Windows Terminal, select history from the right pane
across a divider and paste it into another application. Try a tall
original Console Host buffer too. If the host consumes wheel events,
use **Ctrl-b [** or `capture-pane` to access retained history.

### Pane-local copy branch

Candidate [`d9b8177`](https://github.com/oodler577/p5-App-Pmux/commit/d9b8177692875787ee0256ce1d11e3ac9c236e92) is on the
[verification branch](https://github.com/oodler577/p5-App-Pmux/tree/verify/pane-copy-mode).

| Environment | Result |
| --- | --- |
| Linux | 71 checks passed, including nested panes and the Pvim paste test. |
| OpenBSD | 71 checks passed on OpenBSD 8.0 amd64. |
| FreeBSD | 71 checks passed on FreeBSD 15.2 amd64. |
| Windows Server 2022 with Strawberry Perl | 60 checks passed, including CMD scrollback pasted into Pvim through ConPTY. |
| Perl 5.10.1 | 42 checks passed. |
| Windows 10 CMD in classic Console Host | Classic Console Host desktop check pending. |

[GitHub Actions run](https://github.com/oodler577/p5-App-Pmux/actions/runs/51548949087)

On Linux, pmux and tmux 3.4 produced identical bytes for a vi copy-mode
search and whole-line selection from scrollback. The Windows Server
test uses a real ConPTY and CMD pane to copy a history line into unmodified
Pvim and save it after detach and reattach.

Install this exact candidate with CPAN Minus:

```text
cpanm https://github.com/oodler577/p5-App-Pmux/archive/d9b8177692875787ee0256ce1d11e3ac9c236e92.tar.gz
```

### Windows 10 CMD desktop check

Use `cmd.exe` in classic Console Host with Strawberry Perl on `PATH`.
From a scratch directory, start `pmux new -s copy-check`. Run
`pvim --no-splash notes.txt` in the first pane. Press **Ctrl-b |** and
run `for /L %i in (1,1,80) do @echo copy-line-%i` in the second pane.

1. Press **Ctrl-b :**, enter `set -wg mode-keys vi`, then open copy
   mode in the second pane with **Ctrl-b [**. Search with `?copy-line-42`
   and Enter. Press `0`, tap Space, move 11 characters right, and press
   Enter to copy the line without its newline. Switch panes, enter Insert
   mode in Pvim, and press **Ctrl-b ]**. Detach, reattach and save the file.
2. Wheel up and drag near the top edge of the output pane. Keep
   dragging across the divider and check that the clipboard contains
   only lines from the output pane. Paste into Notepad and use the
   console host's paste shortcut to try the reverse trip into Pvim.
3. In a separate run, test wrapped lines, Unicode text and a
   multiline selection. Repeat in Windows Terminal if the result
   differs between clipboard paste and **Ctrl-b ]**.
