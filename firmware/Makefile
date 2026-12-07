CC = arm-none-eabi-gcc
CFLAGS = -mcpu=cortex-m4 -g -O0 -Wall -mthumb -DSTM32F446xx -I lib/cmsis_device_f4/Include -I lib/CMSIS_5/CMSIS/Core/Include
OBJS = main.o startup_stm32f446xx.o system_stm32f4xx.o
VPATH = lib/cmsis_device_f4/Source/Templates/gcc:lib/cmsis_device_f4/Source/Templates

ninepad.elf: $(OBJS)
	$(CC) $(CFLAGS) --specs=nano.specs --specs=nosys.specs $^ -o $@ -T STM32F446RETX_FLASH.ld

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

%.o: %.s
	$(CC) $(CFLAGS) -c $< -o $@

.PHONY: clean
clean:
	rm -f $(OBJS) ninepad.elf
