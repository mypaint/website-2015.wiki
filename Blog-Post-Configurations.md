All of our posts are in the `_posts` folder. 

All of our documents on our Jekyll Site are written in Markdown using the [Kramdown] markdown syntax.

Use Reference Style when it comes to adding Link or Images to your Document. With the Kramdown Markdown, you can also assign classes and id to your images.

```md
This is a [link].
![alt text][image]

[link]: www.mypaint.org
[image]: /url/to/image
{class="post-image" id="float-left"}
```

List of Classes and ID for Images. The Classes mainly allow you easily create a Feature Images or just standard post images. The IDs are mainly used for text wrapping.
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

**Discourse Comments**

MyPaint.Org Blog's Comment system is powered by our Discourse site over at http://community.mypaint.org. Comments are enabled by default for all new posts. If you wish to disable comments for a blog post, add this to your Front Matter of your Markdown document.

```md
----
comments: off
----
```

You can also just connect a thread from our Discourse site. This allow you to instead link a thread to the blog post incase the conversation was started on our Community Fourms. Keep in mind that the thread already needs to be created before you post in order for it to work. You will need the `topicId` which is in the thread's URL.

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