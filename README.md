# STM32-Based Urine Test Strip Reader Using Colorimetry

## Project Overview
A low-cost embedded system designed to measure and classify the colours of ten urine test strip reagent pads using an RGBC colour sensor and STM32 microcontroller.

## Hardware Used
- STM32F411 Black Pill
- TCS3472-family RGBC colour sensor
- DIRUI H10 urine test strips
- ST-LINK programmer
- 16×2 I2C LCD (planned integration)
- Manual strip sliding mechanism

## Software Used
- STM32CubeIDE
- STM32 HAL Library
- Embedded C
- Live Expressions

## Methodology
- RGBC data acquisition using I2C
- Ten-sample averaging
- RGB normalization
- White-balance correction
- Reagent-specific colour reference matching
- Euclidean distance-based classification
- Result mapping and storage

## Project Team
- Vivek Rai — Roll No. 44
- Aditya Panchal — Roll No. 37
- Nevil Sakariya — Roll No. 47

## Project Guide
Prof. Sunil Patil

## Institution
K. J. Somaiya Institute of Technology

Department of Electronics and Telecommunication Engineering

Academic Year 2026–2027

## Disclaimer
This project is an educational prototype and is not a clinically validated diagnostic device.
