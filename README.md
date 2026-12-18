# Hi, I'm Malfwa

**Systems programming and embedded software.** I like code that runs close to
the metal: boot stubs, linker scripts, memory-mapped registers, and the
occasional ray tracer.

42 Paris student, currently looking for an **apprenticeship in embedded
systems** (alternance, 2027).

---

## What I work on

- **Bare metal** — an ESP32 running with no SDK and no Arduino: linker script
  written by hand, boot stub in Xtensa assembly, watchdog and GPIO driven
  straight through their registers.
- **Systems in C** — a ray tracer with textures, bump mapping and multithreaded
  rendering; a shell; a push_swap that sorts 500 numbers in ~4 400 instructions.
- **Services in Go** — a REST API with handlers, services and a repository
  layer, PostgreSQL migrations and tests.
- **Infrastructure** — a self-hosted Debian server: Docker, Home Assistant,
  Zigbee2MQTT, Matter, a Cloudflare tunnel, and nightly rsync backups with
  hard links.

---

## Selected projects

### [ESP-Blink](https://github.com/Malfwa215/ESP-Blink) — bare-metal ESP32
No SDK, no framework. A linker script, a boot stub in assembly, then C that
talks to the watchdog and IO_MUX registers directly. The LED blinks; the
interesting part is everything that had to be right before it could.

`Xtensa assembly` · `linker script` · `C` · `embedded`

### [miniRT](https://github.com/Malfwa215/minirt2) — ray tracer in C
A small ray tracer built on MiniLibX: spheres, planes, cylinders, hard shadows,
coloured lights, specular highlights, bump-mapped textures, adaptive
anti-aliasing and progressive rendering on 8 threads. Every scene file is
validated before a single pixel is drawn.

`C` · `graphics` · `multithreading` · `parsing`

### [LibASM](https://github.com/Malfwa215/LibASM) — x86-64 assembly library
`ft_strlen`, `ft_strcpy`, `ft_strcmp` written in NASM, with the same ABI
contract as libc. Where you learn what a register window really costs.

`NASM` · `x86-64` · `ABI`

### HabitApp — habit tracking in Go *(private)*
REST API in Go: handlers, services, repository, PostgreSQL with versioned
migrations. An exercise in layering more than in features.

`Go` · `PostgreSQL` · `REST`

### 42 common core
[`Libft`](https://github.com/Malfwa215/Libft) · [`ft_printf`](https://github.com/Malfwa215/Printf) · [`get_next_line`](https://github.com/Malfwa215/Get_next_line) · [`push_swap`](https://github.com/Malfwa215/PS) · [`Philosophers`](https://github.com/Malfwa215/Philosophers) (threads and mutexes; processes and
semaphores) · [`Minishell`](https://github.com/Malfwa215/Minishell) (team project).

`C` · `UNIX` · `pthreads` · `signals`

---

## Toolbox

![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)
![ASM](https://img.shields.io/badge/ASM%20x86--64-808080?style=flat&logo=gnubash&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat&logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

Also used: `valgrind` · `AddressSanitizer` · `ThreadSanitizer` · `gdb` ·
`objdump` · `esptool` · `rsync`

---

## Get in touch

Open an issue on any repository, or reach me on GitHub.
