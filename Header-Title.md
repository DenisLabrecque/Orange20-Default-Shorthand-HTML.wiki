Used like so:
```
<h-title title="Title Text"
         subtitle="Subtitle Text"
         level="h2">
   Text that supports the header, such as an extended description or article preview.
</h-title>
```

Will expand to:
```
<header>
   <h2>Title Text</h2>
   <p class="subtitle>Subtitle Text</p>
   <div class="emphasis">Text that supports the header, such as an extended description or article preview.</div>
</header>
```

# Attributes
## `title`
**Purpose:** defines the title tag's text.

**Required:** creates a blank title tag if left empty.

**Value:** text.

## `subtitle`
**Purpose:** defines the subtitle paragraph's text.

**Optional:** defines the subtitle paragraph's text. The subtitle paragraph will be omitted if not included.

**Value:** text.

## `level`

**Purpose:** defines the title tag's important in the document (from `<h1>` to `<h6>`).

**Values:** `[1, 2, 3, 4, 5, 6, h1, h2, h3, h4, h5, h6]`

# Content
Content inside this tag represents a hero paragraph or set of paragraphs. Any elements that are valid inside a `<div>` are accepted.