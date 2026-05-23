#
#	Copyright abandoned, 1983, The Rand Corporation
#

DFS     = -DUNIXV7
LOCALINCL = ../include/
CCF     = -g
LDF     = -g
RANLIB  = ranlib
DEFS    = $(DFS)
INCL    = -I. -I$(LOCALINCL)
CFLAGS  = $(CCF) $(DEFS) $(INCL)
LIB     = libff.a

# open.o can be first because it always HAS to be loaded anyway,
# and it might speed up the linker to get it out of the way.
OFILES = \
	open.o \
	close.o \
	fd.o \
	free.o \
	getc.o \
	grow.o \
	pos.o \
	putc.o \
	read.o \
	seek.o \
	size.o \
	sync.o \
	flush.o \
	sort.o \
	write.o \
	point.o \
	move.o \
	fill.o

CFILES = \
	close.c \
	fd.c \
	flush.c \
	fill.c \
	free.c \
	getc.c \
	grow.c \
	move.c \
	open.c \
	pos.c \
	putc.c \
	read.c \
	seek.c \
	size.c \
	sort.c \
	sync.c \
	write.c \
	point.c \
	move.c \
	fill.c

$(LIB): $(OFILES)
	ar r $(LIB) $(OFILES)
	$(RANLIB) $(LIB)

lint:
	lint -abch $(DEFS) $(INCL) $(CFILES)

lintlib:
	lint -Cff $(DEFS) $(INCL) $(CFILES) -lc

# Be sure the defs in "Ifdefs" agree with $(DEFS)
Calls:  $(CFILES)
	Makecalls $(CFILES)

clean : 
	rm -f $(OFILES) test

clobber:  clean
	rm -f $(LIB) ,* .??* llib*

test: test.c $(LIB)
	$(CC) $(CFLAGS) -o test test.c $(LIB)

$(OFILES) : ff.local.h ff.h $(LOCALINCL)/c_env.h

depend:
	makedepend $(CFLAGS) *.h *.c

# DO NOT DELETE THIS LINE -- make depend depends on it.

