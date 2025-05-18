<h2>What is a Composition in Umbraco 8?</h2>
<p>A <strong>Composition</strong> is like a “mixin” or a reusable bundle of properties and tabs that you can <strong>add to any Document Type</strong> (or Media/Member Types).<br>
It helps you <strong>avoid duplication</strong> when you want different content types to share some common fields or groups of fields.</p>
<hr>
<h3>Why Use Compositions?</h3>
<ul>
<li>
<p><strong>DRY Principle:</strong> Don’t Repeat Yourself! Add shared fields in one place, then reuse everywhere.</p>
</li>
<li>
<p><strong>Easy Updates:</strong> Update a property in one composition and all Document Types using it get the update.</p>
</li>
<li>
<p><strong>Separation of Concerns:</strong> Keep things modular (SEO fields, Contact Info, Metadata, etc.).</p>
</li>
</ul>
<hr>
<h2>Example Scenario</h2>
<p>Suppose you have:</p>
<ul>
<li>
<p><strong>News Article</strong></p>
</li>
<li>
<p><strong>Event</strong></p>
</li>
<li>
<p><strong>Blog Post</strong></p>
</li>
</ul>
<p>All need <strong>SEO fields</strong> (<code inline="">Meta Title</code>, <code inline="">Meta Description</code>, <code inline="">Open Graph Image</code>).</p>
<h3>Without Compositions</h3>
<p>You create these SEO properties on each Document Type, and you have to update all three if you add a new field.</p>
<h3>With Compositions</h3>
<p>You create an <strong>SEO Composition</strong> (Document Type with no template), add SEO fields there, and then <strong>compose</strong> it into all three Document Types.<br>
Now, all of them have the SEO fields—and you maintain them in one place.</p>
<hr>
<h2>How to Create &amp; Use a Composition</h2>
<h3>1. <strong>Create a Composition (Reusable DocType)</strong></h3>
<ul>
<li>
<p>Go to <strong>Settings &gt; Document Types</strong>.</p>
</li>
<li>
<p>Create a new Document Type (e.g., “SEO Metadata”).</p>
<ul>
<li>
<p><strong>Uncheck</strong> “Is an Element Type” (unless you want to use it in Nested Content/Blocks).</p>
</li>
<li>
<p><strong>Do not assign a template</strong> (Compositions usually don’t render on their own).</p>
</li>
<li>
<p>Add your common properties (e.g., SEO Title, Description, OG Image).</p>
</li>
</ul>
</li>
</ul>
<h3>2. <strong>Apply Composition to Document Types</strong></h3>
<ul>
<li>
<p>Edit your target Document Type (e.g., “News Article”).</p>
</li>
<li>
<p>Go to the <strong>Compositions</strong> tab (found in the Document Type editor).</p>
</li>
<li>
<p>Search for and select your composition (e.g., “SEO Metadata”).</p>
</li>
<li>
<p>Save.</p>
</li>
<li>
<p>The properties from the composition are now available in this Document Type.</p>
</li>
</ul>
<p>You can compose in <strong>as many compositions as you want</strong>!</p>
<hr>
<h2>Where Are Compositions Used?</h2>
<ul>
<li>
<p><strong>Document Types</strong> (Content nodes)</p>
</li>
<li>
<p><strong>Media Types</strong> (For media items like images, videos)</p>
</li>
<li>
<p><strong>Member Types</strong> (User/member profiles)</p>
</li>
</ul>
<hr>
<h2>Visual Analogy</h2>
<p>Think of <strong>Compositions</strong> like <strong>LEGO bricks</strong>:<br>
Build a small brick (composition), then snap it onto any content type that needs it!</p>
<hr>
<h2>Pro Tips</h2>
<ul>
<li>
<p>If you only want to use the composition as a composition (not as a standalone content node), don’t assign a template.</p>
</li>
<li>
<p>Compositions can have <strong>tabs</strong>; these tabs will appear merged into the parent DocType’s tabs.</p>
</li>
<li>
<p>You can use multiple compositions in a single DocType.</p>
</li>
</ul>
<hr>
<h3><strong>Summary Table</strong></h3>

Feature | Without Composition | With Composition
-- | -- | --
Shared SEO | Must repeat on every DocType | Define once, reuse everywhere
Updates | Tedious, repetitive | One update affects all
Structure | Harder to maintain | Modular, maintainable


<hr>


---

## Step 1: Create the SEO Metadata Composition

1. **Go to:**
   *Settings* → *Document Types* → *Create Document Type*

2. **Name it:**
   **SEO Metadata**

3. **Do not assign a template** (leave it blank).
   This ensures it won’t be used as a standalone page.

4. **Add a new tab** (optional, but tidy):

   * Click **Add Tab**
   * Name it **SEO**

5. **Add SEO properties** to the SEO tab:

   * **SEO Title** (Property Editor: Textstring, Alias: `seoTitle`)
   * **Meta Description** (Property Editor: Textbox or Text Area, Alias: `metaDescription`)
   * **Open Graph Image** (Property Editor: Media Picker, Alias: `openGraphImage`)
   * *(Add more as you like, e.g., robots, canonical URL, etc.)*

6. **Save** the document type.

---

## Step 2: Apply the SEO Composition to Other Document Types

Let’s say you want to add SEO fields to your **News Article** and **Event** Document Types:

1. **Go to:**
   *Settings* → *Document Types* → *(Select your DocType, e.g., News Article)*

2. In the editor, find and click the **Compositions** tab.

3. **Search for your “SEO Metadata”** document type and **select** it.

4. **Save** the document type.

Repeat these steps for any other document types you want to include SEO fields.

---

## Step 3: Using SEO Fields in Templates

In your Razor views (e.g., `NewsArticle.cshtml`), you can access the new fields just like any property:

```csharp
@{
    var seoTitle = Model.Value("seoTitle");
    var metaDescription = Model.Value("metaDescription");
    var ogImage = Model.Value("openGraphImage");
}
<title>@(seoTitle ?? Model.Name)</title>
<meta name="description" content="@metaDescription" />
@if(ogImage != null) {
    <meta property="og:image" content="@Umbraco.Media(ogImage).Url" />
}
```

---

## Step 4: Enjoy the Benefits!

* **Edit once, use everywhere:**
  If you ever add more fields to the SEO Metadata composition, all document types using it get those fields instantly.
* **Keeps your Umbraco clean and DRY.**

---

**That’s it!** You’ve created a reusable SEO Metadata composition and applied it to multiple document types—saving time and making future updates a breeze.

