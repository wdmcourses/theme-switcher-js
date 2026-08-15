# theme-switcher.js
A universal script for switching between light and dark themes.

### mode classes (root):
```
.light
.dark
```

### theme switcher:
```
<span data-mode="light">Light</span>
<span data-mode="dark">Dark</span>
<span data-mode="auto">Auto</span>
```

### theme toggler:
```
<div class="toggler"><button></button></div>
```

### switcher active item:
```
[data-mode].active {}
```

### toggler active item:
```
(recommended):
.light .toggler {}
.dark .toggler {}

(optional):
.toggler.toggler-light {}
.toggler.toggler-dark {}
```

### default mode (clear localstorage require):
```
<html data-mode-default="light">
...
```
