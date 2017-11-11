CC = arm-linux-gnueabi-gcc
LD = arm-linux-gnueabi-ld
OBJCOPY = arm-linux-gnueabi-objcopy
prefix=/lib/firmware/av7110
install_program=install

bootcode.bin: Boot.S
	$(CC) -mbig-endian -c Boot.S
	$(LD) -Ttext 0x2c000000 -EB -o Boot Boot.o
	$(OBJCOPY) -Obinary Boot bootcode.bin

install: bootcode.bin
	$(install_program) -D bootcode.bin $(prefix)/bootcode.bin

clean:
	rm -f Boot.o Boot bootcode.bin
