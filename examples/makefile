#future version should use autoconf
CC=gcc
CFLAGS=-Wall -g -I/usr/include/X11
LDFLAGS=-L.
LOADLIBES= -lX11 -lXt -lXaw 
FILES=viewport toggle strip scrollbar repeater pane menu list xawhisto simple

all: $(FILES)

clean:
	$(RM) *.o $(FILES)
