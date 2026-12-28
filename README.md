# Bookmarks

My links, saved with NomNom Bookmarks. One file per year in `bookmarks/`, one link per line.

Find everything with a tag:

    jq -r 'select(.tags | index("essay")) | "\(.title)  \(.url)"' bookmarks/*.jsonl
