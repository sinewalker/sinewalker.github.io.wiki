
* Making a new blog

I've been considering writing a new blog from scratch.

** Why

The advantages of static HTML for blogging (over a system like
Wordpress or Blogger) have been discussed by a few bloggers.  The key
motivators for me are:

 - less friction between ideas and posting -- no slow online editor, or
   wrestling with the publishing system's presentation quirks, can be
   written and previewed offline
 - can be hosted on any web server -- no need for database back-ends or
   server-side scripting systems, I can move it around and change host
   providers at a whim
 - can be kept in a revisioning system -- easy to back up or review
   changes 
 - it's simpler -- easier to control the appearance and layout

** How

I like to keep my project and research notes as Emacs Org-mode files,
and/or IPython notebooks.  Currently I hand-convert some of these for
posting at my wordpress site, but it's very laborious.  I am looking
into Org-mode's ability to publish files to HTML directly, but it
needs to handle templates for common page elements.

*** Hyde
So, for a template solution, I'm could try [[http://hyde.org][Hyde]], [[http://jekyllrb.com/][Jekyll]]'s [[http://hyde.github.io/][evil twin]].
There have been a few recommendations out there for [[http://orgmode.org/worg/org-blog-wiki.html][blogging from org]]
and a very good guide by Steve Losh which details [[http://stevelosh.com/blog/2010/01/moving-from-django-to-hyde][moving from Django
to Hyde]] using Textmate and Markdown.  There is also a guide to [[http://www.kendix.org/blog/moving_from_textpattern_to_hyde][using
Hyde and org together]].

A couple of org-to-hyde publishing tools to look at:

 - https://github.com/dustinlacewell/ghorg
 - https://github.com/punchagan/org-hyde
 - http://punchagan.muse-amuse.in/blog/2010/10/wp-to-org-mode-hyde-disqus.html
 - http://orgmode.org/worg/org-tutorials/org-publish-html-tutorial.html
 - http://orgmode.org/manual/Publishing.html


A good overview of Hyde itself (new version) is here:
 http://merlin.rebrovic.net/hyde-starter-kit/index.html

*** Pelican

It's been a while since I wrote these notes.  I've been stalled by
two things:

1) Job redundancy, new employment and move to Tasmania
2) Hyde/Orgmode setup is more difficult than anticipated.

So I haven't got anywhere.  Hyde may yet be an option, but I've since
found out about [[http://ipython.org/notebook.html][IPython Notebooks]] which rock., and a couple of people
using it for blogging by integrating it with [[http://http://docs.getpelican.com][Pelican]].

**** Pelican references:

 - [[http://sindhus.bitbucket.org/pelican-101.html][The real quickstart guide to pelican]] (very down-to-earth)
 - [[http://docs.getpelican.com/en/latest/getting_started.html][Pelican getting started guide]] (vanilla Pelican, no weirds)
 - [[http://ianbarton.net/posts/2013/Apr/06/blogging-with-emacs-org-mode-and-pelican/][Blogging with Emacs Org Mode and Pelican]]  (I can use just Org mode too)
 - [[http://datafight.com/getting-this-blog-working.html][Getting this Blog Working with IPython Notebook]] (newer - Pelican
   and Liquid Tags for the IPython integration?)

**** IPython Notebook:
 - http://ipython.org/notebook.html
 - [[http://www.youtube.com/watch?v=t_TzRaK9kpU][The IPython Notebook Revolution (YouTube)]]
 - [[http://blog.fperez.org/2012/09/blogging-with-ipython-notebook.html][Blogging with the IPython notebook - Ferando Perez]] (older - Blogger)

From above, it appears I can begin with just Org-Mode for writing
posts, and add IPython Notebooks when I feel ready for them. I can
have the best of both worlds

*** Nikola

In the course of learning about IPython, I also saw mention of a third
framework called [[http://getnikola.com/][Nikola]]. [[http://www.damian.oquanta.info/index.html][Damien Avila]] blogs exclusively using IPython
Notebooks published with Nikola. He created [[http://www.damian.oquanta.info/posts/a-new-nikolas-theme-for-my-site-zen.html][a nice Zen theme]] and also
posts some tips, including [[http://www.damian.oquanta.info/posts/a-new-nikolas-theme-for-my-site-zen.html][his own workflow]].

[[http://stephaniehiga.com/posts/goodbye-wordpress-hello-nikola.html][This blog post]] seems to mirror my own sentiments about Wordpress,
Pelican and his choice to move to Nikola. Yes, he only lasted about a
month and then stopped posting. Hmm. Anyway, it has lots of cool
features like Pelican too, plus it seems to be more ready
out-of-the-box for what I want to do with it, even if it may be less
customisable? Here's [[http://blog.aquinzi.com/pelican-nikola/][another comparison]].

** Where

All the cool kids are doing static blogs on github pages, but I
dislike Git and prefer Mercurial (it has a simpler UI and runs
wherever python does -- even on Windows). To me, github is exactly
like how some people perceive emacs: it has all the features you could
possibly want, but I sure wish it had a decent revision control
system.

So at first, I thought this new static HTML blog will be hosted at
BitBucket pages (which is quite a lot like [[http://pages.github.com][Github Pages]], [[http://pages.bitbucket.org][only much
simpler]]).

*However*... you can't bind a CNAME domain name to BitBucket :-/ This
is going to be a crucial point which I didn't consider earlier: I
don't really want my personal blog to be tied to someone else's
domain, like sinewalker.wordpress.com is.

I am going to bite the bullet and purchase a domain of my own. This
means bitbucket's out, and github pages is in (at least for deployment
on the Internet).  I guess I just found my reason to learn me some
git. I will still keep the blog source and posts in bitbucket though.

** Site name ideas

While sinewalker is still useful in that it's unique to me, I've
grown tired of the dorky name and I'd like something fresh, especially
for DNS.  Here are some ideas (courtesy of [[http://wordoid.com/][Wordroid]]): 

 - milosophical (v.nice!  I may yet use this for personal reflections?
                 milosophical.me is available - I've bought it for 1
                 year 2014-08-21-2015-08-21, but not hosted yet...) 
 - milomemes 
 - hacknites
 - hacksine ( a bit like hacksaw?)

 ----
 
** Sections

 - Main launch page (pie menu)

 - About Me (sub menu)
   - Blurb (/about)
   - Linked In
   - Google Plus
   - Stack Overflow
   - Calendar (public)
   - Facebook ?

 - Blog 
    [2015-01-17 Sat 22:13] I am wondering if a Redpill / Bluepill submenu might be nice here?

    - Red pill (on left) goes to /blog (technical blog)
    - Blue pill (on right) goes to ? (personal blog? old blog?)

 - Code (sub menu)
   - Bitbucket
   - Github
   - Source Forge ?
   - (later) Javascript live code pages (The Code Player)?

 - Experiments (sub menu)

 - Notebooks ?

 - iDrive (sub menu)
   - DropBox Public
   - Copy Public
   - GoogleDrive Public
   
** Links on left of blog

 - Home: Goes to /
 - Archive: Nikola archive
 - Categories: Nikola tags
 - RSS: Nikola RSS feed
 - LinkedIn
 - BitBucket
 - GitHub
 - Google+
 - Stack Overflow

