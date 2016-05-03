All of our documents on our Jekyll Site are written in Markdown using the [Kramdown] markdown syntax.

<a name="structure"></a>
[**Website Folder Structure**](#structure)

Here is a basic breakdown of our website and where to find everything.
```
assets: Where our image assets are stored.
  |discourse: Assets for community forums.
  |pages: Images for our individual webpages
  |posts: Images for our blog posts
css: style sheets location
_includes: Location for our head, header, and footer html files.
_layouts: Page layouts that pull in the necessary includes.
_posts: Blog post files location.
about.md
CNAME: Domain Identifier
_config.yml: The main configuration file for our Jekyll site
downloads.md
favicon.ico: Website Icon
feed.xml: RSS 
index.html
join.md
```
<a name="filename"></a>
[**Filename Formats**](#filename)

This is a list of file name scheme for the majority of our files.
```
Blog Post: YYYY-MM-DD-title-of-blog.md
Images: YYYY-MM-DD-image-name.jpg
Pages: permalink-name.md
```
<a name="matter"></a>
[**Jekyll Front Matter**](#matter)

On all of our blog posts, these are the required in order Front Matter configs:
```
layout: post
title: Title of Blog Post
author: Jon Doe
date: YYYY-MM-DD HH:MM:SS
category: blog
excerpt: "Summary of your blog post goes here. Keep it less than 250 characters."
```

On all our website pages just require these three Front Matter configs:
```
---
layout: page
title: Page Name Goes Here
permalink: /one_word_permalink/
---
```

<a name="links"></a>
[**Links**](#links)

Use Reference Style when it comes to adding Links to your Document. Please keep the order of the reference link in the order of appearance on the document.
```md
This is a [link][link.one]. This is a [second link][link.two]. This is a link that is 
pointing to the first [link][link.two].

[link.one]: http://fistlink.com
[link.two]: http://secondlink.com
```

<a name="images"></a>
[**Images**](#images)

Images also use the Reference Style like Links. With the Kramdown Markdown, you can also assign classes and id to your images to follow styles in our for our CSS. 

```md
![alt text][image.flower]

[image]: /url/to/image/in/assets/folder
{class="post-image" id="float-left"}
```
We like to keep local copies of our images. To upload a image to our site, please follow these [instructions][wiki.upload]

Here are the list of Classes and ID for Images. The Classes mainly allow you easily create a Feature Images or just standard post images. The IDs are mainly used for text wrapping.
```css

/* List of Classes */
.post-image {
    max-width: 500px;
    margin-left: 10px;
    margin-right: 10px;
}

.feature-image {
    max-width: 300px;
    margin-right: 10px;

@media screen and (max-width: 866){
  .post-image {
    max-width: 100%;
  }

  .feature-image {
    max-width: 100%;
  }
}

/* List of IDs */
#float-left {
    float: left; 
    }

#float-right {
    float: right; 
    }
```
<a name="comments"></a>
[**Discourse Comments**](#comments)

MyPaint.Org Blog's Comment system is powered by our Discourse site over at http://community.mypaint.org. Comments are enabled by default for all new posts. If you wish to disable comments for a blog post, add this to your Front Matter of your Markdown document.

```md
----
comments: off
----
```

You can also connect a thread from our Discourse site as the comments thread on the blog post. By default, Discourse already assigns a topicID to a blog post. The only time you would really need to use this is when the conversation already started on the Community forums and warranted a blog post for a wider audience. So the thread will need to exist before you add this to your front matter. So don't use unless you have to. You will need the `topicId` which is in the thread's URL.

```
http://community.mypaint.org/t/the-state-of-mypaint-org/128 <-- topicId
```

Then add the `topicId` to your Front Matter of your Markdown document under `discourseID`.

```md
---
discourseID: 128
---
```

[Kramdown]: http://kramdown.gettalong.org/
[wiki.upload]: https://github.com/mypaint/mypaint.github.io/wiki/Submitting-Blog-Posts%2C-Artwork%2C-or-Brushespacks./_edit#upload