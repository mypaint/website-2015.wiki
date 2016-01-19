All of our posts are in the `_posts` folder. They are written in the [Kramdown] markdown syntax.

Use reference style linking when possible.

```md
This is a [link]

[link]: www.mypaint.org
```

Same with images.Also with the kramdown markdown, you can also assign class and id.


```md
![alt text][image]

[image]: /url/to/image
{class="post-image" id="float-left"}
```
List of Classes for images and their effect in css.
```css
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
```

List of ids for images. They are mainly used for text wrapping.

```css
#float-left {
    float: left; 
    }

#float-right {
    float: right; 
    }
```
**Discourse Comments**

MyPaint.Org Blog's Comment system is powered by our Discourse site over at http://community.mypaint.org. Comments are enabled by default for all new posts. If you wish to disable comments for a blog post, add this to your Front Matter of your Markdown document.

```md
----
comments: off
----
```

You can also just connect a thread from our Discourse site if you don't wish to create a new thread for the blog post. Keep in mind that the thread already needs to be created before you post in order for it to work. You will need the `topicId` which is in the thread URL.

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