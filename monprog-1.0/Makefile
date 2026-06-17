CC = gcc
CFLAGS = -Wall -Iinclude
TARGET = monprog
SRCS = arc/main.c arc/utils.c
all: $(TARGET)

$(TARGET):$(SRCS)
		  $(CC) $(CFLAGS) -o $@ $^
install: 
		  cp $(TARGET) /usr/local/bin/
clean: 
          rm -f $(TARGET) *.o
dist: 
		  tar -czf monprog-1.0.tar.gz .		  		  		  


