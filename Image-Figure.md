The tag used like this:
```
<img-figure src="folder/image.png"
            title="Image Title"
            author="Firstname Lastname"
            author-link="http://authorwebsite.com"
            source="Source Name"
            source-link="http://sourcewebsite.com">
   This textual content describes the image.
</img-figure>
```

Will expand to the following markup:
```
<figure>
   <picture>
      <img src="folder/image.png" class="zoomable-image" loading="auto" alt="Image" />
   </picture>
   <figcaption>
      <header>Image title</header>
      <div>This textual content describes the image.</div>
      <footer>
         <a href="http://authorwebsite.com">Firstname Lastname</a>
         <a href="http://sourcewebsite.com">Source Name</a>
      </footer>
   </figcaption>
</figure>
<div class="image-backdrop"></div>
```

# Attributes

## `src`
**Purpose:** defines the image's source URL.

**Required:** the image's source property will be left blank otherwise, and the browser will display a missing image icon.

## `title`
**Purpose:** defines the image's or painting's title.

**Optional:** the `<header>` element will be omitted if left out.

**Content:** textual content.

## `author`
**Purpose:** gives the author's name.

**Optional:** the author's name will be omitted if left out.

## `author-link`
**Purpose:** link to the author's website.

**Optional:** the author's link will be left out.

## `source`
**Purpose:** give the name of the copyright holder or originator of the work. For example, a website or museum.

**Optional:** the source's name will be left out.

## `source-link`
**Purpose:** link to the source's website.

**Optional:** the source website's link will be left out.

# Content
Content is treated as the image's caption.