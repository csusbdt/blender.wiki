There is a concern I read about in
[Data System > Relative Paths](https://docs.blender.org/manual/en/dev/data_system/files/relative_paths.html)
that may force us to use Blend-files:

> You cannot enter relative paths into a new untitled blend-file; save it before linking to external files.

My concern is that if we use relative paths in our code to refer to linked resources (images, models, etc.),
then we need to save the Blender's state as a Blend-file.
I'm guessing that this sets a current location internally.
It's possible to set this current location using Python;
_I need to do more research on this_.

One result is that when you relocate the Blend-file, you need to use the _Save As_ function to store the file
in the new location.  When you do this, select _Remap Relative_ to relocate a blend-file relative to its linked resources.

