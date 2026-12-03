<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=ffb3d9&height=200&section=header&text=FemDroid&fontColor=ffffff&fontSize=70&animation=fadeIn&desc=soft%20%26%20tiny%20Linux%20for%20cute%20people&descSize=18&descAlignY=72)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1200&color=FF7FB8&center=true&vCenter=true&width=480&lines=Booting+FemDroid+%3C3;nya~+uwu+%3A3;Tiny+Core%2C+but+make+it+cute;hugs+for+your+RAM+%28%3E%5E_%5E%29%3E)](https://git.io/typing-svg)

![Based on](https://img.shields.io/badge/based_on-Tiny_Core_Linux-ffb3d9?style=for-the-badge&logo=linux&logoColor=white)
![Size](https://img.shields.io/badge/ISO-~20_MB-ff9ecb?style=for-the-badge)
![Arch](https://img.shields.io/badge/arch-x86-ffadd6?style=for-the-badge)
![Made with](https://img.shields.io/badge/made_with-Python_%26_love-ff7fb8?style=for-the-badge&logo=python&logoColor=white)
![Vibes](https://img.shields.io/badge/vibes-immaculate-f78fc3?style=for-the-badge)
![For fun](https://img.shields.io/badge/purpose-just_for_fun-a8e6ff?style=for-the-badge)

**English** | [Русский](README.ru.md)

</div>

---

## 🌸 What is this?

**FemDroid** is a soft little remix of [Tiny Core Linux](http://tinycorelinux.net/) (Core 17.1, kernel 6.18).
Everything that makes the original great is still here: tiny size, boots into RAM, text-mode console.
On top of that comes a gentle pink and baby-blue theme, a few cute extras, and lots of care for your terminal 💕

> Made **purely for fun**, just to see how it turns out. No serious mission, only vibes ✨

## 🎀 What's inside

| | |
|---|---|
| 🎨 **Pastel console palette** | pink, baby blue and plum background instead of the default VT colors |
| 🐱 **Gentle boot** | `Booting FemDroid 17.1 <3` and `Bye bye, see you soon <3` on shutdown |
| 💌 **Boot menu** | a pink kitty in isolinux, `femdroid` as the default entry (the old `mc` still works) |
| 🌷 **Greeting** | a pink `motd` with a cat when you log in |
| 💗 **Prompt** | `root@femdroid:~ <3 #` |
| 🍓 **`femfetch`** | tiny system info, but with a kitty |
| 🧸 **Aliases** | `nya`, `meow`, `uwu`, `hug`, `please` |
| 🪪 **Identity** | hostname `femdroid`, custom `os-release` and `issue` |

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

## 🚀 Running it

Grab `FemDroid.iso` and boot it in a VM:

**QEMU**
```bash
qemu-system-i386 -m 256 -cdrom FemDroid.iso
```

**VirtualBox / VMware:** create a VM (Linux, 32-bit, 256 MB RAM) and attach the ISO as a CD.

You can also write it to a USB stick and boot from it, ideally with `dd` or Ventoy.

> 🌷 At the boot screen press `Enter`, or `F2`, `F3`, `F4` to see boot options (same as in Tiny Core).

## 🛠️ Build it yourself

Everything is written in **pure Python 3**: no `xorriso`, no `cpio`, no root needed.

```bash
cd tools
python3 extract.py /path/to/Core-current.iso   # unpack the original into ./orig
mkdir -p new && python3 build.py               # rebuild core.gz and the boot menu
python3 mkiso.py                               # build FemDroid.iso (El Torito + isolinux)
```

| File | What it does |
|---|---|
| `tools/isoread.py` | reads ISO9660 |
| `tools/cpio_tool.py` | unpacks and repacks the initramfs (cpio newc) |
| `tools/build.py` | all the theming: palette, texts, prompt, `femfetch` |
| `tools/mkiso.py` | writes the bootable ISO and patches isolinux's boot info table |

Want different colors? They live in the `palette` dict in `build.py` 🎨

## 🗺️ Roadmap

- [ ] 🖼️ wallpapers and a graphical theme (needs an X environment)
- [ ] 🧁 more cute utilities
- [ ] 🪶 an even lighter version
- [ ] 🌈 alternative pastel palettes

## 💞 Credits & license

- Huge thanks to the authors of **[Tiny Core Linux](http://tinycorelinux.net/)**, none of this would exist without them 🙏
- FemDroid is not affiliated with the Tiny Core project and is not an official release.
- Tiny Core and the Linux kernel are distributed under the GPL, so FemDroid's changes are open too (see the scripts in `tools/`).

<div align="center">

**Made with love and a little bit of cat ears** 🎀

![footer](https://capsule-render.vercel.app/api?type=waving&color=ffb3d9&height=100&section=footer)

</div>
