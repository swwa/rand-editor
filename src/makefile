#
#	Copyright abandoned, 1983, The Rand Corporation
#

# Rand Editor with LA package
# The following groups go together
#   CFLAGS=-g and LIBC=-lg for debugging on the VAX
#   DEFS=-DTERMCAP and TERMCAP=-ltermcap
#   DEFS=-DPROFILE and PROFILE=-p
#

DFS     = -DUNIXV7 -DTERMCAP -DSYSIII -DNOSOBUF
CCF     = -g -traditional
LDF     = -g
LD      = gcc
CC      = gcc

LOCALINCL = ../include
LA      = ../la1/
LALIB   = ../la1/libla.a
FF      = ../ff3/
FFLIB   = ../ff3/libff.a
MISC    = ../lib
MISCLIB = ../lib/libtmp.a
DEFS    = $(DFS)
# NEWVERSION creates e.r.c
NEWVERSION = newversion
INCL    = -I. -I$(LA) -I$(FF) -I$(LOCALINCL)
SIG_INCL =signal.h
SGTT_INCL =ioctl.h
CFLAGS  = $(CCF) $(DEFS) $(INCL) $(PROFILE)
LDFLAGS = $(LDF)
RM      = rm -f
LIBS    = $(LALIB) $(FFLIB) -ltermcap

HFILES  = \
	e.cm.h \
	e.e.h \
	e.fn.h \
	e.func.h \
	e.h \
	e.inf.h \
	e.m.h \
	e.ru.h \
	e.se.h \
	e.sg.h \
	e.t.h \
	e.tt.h \
	e.wi.h

OFILES  = \
	e.o \
	e.cm.o \
	e.d.o \
	e.e.o \
	e.f.o \
	e.h.o \
	e.iit.o \
	e.it.o \
	e.la.o \
	e.m.o \
	e.main.o \
	e.mk.o \
	e.nm.o \
	e.p.o \
	e.pa.o \
	e.profile.o \
	e.put.o \
	e.q.o \
	e.ra.o \
	e.re.o \
	e.ru.o \
	e.sb.o \
	e.se.o \
	e.sv.o \
	e.t.o \
	e.tb.o \
	e.tt.o \
	e.u.o \
	e.wi.o \
	e.wk.o \
	e.x.o \
	getshort.o \
	getlong.o  \
	putshort.o \
	putlong.o

CFILES  = \
	e.c \
	e.cm.c \
	e.d.c \
	e.e.c \
	e.f.c \
	e.h.c \
	e.iit.c \
	e.it.c \
	e.la.c \
	e.m.c \
	e.main.c \
	e.mk.c \
	e.nm.c \
	e.p.c \
	e.pa.c \
	e.profile.c \
	e.put.c \
	e.q.c \
	e.r.c \
	e.ra.c \
	e.re.c \
	e.ru.c \
	e.sb.c \
	e.se.c \
	e.sv.c \
	e.t.c \
	e.tb.c \
	e.tt.c \
	e.u.c \
	e.wi.c \
	e.wk.c \
	e.x.c \
	getshort.c \
	getlong.c  \
	putshort.c \
	putlong.c

nle:     $(OFILES)
	/bin/sh $(NEWVERSION)
	$(CC) $(CFLAGS) -c e.r.c
	$(LD) -o nle $(LDFLAGS) $(OFILES) e.r.o $(LIBS)

ofiles: $(OFILES)

newrev:
	/bin/sh $(NEWVERSION)
	$(CC) $(CFLAGS) -c e.r.c

$(LALIB):

$(FFLIB):

$(MISCLIB):

# Be sure the defs in "Ifdefs" agree with $(DEFS)
depend:
	makedepend $(CFLAGS) $(HFILES) $(CFILES)

# Be sure the defs in "Ifdefs" agree with $(DEFS)
Comments: $(CFILES)
	Makedoc $(CFILES)

# Be sure the defs in "Ifdefs" agree with $(DEFS)
Calls:  $(CFILES)
	Makecalls $(CFILES)

lint:
	lint $(DEFS) $(INCL) $(CFILES) \
        $(FF)llib-lff.ln \
        $(LA)llib-lla.ln \
	-lc

pres: pres.o $(MISCLIB)
	$(CC)        \
	pres.o \
	$(MISCLIB)
	-mv pres pres.old
	mv a.out pres

clobber:      clean
	$(RM) nle pres pres.old ,* .??*
clean:
	$(RM) $(OFILES) pres.o

# DEPENDENCIES MUST END AT END OF FILE
# IF YOU PUT STUFF HERE IT WILL GO AWAY
# see make depend above
# DO NOT DELETE THIS LINE -- make depend depends on it.

