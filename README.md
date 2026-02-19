# STM32F401VE (CMSIS + GCC) in Proteus — UART `printf()` + LED Blink (SysTick)

A small bare-metal **STM32F401VE** demo that runs in **Proteus VSM (Trial)** using **CMSIS register-level code** and the **GNU Arm Embedded Toolchain** (`arm-none-eabi-gcc`).

It demonstrates:
- SysTick 1ms timebase
- Non-blocking delay helper (`DelayMs()`)
- LED blink on **PD1**
- **USART1 TX on PB6 (AF7)** at **115200**
- `printf()` retargeted to UART using **newlib-nano** + `_write()`

---

## Demo Output

Virtual Terminal:

```
Boot OK. USART1 TX=PB6 @115200
LED=1 (ON)
LED=0 (OFF)
LED=1 (ON)
...
```

---

## Hardware / Simulation Wiring (Proteus)

**MCU:** STM32F401VE (Cortex-M4F)

### LED (PD1)
- **PD1** → series resistor (e.g., 470Ω) → LED → GND  
  (If you prefer active-low wiring, flip LED orientation accordingly.)

### UART (TX only)
- **USART1 TX: PB6 (AF7)** → Virtual Terminal **RXD**
- Terminal settings: **115200**, 8N1

---

## Project Structure (typical)

```
stm/
└─ test/
   ├─ test.pdsprj                      # Proteus project/schematic
   └─ firmware/
      └─ STM32F401VE_2/
         ├─ main.c                     # main app (CMSIS)
         ├─ STM32F401XE.ld             # linker script
         ├─ cmsis/
         │  ├─ core/                   # core_cm4.h etc
         │  └─ device/                 # stm32f4xx.h + startup + system_*.c
         └─ Debug/
            └─ Makefile                # build rules (mingw32-make)
```

> Your exact folder names may differ; the key files are `main.c`, `startup_stm32f401xx.s`, `system_stm32f4xx.c`, `STM32F401XE.ld`, and the `Debug/Makefile`.

---

## Toolchain

- **GNU Arm Embedded Toolchain** (`arm-none-eabi-gcc`)
- **mingw32-make** (Windows MinGW)
- **Proteus Trial (VSM)**

---

## Build Instructions (Windows)

1) Install GNU Arm toolchain and ensure these are in your PATH:
- `arm-none-eabi-gcc`
- `arm-none-eabi-objcopy`

2) Open a terminal in the Makefile folder, e.g.
```
.../firmware/STM32F401VE_2/Debug
```

3) Build:
```bash
mingw32-make rebuild
```

Outputs:
- `Debug.elf` (used by Proteus)
- `Debug.hex`

> You may see warnings like `_close is not implemented` when linking with `--specs=nosys.specs`.  
> This is expected for bare-metal projects and does not affect UART `printf()`.

---

## Run in Proteus

1) Open the Proteus project:
- `test.pdsprj`

2) Point the MCU “Program File” to your compiled ELF:
- `.../Debug/Debug.elf`

3) Start simulation ▶  
   You should see UART logs in **Virtual Terminal** and the LED toggling.

---

## Key Implementation Notes

### SysTick timebase (1 ms)
- SysTick configured with:
```c
SysTick_Config(SystemCoreClock / 1000U);
```
- `SysTick_Handler()` increments `g_ms`.

### Non-blocking delay
`DelayMs(&t0, ms)` returns true only when the interval elapses, so the loop stays responsive.

### UART `printf()` retargeting (recommended)
- Implemented via `_write()`:
```c
int _write(int file, char *ptr, int len)
{
    (void)file;
    for (int i = 0; i < len; i++) {
        if (ptr[i] == '\n') UART1_WriteChar('\r');
        UART1_WriteChar(ptr[i]);
    }
    return len;
}
```

- Linker flags used:
    - `--specs=nano.specs` (smaller `printf`)
    - `--specs=nosys.specs` (syscall stubs)

Example Makefile link flags:
```make
LDFLAGS = -mcpu=cortex-m4 -mthumb -nostartfiles --specs=nano.specs --specs=nosys.specs
```

---

## Oscilloscope / Waveform Tips (Proteus)

If the scope trace looks too small/flat:

### LED toggle (~500 ms)
- Time/Div: **100 ms/div** (or 200 ms/div)
- Volts/Div: **1 V/div**
- Trigger: channel A, Auto, level ~1.5–2.0 V

### UART (115200 bps)
- Time/Div: **10 µs/div** (or 20 µs/div)
- Trigger: channel A on falling edge (start bit), level ~1.5 V

Also resize/maximize the scope window (Proteus scope windows are resizable).

---

## Roadmap / Next Steps

- USART RX + IRQ-driven ring buffer
- Command parser via terminal (toggle LED, change blink rate)
- DMA-based UART TX logging
- Additional USART instances (USART2/USART6) validation

---

