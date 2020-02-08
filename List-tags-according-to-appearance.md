Here a one-liner to list all the tagnames according to appearance.

`buku --np -t | awk 'gsub( /\(|\)$/, "" ) { $1 = $NF; $NF = ""; print }'`

Or the same but sorted on appearance:

`buku --np -t | awk 'gsub( /\(|\)$/, "" ) { $1 = $NF; $NF = ""; print }' | sort -nr `



Output will be something like:

  232 programming

  188 linux

  171 os

  111 software

  ...