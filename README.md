# STM32F429 Sawtooth Generator

Firmware for the **STM32F429I-DISC1** development board that produces a repeating sawtooth waveform on the board's DAC output. The project is configured with STM32CubeMX and includes a Keil MDK-ARM project.

> **Implementation status:** the firmware currently plays a fixed, precomputed waveform. It does not sample a sinusoidal input, estimate phase or frequency, perform amplitude normalization, or implement the PLL/CGDPE algorithms discussed in the project presentation. Those are research goals and presentation material, not behavior implemented by this firmware.

## What the firmware does

At startup, `main.c` fills a 1,000-sample buffer with a rising ramp, applies a 250-sample phase offset, and starts DAC channel 1 using circular DMA. TIM2 triggers the DAC at a fixed sample rate. The DMA repeats the buffer continuously, so the analog output is a periodic sawtooth.

With the project's configured clocks and timer settings:

| Setting | Configured value |
| --- | ---: |
| External clock (HSE) | 8 MHz |
| System clock | 168 MHz |
| APB1 timer clock | 84 MHz |
| TIM2 prescaler | 83 |
| TIM2 period (auto-reload) | 19 |
| DAC sample rate | 50 ksample/s |
| Samples per waveform period | 1,000 |
| Sawtooth repetition frequency | 50 Hz |
| DAC peak target | Approximately 1.0 V |

The resulting frequency is `50,000 samples/s ÷ 1,000 samples = 50 Hz`. The DAC code uses a 3.3 V reference assumption and scales the 12-bit DAC codes to a 1.0 V peak. Actual measured voltage and frequency depend on the board, clock accuracy, and measurement setup.

The phase offset means the first output sample is not zero. The waveform then ramps upward and wraps back to its starting level at the end of each buffer cycle.

## Hardware and output

- **Board:** STM32F429I-DISC1
- **Microcontroller:** STM32F429ZIT6
- **Output:** DAC channel 1, `PA4` (`DAC_OUT1`)
- **Expected measurement:** a repeating ramp waveform, approximately 0 V to 1 V at approximately 50 Hz
- **Recommended check:** connect an oscilloscope probe to `PA4` and ground, and inspect the waveform. Use appropriate common-ground and voltage limits for your measurement equipment.

The ADC is configured for channel 0 on `PA0`, but the application does not start ADC conversions or use its samples. UART1 is initialized but no telemetry is transmitted.

## Build

### Keil MDK-ARM

1. Install Keil MDK-ARM/µVision and the STM32F4 device support pack required by the project.
2. Open [`MDK-ARM/sawtooth.uvprojx`](MDK-ARM/sawtooth.uvprojx).
3. Select the `sawtooth` target and build the project.
4. The project is configured to create `sawtooth.hex` under `MDK-ARM/sawtooth/`.

The repository also includes the STM32CubeMX configuration at [`sawtooth.ioc`](sawtooth.ioc). If you regenerate code from CubeMX, review the generated changes and preserve application code in the designated `USER CODE` sections.

## Flash the board

1. Build the project in Keil and confirm the build succeeds.
2. Connect the board to the computer through its ST-LINK USB connection and power it.
3. Open STM32CubeProgrammer, connect to the target using ST-LINK, and select the generated `MDK-ARM/sawtooth/sawtooth.hex` file.
4. Program the device, then run/reset it.
5. Measure the analog waveform at `PA4` with an oscilloscope.

The `.hex` file is a build output and is ignored by Git; build it from the project before flashing rather than relying on any pre-existing local output.

## Project layout

| Path | Purpose |
| --- | --- |
| [`Core/Src/main.c`](Core/Src/main.c) | Application startup, waveform generation, DAC DMA start, clock and peripheral configuration |
| [`Core/Inc/main.h`](Core/Inc/main.h) | Shared HAL include and board pin definitions |
| [`Core/Src/stm32f4xx_hal_msp.c`](Core/Src/stm32f4xx_hal_msp.c) | Low-level peripheral, GPIO, and DMA setup |
| [`Core/Src/stm32f4xx_it.c`](Core/Src/stm32f4xx_it.c) | Interrupt handlers |
| [`sawtooth.ioc`](sawtooth.ioc) | STM32CubeMX board and peripheral configuration |
| [`MDK-ARM/sawtooth.uvprojx`](MDK-ARM/sawtooth.uvprojx) | Keil MDK-ARM project |
| [`docs/BTP_Project_Presentation.pptx`](docs/BTP_Project_Presentation.pptx) | Project presentation supplied with this repository |
| `Drivers/`, `Middlewares/` | STM32 HAL, CMSIS, and middleware source files |

## Project and research context

The presentation describes the broader project goal: estimate phase and frequency from a noisy sinusoidal input, then generate a normalized sawtooth synchronized to that input. It discusses a Hilbert-transform PLL as a reference and presents a Complex Gradient Descent Phase Estimator (CGDPE) as a proposed approach.

The presentation also notes an important research distinction: if an estimator uses a phase detector, PI controller, and numerically controlled oscillator in a closed feedback loop, it retains the core structure of a PLL. Amplitude normalization can reduce sensitivity to input-amplitude variation, but by itself does not establish a new PLL-free synchronization method. Claims about a new estimator should be supported by a clearly specified algorithm and measured comparison.

To meet the broader project objective, the firmware would still need an end-to-end input-sampling and estimation path, phase/frequency tracking, and tests comparing synchronization accuracy, frequency stability, transient response, computational cost, and amplitude/noise robustness. The current waveform generator is a useful DAC/timer starting point, not evidence that these estimator objectives have been completed.

## Tuning the generated waveform

The waveform parameters are defined near the top of [`Core/Src/main.c`](Core/Src/main.c):

- `SAW_SAMPLES` controls the number of samples in one repeating ramp.
- `SAW_PHASE_OFFSET` controls the starting phase within that buffer.
- `SAW_PEAK_MV` controls the target peak voltage used to calculate the DAC code.
- TIM2's prescaler and period control the DAC sample-trigger rate.

For a fixed buffer length, the output frequency is the TIM2 update/sample rate divided by `SAW_SAMPLES`. Rebuild and reflash after changing these values. The `SAW_PEAK_MV` calculation assumes a 3.3 V DAC reference and must be adjusted if the hardware reference or desired output range changes.
