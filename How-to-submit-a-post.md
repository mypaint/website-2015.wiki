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

[Kramdown]: http://kramdown.gettalong.org/