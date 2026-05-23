#
#	Copyright abandoned, 1983, The Rand Corporation
#

#
#       MAKEFILE FOR RAND "LA" LINE-ACCESS I/O PACKAGE
#
#       Original Design by David Yost
#       Coded by David Yost and Rick Kiessig
#
#DFS     = -DUNIXV7 -DLA_DEBUG
DFS     = -DUNIXV7
LOCALINCL = ../include/
CC      = gcc
CCF     = -g -O -Wall
LDF     = -g
RANLIB  = ranlib
FFL     = ff3
DEFS    = $(DFS)
LIB     = libla.a
LIBTMP  = ../lib/libtmp.a
#
FF      = ../$(FFL)/
FFLIB   = $(FF)libff.a
INCL    = -I. -I$(FF) -I$(LOCALINCL)
CFLAGS  = $(CCF) $(DEFS) $(INCL)
LINT    = lint
LIBC    =

# laopen.o can be first because it always HAS to be loaded anyway,
# and it might speed up the linker to get it out of the way.
OFILES =\
	laopen.o \
	laalign.o \
	lablank.o \
	labsize.o \
	ladeb.o \
	laerr.o \
	lafrpl.o \
	lalcnt.o \
	lalcopy.o \
	lalflush.o \
	lalget.o \
	lalpnt.o \
	laadv.o \
	lalrpl.o \
	laldel.o \
	lalcol.o \
	lalins.o \
	labreak.o \
	laclose.o \
	lalink.o \
	lalrsize.o \
	lalseek.o \
	lalwsize.o \
	lacfile.o \
	laint.o \
	laother.o \
	laabort.o

CFILES =\
	laabort.c \
	laadv.c \
	laalign.c \
	lablank.c \
	labreak.c \
	labsize.c \
	lacfile.c \
	laclose.c \
	ladeb.c \
	laerr.c \
	lafrpl.c \
	laint.c \
	lalcnt.c \
	lalcol.c \
	lalcopy.c \
	laldel.c \
	lalflush.c \
	lalget.c \
	lalink.c \
	lalins.c \
	lalpnt.c \
	lalrpl.c \
	lalrsize.c \
	lalseek.c \
	lalwsize.c \
	laopen.c \
	laother.c


$(LIB): $(OFILES)
	ar r $(LIB) $(OFILES)
	$(RANLIB) $(LIB)

lint:
	$(LINT) -abch $(DEFS) $(INCL) $(CFILES) $(FF)llib-lff.ln

lintlib:
	$(LINT) -Cla $(DEFS) $(INCL) $(CFILES) $(FF)llib-lff.ln

Calls:  $(CFILES)
	Makecalls $(CFILES)

test:   test.o $(LIB) $(LIBTMP)
	$(CC) $(LDF) $(O)test.o $(LIB) $(LIBTMP) $(FFLIB) $(LIBC)
	-mv test ,test
	mv a.out test

$(FFLIB): $(.PRECIOUS)
	cd $(FF); make

clean:
	rm -f $(OFILES) test test1 *.o

clobber: clean
	rm -f $(LIB) ,* .??* llib*

$(OFILES) : la.local.h la.h $(LOCALINCL)/c_env.h $(FF)ff.h

test1:	test1.o $(LIB)
	$(CC) $(LDF) test1.o $(LIB) $(LIBTMP) $(FFLIB) -o test1

depend:
	makedepend $(CFLAGS) *.h *.c
# DO NOT DELETE THIS LINE -- make depend depends on it.

