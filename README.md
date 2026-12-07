# BitDog_C — Modular RP2040 & PIO Driver Suite for BitDogLab

Lightweight C driver libraries for the **BitDogLab (RP2040 / Raspberry Pi Pico)** hardware platform, built with the **Pico SDK**, **CMake**, and **RP2040 PIO assembly**.

> **[Try the Live 5x5 WS2812B Matrix Simulator](https://ellops.github.io/?lab=github#lab)** — Draw pixels interactively in your browser and generate matching `BitDog_C` C code & serpentine GRB buffers.

---

## Included Libraries

| Library | Path | Hardware / Protocol | Description |
| :--- | :--- | :--- | :--- |
| **`pico_matrix`** | `libs/pico-matrix/` | WS2812B 5x5 RGB Matrix (`GPIO 7`, PIO) | PIO state machine driver (`matrix.pio.h`, `matrix.c`, `matrix.h`) with `URGB_U32(r, g, b)` color packing, `put_pixel_at_position(x, y, color)`, and `clean_matrix()` |
| **`pico_ssd1306`** | `libs/pico-ssd1306/` | SSD1306 OLED (I2C) | Monochrome OLED display driver and text/graphics helpers |

---

## Quick Integration (Pico SDK / CMake)

Add the desired library subdirectory to your project's `CMakeLists.txt`:

```cmake
add_subdirectory(libs/pico-matrix)
add_subdirectory(libs/pico-ssd1306)

target_link_libraries(your_target
    pico_stdlib
    pico_matrix
    pico_ssd1306
)
```

### Example: Driving the 5x5 WS2812B Matrix (`pico_matrix`)

```c
#include "matrix.h"

int main(void) {
    init_matrix();
    clean_matrix();

    put_pixel_at_position(2, 2, U32_GREEN);
    put_pixel_at_position(0, 0, U32_RED);

    while (true) {
        tight_loop_contents();
    }
}
```

---

## License

Released under the [MIT License](LICENSE).
