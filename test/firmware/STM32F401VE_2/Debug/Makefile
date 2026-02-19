###############################################################################
# Makefile for project 
###############################################################################

## General options
PROJECT = 
MCU = STM32F401VE
COMPILER = "GCC for ARM"
TARGET = Debug
SHELL = C:\Windows\system32\cmd.exe

## Tools general options
ASMFLAGS=-x assembler-with-cpp -gdwarf-2 -mcpu=cortex-m4 -mfloat-abi=hard -mfpu=fpv4-sp-d16 -mthumb
CCFLAGS=-gdwarf-2 -fomit-frame-pointer -Wall -fverbose-asm -MD -MP -fsigned-char -O0 -mcpu=cortex-m4 -mfloat-abi=hard -mfpu=fpv4-sp-d16 -mthumb -I../cmsis/core -I../cmsis/device -DSTM32F401xx
LDFLAGS=-mcpu=cortex-m4 -mthumb -nostartfiles --specs=nano.specs --specs=nosys.specs

## Processing Tools
CC=arm-none-eabi-gcc.exe
LD=arm-none-eabi-gcc.exe
ASM=arm-none-eabi-gcc.exe
BIN2HEX=arm-none-eabi-objcopy.exe
#  C:/Users/afaid/AppData/Local/Temp/VSM Studio/82efdfad08c446b7b2f55396cf93f926/STM32F401VE_2/Debug/Debug.elf: TOOL=LD
#     C:/Users/afaid/AppData/Local/Temp/VSM Studio/82efdfad08c446b7b2f55396cf93f926/STM32F401VE_2/Debug/main.o: TOOL=CC
#        C:/Users/afaid/AppData/Local/Temp/VSM Studio/82efdfad08c446b7b2f55396cf93f926/STM32F401VE_2/main.c
#     C:/Users/afaid/AppData/Local/Temp/VSM Studio/82efdfad08c446b7b2f55396cf93f926/STM32F401VE_2/Debug/STARTU~1.o: TOOL=ASM
#        C:/Users/afaid/AppData/Local/Temp/VSM Studio/82efdfad08c446b7b2f55396cf93f926/STM32F401VE_2/cmsis/device/startup_stm32f401xx.s
#     C:/Users/afaid/AppData/Local/Temp/VSM Studio/82efdfad08c446b7b2f55396cf93f926/STM32F401VE_2/Debug/SYSTEM~1.o: TOOL=CC
#        C:/Users/afaid/AppData/Local/Temp/VSM Studio/82efdfad08c446b7b2f55396cf93f926/STM32F401VE_2/cmsis/device/system_stm32f4xx.c
#     C:/Users/afaid/AppData/Local/Temp/VSM Studio/82efdfad08c446b7b2f55396cf93f926/STM32F401VE_2/STM32F401XE.ld

# Build tree:
all:	Debug

Debug:	Debug.elf Debug.hex

Debug.hex: Debug.elf
	$(BIN2HEX) -O ihex Debug.elf Debug.hex

Debug.elf:	main.o STARTU~1.o SYSTEM~1.o ../STM32F401XE.ld 
	$(LD) $(LDFLAGS) -Wl,-Map,Debug.map,--cref,--no-warn-mismatch,--gc-sections \
	-o "Debug.elf" "main.o" "STARTU~1.o" "SYSTEM~1.o" -T "../STM32F401XE.ld" \
	-lc -lm -lgcc

main.o:	../main.c 
	$(CC) -c $(CCFLAGS)   "../main.c" -o "main.o" 

STARTU~1.o:	../cmsis/device/startup_stm32f401xx.s 
	$(ASM) $(ASMFLAGS) -c  -o "STARTU~1.o" "../cmsis/device/startup_stm32f401xx.s"

SYSTEM~1.o:	../cmsis/device/system_stm32f4xx.c 
	$(CC) -c $(CCFLAGS)   "../cmsis/device/system_stm32f4xx.c" -o "SYSTEM~1.o" 

# tidy - delete all temporary files which are not involved in the target generation
tidy:
	@if exist STARTU~1.hex del /Q STARTU~1.hex
	@if exist STARTU~1.err del /Q STARTU~1.err
	@if exist STARTU~1.lst del /Q STARTU~1.lst

# cleanup - delete all generated files
clean: tidy
	@if exist Debug.elf del /Q Debug.elf
	@if exist main.o del /Q main.o
	@if exist STARTU~1.o del /Q STARTU~1.o
	@if exist SYSTEM~1.o del /Q SYSTEM~1.o
	@if exist Debug.map del /Q Debug.map
	@if exist Debug.hex del /Q Debug.hex

.PHONY: all clean tidy rebuild

rebuild:
	$(MAKE) clean
	$(MAKE) all


# Auto dependency include (ignore missing .d files)
-include main.d SYSTEM~1.d
