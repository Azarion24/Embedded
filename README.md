# Embedded Systems Projects

Firmware and real-time signal processing projects for STM32 microcontrollers and the BeagleBone AI, written in C. Each folder is a self-contained project with its own README.

**Featured: [Master thesis: vehicle tracker](Master%20thesis).** A complete IoT system: STM32 firmware detects trips with an accelerometer, reads GPS position and uploads events over GSM. Because the SIM800L modem cannot do HTTPS, the data goes through a PHP proxy on AWS to Firebase. A Kotlin Android app shows live location, trip history and alerts.

## Projects

| Project | Platform | Highlights |
|---|---|---|
| [Master thesis: vehicle tracker](Master%20thesis) | STM32, LIS3DH, GPS, SIM800L, AWS, Firebase, Android | Motion-triggered trip logging, GPS tracking, GSM data upload through an HTTP-to-HTTPS proxy on AWS, companion Android app in Kotlin |
| [FreeRTOS ADC monitor](FreeRTOS) | STM32L4, FreeRTOS | Five tasks communicating through message queues, ADC sampling, AVG/MAX/MIN analysis, threshold alerts, UART command line |
| [DSC Project 1: PWM LED control](DSC/Project%201) | STM32L4, LL drivers | PWM brightness and blink frequency control over UART, non-blocking main loop driven by SysTick |
| [DSC Project 2: clock system control](DSC/Project%202) | STM32L432KC | Runtime switching between MSI, HSI and PLL, MCO output, MSI calibration against the LSE crystal, flash latency handling |
| [DSC Project 3: signal processing chain](DSC/Project%203) | STM32L4, CMSIS-DSP | ADC to DAC pipeline with DMA ping-pong buffering, sine generator, gain and 32-tap FIR low-pass filter |
| [BeagleBone AI: real-time DSP](BeagleBoard) | BeagleBone AI, TI SYS/BIOS | Interrupt-driven audio via McASP, FIR filtering, FFT with windowing, DTMF tone decoding |

## Skills demonstrated

- Bare-metal and RTOS-based firmware (STM32 HAL and LL drivers, FreeRTOS)
- Peripherals: UART, SPI, ADC, DAC, DMA, timers and PWM, clock tree configuration
- Digital signal processing: FIR filters, FFT, windowing, DTMF detection, CMSIS-DSP
- IoT system design: GSM modem (AT commands), GPS NMEA parsing, cloud backend, mobile app

## Tools

STM32CubeIDE, CMSIS-DSP, FreeRTOS, TI SYS/BIOS, Kotlin (Android).
