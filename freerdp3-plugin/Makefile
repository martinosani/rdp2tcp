# Build the rdp2tcp channel plugin for FreeRDP3 on Linux.
# Requires: freerdp3-dev (apt install freerdp3-dev)

CC       ?= gcc
CFLAGS   := -shared -fPIC
INCLUDES := -I/usr/include/freerdp3 -I/usr/include/winpr3
LIBS     := -lfreerdp3 -lwinpr3
LDFLAGS  := -Wl,-soname,librdp2tcp-client.so

# FreeRDP3 plugin directory (Ubuntu amd64 default)
PLUGINDIR := /usr/lib/x86_64-linux-gnu/freerdp3

TARGET   := librdp2tcp-client.so
SRC      := rdp2tcp_main.c

.PHONY: all install clean check

all: $(TARGET)

$(TARGET): $(SRC)
	$(CC) $(CFLAGS) -o $@ $< $(INCLUDES) $(LIBS) $(LDFLAGS)

install: $(TARGET)
	install -d $(DESTDIR)$(PLUGINDIR)
	install -m 644 $(TARGET) $(DESTDIR)$(PLUGINDIR)/

clean:
	rm -f $(TARGET)

# Verify exported symbols
check: $(TARGET)
	@nm -D $(TARGET) | grep -q 'T VirtualChannelEntryEx' \
		&& nm -D $(TARGET) | grep -q 'T VirtualChannelEntry$$' \
		&& nm -D $(TARGET) | grep -q 'T rdp2tcp_VirtualChannelEntryEx' \
		&& echo "OK: all 3 entry points exported" \
		|| (echo "FAIL: missing entry point symbols"; exit 1)
