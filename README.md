<p align="center">
  <img src="logo.png" alt="GlowLang Logo" width="400">
</p>

<h1 align="center">GlowLang</h1>

<p align="center">
  Интерпретируемый язык программирования на Python
</p>

<p align="center">
  <a href="docs/Documentation.md">Документация</a> ·
  <a href="docs/Modules.md">Модули</a> ·
  <a href="docs/Architecture.md">Архитектура</a> ·
  <a href="https://github.com/keeniGithub/GlowLang/discussions">Discussions</a> ·
  <a href="https://github.com/keeniGithub/GlowLang-VSCode">VS Code Extension</a>
</p>


> [!WARNING]  
> Проект теперь разрабатывется под форком [Omi Lang](https://github.com/omilang/omi) 

---

## Quick Start

> Требуется [Python](https://www.python.org/downloads/) >= 3.11

```bash
git clone https://github.com/keeniGithub/GlowLang.git
cd GlowLang
python shell.py
```

Запуск файла:

```
GlowShell >>> run example.gl
```

## Пример

<!-- js - потому что он нормалее всего подсвечивает синтаксис глоу ланга -->

```js
func factorial(n)
  if n <= 1: return 1
  return n * factorial(n - 1)
end

// Факториал от 1 до 6
for i = 1 to 6:
  print(factorial(i))
end
```

```js
@import "system" as sys

func greet(name)
  print("Hello, " + name + "!")
end

greet(sys.username())
```
