# FreeRTOS Demo for STM32L432KC

## Steps to Configure

1. Download FreeRTOS from the [FreeRTOS website](https://www.freertos.org/index.html).
2. Modify and prune codebase to leave only portions relevant to your specific compiler and architecture in `portable`.
3. Set up a new project in SEGGER Embedded Studio
4. Move files in and configure preprocessor include paths
5. Modify `FreeRTOSConfig.h` with desired options and to include the device-specific header (e.g., CMSIS `stm32l432xx.h`).
6. Build exactly one example from `src/0*.c` at a time (each one defines `main`), together with the kernel sources in `src/`. Link exactly one heap file: these examples use `heap_4.c`, so exclude `heap_1.c`, `heap_2.c`, `heap_3.c` and `heap_5.c` from the build (each defines `pvPortMalloc`, so linking more than one fails). The other heaps are kept for comparison; see [FreeRTOS memory management](https://www.freertos.org/a00111.html).
7. Run examples.

## Pin Mapping (E155 Development Board)

| Pin  | Use |
|------|-----|
| PB3  | LED (Nucleo LD3 and board LED D5) |
| PA2  | USART2 TX to the ST-LINK virtual COM port (9600 baud) |
| PA15 | USART2 RX |
| PA4  | Push button SW2 (active low, internal pull-up), used by example 04 |

## Setup Loom

<div>
  <a href="https://www.loom.com/share/1d36fd2235a8419096f5672c5d008b35">
    <p>FreeRTOS on STM32L432KC in SEGGER Embedded Studio - Watch Video</p>
  </a>
  <a href="https://www.loom.com/share/1d36fd2235a8419096f5672c5d008b35">
    <img style="max-width:300px;" src="https://cdn.loom.com/sessions/thumbnails/1d36fd2235a8419096f5672c5d008b35-1701316660368-with-play.gif">
  </a>
</div>

## Resources

- [FreeRTOS Homepage](https://www.freertos.org/index.html)
- [Helpful wiki page](https://wiki.segger.com/How_to_create_a_simple_FreeRTOS_project_with_Embedded_Studio) from SEGGER's documentation with step-by-step instructions for configuring FreeRTOS in SEGGER Embedded Studio.
- Video [here](https://www.loom.com/share/1d36fd2235a8419096f5672c5d008b35) for a tutorial on how to set FreeRTOS up in SEGGER Embedded Studio.