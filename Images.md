I keep my images in the Nikola `GALLERY_FOLDERS` location, which is set to `/pixels`:

```python
GALLERY_FOLDERS = {"pixels": "pixels"}
```

And I like to use *relative* URLs for anchors and images so that I can preview my blog offline (and also so that I'm not referencing things by DNS name, in case I ever change it):

```markdown
![](/pixels/minecraft/zhouwei_rainbow.png)
```

But this doesn't work when using the Nikola / Python HTTP server to preview the blog.  The images 404.

I found a work-around: make a link from the computer's root to the pixels folder.  e.g.

```
sudo ln -s /Users/mjl/hax/net/blog/milosophical.me/pixels /pixels
```

Now, doing `nikola serve` I can view a page and the images will load.

I tried removing /pixels again to confirm the error message -- it still works.  I don't understand.