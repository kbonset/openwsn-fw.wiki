# Branches
* samr21-uart-workaround -- Provides fragmented openserial messages with SW to work around 'busy receiving' error. Requires a compatible SW branch.
* samr21-studio-fix -- Atmel Studio project files for 03oos_openwsn project.
* nethead-hello -- Sends a small CoAP message as a kind of 'Hello World' use of CoAP in firmware. The message content isn't relevant, and is derived from a separate project.

## Test Branches
* test-uart-workaround-on-studio-fix -- Contains both _samr21-uart-workaround_ and _samrr21-studio-fix_ branches. Also adds a MORESERIALRX slot.
* test-uart-workaround-jrubis -- Extends _test-uart-workaround-on-studio-fix_ for sub-GHz board.
