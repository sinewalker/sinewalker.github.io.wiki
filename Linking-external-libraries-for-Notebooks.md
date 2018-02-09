Experiments with using Jupyter Notebooks for writing posts about Minecraft show that, in order to `import` the `mcpi` code, it must be on the Python search path when Jupyter starts.

This can be accomplished in two ways:

 1. set an environment variable `PYTHONPATH` before running `jupyter notebook`
 1. make a symlink to the library from the post's containing directory

I have opted for the 2nd method, because I'll forget about setting the variable, or where the library is.

To this end, I have added `mcpi` to the `.gitignore` for the blog project, and then make a link in the 2018 posts:

`ln -s ~/fun/minecraft/mcpipy/mcpi posts/2018/mcpi`

There's one problem though:  Nikola will crash when it's scanning new posts:

```
[src:!][mjl@milo:~/hax/net/blog/milosophical.me]
[07:54](nikola)$ nikola build
Scanning posts..[2018-02-09T21:59:26Z] ERROR: Nikola: Missing date in file posts/2018/mcpi/minecraft-pi-edition-LICENSE.txt
[2018-02-09T21:59:26Z] ERROR: scan_posts: Error reading post posts/2018/mcpi/minecraft-pi-edition-LICENSE.txt
[2018-02-09T21:59:26Z] ERROR: Nikola: Error reading timeline
[2018-02-09T21:59:26Z] ERROR: Nikola: Error loading tasks. An unhandled exception occurred.
[2018-02-09T21:59:26Z] ERROR: Nikola: ValueError: Missing date in file posts/2018/mcpi/minecraft-pi-edition-LICENSE.txt
[2018-02-09T21:59:26Z] NOTICE: Nikola: To see more details, run Nikola in debug mode (set environment variable NIKOLA_DEBUG=1)
```

It's finding any files that end in `.txt` or `.md` and trying to use them as part of the scanning process.

A work-around is to go into the external library and remove or rename the files so that Nikola will ignore them.