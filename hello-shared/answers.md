# Questions and answers

Which compiler option produces position-independent code, and why is it used for shared-library objects?
=> -fPIC

Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?
=> Because what matters is the target of the compilation, not the host

Which NEEDED entry in hello records its dependency on your library?
=> 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]

Where is print_message undefined, and where is it defined?
=> undefined in hello, defined in message.o

Which library supplies the C output routine used by message.c
libc.so

How will the runtime dynamic loader find libmessage.so after the two files are copied to another machine?
=> He will find it thanks to the Library runpath entry in the ELF (I chose to set it to ORIGIN because I consider that the lib and the executable have no reason to be separated)
