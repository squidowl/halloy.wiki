Keyboard shortcuts for Halloy

| Name                     | Configuration field     | MacOS              | Other              |
|--------------------------|-------------------------|--------------------|--------------------|
| Moves focus up           | `move_up`               | <kbd>⌥</kbd> + <kbd>↑</kbd>              | <kbd>alt</kbd>+ <kbd>↑</kbd>            |
| Moves focus down         | `move_down`             | <kbd>⌥</kbd> + <kbd>↓</kbd>              | <kbd>alt</kbd>+ <kbd>↓</kbd>            |
| Moves focus left         | `move_left`             | <kbd>⌥</kbd> + <kbd>←</kbd>              | <kbd>alt</kbd>+ <kbd>←</kbd>            |
| Moves focus right        | `move_right`            | <kbd>⌥</kbd> + <kbd>→</kbd>              | <kbd>alt</kbd>+ <kbd>→</kbd>            |
| Close focused buffer     | `close_buffer`          | <kbd>⌘</kbd> + <kbd>w</kbd>              | <kbd>ctrl</kbd> + <kbd>w</kbd>           |
| Maximize focused buffer  | `maximize_buffer`       | <kbd>⌘</kbd> + <kbd>↑</kbd>              | <kbd>ctrl</kbd> + <kbd>↑</kbd>           |
| Restore focused buffer   | `restore_buffer`        | <kbd>⌘</kbd> + <kbd>↓</kbd>              | <kbd>ctrl</kbd> + <kbd>↓</kbd>           |
| Cycle to next buffer     | `cycle_next_buffer`     | <kbd>ctrl</kbd> + <kbd>tab</kbd>         | <kbd>ctrl</kbd> + <kbd>tab</kbd>         |
| Cycle to previous buffer | `cycle_previous_buffer` | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>tab</kbd> | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>tab</kbd> |
| Toggle nick list         | `toggle_nick_list`      | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>m</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>m</kbd>     |

# Configuration

To configure these shortcuts, add the following to `config.yaml`:

```yaml
keys:
  move_up: alt+k
  move_down: alt+j
  move_left: alt+h
  move_right: alt+l
  # ..
  # [field]: [keybind]
```


```