<div align="center">

# Serpantinum Custom Scripts

Кастомные патчи и виджеты для **Serpantinum** (Quickshell / Hyprland).

[![English](https://img.shields.io/badge/lang-English-27272a?style=flat-square)](README.md)
[![Русский](https://img.shields.io/badge/lang-Русский-6366f1?style=flat-square)](README.ru.md)

</div>

---

## Виджет GPU (NVIDIA)

Добавляет отдельный виджет **GPU** (загрузка в `%` и температура в `°C`) через `nvidia-smi` во вкладку «Система» и на экран блокировки.

- **Требования:** видеокарта NVIDIA с проприетарным драйвером (`nvidia-smi`), Serpantinum
- **Примечание:** если появится `PermissionError`, предварительно выдайте права на запись на файлы в `~/.local/share/serpantinum/versions/.../src/quickshell/`
- **После запуска:** нажмите `Meta + A` для перезапуска оболочки

> <details>
> <summary><b>Раскрыть скрипт (копировать и запустить)</b></summary>
>
> ```bash
> python3 - << 'EOF'
> from pathlib import Path
> import shutil
>
> versions_dir = Path.home() / ".local/share/serpantinum/versions"
> if not versions_dir.exists():
>     raise FileNotFoundError(f"Папка не найдена: {versions_dir}")
>
> candidates = sorted(
>     [p for p in versions_dir.iterdir() if (p / "src/quickshell").is_dir()],
>     key=lambda p: p.stat().st_mtime,
>     reverse=True
> )
> if not candidates:
>     raise FileNotFoundError("Не найдена папка src/quickshell ни в одной версии Serpantinum")
>
> base = candidates[0] / "src/quickshell"
> print(f"Используется путь: {base}")
>
> def patch(rel_path, replacements):
>     p = base / rel_path
>     bak = p.with_suffix(p.suffix + ".bak")
>     if not bak.exists():
>         shutil.copy2(p, bak)
>     text = p.read_text(encoding="utf-8")
>     for old, new in replacements:
>         if new in text:
>             print(f"Пропущено (уже применено): {rel_path}")
>             continue
>         assert old in text, f"Не найден фрагмент в {rel_path}:\n{old}"
>         text = text.replace(old, new, 1)
>     p.write_text(text, encoding="utf-8")
>     print(f"OK: {rel_path}")
>
> patch("singletons/info/SysData.qml", [
>     (
>         "    property int cpu: 0\n",
>         "    property int cpu: 0\n    property int gpu: 0\n    property int gpuTemp: 0\n"
>     ),
>     (
>         "            onStreamFinished: root.applyUsage(this.text, false)\n        }\n    }\n}",
>         """            onStreamFinished: root.applyUsage(this.text, false)
>         }
>     }
>
>     Timer {
>         id: gpuTimer
>         interval: root.streamInterval * 1000
>         running: root.active
>         repeat: true
>         triggeredOnStart: true
>         onTriggered: {
>             if (!gpuProc.running) gpuProc.running = true;
>         }
>     }
>
>     Process {
>         id: gpuProc
>         running: false
>         command: ["nvidia-smi", "--query-gpu=utilization.gpu,temperature.gpu", "--format=csv,noheader,nounits"]
>         stdout: StdioCollector {
>             onStreamFinished: {
>                 let t = this.text ? this.text.trim() : "";
>                 if (!t) return;
>                 let parts = t.split(",");
>                 if (parts.length >= 2) {
>                     let u = parseFloat(parts[0].trim());
>                     let temp = parseFloat(parts[1].trim());
>                     if (!isNaN(u)) root.gpu = Math.round(u);
>                     if (!isNaN(temp)) root.gpuTemp = Math.round(temp);
>                 }
>             }
>         }
>     }
> }"""
>     )
> ])
>
> for rel in ["widgets/faces/usage/UsageFaceBase.qml", "widgets/faces/usage/UsageFaceCircleBase.qml"]:
>     patch(rel, [
>         (
>             'if (root.metric === "temp") return isNaN(SysData.temp) ? 0.0 : Math.max(0.0, Math.min(1.0, SysData.temp / 100.0));',
>             'if (root.metric === "temp") return isNaN(SysData.temp) ? 0.0 : Math.max(0.0, Math.min(1.0, SysData.temp / 100.0));\n        if (root.metric === "gpu") return isNaN(SysData.gpu) ? 0.0 : SysData.gpu / 100.0;'
>         ),
>         (
>             'if (root.metric === "temp") return isNaN(SysData.temp) ? 0.0 : SysData.temp;',
>             'if (root.metric === "temp") return isNaN(SysData.temp) ? 0.0 : SysData.temp;\n        if (root.metric === "gpu") return isNaN(SysData.gpuTemp) ? 0.0 : SysData.gpuTemp;'
>         ),
>         (
>             'if (root.metric === "temp") return ThemeBackend.mauve;',
>             'if (root.metric === "temp") return ThemeBackend.mauve;\n        if (root.metric === "gpu") return ThemeBackend.blue;'
>         ),
>         (
>             'if (root.metric === "temp") return String.fromCodePoint(0xF050F);',
>             'if (root.metric === "temp") return String.fromCodePoint(0xF050F);\n        if (root.metric === "gpu") return String.fromCodePoint(0xF08AE);'
>         ),
>         (
>             'if (root.metric === "temp") return I18n.t("quickactions.systemusage.temp");',
>             'if (root.metric === "temp") return I18n.t("quickactions.systemusage.temp");\n        if (root.metric === "gpu") return "GPU";'
>         ),
>         (
>             'if (root.metric === "temp") return Math.round(root.animAux) + "°";',
>             'if (root.metric === "temp") return Math.round(root.animAux) + "°";\n        if (root.metric === "gpu") return Math.round(root.animValue * 100) + "%";'
>         ),
>     ])
>
> patch("widgets/faces/usage/UsageFaceGraphBase.qml", [
>     (
>         'if (root.metric === "temp") return ThemeBackend.mauve;',
>         'if (root.metric === "temp") return ThemeBackend.mauve;\n        if (root.metric === "gpu") return ThemeBackend.blue;'
>     ),
>     (
>         'if (root.metric === "temp") return I18n.t("quickactions.systemusage.temp");',
>         'if (root.metric === "temp") return I18n.t("quickactions.systemusage.temp");\n        if (root.metric === "gpu") return "GPU";'
>     ),
> ])
>
> patch("lock/LockScreen.qml", [
>     (
>         '_layoutHasWidgetKeys(["cpu", "ram", "temp", "disk"])',
>         '_layoutHasWidgetKeys(["cpu", "gpu", "ram", "temp", "disk"])'
>     )
> ])
>
> patch("widgets/WidgetRegistry.qml", [
>     (
>         '        "ram": {',
>         '''        "gpu": {
>             name: "GPU",
>             category: "system",
>             icon: String.fromCodePoint(0xF08AE),
>             defaultSize: { width: 186, height: 170 },
>             minSize: { width: 110, height: 100 },
>             maxSize: { width: 420, height: 420 },
>             variants: {
>                 "default": { file: "faces/usage/UsageFaceBase.qml",       props: { metric: "gpu" }, icon: "1", label: I18n.t("widgets.variants.default") },
>                 "circle":  { file: "faces/usage/UsageFaceCircleBase.qml", props: { metric: "gpu" }, icon: "2", label: I18n.t("widgets.variants.circle", "Circle") }
>             }
>         },
>         "ram": {'''
>     )
> ])
> EOF
> ```
> </details>

---

<!-- ШАБЛОН ДЛЯ БУДУЩИХ СКРИПТОВ
## Название скрипта

Краткое описание, что делает скрипт.

- **Требования:** ...
- **После запуска:** ...

> <details>
> <summary><b>Раскрыть скрипт (копировать и запустить)</b></summary>
>
> ```bash
> # вставь команду сюда
> ```
> </details>
-->
