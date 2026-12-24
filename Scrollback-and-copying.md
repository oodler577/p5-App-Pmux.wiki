# Scrollback and copying

The pane-local copy views and tmux copy/paste commands on this page are available in the [verification branch](https://github.com/oodler577/p5-App-Pmux/tree/verify/pane-copy-mode). See [Platform verification](Platform-verification) for the desktop test status.

Each pane keeps its own history. With `set -g history-limit 1000`, new
panes retain up to 1,000 scrolled-off rows plus the live screen. Output
continues to arrive when you detach or open copy mode. An open copy
view freezes its rows so you can switch panes or windows, or detach and
reattach, without losing your place or your selection.

Press **Ctrl-b [** to open copy mode. With `set -g mouse on`, wheel up
over a shell pane or drag within a pane to start a selection. Hold the
pointer at the pane's top or bottom edge to scroll while you select.
Dragging across a divider keeps the selection within the original
pane. Releasing the button copies to a Pmux buffer.

Set `mode-keys` in `~/.pmux.conf` to use the same keyboard layout as
tmux. Pmux defaults to Emacs keys unless `VISUAL` or `EDITOR` contains
`vi`.

| Action | `set -wg mode-keys vi` | `set -wg mode-keys emacs` |
| --- | --- | --- |
| Move | Arrows or `h j k l` | Arrows or `Ctrl-f`, `Ctrl-p`, `Ctrl-n` |
| Page up or down | Page Up or Page Down | Page Up or Page Down |
| Oldest or newest row | `g`, `G` | `Alt-<`, `Alt->` |
| Search forward or backward | `/`, `?` then Enter | `Ctrl-s`, `Ctrl-r` then Enter |
| Repeat or reverse the search | `n`, `N` | `n`, `N` |
| Start selection | Space | `Ctrl-Space` |
| Copy and exit | Enter | `Alt-w` or `Ctrl-w` |
| Leave copy mode | `q` | `q` |

Search matches text within a displayed row. Use `bind-key -T
copy-mode-vi` or `bind-key -T copy-mode` for custom keys. Common
`send-keys -X` actions include `begin-selection`, `clear-selection`,
`copy-selection`, `copy-selection-and-cancel`, `history-top`,
`history-bottom`, and `cancel`.

**Ctrl-b ]** pastes the latest Pmux buffer into the focused pane using
`paste-buffer -p`. Use `paste-buffer -b NAME` for a named buffer, `-r`
to preserve line feeds, `-s SEPARATOR` to replace them, and `-d` to
delete the buffer after queuing the paste.

On Windows, interactive copies also try to write to the system
clipboard. Set `set -g set-clipboard off` to keep copies inside Pmux.
The system clipboard and the Pmux paste buffer have separate contents.
Use the host terminal's clipboard paste when available.

To print all retained history and visible shell output for a pane:

```text
pmux capture-pane -p -S - -t work:0.1
```

Omit `-S -` to capture only the screen. Add `-J` to join soft wraps.
To save to a file:

```text
pmux capture-pane -S - -t work:0.1 -b export
pmux save-buffer -b export build.txt
```

Pvim uses an alternate screen. Open copy mode in the Pvim pane to
select text visible in the editor. `capture-pane` reads the pane's
underlying shell screen and history.
