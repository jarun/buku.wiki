## Piped input

`buku` waits until its input is closed when not started in a tty. For example, the following hangs:

    $ cat | buku
This is the intended behaviour as the primary reason behind supporting piped input is to add bookmarks with a keyboard shortcut. Third-party applications should explicitly close the input stream or use a wrapper script like the following one:

    #!/bin/bash

    echo $1 | buku -a

## Fuzzy search
[fzf](https://github.com/junegunn/fzf) can be used for as you type searching and opening of bookmarks. Multilple bookmarks can be selected with tab (enter to open). Install fzf and place this function in `~/.bashrc`
```sh
fb() {
    # save newline separated string into an array
    mapfile -t website <<< "$(buku -p -f 5 | column -ts$'\t' | fzf --multi)"

    # open each website
    for i in "${website[@]}"; do
        index="$(echo "$i" | awk '{print $1}')"
        buku -p "$index"
        buku -o "$index"
    done
}
```