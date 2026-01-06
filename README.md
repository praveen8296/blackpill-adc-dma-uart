STM32 Blackpill ADC with DMA and UART Communication

Project Overview
This project demonstrates Analog to Digital Conversion using DMA and UART communication on the STM32 Blackpill STM32F411CEU6 microcontroller.
The project is configured using STM32CubeMX IOC file and developed in STM32CubeIDE using HAL driver based architecture.

Objectives
Configure ADC peripheral
Enable DMA for efficient ADC data transfer
Configure UART for serial communication
Understand CubeMX based project workflow
Build and verify an STM32 project without physical hardware

Hardware
STM32 Blackpill development board STM32F411CEU6
Physical hardware was not available during development
Verification was done through correct configuration and successful build

Software Tools
STM32CubeIDE
STM32CubeMX
STM32 HAL Drivers

Features Implemented
ADC1 peripheral configuration
DMA configuration for ADC data transfer
USART2 configuration for UART communication
System clock configuration
CubeMX auto generated and user safe code structure
Successful project build without errors

Project Structure

blackpill_adc_dma_uart
Core
Inc
main.h
stm32f4xx_hal_conf.h
stm32f4xx_it.h
Src
main.c
stm32f4xx_hal_msp.c
stm32f4xx_it.c
system_stm32f4xx.c
syscalls.c
sysmem.c
Drivers
Startup
blackpill_adc_dma_uart.ioc
STM32F411CEUX_FLASH.ld
STM32F411CEUX_RAM.ld

Configuration Verification Without Hardware

ADC Verification
ADC1 enabled and configured in IOC file
ADC channel selected correctly
MX ADC1 Init function generated
hadc1 handle available in application code

DMA Verification
DMA enabled through CubeMX
MX DMA Init function generated
DMA linked with ADC at code level

UART Verification
USART2 enabled in asynchronous mode
Baud rate configured to 115200
TX and RX pins assigned correctly
MX USART2 UART Init function generated
huart2 handle available in application code

Timer Verification
TIM2 configured
MX TIM2 Init function generated

Build Status
Project builds successfully in STM32CubeIDE
No compilation errors
HAL initialization functions generated correctly

Conclusion
This project successfully demonstrates the configuration of ADC DMA and UART peripherals on STM32 Blackpill using STM32CubeIDE.
Even without physical hardware the project is correctly configured generated and verified through successful compilation.
The firmware is ready for hardware testing and further expansion.

Future Improvements
Start ADC with DMA in application code
Transmit ADC values through UART
Test the project on physical STM32 Blackpill hardware
Implement timer triggered ADC conversions

