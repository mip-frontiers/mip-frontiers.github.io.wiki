# Blog Posts

Here are some standardized patterns that can be used for writing blog posts.

## Cover image and other resources

Please find a nice cover image to be used as a cover and will pop up in social media sharing. Create a directory in `/posts/your-post` and put the image and all your other resources there. 

## Figures

Here is the proper way to add images with image and captions centered

```html
<figure class="figure w-100">
  <img src="{{ '/posts/path/to/figure.png' | relative_url }}" alt="Description of image" class="figure-img img-fluid mx-auto d-flex">
  <figcaption class="figure-caption text-center" markdown="1">
  Figure caption
  </figcaption>
</figure>
```

If you want to reduce the size of the image, add `style="width: 500px;"` with desired width to the `<img>` tag. Please don't use `width` property.

## Citations

The recommended way of doing citations is to use [extended markdown footnotes](https://www.markdownguide.org/extended-syntax/#footnotes). Example
```
... using Transformers[^1] ...

## References
[^1]: A. Vaswani et al. "Attention is all you need." In *Advances in Neural Information Processing Systems*, 2017. <https://arxiv.org/abs/1706.03762>{:target="_blank"}
```
Please provide hyperlinked DOI or short URL in the references section to streamline the reader's experience. You can use whatever citation style, as long as it is consistent within the post.

## Math

Thanks to [MathJax](https://www.mathjax.org/) you can use LaTeX in the markdown to do equations and variables, just enclose it like this: `$$f(x)$$`.

## Proof-reading

At a minimum, please use [Grammarly](https://app.grammarly.com/) to check basic grammar and spelling.

## Publishing

Once the blog post had been proof-read, please write in the #blog channel in slack, so we can tweet the link to the blog post. Make sure that the **dates** in both the filename and front matter are updated.