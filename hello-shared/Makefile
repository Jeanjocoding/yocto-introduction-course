CC = gcc
AARCH64_CC = aarch64-linux-$(CC)
CFLAGS = -Wall -Wextra -Werror -MMD -MP 
LDFLAGS = -L. -Wl,-rpath,'$$ORIGIN' 
LDLIBS = -lmessage
LIB_TARGET = libmessage.so
LIB_HEADER = message.h
NAME = hello

$(NAME): main.o $(LIB_TARGET) 
	$(CROSS_COMPILE)$(CC) $(LDFLAGS) -I. $< $(LDLIBS) -o $@

main.o: main.c message.h
	$(CROSS_COMPILE)$(CC) -c $< -o $@


$(LIB_TARGET): message.o
	$(CROSS_COMPILE)$(CC) -shared $< -o $@

message.o: message.c message.h
	$(CROSS_COMPILE)$(CC) -c -fPIC $< -o $@

clean:
	rm -rf $(NAME) $(LIB_TARGET)  $(wildcard *.o)

cross_compile:
	make CROSS_COMPILE=$(AARCH64_CC)
