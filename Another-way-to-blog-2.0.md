[This collection of gists from jallspaw](https://gist.github.com/jallspaw) is a fascinating way to blog.

I recently decided to remove the comments integration to Google+ on [milosophical.me/blog](http://milosophical.me/blog) because:

 * [4-bit](http://milosophical.me/tags/4-bit-rules.html) [Rule 5](http://milosophical.me/blog/2015/4-bit-rules-of-computing-part-2.html) -- social system comments are more trouble than good, in general
 * The interraction to Google+ doubles the page load times and adds a large amount (I didn't record my meausurment of it, but I recall it was about 1MB) to the page bandwidth needs
 * No-one comments on my blog anyway, or if they do/did I lost those
 * I think the 2nd-last point may be because Google+ is kind of an abandoned backwater, at least for the crowd who may be reading my blog and also be motivated enough to comment.

I stumbled upon [jallspaw](https://github.com/jallspaw) while reading an [O'Reilly whitepaper about DevOps](http://shop.oreilly.com/product/0636920026822.do?intcmp=il-velocity-books-what-is-devops-radar-edition) (which in turn was referenced by [Building a DevOps Culture](http://www.oreilly.com/webops-perf/free/files/devops-culture.pdf), that I had reached via a [Puppet paper on creating a DevOps Team](https://puppet.com/resources/white-paper/how-build-high-performing-it-team).  I haven't actually read any of these links as I write this Wiki page, I've been distracted by the idea of blogging with GitHub Gists.

The things I Like about jallspaw's use of Gists as a blog are:
----

 * It's simple and direct to edit online in a browser
 * Gists don't get mangled by some blog presentation layer, unlike Wordpress or Blogger etc.
 * Posts can be written in whichever markup is suitable for *that* post: Markdown, Org, reStructuredText, AsciiDoc...
 * You can embed code within a post and it will be marked up with GitHub's CSH engine
 * Each post is a gist: You can view the revision history and post's source right away with GitHub's interface. You can even Fork the post if you want, and take the idea in a new direction
 * You can comment on the posts directly with your GitHub account


But things I dislike are:
----

 * No custom DNS.  These posts are at https://gist.github.com/«ghusername»
 * Each post is a gist: it's its own git repository. So to clone them all somewhere... you'd have to use [a script to clone all your gists](https://gist.github.com/jpmens/1780810) and then maintain each local?
 * You can't theme it or change the interface: these are entirely up to GitHub (plus any UserStyles a visitor may apply, like my own favourite: [GitHub Dark](https://userstyles.org/styles/37035/github-dark)

So basically: the posts would be at the mercy of GitHub's fortunes.  This is no different to, say, blogging at blogger.com or wordpress.com, or microblogging with Twitter, Google+, or even Facebook.  

When I built this GitHub Pages-hosted site with it's own domain name, I did so because I had wanted to move to something under my own control, to separate from the (unlikely) possibility that the hosting provider goes under or is taken over, changing my posts URLS, or the (more likely) possibility that I want to move to a different provider in the future for some unforeseen reason.

Balance?
----

Maybe I *will* blog this way, for some things? Or maybe I'll replace my Google+ microblogging with this instead? Actually *that* idea appeals the most.  Why not both GHP/milosophical.me *and* gists? I already do that with G+... hmm.

At work we have a private Git*Lab*.  It has gists too.  This might be the solution I've been looking for to have an internal blog at work.