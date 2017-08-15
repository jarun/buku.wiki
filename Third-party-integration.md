`buku` waits until its input is closed when not started in a tty. For example, the following hangs:

        $ cat | buku
   This is the intended behaviour as the primary reason behind supporting piped input is to add bookmarks with a keyboard shortcut. Third-party applications should explicitly close the input stream or use a wrapper script like the following one:

        #!/bin/bash

        echo $1 | buku -a
