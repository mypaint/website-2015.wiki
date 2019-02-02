**NOTE FROM ADMIN: This is a Rough Draft. This article is subject to Change.**

<a name="blog"></a>
[**Submitting a Blog Post:**](#blog)

Requirements:
* Github Account
* Writting Markdown
* Using [Prose.Io][website.prose]

In order to submit a blog post on our sit, you will fist need to fork our [mypaint.github.io website repository][repository.website]. This will allow you to have a fresh copy of our site that you can modify. Next you need to authorize [Prose.io][website.prose] to a have edit access to your repositories, and open your forked copy of our website repository. Go to the `_posts` folder and click on the green new file button on the upper right-hand side of the column and write away. Keep in mind that our Markdown follows the [Kramdown][website.kramdown] syntax and not the standard syntax or GitHub flavor syntax. After you are finish writing your blog post, click on the meta-data icon on the right side of the website and enter the required [Front Matter][syntax.matter] data for our Jekyll site. Next you need to make sure the filename needs to follow the ```YYYY-MM-DD-blog-post-title.md``` format. If you need to disable comments for this post, or want to link a specific thread from our [Community Forums][website.forums], please use [these Jekyll Front Matter configs][wiki.comments]. If you would like to add images, you first need to [upload](#upload) it to your fork repository. After you are done, click on the save and enter the following Commit Message:

```
Blog Post: YYYY-MM-DD Blog Post Title ## New Line
Paste Blog Post Excerpt Here.
```
After you are done writing, click on the commit button and your repository will be updated. To submit your article to be merge to our website, go to our [website repository][repository.website] and [Create a Pull Request][help.pull-request].

<a name="upload"></a>
[**Submitting Artwork or Uploading Images:**](#upload)

TODO: NEED TO WRITE

<a name="brush"></a>
[**Submitting Brushpacks:**](#brush)

TODO: NEED TO WRITE

[website.prose]: http://prose.io
[repository.website]: https://github.com/mypaint/mypaint.github.io
[website.kramdown]: http://kramdown.gettalong.org/syntax.html
[syntax.matter]: https://github.com/mypaint/mypaint.github.io/wiki/Website-Syntax-Reference/#matter
[website.forums]: http://community.mypaint.org
[wiki.comments]: https://github.com/mypaint/mypaint.github.io/wiki/Website-Syntax-Reference#comments
[help.pull-request]: https://help.github.com/articles/using-pull-requests/