#CC      = gcc -traditional
CFLAGS  = $(CCF) $(DEFS) $(INCL)
LIB     = /usr/local/etc
BIN     = /usr/local/bin
OWNER   = bin
EXECS   = fill just center run
SHELLSC = rb

all:    $(EXECS)

install:
	cp $(EXECS) $(LIB)
	cp $(SHELLSC) $(BIN)
	cd $(LIB); chmod 755 $(EXECS); chown $(OWNER) $(EXECS)
clean:
	rm -f $(EXECS)
clobber: clean
	rm -f .es* *%

just:   fill
	ln fill just

depend:
	makedepend $(CFLAGS) *.c
# DO NOT DELETE THIS LINE -- make depend depends on it.

