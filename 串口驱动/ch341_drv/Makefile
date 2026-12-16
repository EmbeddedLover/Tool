obj-m    := ch341.o tty_ioctl.o

KDIR    := /lib/modules/$(shell uname -r)/build
PWD    := $(shell pwd)

default:
	$(MAKE) -C $(KDIR) SUBDIRS=$(PWD) modules

uninstall:
	rmmod ch341
	rmmod tty_ioctl

clean:
	rm -rf *.o
	rm -rf *.ko
