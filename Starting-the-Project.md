<h2><strong>Why Create a Site Settings Document Type in Umbraco?</strong></h2>
<h3><strong>1. Centralized Global Settings</strong></h3>
<ul>
<li>
<p><strong>Purpose:</strong> Store content and configuration that is relevant across the whole site, not just for one page.</p>
</li>
<li>
<p><strong>Examples:</strong></p>
<ul>
<li>
<p>Site logo</p>
</li>
<li>
<p>Social media links</p>
</li>
<li>
<p>Footer content</p>
</li>
<li>
<p>Contact details</p>
</li>
<li>
<p>SEO metadata defaults</p>
</li>
<li>
<p>Google Analytics scripts</p>
</li>
</ul>
</li>
</ul>
<h3><strong>2. Editor-Friendly</strong></h3>
<ul>
<li>
<p>Editors can update key settings (e.g., change the logo or contact info) without developer intervention or having to hunt through templates or config files.</p>
</li>
<li>
<p>All global settings are easily accessible in one place in the backoffice.</p>
</li>
</ul>
<h3><strong>3. Separation of Concerns</strong></h3>
<ul>
<li>
<p><strong>Keeps content separate from configuration:</strong> Page content lives in content nodes; site-wide settings live in the settings node.</p>
</li>
<li>
<p>Avoids hard-coding values or spreading “global” content across multiple templates or pages.</p>
</li>
</ul>
<h3><strong>4. Easier Maintenance and Scalability</strong></h3>
<ul>
<li>
<p>Centralized updates: Change once, reflected everywhere.</p>
</li>
<li>
<p>Less risk of mistakes or inconsistencies (e.g., multiple versions of a phone number).</p>
</li>
<li>
<p>When you add new global features, you have a clear place to manage them.</p>
</li>
</ul>
<h3><strong>5. Reusability and Clean Code</strong></h3>
<ul>
<li>
<p>Templates and partial views can reference settings from a single location (e.g., <code inline="">Model.Root().DescendantOrSelf("siteSettings")</code>).</p>
</li>
<li>
<p>If you ever run a multi-site install, you can set up one settings node per site.</p>
</li>
</ul>
<h3><strong>6. Makes Content Migration &amp; Deployment Easier</strong></h3>
<ul>
<li>
<p>Easier to export/import global settings during migration.</p>
</li>
<li>
<p>Clean separation between dynamic content and static/global configuration.</p>
</li>
</ul>
<hr>
<h2><strong>How It Typically Works</strong></h2>
<ul>
<li>
<p>Create a <strong>Site Settings</strong> Document Type (often with an icon like a gear or cog).</p>
</li>
<li>
<p>Add relevant properties (logo, company info, etc.).</p>
</li>
<li>
<p>Place a single Site Settings node under the root of your Content tree (often hidden from navigation).</p>
</li>
<li>
<p>Reference these settings in your Razor templates (header, footer, etc.).</p>
</li>
</ul>
<hr>
<h2><strong>Sample Structure</strong></h2>
<pre><code>Content
├── Home
├── About Us
├── Contact
├── Site Settings  &lt;-- Not a page, but a node for global settings
</code></pre>
<hr>
<h2><strong>Summary Table</strong></h2>

Benefit | Description
-- | --
Centralized management | One place for all global settings
Editor empowerment | No need for developer for simple global changes
Clean templates | No hard-coded or repeated values
Future-proofing | Easy to add more settings as your site grows
Consistency | Prevents inconsistencies across the site


<hr>

<h2><strong>Step 1: Create the “Site Settings” Document Type</strong></h2>
<h3><strong>A. In the Umbraco Backoffice</strong></h3>
<ol>
<li>
<p><strong>Go to</strong>: <em>Settings &gt; Document Types</em><br>
Click <strong>Create Document Type</strong>.</p>
</li>
<li>
<p><strong>Name:</strong><br>
<code inline="">Site Settings</code></p>
</li>
<li>
<p><strong>Icon:</strong><br>
Choose something like a gear ⚙️ or a toolbox.</p>
</li>
<li>
<p><strong>Permissions:</strong></p>
<ul>
<li>
<p><em>Allow as root</em>: Yes</p>
</li>
<li>
<p><em>Can be composed into other types</em>: No</p>
</li>
</ul>
</li>
<li>
<p><strong>Add Properties (Tabs/Groups &amp; Fields):</strong></p>
<p><strong>General Tab:</strong></p>
<ul>
<li>
<p><strong>Logo</strong> (Type: Media Picker, Alias: <code inline="">logo</code>)</p>
</li>
<li>
<p><strong>Site Name</strong> (Type: Textstring, Alias: <code inline="">siteName</code>)</p>
</li>
</ul>
<p><strong>Social Tab:</strong></p>
<ul>
<li>
<p><strong>Facebook URL</strong> (Type: Textstring, Alias: <code inline="">facebookUrl</code>)</p>
</li>
<li>
<p><strong>Instagram URL</strong> (Type: Textstring, Alias: <code inline="">instagramUrl</code>)</p>
</li>
<li>
<p><strong>Twitter URL</strong> (Type: Textstring, Alias: <code inline="">twitterUrl</code>)</p>
</li>
</ul>
</li>
</ol>
<hr>

![site settings 1](https://github.com/user-attachments/assets/186c66e0-7fdd-43dd-b5f6-8f679b4e22aa)

![Site Settings 2](https://github.com/user-attachments/assets/3ca956e5-b40e-4a12-b186-dc477ef99983)

![site settings 3](https://github.com/user-attachments/assets/9ca72f6f-c0e7-4af5-881e-d06199f8794a)

![Site Settings 4](https://github.com/user-attachments/assets/8125d555-68b5-495e-b0e4-7a614c79b68f)

![Site Settings 5](https://github.com/user-attachments/assets/d3ae56a0-8b40-4039-8167-f1bc52ff9a72)

![Site Settings 6](https://github.com/user-attachments/assets/f5838bc3-cae2-4740-a896-ef02fcbf1ffc)


## Permission

![Allow as root](https://github.com/user-attachments/assets/64a8c526-318e-4c18-ae35-3384d0c84792)

<hr>

## Page Content

![Page Content](https://github.com/user-attachments/assets/c277760e-7c6d-4617-8812-845e3dca222f)

### Permission Is Element Type

![Page Content is Element Type](https://github.com/user-attachments/assets/61738115-49d6-46cd-9c34-2fa8aa560fdb)


---

## Content Page 

![Content Page 1](https://github.com/user-attachments/assets/0b9a8855-44b5-4664-a013-43a8e184c7bc)

![Content Page 2](https://github.com/user-attachments/assets/477c130b-25c6-48af-820e-07ad4b20024a)

![Content Page 3](https://github.com/user-attachments/assets/e418226a-50f3-4665-8e79-169ef91bb3d6)

![Content Page 4](https://github.com/user-attachments/assets/654f288f-49da-44d0-9cc3-ac61d916357f)

![Content Page 5](https://github.com/user-attachments/assets/999d1645-d40f-4e41-813c-63c675dae8cc)

---

## Verify

![Verify](https://github.com/user-attachments/assets/91a6cf02-da41-4afc-9cfa-b913b5e7060b)

---

## Useful Link

![Useful Link](https://github.com/user-attachments/assets/d0ddd1fc-a67c-43ff-9140-db01c7af3b41)

![Useful Link 2](https://github.com/user-attachments/assets/10d6d055-d7bc-45e9-a72c-41384270cea1)

## Permission

![Useful Links Permissions](https://github.com/user-attachments/assets/923fc8be-0c64-4155-885f-84d85de9a68f)

---

<h2>What is a Composition Document Type in Umbraco 8?</h2>
<p><strong>Compositions</strong> in Umbraco 8 are a way to create <strong>reusable sets of fields</strong> (properties) that can be “mixed in” to multiple Document Types—kind of like adding “traits” or “features” to different content blueprints.</p>
<h3>Think of it Like This:</h3>
<ul>
<li>
<p><strong>Normal Document Types:</strong><br>
Define the fields for a single content type (e.g., Blog Post, Product, Content Page).</p>
</li>
<li>
<p><strong>Composition Document Types:</strong><br>
Define a set of fields (like a “component” or “mixin”) that can be reused by multiple Document Types.</p>
</li>
</ul>
<hr>
<h2>Why Use Compositions?</h2>
<ul>
<li>
<p><strong>DRY Principle:</strong> Avoid repeating the same fields across multiple Document Types.</p>
</li>
<li>
<p><strong>Consistency:</strong> Ensure fields like SEO, Hero Section, or Metadata are always the same everywhere they’re used.</p>
</li>
<li>
<p><strong>Maintainability:</strong> Update the composition in one place, and all Document Types using it get the change.</p>
</li>
</ul>
<hr>
<h2>Real-World Example</h2>
<p>Let’s say you want every page on your site to have <strong>SEO fields</strong> (Meta Title, Meta Description, Open Graph Image).<br>
Instead of adding these fields manually to every Document Type (Home, About, Blog, etc.), you:</p>
<ol>
<li>
<p><strong>Create a “SEO” Composition Document Type</strong></p>
<ul>
<li>
<p>Add fields: Meta Title, Meta Description, OG Image.</p>
</li>
</ul>
</li>
<li>
<p><strong>Attach the SEO Composition</strong> to any Document Type that needs SEO settings.</p>
</li>
</ol>
<p>Now, each page that uses this composition automatically gets the SEO fields—no copy-pasting, no extra work.</p>
<hr>
<h2>How to Create and Use a Composition in Umbraco 8</h2>
<ol>
<li>
<p><strong>Create a New Document Type (Composition):</strong></p>
<ul>
<li>
<p>Go to <strong>Settings &gt; Document Types</strong>.</p>
</li>
<li>
<p>Click “Create new Document Type.”</p>
</li>
<li>
<p><strong>Name:</strong> “SEO” (or “Hero Section”, “Metadata”, etc.)</p>
</li>
<li>
<p>Set “Allow as root” to <strong>No</strong> (this keeps it out of the content tree—it’s just for composing).</p>
</li>
<li>
<p>Add your reusable fields (properties).</p>
</li>
</ul>
</li>
<li>
<p><strong>Add the Composition to Another Document Type:</strong></p>
<ul>
<li>
<p>Edit any Document Type (e.g., Blog Post, Content Page).</p>
</li>
<li>
<p>Go to the <strong>Compositions</strong> tab.</p>
</li>
<li>
<p><strong>Select</strong> your SEO Composition.</p>
</li>
<li>
<p>Save.<br>
Now, this Document Type will include all the fields from the SEO Composition!</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>Visual Analogy</h2>
<ul>
<li>
<p><strong>Compositions</strong> are like Lego bricks:</p>
<ul>
<li>
<p>Build a brick (e.g., SEO fields).</p>
</li>
<li>
<p>Attach that brick to any model (Document Type) you want.</p>
</li>
<li>
<p>You can reuse the same brick in lots of places—just “click it in.”</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>Typical Use Cases</h2>
<ul>
<li>
<p>SEO properties (meta fields, OG image)</p>
</li>
<li>
<p>Hero sections (title, subtitle, background image)</p>
</li>
<li>
<p>Common settings (visibility, publish date, tags)</p>
</li>
<li>
<p>Social media fields</p>
</li>
</ul>
<hr>
<h2>Summary Table</h2>

Term | Used For | Shows in Content Tree? | Typical Example
-- | -- | -- | --
Document Type | Pages, blocks, main content | Yes | Blog Post, Product
Composition | Reusable field sets, shared by many types | No | SEO, Hero Section


<hr>
<h2>Key Points</h2>
<ul>
<li>
<p><strong>Compositions</strong> = reusable field groups for Document Types.</p>
</li>
<li>
<p>Keeps your site DRY, organized, and maintainable.</p>
</li>
<li>
<p>Update in one place; affect many types.</p>
</li>
</ul>
<hr>

## Composition Call To Action 

![Composition Call To Action](https://github.com/user-attachments/assets/6ef5060e-a495-478b-b0b2-cea8ba5358bb)

![Composition Call To Action 2](https://github.com/user-attachments/assets/81c81084-91a0-4049-a269-653df9178fd7)

---

## Composition Hero

![Composition Hero](https://github.com/user-attachments/assets/47b4b6c7-c9b1-4499-88fb-e03c182852f1)

![Composition Hero 2](https://github.com/user-attachments/assets/2d56b97c-f06d-46ac-acbe-12506dfada72)

---

## Composition Navigation

![Composition Navigation](https://github.com/user-attachments/assets/77d56b60-f4f4-421b-a181-9cebdae17a1b)

---

## Composition Useful Links

![Composition Useful Links](https://github.com/user-attachments/assets/e2e54ff2-6552-4d08-bd14-b4ae6812f759)

---

## Contact Form

![Contact Form](https://github.com/user-attachments/assets/fdd7e6bd-dff1-4c8f-b3e2-2e08444d2409)

![Contact Form 2](https://github.com/user-attachments/assets/838e6826-6867-4c56-9662-e9b6cbfaacaf)

## Contact Forms

![Contact Forms](https://github.com/user-attachments/assets/34ecd84b-4f9d-4050-a8c8-9517438b832e)

## Contact Forms List View

![Contact Forms](https://github.com/user-attachments/assets/6c39d19f-409e-4f86-9108-aea5b52c9288)

![Contact Forms List Views 2](https://github.com/user-attachments/assets/1a69abfe-ad84-4c01-abd8-413fd2906013)

![Contact Forms List Views 3](https://github.com/user-attachments/assets/d5468585-2565-4282-80ae-493d67f33131)

![Contact Forms List Views 4](https://github.com/user-attachments/assets/8ceed4e5-e97c-42e9-a29d-1934c7714a1f)

![Contact Forms List Views 5](https://github.com/user-attachments/assets/e9290283-a647-4644-a02e-4093e3d9339a)

---

## Email

![Email 1](https://github.com/user-attachments/assets/b9d095b8-4332-4b7e-ad76-0e0ea46be77a)

![Email 2](https://github.com/user-attachments/assets/97652789-a404-435d-9a25-20a9beaac4d6)

![Email 3](https://github.com/user-attachments/assets/10963edf-0596-433c-bc7b-6cb7b6936d4d)


## Emails 
![Emails](https://github.com/user-attachments/assets/0601bf83-cca8-4bf8-bfb2-54f10de9c780)
### Emails Template Same List Content
![Emails Same List Content Default](https://github.com/user-attachments/assets/999e00ae-79ba-4509-aa86-449ec41a6de3)
### Permis
![Emails Allow child nodes](https://github.com/user-attachments/assets/c74b8f72-2779-4e43-86ee-20ec11335215)
sion


![Email Template 1](https://github.com/user-attachments/assets/5588ced6-bb8d-4285-9cd0-26e5cfc53fc5)

![Email Template 2](https://github.com/user-attachments/assets/1c2a0b25-9115-4ce3-a582-206f9917ee9d)

![Email Templates](https://github.com/user-attachments/assets/10f65f92-cafc-4c61-ab7e-8c1f771b2bca)
### Email Templates Same List Content
![Email Templates Same List Content Default](https://github.com/user-attachments/assets/001227a0-d9b7-467a-8465-2e28a06bc3e9)
### Permission
![Email Templates Allow child noe Emails](https://github.com/user-attachments/assets/3c86ad0d-8885-4d5d-a6a9-680a46217d05)

---

## Login , Logout , My Account


![Login](https://github.com/user-attachments/assets/b6c1cc38-74ff-4af6-a932-1b8f3017b9a8)

![Logout](https://github.com/user-attachments/assets/7e9330a5-8bd6-4f88-8d5f-6bce77eb6964)

![Register](https://github.com/user-attachments/assets/a02fb61f-0ed5-445e-a327-fcec8681505c)

![Reset Password](https://github.com/user-attachments/assets/8154e2b0-1eeb-45bf-989a-d0911324b1ea)

![My Account](https://github.com/user-attachments/assets/b8da4de8-61df-498b-ac87-2ef8ec87ec46)

---

## Search

![Search](https://github.com/user-attachments/assets/2b458bca-669d-4cf9-b059-4662290d1765)


![Search 2](https://github.com/user-attachments/assets/83abb906-0640-4d6c-a5fb-05e081688f87)

---

## Useful Link

![Useful Link](https://github.com/user-attachments/assets/f9b91d10-e82d-445e-a7d0-a79ef52b50da)

![Useful Link 2](https://github.com/user-attachments/assets/d90607c1-40f4-441a-941e-067367e304a6)


## News Article

![News Article 1](https://github.com/user-attachments/assets/0adc70a5-8be7-4b23-a83e-c4c915c86d15)

![News Article 2](https://github.com/user-attachments/assets/75beba5b-44d9-47a8-806b-bdd96bf9c9c1)

![News Article 3](https://github.com/user-attachments/assets/ad155a31-5ff2-4e2d-918c-bff19192ac87)

![News Articles](https://github.com/user-attachments/assets/0165ea80-cd0c-4ac0-86fc-bbe379562a01)

![News Articles 2](https://github.com/user-attachments/assets/f5d72dae-7ec0-4499-925e-118cbfc6e808)

### Permission

![News Articles Allow Child Nodes](https://github.com/user-attachments/assets/5b025460-6924-4794-8291-e5c4935b30d7)

## Data

![Data](https://github.com/user-attachments/assets/002fcd46-398f-4d1b-a84b-60cc931d3f71)

### Permission

![Data Child](https://github.com/user-attachments/assets/0704d50f-da15-4d2c-9865-954db32a8c12)

## Home 

![Home](https://github.com/user-attachments/assets/44509492-9bd1-4b32-b424-bf5d748bb39a)

## Permission

![Home Allow As Root](https://github.com/user-attachments/assets/c0d844e2-8d81-40fa-ab77-25b0d4e3b9e0)

![Home Allow Child Nodes](https://github.com/user-attachments/assets/36e3bc83-c6d5-4b89-84a3-61cbb5ba0e02)


<hr>
<h2><strong>Step 2: Add the Site Settings Node</strong></h2>
<ol>
<li>
<p><strong>Go to</strong>: <em>Content</em></p>
</li>
<li>
<p><strong>Create a new node</strong> at the root, choose <strong>Site Settings</strong>.</p>
</li>
<li>
<p><strong>Fill in</strong> the logo and social links.</p>
</li>
</ol>
<hr>
<h2><strong>Step 3: Hide from Navigation</strong></h2>
<p>To prevent editors from accidentally publishing the Site Settings as a page:</p>
<ul>
<li>
<p><strong>Set permissions</strong> so only admins can access/edit.</p>
</li>
<li>
<p>(Optional) Use a property like “Hide from Navigation” if your navigation renders all root nodes by default.</p>
</li>
</ul>
<hr>
<h2><strong>Step 4: Use Site Settings in Razor Templates</strong></h2>
<p>Here’s how you fetch and use Site Settings values in your views (e.g., header, footer).</p>
<h3><strong>A. Fetch the Site Settings Node</strong></h3>
<pre><code class="language-csharp">@{
    // Get the root node (homepage or site root)
    var root = Model.Root();
    // Find the Site Settings node by document type alias
    var siteSettings = root.DescendantsOrSelf("siteSettings").FirstOrDefault();
}
</code></pre>
<h3><strong>B. Render the Logo</strong></h3>
<pre><code class="language-csharp">@if (siteSettings != null &amp;&amp; siteSettings.HasValue("logo"))
{
    var logoMedia = siteSettings.Value&lt;IPublishedContent&gt;("logo");
    &lt;img src="@logoMedia?.Url" alt="Site Logo" /&gt;
}
</code></pre>
<h3><strong>C. Render Social Links</strong></h3>
<pre><code class="language-csharp">@if (siteSettings != null)
{
    &lt;ul class="social-links"&gt;
        @if (!string.IsNullOrEmpty(siteSettings.Value&lt;string&gt;("facebookUrl")))
        {
            &lt;li&gt;&lt;a href="@siteSettings.Value&lt;string&gt;("facebookUrl")" target="_blank"&gt;Facebook&lt;/a&gt;&lt;/li&gt;
        }
        @if (!string.IsNullOrEmpty(siteSettings.Value&lt;string&gt;("instagramUrl")))
        {
            &lt;li&gt;&lt;a href="@siteSettings.Value&lt;string&gt;("instagramUrl")" target="_blank"&gt;Instagram&lt;/a&gt;&lt;/li&gt;
        }
        @if (!string.IsNullOrEmpty(siteSettings.Value&lt;string&gt;("twitterUrl")))
        {
            &lt;li&gt;&lt;a href="@siteSettings.Value&lt;string&gt;("twitterUrl")" target="_blank"&gt;Twitter&lt;/a&gt;&lt;/li&gt;
        }
    &lt;/ul&gt;
}
</code></pre>
<hr>
<h2><strong>Summary Table</strong></h2>

Property | Type | Alias | Example Value
-- | -- | -- | --
Logo | Media Picker | logo | /media/1234/logo.png
Site Name | Textstring | siteName | My Awesome Site
Test Mode | boolean | Test mode state | true
Facebook URL | Textstring | facebookUrl | https://facebook.com/mysite
Instagram URL | Textstring | instagramUrl | https://instagram.com/mysite
Twitter URL | Textstring | twitterUrl | https://twitter.com/mysite


<hr>

<p>Your Views Folder Structure should be as following <code inline="">Views</code> folder:</p>
<pre><code>Views/
  About.cshtml
  Home.cshtml
  main.cshtml
  Web.config
  /Partials
    NavBar.cshtml
    Footer.cshtml
    /Grid
      Bootstrap3.cshtml
      Bootstrap3-Fluid.cshtml
      /Editors
        Base.cshtml
        Embed.cshtml
        Macro.cshtml
        Media.cshtml
        Rte.cshtml
        Textstring.cshtml
</code></pre>
<p>You’re using:</p>
<ul>
<li>
<p>A main layout file: <strong>main.cshtml</strong></p>
</li>
<li>
<p>Partials: <strong>NavBar.cshtml</strong>, <strong>Footer.cshtml</strong></p>
</li>
<li>
<p>Grid/Editors: for advanced content—these are fine as-is for the layout tutorial</p>
</li>
</ul>
<hr>
<h2><strong>How to Apply the Tutorial to Your Project’s Files</strong></h2>
<p>Here’s a step-by-step guide <strong>customized to your actual folder and file names</strong>.</p>
<hr>
<h3><strong>1. Use <code inline="">main.cshtml</code> as Your Master Layout</strong></h3>
<p><strong>File:</strong> <code inline="">Views/main.cshtml</code><br>
This is your <code inline="">_Layout.cshtml</code> equivalent!</p>
<h4><strong>A. Add Third-Party Libraries to <code inline="">&lt;head&gt;</code> and Before <code inline="">&lt;/body&gt;</code></strong></h4>
<p>Add these lines to the <code inline="">&lt;head&gt;</code> section of <code inline="">main.cshtml</code>:</p>
<pre><code class="language-html">&lt;!-- Bootstrap 4 CSS --&gt;
&lt;link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" /&gt;
&lt;!-- Google Fonts --&gt;
&lt;link href="https://fonts.googleapis.com/css?family=Roboto:400,700&amp;display=swap" rel="stylesheet" /&gt;
&lt;!-- Font Awesome --&gt;
&lt;link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css" /&gt;
</code></pre>
<p>Just before <code inline="">&lt;/body&gt;</code>, add:</p>
<pre><code class="language-html">&lt;!-- Scripts: jQuery, Popper, Bootstrap --&gt;
&lt;script src="https://code.jquery.com/jquery-3.5.1.slim.min.js"&gt;&lt;/script&gt;
&lt;script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js"&gt;&lt;/script&gt;
&lt;script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/js/bootstrap.min.js"&gt;&lt;/script&gt;

&lt;script&gt;
    // Cookie Consent Logic
    $(document).ready(function () {
        if (!localStorage.getItem('cookieConsentAccepted')) {
            $('#cookieConsent').fadeIn();
        }
        $('#acceptCookies').on('click', function () {
            localStorage.setItem('cookieConsentAccepted', 'true');
            $('#cookieConsent').fadeOut();
        });
    });
&lt;/script&gt;
</code></pre>
<hr>
<h3><strong>2. Render Shared Components (Partials) Inside Your Layout</strong></h3>
<p>In <code inline="">main.cshtml</code>, <strong>replace any static navigation/footer HTML with calls to your partials</strong>:</p>
<pre><code class="language-cshtml">@Html.Partial("Partials/NavBar")
...
@RenderBody()
...
@Html.Partial("Partials/Footer")
...
@Html.Partial("Partials/CookieConsent") &lt;!-- (You'll need to add this file, see below) --&gt;
</code></pre>
<hr>
<h3><strong>3. Create the Cookie Consent Partial</strong></h3>
<p><strong>File:</strong> <code inline="">Views/Partials/CookieConsent.cshtml</code></p>
<pre><code class="language-cshtml">@inherits Umbraco.Web.Mvc.UmbracoViewPage

&lt;div class="cookie-consent" id="cookieConsent" style="display:none;position:fixed;bottom:0;width:100%;background:#333;color:#fff;padding:1rem;z-index:1000;"&gt;
    This website uses cookies to ensure you get the best experience.
    &lt;button class="btn btn-primary btn-sm" id="acceptCookies"&gt;Accept&lt;/button&gt;
&lt;/div&gt;
</code></pre>
<hr>
<h3><strong>4. Use Your Layout in Page Templates</strong></h3>
<p>In each template (e.g., <code inline="">Views/Home.cshtml</code>, <code inline="">Views/About.cshtml</code>), set:</p>
<pre><code class="language-cshtml">@{
    Layout = "main.cshtml";
}
</code></pre>
<p>Write your page-specific content below that.</p>
<hr>
<h3><strong>5. Navigation and Footer</strong></h3>
<h4><strong>A. Navigation</strong> (<code inline="">Views/Partials/NavBar.cshtml</code>)</h4>
<p>Enhance if needed to loop through your root nodes, for example:</p>
<pre><code class="language-cshtml">@inherits Umbraco.Web.Mvc.UmbracoViewPage

&lt;nav class="navbar navbar-expand-lg navbar-light bg-light"&gt;
  &lt;a class="navbar-brand" href="/"&gt;@Umbraco.Field("siteName", recursive: true)&lt;/a&gt;
  &lt;button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav"
    aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation"&gt;
    &lt;span class="navbar-toggler-icon"&gt;&lt;/span&gt;
  &lt;/button&gt;
  &lt;div class="collapse navbar-collapse" id="navbarNav"&gt;
    &lt;ul class="navbar-nav ml-auto"&gt;
      @{
          var root = Umbraco.ContentAtRoot().FirstOrDefault();
          if (root != null)
          {
              foreach (var page in root.Children().Where(x =&gt; x.IsVisible()))
              {
                  &lt;li class="nav-item"&gt;
                      &lt;a class="nav-link" href="@page.Url"&gt;@page.Name&lt;/a&gt;
                  &lt;/li&gt;
              }
          }
      }
    &lt;/ul&gt;
  &lt;/div&gt;
&lt;/nav&gt;
</code></pre>
<h4><strong>B. Footer</strong> (<code inline="">Views/Partials/Footer.cshtml</code>)</h4>
<p>Enhance as needed; for example:</p>
<pre><code class="language-cshtml">@inherits Umbraco.Web.Mvc.UmbracoViewPage

&lt;footer class="bg-dark text-light text-center py-4 mt-5"&gt;
    &lt;div&gt;
        &lt;span&gt;&amp;copy; @DateTime.Now.Year @Umbraco.Field("siteName", recursive: true) | All rights reserved.&lt;/span&gt;
    &lt;/div&gt;
    &lt;div&gt;
        &lt;a href="#" class="text-light mx-2"&gt;&lt;i class="fab fa-facebook"&gt;&lt;/i&gt;&lt;/a&gt;
        &lt;a href="#" class="text-light mx-2"&gt;&lt;i class="fab fa-instagram"&gt;&lt;/i&gt;&lt;/a&gt;
        &lt;a href="#" class="text-light mx-2"&gt;&lt;i class="fab fa-twitter"&gt;&lt;/i&gt;&lt;/a&gt;
    &lt;/div&gt;
&lt;/footer&gt;
</code></pre>
<hr>
<h3><strong>6. (Optional) Style Adjustments</strong></h3>
<p>You can keep your CSS in the <code inline="">&lt;style&gt;</code> tag in <code inline="">main.cshtml</code> or add a custom CSS file and link it in the head.</p>
<hr>
<h2><strong>Summary Table (Your Project’s Structure)</strong></h2>

File Location | Purpose
-- | --
Views/main.cshtml | Main layout (“master page”)
Views/Partials/NavBar.cshtml | Navigation bar partial
Views/Partials/Footer.cshtml | Footer partial
Views/Partials/CookieConsent.cshtml | Cookie consent popup partial
Views/Home.cshtml, etc. | Actual page templates


<hr>
<h2><strong>What to Do Next (Step-by-Step, In Your Project):</strong></h2>
<ol>
<li>
<p><strong>Edit <code inline="">main.cshtml</code>:</strong></p>
<ul>
<li>
<p>Add the library references in <code inline="">&lt;head&gt;</code> and before <code inline="">&lt;/body&gt;</code>.</p>
</li>
<li>
<p>Insert <code inline="">@Html.Partial</code> for NavBar, Footer, and CookieConsent in the correct spots.</p>
</li>
</ul>
</li>
<li>
<p><strong>Create <code inline="">CookieConsent.cshtml</code></strong> in <code inline="">/Views/Partials/</code> with the code above.</p>
</li>
<li>
<p><strong>Check NavBar and Footer:</strong></p>
<ul>
<li>
<p>If needed, update their code per examples to support Bootstrap and dynamic site data.</p>
</li>
</ul>
</li>
<li>
<p><strong>Set the Layout</strong> in all page templates (<code inline="">Home.cshtml</code>, <code inline="">About.cshtml</code>, etc.):</p>
<pre><code class="language-cshtml">@{
    Layout = "main.cshtml";
}
</code></pre>
</li>
<li>
<p><strong>Test the site</strong> to make sure the layout, navigation, footer, and cookie consent show as expected.</p>
</li>
</ol>
<hr>

## **Final: `/Views/main.cshtml`**

```cshtml
@inherits Umbraco.Web.Mvc.UmbracoViewPage

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <title>
        @if (Umbraco.Field("title", recursive: true).HasValue())
        {
            @Umbraco.Field("title", recursive: true)
        }
        else
        {
            @Umbraco.Field("siteName", recursive: true)
        }
    </title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    
    <!-- Bootstrap 4 CSS -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" />

    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css?family=Roboto:400,700&display=swap" rel="stylesheet" />

    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css" />

    <style>
        body { font-family: 'Roboto', Arial, sans-serif; }
        .cookie-consent { position: fixed; bottom: 0; width: 100%; background: #333; color: #fff; padding: 1rem; display: none; z-index: 1000; }
        .cookie-consent button { margin-left: 1rem; }
    </style>
    @RenderSection("Head", required: false)
</head>
<body>

    <!-- NAVIGATION -->
    @Html.Partial("Partials/NavBar")

    <!-- PAGE CONTENT -->
    <main class="container my-4">
        @RenderBody()
    </main>

    <!-- FOOTER -->
    @Html.Partial("Partials/Footer")

    <!-- COOKIE CONSENT -->
    @Html.Partial("Partials/CookieConsent")

    <!-- SCRIPTS -->
    <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/js/bootstrap.min.js"></script>
    <script>
        // Cookie Consent Logic
        $(document).ready(function () {
            if (!localStorage.getItem('cookieConsentAccepted')) {
                $('#cookieConsent').fadeIn();
            }
            $('#acceptCookies').on('click', function () {
                localStorage.setItem('cookieConsentAccepted', 'true');
                $('#cookieConsent').fadeOut();
            });
        });
    </script>
    @RenderSection("Scripts", required: false)
</body>
</html>
```

---

## **What Else You Need**

### **1. `/Views/Partials/CookieConsent.cshtml`**

Create this file if it does not exist:

```cshtml
@inherits Umbraco.Web.Mvc.UmbracoViewPage

<div class="cookie-consent" id="cookieConsent">
    This website uses cookies to ensure you get the best experience.
    <button class="btn btn-primary btn-sm" id="acceptCookies">Accept</button>
</div>
```

---

### **2. Link Layout in Pages**

At the top of each of your page templates (e.g., `Home.cshtml`, `About.cshtml`):

```cshtml
@{
    Layout = "main.cshtml";
}
```

---

### **3. NavBar and Footer**

* The partials already exist:

  * `/Views/Partials/NavBar.cshtml`
  * `/Views/Partials/Footer.cshtml`
* Make sure they use Bootstrap classes and pull dynamic data as needed (see earlier examples for dynamic navigation and footer).

---

### **4. Test**

* Start your site.
* You should see:

  * Bootstrap/Font Awesome styling
  * Your navigation and footer
  * Page content in the main container
  * Cookie consent banner on first visit (should disappear on click and not return after reload)

---

## **1. Navigation Partial: `/Views/Partials/NavBar.cshtml`**

### **Checklist for a Good Bootstrap Navigation in Umbraco:**

* Uses Bootstrap 4 markup and classes.
* Loops through **children of the root node** to build top-level navigation.
* Hides nodes not meant for navigation (`IsVisible()`).
* Highlights the current page (optional, but a nice touch).

### **Review/Upgrade Example:**

```cshtml
@inherits Umbraco.Web.Mvc.UmbracoViewPage

<nav class="navbar navbar-expand-lg navbar-light bg-light">
  <a class="navbar-brand" href="/">
    @Umbraco.Field("siteName", recursive: true)
  </a>
  <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav"
    aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
    <span class="navbar-toggler-icon"></span>
  </button>
  <div class="collapse navbar-collapse" id="navbarNav">
    <ul class="navbar-nav ml-auto">
      @{
          var root = Umbraco.ContentAtRoot().FirstOrDefault();
          if (root != null)
          {
              foreach (var page in root.Children().Where(x => x.IsVisible()))
              {
                  var isActive = page.Id == Model.Id ? "active" : "";
                  <li class="nav-item @isActive">
                      <a class="nav-link" href="@page.Url">@page.Name</a>
                  </li>
              }
          }
      }
    </ul>
  </div>
</nav>
```

**What this does:**

* Gets the root node (your homepage or site root).
* Loops through all visible children (i.e., pages set to show in navigation).
* Renders each as a Bootstrap navigation item.
* Adds the `active` class if the item matches the current page.

---

## **2. Footer Partial: `/Views/Partials/Footer.cshtml`**

### **Checklist for a Good Footer:**

* Uses Bootstrap for layout.
* Dynamically displays the site name and current year.
* Optionally links to social networks—ideally, these would be pulled from Site Settings (see earlier tutorial), but can be hard-coded as placeholders.

### **Review/Upgrade Example:**

```cshtml
@inherits Umbraco.Web.Mvc.UmbracoViewPage

<footer class="bg-dark text-light text-center py-4 mt-5">
    <div>
        <span>&copy; @DateTime.Now.Year @Umbraco.Field("siteName", recursive: true) | All rights reserved.</span>
    </div>
    <div>
        <a href="#" class="text-light mx-2"><i class="fab fa-facebook"></i></a>
        <a href="#" class="text-light mx-2"><i class="fab fa-instagram"></i></a>
        <a href="#" class="text-light mx-2"><i class="fab fa-twitter"></i></a>
    </div>
</footer>
```

---

## **3. Does This Adapt to Your Content?**

* **If your content tree is:**

  ```
  Content
  ├─ Home
  ├─ About
  ├─ Contact
  ├─ (others)
  ```

  All pages under root (and set to “Show in navigation”) will **automatically appear in the navigation bar**.
* **The site name** will always pull from the root node (ensure your Home/root node has the `siteName` property).

---

## **How to Test:**

1. **Add pages** in the Content tree, set “Show in navigation.”
2. **Reload the site**—they should appear in the navigation, styled by Bootstrap.
3. **Footer** always shows the current year and site name.
4. **Mobile?** Resize your window—the Bootstrap nav should collapse into a hamburger menu.

---

## **If You Want Dynamic Social Links in Footer:**

Update the footer to pull from your Site Settings node, like this (if you set those up):

```cshtml
@{
    var root = Umbraco.ContentAtRoot().FirstOrDefault();
    var siteSettings = root?.DescendantsOrSelf("siteSettings").FirstOrDefault();
}
<footer class="bg-dark text-light text-center py-4 mt-5">
    <div>
        <span>&copy; @DateTime.Now.Year @Umbraco.Field("siteName", recursive: true) | All rights reserved.</span>
    </div>
    <div>
        @if (siteSettings != null)
        {
            if (!string.IsNullOrWhiteSpace(siteSettings.Value<string>("facebookUrl")))
            {
                <a href="@siteSettings.Value<string>("facebookUrl")" class="text-light mx-2" target="_blank"><i class="fab fa-facebook"></i></a>
            }
            // Repeat for instagramUrl, twitterUrl, etc.
        }
    </div>
</footer>
```

*(Replace `"siteSettings"`, `"facebookUrl"` etc. with your actual Document Type and field aliases)*

---

## **Summary**

* Your current partials **do** adapt to your content tree if they use the above Razor code.
* Bootstrap 4 ensures navigation/footer are responsive and styled.
* The footer and navigation update automatically as you add, remove, or rename nodes in the backoffice.

---

### **Assumptions**

* You have a **Site Settings** Document Type (alias: `siteSettings`) in your Content tree.
* It has fields like:

  * `facebookUrl`
  * `instagramUrl`
  * `twitterUrl`
* The settings node is typically under the root of your Content tree.

---

## **Final `/Views/Partials/Footer.cshtml`**

```cshtml
@inherits Umbraco.Web.Mvc.UmbracoViewPage

@{
    var root = Umbraco.ContentAtRoot().FirstOrDefault();
    var siteSettings = root?.DescendantsOrSelf("siteSettings").FirstOrDefault();
}

<footer class="bg-dark text-light text-center py-4 mt-5">
    <div>
        <span>&copy; @DateTime.Now.Year @Umbraco.Field("siteName", recursive: true) | All rights reserved.</span>
    </div>
    <div>
        @if (siteSettings != null)
        {
            if (!string.IsNullOrWhiteSpace(siteSettings.Value<string>("facebookUrl")))
            {
                <a href="@siteSettings.Value<string>("facebookUrl")" class="text-light mx-2" target="_blank" rel="noopener">
                    <i class="fab fa-facebook"></i>
                </a>
            }
            if (!string.IsNullOrWhiteSpace(siteSettings.Value<string>("instagramUrl")))
            {
                <a href="@siteSettings.Value<string>("instagramUrl")" class="text-light mx-2" target="_blank" rel="noopener">
                    <i class="fab fa-instagram"></i>
                </a>
            }
            if (!string.IsNullOrWhiteSpace(siteSettings.Value<string>("twitterUrl")))
            {
                <a href="@siteSettings.Value<string>("twitterUrl")" class="text-light mx-2" target="_blank" rel="noopener">
                    <i class="fab fa-twitter"></i>
                </a>
            }
        }
    </div>
</footer>
```

---

### **How this works:**

* **Finds the Site Settings node** (`siteSettings`), starting from the root.
* **Checks if each social link is present** (not empty or null).
* **Outputs a link/icon** only if the value exists.
* **Best practice:**

  * Uses `target="_blank"` and `rel="noopener"` for security when opening new tabs.

---

### **Now in Umbraco Backoffice:**

* Go to your **Site Settings** node.
* Enter your Facebook, Instagram, Twitter URLs.
* If a field is empty, its icon won’t appear in the footer.

---

<h2><strong>1. The Basics: How Razor Views Access Content in Umbraco 8</strong></h2>
<h3><strong>A. The Default Model: <code inline="">@Model</code></strong></h3>
<ul>
<li>
<p>In a standard Umbraco Razor view, the <code inline="">@Model</code> variable represents the <strong>current content node</strong> being rendered.</p>
</li>
<li>
<p>By default, <code inline="">@Model</code> is of type <code inline="">Umbraco.Web.Models.RenderModel</code>.</p>
</li>
<li>
<p>The actual content data is stored in <code inline="">@Model.Content</code>, which is of type <code inline="">IPublishedContent</code>.</p>
</li>
</ul>
<h4><strong>Typical access pattern (without Models Builder):</strong></h4>
<pre><code class="language-cshtml">@inherits Umbraco.Web.Mvc.UmbracoViewPage

@{
    var pageTitle = Model.Content.GetPropertyValue("title");
}
&lt;h1&gt;@pageTitle&lt;/h1&gt;
</code></pre>
<p>or using the shortcut:</p>
<pre><code class="language-cshtml">@Umbraco.Field("title")
</code></pre>
<p>Or:</p>
<pre><code class="language-cshtml">@Model.Content.GetValue&lt;string&gt;("title")
</code></pre>
<hr>
<h2><strong>2. The Problem with Dynamic Access</strong></h2>
<ul>
<li>
<p><strong>Dynamic API</strong> (<code inline="">GetPropertyValue</code>, <code inline="">GetValue</code>, <code inline="">Umbraco.Field</code>) is flexible, but:</p>
<ul>
<li>
<p><strong>Error-prone:</strong> Property names are strings (easy to mistype).</p>
</li>
<li>
<p><strong>No compile-time checking or IntelliSense.</strong></p>
</li>
<li>
<p><strong>Refactoring</strong> is harder (renaming fields won’t break code until runtime).</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>3. The Solution: Models Builder (Strongly-Typed Models)</strong></h2>
<p><strong>Umbraco Models Builder</strong> is a code generation tool that turns your document types into C# classes.<br>
With it enabled, you get <strong>strongly-typed models</strong> for your content nodes!</p>
<h3><strong>How it works:</strong></h3>
<ul>
<li>
<p>For every Document Type you define in Umbraco, Models Builder generates a class (e.g., if you have a document type called "HomePage", you get a <code inline="">HomePage</code> class).</p>
</li>
<li>
<p>Each property on your Document Type becomes a property in the class (e.g., <code inline="">public string Title { get; }</code>).</p>
</li>
</ul>
<h3><strong>Benefits:</strong></h3>
<ul>
<li>
<p><strong>IntelliSense</strong> and compile-time checking in Razor views.</p>
</li>
<li>
<p>Easy refactoring.</p>
</li>
<li>
<p>Clearer, cleaner code: <code inline="">@Model.Title</code> vs. <code inline="">@Model.GetValue&lt;string&gt;("title")</code></p>
</li>
</ul>
<hr>
<h2><strong>4. Strongly-Typed Views with Models Builder</strong></h2>
<h3><strong>A. How Do You Use It?</strong></h3>
<ol>
<li>
<p><strong>Enable Models Builder (default in Umbraco 8):</strong></p>
<ul>
<li>
<p>It will generate models in <code inline="">/App_Data/Models/</code> by default.</p>
</li>
<li>
<p>You can also configure it to generate models in a different folder, or use API-only mode.</p>
</li>
</ul>
</li>
<li>
<p><strong>Change Your View to Use the Model:</strong></p>
<ul>
<li>
<p>Instead of inheriting from the generic <code inline="">UmbracoViewPage</code>, inherit from <code inline="">UmbracoViewPage&lt;HomePage&gt;</code> (if your document type is <code inline="">HomePage</code>).</p>
</li>
</ul>
<pre><code class="language-cshtml">@inherits Umbraco.Web.Mvc.UmbracoViewPage&lt;YourNamespace.Models.HomePage&gt;

&lt;h1&gt;@Model.Title&lt;/h1&gt;
&lt;p&gt;@Model.ContentText&lt;/p&gt;
</code></pre>
<ul>
<li>
<p>Here, <code inline="">@Model.ContentText</code> is a <strong>strongly-typed property</strong>, representing the "contentText" property on your "HomePage" document type.</p>
</li>
<li>
<p>If you have a property named "contentText" in the backoffice, Models Builder creates:</p>
<pre><code class="language-csharp">public string ContentText { get; }
</code></pre>
</li>
</ul>
</li>
</ol>
<h3><strong>B. Property Access Comparison Table</strong></h3>

Access Pattern | Example | Compile-Time Safety? | IntelliSense? | Recommended?
-- | -- | -- | -- | --
Dynamic (string key) | @Model.Content.GetValue<string>("foo") | ❌ | ❌ | For quick tests
Umbraco.Field shortcut | @Umbraco.Field("foo") | ❌ | ❌ | For simple cases
Strongly Typed (Models Builder) | @Model.Foo | ✅ | ✅ | ✅


<hr>
<h2><strong>TL;DR</strong></h2>
<ul>
<li>
<p><strong>Models Builder</strong> generates C# classes for your content types for strongly-typed, safer, and easier-to-maintain code.</p>
</li>
<li>
<p>Use <strong><code inline="">@Model.PropertyName</code></strong> instead of <strong><code inline="">@Model.GetValue&lt;string&gt;("propertyName")</code></strong> whenever possible.</p>
</li>
<li>
<p><strong><code inline="">@Model.ContentText</code></strong> is available if your Document Type has a property called <code inline="">contentText</code> and you use the strongly-typed model in your view.</p>
</li>
</ul>
<hr>

<h1><strong>Dynamic Navbar in Umbraco 8 — Step-by-Step</strong></h1>
<hr>
<h2><strong>1. Understand the Content Tree Structure</strong></h2>
<p>In Umbraco, navigation menus are usually based on the <strong>root node’s children</strong>—the main pages at the top of your Content tree.</p>
<p>Example Content tree:</p>
<pre><code>Content
├─ Home (root)
├─ About
├─ Services
├─ Contact
├─ ... (others)
</code></pre>
<p>Only the pages set to <strong>“Show in navigation”</strong> (via <code inline="">IsVisible()</code>) will appear in the navbar.</p>
<hr>
<h2><strong>2. Locate or Create <code inline="">NavBar.cshtml</code></strong></h2>
<p><strong>Location:</strong><br>
<code inline="">/Views/Partials/NavBar.cshtml</code></p>
<hr>
<h2><strong>3. Bootstrap 4 Navbar Razor Code (Dynamic &amp; Responsive)</strong></h2>
<p>Paste or update the following code:</p>
<pre><code class="language-cshtml">@inherits Umbraco.Web.Mvc.UmbracoViewPage

&lt;nav class="navbar navbar-expand-lg navbar-light bg-light"&gt;
    &lt;a class="navbar-brand" href="/"&gt;
        @Umbraco.Field("siteName", recursive: true)
    &lt;/a&gt;
    &lt;button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav"
        aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation"&gt;
        &lt;span class="navbar-toggler-icon"&gt;&lt;/span&gt;
    &lt;/button&gt;
    &lt;div class="collapse navbar-collapse" id="navbarNav"&gt;
        &lt;ul class="navbar-nav ml-auto"&gt;
            @{
                // Get the root node (e.g., Home)
                var root = Umbraco.ContentAtRoot().FirstOrDefault();
                if (root != null)
                {
                    // Loop through each visible child (top-level nav items)
                    foreach (var page in root.Children().Where(x =&gt; x.IsVisible()))
                    {
                        // Add "active" class if this is the current page
                        var isActive = (page.Id == Model.Id) ? "active" : "";
                        &lt;li class="nav-item @isActive"&gt;
                            &lt;a class="nav-link" href="@page.Url"&gt;@page.Name&lt;/a&gt;
                        &lt;/li&gt;
                    }
                }
            }
        &lt;/ul&gt;
    &lt;/div&gt;
&lt;/nav&gt;
</code></pre>
<hr>
<h2><strong>4. Explanation and Best Practices</strong></h2>
<ul>
<li>
<p><strong><code inline="">Umbraco.ContentAtRoot().FirstOrDefault()</code></strong>: Gets the root of your site (usually "Home").</p>
</li>
<li>
<p><strong><code inline="">.Children().Where(x =&gt; x.IsVisible())</code></strong>: Loops only through pages set to show in navigation.</p>
</li>
<li>
<p><strong><code inline="">page.Id == Model.Id</code></strong>: Highlights the current page as active for user feedback.</p>
</li>
<li>
<p><strong><code inline="">@Umbraco.Field("siteName", recursive: true)</code></strong>: Uses your global Site Name for the brand link.</p>
</li>
</ul>
<hr>
<h2><strong>5. Add to Your Master Layout</strong></h2>
<p>In your <code inline="">/Views/main.cshtml</code> (master layout), include the navbar like this:</p>
<pre><code class="language-cshtml">@Html.Partial("Partials/NavBar")
</code></pre>
<hr>
<h2><strong>6. How to Add Dropdowns or More Levels</strong></h2>
<p>For most sites, <strong>top-level navigation is enough</strong>. If you want dropdowns for child pages, add inside the loop:</p>
<pre><code class="language-cshtml">@if (page.Children().Any(x =&gt; x.IsVisible()))
{
    // Render dropdown menu
}
</code></pre>
<p>But keep it simple at first—expand later if you have a lot of subpages.</p>
<hr>
<h2><strong>7. To Update Navigation:</strong></h2>
<ul>
<li>
<p>Just add, rename, or re-order pages in Umbraco’s Content section.</p>
</li>
<li>
<p>Set “Show in navigation” for any page you want in the menu.</p>
</li>
<li>
<p>The navigation updates automatically—<strong>no code changes needed</strong>.</p>
</li>
</ul>
<hr>
<h2><strong>8. Summary Table</strong></h2>

Step | File | Action
-- | -- | --
Dynamic Nav | /Views/Partials/NavBar.cshtml | Use code above for dynamic nav
Add to Layout | /Views/main.cshtml | @Html.Partial("Partials/NavBar")
Control Nav | Umbraco Content section (backoffice) | Use “Show in navigation” toggle


<hr>
<h2><strong>9. Result</strong></h2>
<ul>
<li>
<p><strong>Responsive Bootstrap navbar</strong></p>
</li>
<li>
<p><strong>Reflects real-time Content tree</strong></p>
</li>
<li>
<p><strong>Highlights current page</strong></p>
</li>
<li>
<p><strong>Zero hard-coded links!</strong></p>
</li>
</ul>
<hr>

<h1><strong>Step-by-Step: Cookie Consent with <code inline="">CookieConsent.js</code> in Umbraco 8</strong></h1>
<hr>
<h2><strong>1. Create the Partial for Cookie Consent</strong></h2>
<p><strong>Location:</strong><br>
<code inline="">/Views/Partials/CookieConsent.cshtml</code></p>
<p><strong>Code:</strong></p>
<pre><code class="language-cshtml">@inherits Umbraco.Web.Mvc.UmbracoViewPage

&lt;div class="cookie-consent" id="cookieConsent" style="display:none;position:fixed;bottom:0;width:100%;background:#333;color:#fff;padding:1rem;z-index:1000;"&gt;
    This website uses cookies to ensure you get the best experience.
    &lt;button class="btn btn-primary btn-sm" id="acceptCookies"&gt;Accept&lt;/button&gt;
&lt;/div&gt;
</code></pre>
<hr>
<h2><strong>2. Create the JavaScript File</strong></h2>
<p><strong>Location suggestion:</strong><br>
<code inline="">/wwwroot/js/CookieConsent.js</code><br>
<em>(or wherever you keep your static files; for Umbraco 8, <code inline="">~/js/</code> or <code inline="">/Scripts/</code> is common)</em></p>
<p><strong>Code:</strong></p>
<pre><code class="language-js">// /js/CookieConsent.js

document.addEventListener("DOMContentLoaded", function () {
    // Only show if not previously accepted
    if (!localStorage.getItem('cookieConsentAccepted')) {
        var consent = document.getElementById('cookieConsent');
        if (consent) consent.style.display = "block";
    }
    var acceptBtn = document.getElementById('acceptCookies');
    if (acceptBtn) {
        acceptBtn.addEventListener('click', function () {
            localStorage.setItem('cookieConsentAccepted', 'true');
            var consent = document.getElementById('cookieConsent');
            if (consent) consent.style.display = "none";
        });
    }
});
</code></pre>
<hr>
<h2><strong>3. Reference the Partial and Script in Your Layout</strong></h2>
<p><strong>In <code inline="">/Views/main.cshtml</code>:</strong></p>
<ol>
<li>
<p>Add the partial where you want the popup (usually before <code inline="">&lt;/body&gt;</code>):</p>
<pre><code class="language-cshtml">@Html.Partial("Partials/CookieConsent")
</code></pre>
</li>
<li>
<p><strong>Add the script tag after jQuery/Bootstrap and before <code inline="">&lt;/body&gt;</code>:</strong></p>
<pre><code class="language-html">&lt;script src="https://code.jquery.com/jquery-3.5.1.slim.min.js"&gt;&lt;/script&gt;
&lt;script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js"&gt;&lt;/script&gt;
&lt;script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/js/bootstrap.min.js"&gt;&lt;/script&gt;
&lt;script src="~/js/CookieConsent.js"&gt;&lt;/script&gt;
</code></pre>
<p><em>(Adjust the path to where you put the JS file.)</em></p>
</li>
</ol>
<hr>
<h2><strong>4. Result and Best Practices</strong></h2>
<ul>
<li>
<p>The cookie consent bar appears at the bottom of the page <strong>only if the user hasn’t accepted before</strong>.</p>
</li>
<li>
<p>Clicking <strong>Accept</strong> stores the flag in <code inline="">localStorage</code> and hides the bar.</p>
</li>
<li>
<p>The logic is now modular and can be maintained/extended easily (translations, expiry, etc).</p>
</li>
</ul>
<hr>
<h2><strong>Summary Table</strong></h2>

Step | File/Location | What to Do
-- | -- | --
Partial | /Views/Partials/CookieConsent.cshtml | Create the HTML structure
JS File | /js/CookieConsent.js | Add JS logic for showing/hiding on user action
Reference | /Views/main.cshtml | Add @Html.Partial and <script src=...> tags


<hr>
<h2><strong>Extra</strong></h2>
<ul>
<li>
<p>For full compliance (GDPR, etc.), you may want to link a “Learn more” to your privacy policy, or use a cookie management library in production.</p>
</li>
</ul>
