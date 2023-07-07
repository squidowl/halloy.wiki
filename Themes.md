# Themes

You can add new themes to Halloy by adding the below configurations to a `{themeName}.yaml` file and saving it in your themes directory:
- Linux: `$HOME/.config/halloy/themes`
- macOS: `$HOME/Library/Application Support/halloy/themes`
- Windows: `{FOLDERID_RoamingAppData}\halloy\themes`

You can then change the theme by editing the `theme:` field in your `config.yaml` file to the filename without the .yaml extension to select the theme you want.
e.g.
```yaml
theme: "ferra"
```
# Available themes

## Zenburn

```yaml
name: "zenburn"

palette:
  background: "#3F3F3F"
  text: "#DCDCCC"
  action: "#AFD700"
  accent: "#F0DFAF"
  alert: "#e6db74"
  error: "#D75F00"
  info: "#5FAFAF"
  success: "#5F8700"
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/2248455/7710cd27-1509-48e8-9cf6-0528b064e1bf">

## Material

```yaml
name: "material"

palette:
  background: "#263238"
  text: "#EEFFFF"
  action: "#80CBC4"
  accent: "#FF5370"
  alert: "#e6db74"
  error: "#FF5370"
  info: "#82AAFF"
  success: "#C3E88D"
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/2248455/449edf58-993c-4858-b60f-f6d2a0982f5a">

## Oceanic Next

```yaml
name: "oceanic next"

palette:
  background: "#1B2B34"
  text: "#C0C5CE"
  action: "#6699CC"
  accent: "#5FB3B3"
  alert: "#e6db74"
  error: "#F99157"
  info: "#99C794"
  success: "#99C794"
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/2248455/d50ec389-84bc-4c42-842f-4b85319e6dce">

## Tomorrow Night

```yaml
name: "tomorrow night"

palette:
  background: "#1d1f21"
  text: "#c5c8c6"
  action: "#81a2be"
  accent: "#b294bb"
  alert: "#e6db74"
  error: "#cc6666"
  info: "#8abeb7"
  success: "#b5bd68"
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/2248455/f61c8e1e-62a6-47ef-9140-302f3cd18c7f">

## Monokai Pro

```yaml
name: "monokai pro"

palette:
  background: "#282828"
  text: "#f8f8f2"
  action: "#61afef"
  accent: "#ff6188"
  alert: "#e6db74"
  error: "#ff6188"
  info: "#78dce8"
  success: "#a9dc76"
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/2248455/436317f9-12b2-4cd1-b11d-a592a094ba51">

## One Dark Pro

```yaml
name: "one dark pro"

palette:
  background: "#282c34"
  text: "#abb2bf"
  action: "#61afef"
  accent: "#c678dd"
  alert: "#d19a66"
  error: "#e06c75"
  info: "#56b6c2"
  success: "#98c379"
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/2248455/79c3e3fd-3924-4fc8-917e-9cbb4f31aa56">

## Nord

```yaml
name: "nord"

palette:
  background: "#2e3440"
  text: "#d8dee9"
  action: "#81a1c1"
  accent: "#88c0d0"
  alert: "#ebcb8b"
  error: "#bf616a"
  info: "#5e81ac"
  success: "#a3be8c"
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/2248455/71495e50-a1f6-4826-9510-ce92eaee7e74">

## Solarized (Dark)

```yaml
name: "solarized (dark)"

palette:
  background: "#002b36"
  text: "#839496"
  action: "#268bd2"
  accent: "#b58900"
  alert: "#dc322f"
  error: "#dc322f"
  info: "#2aa198"
  success: "#859900"
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/2248455/881da3be-8eb3-479b-a51a-9e4cd05d82ee">

## Harmony (Dark)

```yaml
name: "harmony (dark)"

palette:
  background: "#1e1e1e"
  text: "#e6e6e6"
  action: "#64b5f6"
  accent: "#f06292"
  alert: "#ffca28"
  error: "#ef5350"
  info: "#4fc3f7"
  success: "#81c784"
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/2248455/34adc266-0c96-47b4-9483-fd8d76aa215c">

## Harmony (Light)

```yaml
name: "harmony (light)"

palette:
  background: "#f5f5f5"
  text: "#333333"
  action: "#4285F4"
  accent: "#FF4081"
  alert: "#FFC107"
  error: "#F44336"
  info: "#2196F3"
  success: "#4CAF50"
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/2248455/edceb470-76f0-4875-9051-180da0fb7652">

## Dracula

```yaml
name: "dracula"

palette:
  background: "#282a36"
  text: "#f8f8f2"
  action: "#50fa7b"
  accent: "#8be9fd"
  alert: "#ff79c6"
  error: "#ff5555"
  info: "#6272a4"
  success: "#f1fa8c"
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/2248455/4f862773-dbb3-49ea-a5df-5e6540a9b3b4">

## Kanagawa

```yaml
name: "kanagawa"

palette:
  background: "#1f1f28"
  text: "#dcd7ba"
  action: "#54546d"
  accent: "#957fb8"
  alert: "#ff9e3b"
  error: "#e46876"
  info: "#6C809A"
  success: "#98bb6c"
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/2248455/cb683c5f-5576-4b5b-aab1-3a9906a67eaf">

## Boo Berry 

```yaml
name: "boo berry"

palette:
  background: "#3A2A4D"
  text: "#C7B8E0"
  action: "#C78DFC"
  accent: "#C78DFC"
  alert: "#E3C0A8"
  error: "#D678B5"
  info: "#C7B8E0"
  success: "#7FC9AB"
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/2248455/c23aef2e-7ed5-4337-bec9-741ccb8f84e2">

## Catppuccin Latte

```yaml
name: "catpuccin-latte"
# https://catppuccin.com/

palette:
  background: "#eff1f5" # Base
  text: "#4c4f69" # Text
  action: "#dc8a78" # Rosewater
  accent: "#5c5f77" # Subtext1
  alert: "#df8e1d" # Yellow
  error: "#d20f39" # Red
  info: "#1e66f5" # Blue
  success: "#40a02b" # Green
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/58074586/1fd2a15d-f08b-4845-900d-db28b8ef9713">

## Catpuccin Frappé

```yaml
name: "catpuccin-frappe"
#https://catppuccin.com/

palette:
  background: "#303446" # Base
  text: "#c6d0f5" # Text
  action: "#f2d5cf" # Rosewater
  accent: "#a5adce" # Subtext1
  alert: "#e5c890" # Yellow
  error: "#e78284" # Red
  info: "#8caaee" # Blue
  success: "#a6d189" # Green
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/58074586/b1f0e4c0-6846-4c12-9064-f000623d7a1d">

## Catpuccin Macchiato

```yaml
name: "catpuccin-macchiato"
# https://catppuccin.com/

palette:
  background: "#24273a" # Base
  text: "#cad3f5" # Text
  action: "#f4dbd6" # Rosewater
  accent: "#b8c0e0" # Subtext1
  alert: "#eed49f" # Yellow
  error: "#ed8796" # Red
  info: "#8aadf4" # Blue
  success: "#a6da95" # Green
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/58074586/33a3d3e2-5481-49a4-ac46-a60db66344ba">

## Catpuccin Mocha

```yaml
name: "catpuccin-mocha"
# https://catppuccin.com/

palette:
  background: "#1e1e2e" # Base
  text: "#cdd6f4" # Text
  action: "#f5e0dc" # Rosewater
  accent: "#bac2de" # Subtext1
  alert: "#f9e2af" # Yellow
  error: "#f38ba8" # Red
  info: "#89b4fa" # Blue
  success: "#a6e3a1" # Green
```

<img width="1136" src="https://github.com/squidowl/halloy/assets/58074586/2b717990-3f68-4240-b076-d279338dd2a6">
