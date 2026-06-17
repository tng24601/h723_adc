# h723_adc

An example for simple ADC on H723.

- PF11 pin is used
- PG7 LED
- Use internal oscillator. No external crystal required
- Using arm-none-eabi-gcc toolchain
- Makefile to build to download and run in RAM. Modify LD_SCRIPTS and ASM_SOURCES in Makefile to change to use flash as build target. Alternatively, load .ioc to CubeMX and regenerate the code.
