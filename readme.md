# RTOS_00_LED

## Project Overview
This project is an entry-level embedded RTOS example built on the **STM32F103C8T6** microcontroller and the **FreeRTOS** Real-Time Operating System, using the **CMSIS-RTOS v2 API** standard.

Unlike traditional bare-metal single-threaded polling or blocking delay approaches (such as `HAL_Delay`), this project manages system timing through **multitasking scheduling** and **non-blocking delay** (`osDelay`), demonstrating how to efficiently utilize CPU resources to control hardware peripherals (LED) in a real-time operating system environment.

## RTOS Core Features & Architecture Design

### 1. Task Scheduling & Non-blocking Delay
- **Task Definition**: Creates an independent RTOS task thread `defaultTask` (Priority: `osPriorityNormal`, Stack Size: 512 bytes).
- **Non-blocking Control**: Uses `osDelay(1000)` instead of traditional blocking delay in the task main loop. When calling `osDelay`, the FreeRTOS scheduler automatically suspends the task (putting it into the Blocked state) and releases CPU execution time to other lower-priority tasks or the Idle task, significantly improving overall system concurrency and responsiveness.

### 2. CMSIS-RTOS v2 API Wrapper
- The project wraps the underlying FreeRTOS kernel using the standardized **CMSIS-RTOS v2 API** (such as `osKernelInitialize`, `osKernelStart`, and `osThreadNew`).
- **Benefits**: Reduces direct dependency on vendor-specific RTOS APIs, making application code standardized and highly portable across different RTOS kernels and hardware platforms.

### 3. Dual Clock Base Separation
- **FreeRTOS System Tick**: Utilizes the ARM Cortex-M core **SysTick** timer exclusively for RTOS task scheduling and time-slicing.
- **STM32 HAL Timebase**: To prevent clock base conflicts with the FreeRTOS SysTick timer, the HAL library timebase (`HAL_IncTick`) is redirected to hardware timer **TIM4**.
- **Advantages**: Eliminates priority preemptive confusion and deadlock risks caused by sharing SysTick between HAL and RTOS, ensuring robust and reliable system operation.


## Hardware & Software Requirements

### Hardware Environment
- **MCU**: STM32F103C8T6 (ARM Cortex-M3, max frequency 72MHz)
- **Peripheral**: On-board LED connected to designated GPIO pin (e.g., PC13)
- **Debugger/Programmer**: ST-Link / J-Link / DAP-Link

### Software Environment & Toolchain
- **OS / Kernel**: FreeRTOS Kernel + CMSIS-RTOS v2 Abstraction Layer
- **HAL Layer**: STM32CubeMX + STM32F1xx HAL Library
- **Build System**: CMake (3.22+) & Arm GNU Toolchain (`arm-none-eabi-gcc`)
- **IDE / Plugins**: VS Code / CLion + Cortex-Debug


## Directory Structure

```text
.
├── Core/                       # Application core source code
│   ├── Inc/                    # Header files (FreeRTOSConfig.h, main.h, gpio.h, etc.)
│   └── Src/                    # Source files (main.c, freertos.c, gpio.c, etc.)
├── Middlewares/                # Third-party middlewares
│   └── Third_Party/FreeRTOS/   # FreeRTOS kernel and CMSIS-RTOS v2 wrapper
├── Drivers/                    # Hardware driver libraries
│   ├── CMSIS/                  # ARM CMSIS core files
│   └── STM32F1xx_HAL_Driver/   # STM32F1 series HAL drivers
├── cmake/                      # CMake toolchain definitions and helper scripts
├── CMakeLists.txt              # Main CMake build file
├── config.ioc                  # STM32CubeMX project configuration file
└── readme.md                   # Project documentation
```


## Building and Flashing

### 1. Build with CMake & GCC

```bash
# Configure project build directory
cmake -B build -G "Ninja" -DCMAKE_TOOLCHAIN_FILE=cmake/gcc-arm-none-eabi.cmake

# Compile project
cmake --build build
```

### 2. Flashing & Debugging

You can use OpenOCD or ST-Flash tools to flash the compiled firmware:

```bash
# Example flashing command with OpenOCD
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg -c "program build/HAL_0_BlinkingLED.elf verify reset exit"
```


## Advanced RTOS Expansion Suggestions

Based on this FreeRTOS foundation, you can easily extend real-time features and synchronization mechanisms:
1. **Multitasking Concurrency**: Add key scanning tasks or UART communication tasks to observe task preemption and time-slicing scheduling.
2. **Inter-Task Communication**: Use **Queues** or **Message Queues** to pass sensor data or key events between different tasks.
3. **Resource Synchronization & Mutual Exclusion**: Utilize **Semaphores** or **Mutexes** to manage shared resources (e.g., UART print output / bus communication).
4. **Software Timers**: Create **FreeRTOS Software Timers** for periodic non-blocking callback execution.



## License & Contribution
- **License**: MIT License


