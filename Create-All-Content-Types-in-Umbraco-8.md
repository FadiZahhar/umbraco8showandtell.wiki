# Create All Content Types in Umbraco

## Step 1: Understanding Document Types (And Why You Need Them)

**Imagine** you’re the admin of a growing website. You need a way to manage not just pages, but the “global” details—your site’s name, Twitter API credentials, email configuration, and spam protection keys—all in one place.

That’s where **Document Types** come in.
Think of them as **blueprints** for content in Umbraco. Every page, block, or setting is defined as a Document Type, with fields describing what editors can fill out. It ensures your site is organized, editors have structure, and developers get consistency.

---

## Step 2: Planning the “Site Settings” Document Type

**Goal:**
Build a “Site Settings” area in the backoffice, so editors can update site-wide info like the site’s name, Twitter credentials, email addresses, and reCAPTCHA keys—*all in one place*.

**Structure:**

* Main “Settings” node (in a separate, non-public area of the Content Tree)
* Fields for:

  * Site name (string)
  * “Is the site enabled?” (true/false)
  * Twitter API section
  * Email configuration section
  * ReCAPTCHA configuration

---

## Step 3: Creating the “Settings” Section in Umbraco Content

**Story:**
You want editors to find all site-wide settings under a single “Settings” node—not mixed in with website pages.

**How-To:**

1. **Login** to the Umbraco Backoffice.

2. **Go to:** Settings > Document Types.

3. **Click:** “Create new Document Type.”

4. **Name it:** `Site Settings`

   * **Alias:** `siteSettings`
   * **Description:** “Centralized settings for site-wide configuration.”

5. **Check:**

   * Is this a container for settings? **Yes**—disable “Is an element type” (you want it as a node in the Content tree).
   * Set icon (gear, wrench, or similar, for clarity).

---

## Step 4: Adding Groups and Properties (Fields)

**Narrative:**
Think of each group as a “section” in your settings panel. This helps editors find what they need quickly.

### **A. Site Basics**

* **Group name:** “Site”

  * **Property:**

    * Name: **Site Name**
      Alias: `siteName`
      Type: **Textstring**
      Description: “Display name for the site.”
    * Name: **Site Enabled**
      Alias: `siteEnabled`
      Type: **True/False**
      Description: “Toggle the site on/off for maintenance.”

### **B. Twitter API Credentials**

* **Group name:** “Twitter”

  * **Property:**

    * Name: **Twitter Access Token**
      Alias: `twitterAccessToken`
      Type: **Textstring**
    * Name: **Twitter Access Token Secret**
      Alias: `twitterAccessTokenSecret`
      Type: **Textstring**
    * Name: **Twitter Consumer Secret API**
      Alias: `twitterConsumerSecretApi`
      Type: **Textstring**

### **C. Email Settings**

* **Group name:** “Email”

  * **Property:**

    * Name: **Email From Address**
      Alias: `emailFromAddress`
      Type: **Textstring**
    * Name: **Admin Email Account**
      Alias: `adminEmailAccount`
      Type: **Textstring**
    * Name: **Test Email Accounts**
      Alias: `emailTestAccounts`
      Type: **Textarea** (or Textstring if only one address)

### **D. reCAPTCHA Settings**

* **Group name:** “ReCAPTCHA”

  * **Property:**

    * Name: **reCAPTCHA Site Key**
      Alias: `recaptchaSiteKey`
      Type: **Textstring**
    * Name: **reCAPTCHA Secret Key**
      Alias: `recaptchaSecretKey`
      Type: **Textstring**

---

## Step 5: Adding the Settings Node in the Content Tree

**Story:**
Now that your Document Type exists, you want editors to have a single “Settings” node in the Content area.

1. **Go to Content**.
2. Click “Create” and pick the “Site Settings” Document Type.
3. Name the node “Settings”.

**Tip:**
You should only have one “Settings” node. To enforce this, you can restrict allowed child nodes and/or use a content app/dashboard for strictness if needed.

---

## Step 6: Why Structure It This Way?

* **Editor-Friendly:** Editors get one place to update all global values.
* **Separation of Concerns:** Site settings are not mixed in with pages or blocks.
* **Consistent Access:** Developers can use `@Model.Value("propertyAlias")` or strongly-typed ModelsBuilder properties in code, ensuring settings are always available and type-safe.

---

## Step 7: Accessing Site Settings in Razor Views

**How do you pull these settings into your site’s templates?**
Assuming you only have one “Settings” node (and you know its location), you can query for it in your Razor views or via dependency injection in controllers.

```csharp
@{
    // Find the settings node (e.g., at root level)
    var settings = Umbraco.ContentAtRoot().FirstOrDefault(x => x.ContentType.Alias == "siteSettings");
}

@if (settings != null)
{
    <div>
        <span>Site Name: @settings.Value("siteName")</span>
        <span>Site Enabled: @(settings.Value<bool>("siteEnabled") ? "Yes" : "No")</span>
    </div>
}
```

---

## Step 8: Next Steps

**You’ve just created your first core Document Type for site-wide settings!**

* Next, use this same structured approach to create more Document Types: Home Page, Landing Page, Blog Post, etc.
* For each, decide: what info do editors need to manage? What makes sense to group together?

---

# Summary

* **Document Types** are the backbone of your content structure in Umbraco.
* A “Site Settings” Document Type centralizes global config.
* Divide fields into clear, named groups for easier editing.
* Place a single “Settings” node in the content tree.
* Access these values in your site templates for dynamic configuration.

---


# Step-by-Step Tutorial: Create the "Content Page" Document Type

## Step 1: **The Scenario**

Your website needs flexible, beautiful content pages—each with a customizable hero banner, rich content, page-specific navigation, and a set of related links. You want editors to easily add, rearrange, and manage these elements.

**Solution:**
Build a **Content Page Document Type** with the following groups:

* Content
* Hero Section
* Navigation Section
* Links

---

## Step 2: **Planning the Fields**

### **Content Section**

* **Page Content**: Rich Text Editor (for formatted text, images, embeds)
* **Content Grid**: Grid layout editor (for building modular layouts with rows/columns)

### **Hero Section**

* **Hero Title**: Textbox (main heading for the banner)
* **Hero Subtitle**: Textbox (secondary line for the banner)
* **Hero Image**: Media Picker (select/upload hero/banner image)
* **Hero Overlay Color**: Color Picker (optional overlay color for the hero image)

### **Navigation Section**

* **Umbraco Navi Hide**: Checkbox (hide this page from navigation menus)

### **Links Section**

* **Links**: Nested Content (flexible list of links, each with its own settings)

---

## Step 3: **Creating the Document Type in Umbraco**

**Story:**
Imagine you’re setting up a “Content Page” blueprint so all future pages are consistent, but flexible for editors’ needs.

1. **Go to:** Umbraco Backoffice > Settings > Document Types.

2. **Click:** “Create new Document Type.”

3. **Name:** `Content Page`

   * **Alias:** `contentPage`
   * **Description:** “Flexible content page with hero, grid, navigation, and links.”
   * **Icon:** Use a page or file icon.

4. **Decide:** Should this be available as a child of the Home node, or anywhere? Set allowed parent/child nodes accordingly.

---

## Step 4: **Adding Groups and Fields**

### 1. **Content Group**

* **Group Name:** “Content”

  * **Property:**

    * **Page Content**

      * Alias: `pageContent`
      * Editor: **Rich Text Editor**
      * Description: “Main page content.”
    * **Content Grid**

      * Alias: `contentGrid`
      * Editor: **Grid Layout**
      * Description: “Flexible content blocks.”

### 2. **Hero Section Group**

* **Group Name:** “Hero Section”

  * **Property:**

    * **Hero Title**

      * Alias: `heroTitle`
      * Editor: **Textbox**
    * **Hero Subtitle**

      * Alias: `heroSubtitle`
      * Editor: **Textbox**
    * **Hero Image**

      * Alias: `heroImage`
      * Editor: **Media Picker**
    * **Hero Overlay Color**

      * Alias: `heroOverlayColor`
      * Editor: **Color Picker**

### 3. **Navigation Section Group**

* **Group Name:** “Navigation”

  * **Property:**

    * **Umbraco Navi Hide**

      * Alias: `umbracoNaviHide`
      * Editor: **Checkbox**
      * Description: “Hide this page from navigation menus.”

### 4. **Links Section Group**

* **Group Name:** “Links”

  * **Property:**

    * **Links**

      * Alias: `links`
      * Editor: **Nested Content**
      * Description: “Add one or more related links.”

**Tip:**
When configuring Nested Content:

* Create a **Link** element type with fields like:

  * **Link Text** (Textbox)
  * **Link URL** (URL Picker or Multinode Treepicker for internal links)
  * **Open in new tab?** (Checkbox)

---

## Step 5: **Using the Content Page Document Type**

**Story:**
Now, editors can create a new “Content Page” and see organized sections:

* Add rich text or grid content.
* Set up a beautiful hero with title, subtitle, image, and overlay color.
* Choose if this page is hidden from navigation.
* Add as many related links as needed.

---

## Step 6: **How to Render These Fields in Razor Views**

Here’s a simple example for your view:

```csharp
@inherits Umbraco.Web.Mvc.UmbracoViewPage<ContentModels.ContentPage>
@using ContentModels = Umbraco.Web.PublishedModels

@{
    // Hero Section
    var heroTitle = Model.Value<string>("heroTitle");
    var heroSubtitle = Model.Value<string>("heroSubtitle");
    var heroImage = Model.Value<IPublishedContent>("heroImage");
    var heroOverlayColor = Model.Value<string>("heroOverlayColor");

    // Page Content
    var pageContent = Model.Value("pageContent");
    var contentGrid = Model.Value("contentGrid");

    // Navigation
    var navHide = Model.Value<bool>("umbracoNaviHide");

    // Links (Nested Content)
    var links = Model.Value<IEnumerable<IPublishedElement>>("links");
}

<!-- Hero Section -->
@if (!string.IsNullOrWhiteSpace(heroTitle) || heroImage != null)
{
    <section class="hero" style="background-image:url('@heroImage?.Url()'); background-color:@heroOverlayColor;">
        <h1>@heroTitle</h1>
        <h2>@heroSubtitle</h2>
    </section>
}

<!-- Main Content -->
<div class="page-content">
    @Html.Raw(pageContent?.ToString())
    @* To render grid content, use Umbraco's grid helpers or custom partials *@
</div>

<!-- Links -->
@if (links != null && links.Any())
{
    <ul class="related-links">
        @foreach (var link in links)
        {
            var linkText = link.Value<string>("linkText");
            var linkUrl = link.Value<string>("linkUrl");
            var newTab = link.Value<bool>("openInNewTab");
            <li>
                <a href="@linkUrl" target="@(newTab ? "_blank" : "_self")">@linkText</a>
            </li>
        }
    </ul>
}
```

---

## Step 7: **Why This Structure Works**

* **Separation:** Each logical area (content, hero, navigation, links) is grouped for editor clarity.
* **Flexibility:** Editors can build rich layouts and manage links as needed.
* **Reusability:** The hero section and links can be used on many different pages, without re-inventing the wheel.
* **Navigation Control:** Editors decide if the page shows up in site menus.

---

## Step 8: **Editor Experience**

When an editor creates a “Content Page,” they see tabs or sections for:

* **Content** (add text, grid layouts)
* **Hero Section** (banner options)
* **Navigation** (hide in menu)
* **Links** (add as many as needed)

**It’s organized, intuitive, and scalable!**

---

## Step 9: **What’s Next?**

* Use similar patterns to create other page types (e.g., Blog, Product, Landing).
* Explore **composition** in Umbraco to share groups/fields between multiple Document Types (great for reusing the Hero Section).
* Add validation or required fields for more structure if needed.

---

## Recap

* **Content Page Document Type** = organized, flexible, and editor-friendly.
* Logical grouping helps editors and developers.
* Nested Content makes lists (like links) manageable and dynamic.

---

## Page Content

create a Page Conetnt Document type as a temparary Content section with pageContentText as a Textbox Type, for temp demo displays.

---

## Verify
Nvigation Section with Umbraco Navi Hide Checkbox

---
