<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=ffb3d9&height=200&section=header&text=FemDroid&fontColor=ffffff&fontSize=70&animation=fadeIn&desc=soft%20%26%20tiny%20Linux%20for%20cute%20people&descSize=18&descAlignY=72)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1200&color=FF7FB8&center=true&vCenter=true&width=480&lines=Booting+FemDroid+%3C3;nya~+uwu+%3A3;Tiny+Core%2C+but+make+it+cute;hugs+for+your+RAM+%28%3E%5E_%5E%29%3E)](https://git.io/typing-svg)

![Based on](https://img.shields.io/badge/based_on-Tiny_Core_Linux-ffb3d9?style=for-the-badge&logo=linux&logoColor=white)
![Size](https://img.shields.io/badge/ISO-~20_MB-ff9ecb?style=for-the-badge)
![Arch](https://img.shields.io/badge/arch-x86-ffadd6?style=for-the-badge)
![Made with](https://img.shields.io/badge/made_with-Python_%26_love-ff7fb8?style=for-the-badge&logo=python&logoColor=white)
![Vibes](https://img.shields.io/badge/vibes-immaculate-f78fc3?style=for-the-badge)
![For fun](https://img.shields.io/badge/purpose-just_for_fun-a8e6ff?style=for-the-badge)

</div>

[English](README.md) | **Русский**

---

## 🌸 Что это?

**FemDroid** это нежный ремикс [Tiny Core Linux](http://tinycorelinux.net/) (Core 17.1, ядро 6.18).
Вся суть оригинала на месте: крошечный размер, загрузка в оперативную память и текстовая консоль.
Сверху добавлена мягкая розово-голубая тема, милые мелочи и немного уважения к вашему терминалу 💕

> Проект сделан **чисто по фану**, чтобы посмотреть на результат. Никакой серьёзной миссии, только vibes ✨

## 🎀 Что внутри

| | |
|---|---|
| 🎨 **Пастельная палитра консоли** | розовый, голубой, сливовый фон вместо стандартных цветов VT |
| 🐱 **Нежная загрузка** | `Booting FemDroid 17.1 <3` и `Bye bye, see you soon <3` при выключении |
| 💌 **Меню загрузчика** | котик в isolinux, пункт `femdroid` по умолчанию (старый `mc` тоже работает) |
| 🌷 **Приветствие** | розовый `motd` с котиком при входе |
| 💗 **Промпт** | `root@femdroid:~ <3 #` |
| 🍓 **`femfetch`** | маленькая инфо о системе, только с котиком |
| 🧸 **Алиасы** | `nya`, `meow`, `uwu`, `hug`, `please` |
| 🪪 **Идентичность** | hostname `femdroid`, свои `os-release` и `issue` |

### `femfetch`

```text
   /\_/\      root@femdroid
  ( o.o )     -----------------
   > ^ <      os      FemDroid (Tiny Core based)
  /|   |\     kernel  6.18.35-tinycore
 (_|___|_)    uptime  0h 3m
              memory  42 / 512 MB
              vibes   immaculate <3
```

## 🚀 Запуск

Скачай `FemDroid.iso` и запусти в виртуалке:

**QEMU**
```bash
qemu-system-i386 -m 256 -cdrom FemDroid.iso
```

**VirtualBox / VMware:** создай виртуалку (Linux, 32-bit, 256 МБ ОЗУ) и подключи ISO как CD.

Можно записать на флешку и загрузиться с неё, но для этого лучше использовать `dd` или Ventoy.

> 🌷 На экране загрузки жми `Enter`, а `F2`, `F3`, `F4` покажут параметры загрузки (как в Tiny Core).

## 🛠️ Как собрать самому

Всё написано на **чистом Python 3**, без `xorriso`, `cpio` и root-прав.

```bash
cd tools
python3 extract.py /path/to/Core-current.iso   # распаковать оригинал в ./orig
mkdir -p new && python3 build.py               # пересобрать core.gz и меню загрузчика
python3 mkiso.py                               # собрать FemDroid.iso (El Torito + isolinux)
```

| Файл | Что делает |
|---|---|
| `tools/isoread.py` | читает ISO9660 |
| `tools/cpio_tool.py` | разбирает и собирает initramfs (cpio newc) |
| `tools/build.py` | вся тематизация: палитра, тексты, промпт, `femfetch` |
| `tools/mkiso.py` | пишет загрузочный ISO и патчит boot info table у isolinux |

Хочешь поменять цвета? Они лежат в словаре `palette` в `build.py` 🎨

## 🗺️ Планы

- [ ] 🖼️ обои и графическая тема (нужен X-окружение)
- [ ] 🧁 ещё больше милых утилит
- [ ] 🪶 ещё более лёгкая версия
- [ ] 🌈 вариант с другими пастельными палитрами

## 💞 Благодарности и лицензия

- Огромное спасибо авторам **[Tiny Core Linux](http://tinycorelinux.net/)**, без них ничего бы не было 🙏
- FemDroid не аффилирован с проектом Tiny Core и не является его официальным выпуском.
- Tiny Core и ядро Linux распространяются под GPL, поэтому изменения FemDroid тоже открыты (скрипты в `tools/`).

<div align="center">

**Сделано с любовью и немного с кошачьими ушками** 🎀

![footer](https://capsule-render.vercel.app/api?type=waving&color=ffb3d9&height=100&section=footer)

</div>
