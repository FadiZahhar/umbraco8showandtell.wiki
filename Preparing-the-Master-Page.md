## 1. Creating "Site Settings" in Umbraco 8

### Step 1: Create a "Site Settings" Document Type

* Go to **Settings > Document Types**.
* Create a new document type:

  * Name: **Site Settings**
  * Alias: `siteSettings`
  * Make it *not* allowed as a root node.
* Add properties you need for global use. Common examples:

  * **Site Logo** (Image Picker)
  * **Footer Text** (Textbox/textarea)
  * **Copyright Notice** (Textbox)
  * **Cookie Message** (Textarea)
  * **Social Links** (Link picker or nested content)

### Step 2: Add a "Site Settings" Node

* In the **Content** section, create a new node of type **Site Settings** as a child (or sibling) to your Home node.
* Fill in all the values you want to display globally.

### Step 3: Access Site Settings from Views

* Use Umbraco’s helper methods to retrieve this node globally (typically by querying for the first node of type `siteSettings`).

```csharp
// _siteSettings = Umbraco.ContentAtRoot().First().Children().First(x => x.ContentType.Alias == "siteSettings");
```

Or, for a small site, you can store the node’s ID in web.config or as a constant.

---

## 2. Adding References to the Master Page

### Step 1: Update the Master Layout (`_Layout.cshtml`)

* Find your `~/Views/Shared/_Layout.cshtml` file (or create it).
* Add references to your CSS and JS here:

```html
<!DOCTYPE html>
<html>
<head>
    @RenderSection("head", false)
    <link rel="stylesheet" href="~/css/main.min.css" />
</head>
<body>
    @RenderBody()
    <script src="~/js/main.min.js"></script>
    @RenderSection("scripts", required: false)
</body>
</html>
```

### Step 2: Reference Site Settings in the Layout

At the top of your layout, add:

```csharp
@inherits Umbraco.Web.Mvc.UmbracoViewPage
@{
    var home = Umbraco.ContentAtRoot().FirstOrDefault();
    var siteSettings = home?.Children.FirstOrDefault(x => x.ContentType.Alias == "siteSettings");
}
```

Now you can use `siteSettings` anywhere in your layout, e.g.

```html
<img src="@siteSettings.Value<IPublishedContent>("siteLogo")?.Url" alt="Site Logo" />
```

---

## 3. Bundling and Minification

### Step 1: Install a Bundling Package (Optional)

* For Umbraco 8, you can use [[Smidge](https://github.com/Shazwazza/Smidge)](https://github.com/Shazwazza/Smidge) for bundling/minification, or pre-bundle assets using Webpack/Gulp/Grunt.

### Step 2: Reference Minified Assets

* In your layout, always reference the `.min.css`/`.min.js` files.
* (If you use Smidge, you can configure and render bundles using Smidge’s helpers in your layout.)



```
    main.cshtml - Main layout view for the HighlyDeveloped.Web application.

    - Inherits from UmbracoViewPage, enabling access to Umbraco content and helpers.
    - Uses ClientDependency.Core.Mvc for managing CSS and JS dependencies.
    - Sets Layout to null, making this a root layout.
    - Retrieves the home page content using Model.AncestorOrSelf<Home>().

    Head Section:
    - Registers external and local CSS files (Bootstrap, Font Awesome, CookieConsent).
    - Registers external and local JS files (jQuery, Popper.js, Bootstrap, Font Awesome, CookieConsent).
    - Uses integrity and crossorigin attributes for CDN resources to enhance security.
    - Renders all required CSS with @Html.RenderCssHere().

    Body Section:
    - Renders the navigation bar via a partial view ("NavBar").
    - Renders the main body content with @RenderBody().
    - Renders the footer via a partial view ("Footer").
    - Displays a cookie consent alert with a call-to-action button.
    - Renders all required JS with @Html.RenderJsHere().

    Note:
    - This layout is designed for use with Umbraco 8 and leverages best practices for dependency management and partial rendering.

```

---

## 4. Adding Site Navigation

### Step 1: Create a Partial View for Navigation

* In **Settings > Partial Views**, create a new partial view called `NavBar.cshtml`.

Example for a top-level navigation:


    Renders a responsive navigation bar using Bootstrap classes.
    - Inherits from UmbracoViewPage to access Umbraco content features.
    - Retrieves the home page node using Model.AncestorOrSelf<Home>().
    - Iterates through the direct children of the home page to generate navigation links.
    - Each child page is rendered as a navigation item with its name and URL.
    - The navigation bar is styled with Bootstrap's dark theme and is mobile-friendly with a collapsible menu.

```csharp
@inherits Umbraco.Web.Mvc.UmbracoViewPage
@{
    var homePage = Model.AncestorOrSelf<Home>();
}
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <div class="container">
        <a class="navbar-brand" href="#">Navbar</a>
        <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav ml-auto">

                @foreach (var page in homePage.Children)
                {
                    <li class="nav-item">
                        <a class="nav-link" href="@page.Url">@page.Name</a>
                    </li>
                }
                
            </ul>
        </div>
    </div>
</nav>
```

### Step 2: Render Navigation Partial in Layout

* In `main.cshtml`, place:

```csharp
@Html.Partial("_Navigation")
```

where you want the navigation menu to appear.

---

## 5. Make Navigation Dynamic (Multi-level)

For dropdowns or submenus, extend the logic:

```csharp
<ul>
@foreach (var item in menuItems)
{
    <li>
        <a href="@item.Url">@item.Name</a>
        @{
            var children = item.Children.Where(x => x.IsVisible());
            if(children.Any())
            {
                <ul>
                    @foreach (var child in children)
                    {
                        <li><a href="@child.Url">@child.Name</a></li>
                    }
                </ul>
            }
        }
    </li>
}
</ul>
```

---

## 6. Refactor Navigation as a Partial View

* Keep all navigation logic in `_Navigation.cshtml`.
* Optionally, add parameters (with `@model`) to control how deep the nav goes, styling, etc.

---

## 7. Add the Footer as a Partial View

### Step 1: Create `_Footer.cshtml`

* In Partial Views, create `_Footer.cshtml`.
* Use site settings, e.g.:

```csharp
@inherits Umbraco.Web.Mvc.UmbracoViewPage
@{
    var home = Umbraco.ContentAtRoot().FirstOrDefault();
    var siteSettings = home?.Children.FirstOrDefault(x => x.ContentType.Alias == "siteSettings");
}
<footer>
    <p>@siteSettings.Value("footerText")</p>
    <p>&copy; @DateTime.Now.Year @siteSettings.Value("copyrightNotice")</p>
</footer>
```

### Step 2: Render the Footer

* In `_Layout.cshtml`:

```csharp
@Html.Partial("_Footer")
```

---

## 8. Add a Cookie Consent Banner

### Step 1: Add Cookie Consent HTML

* In your layout, above the closing `</body>` tag:

```html
<div id="cookieConsent" style="display:none;position:fixed;bottom:0;width:100%;background:#222;color:#fff;padding:1rem;text-align:center;z-index:999;">
    @siteSettings.Value("cookieMessage") ?? "This website uses cookies to ensure you get the best experience."
    <button onclick="acceptCookies()" style="margin-left:10px;">Accept</button>
</div>
```

### Step 2: Add JS to Handle Consent

```html
<script>
function acceptCookies() {
    document.getElementById('cookieConsent').style.display = 'none';
    document.cookie = "cookieAccepted=true; path=/; max-age=31536000";
}
window.onload = function() {
    if (!document.cookie.includes('cookieAccepted=true')) {
        document.getElementById('cookieConsent').style.display = 'block';
    }
}
</script>
```

You can move the script to your `main.min.js` for better bundling.

---

## 9. Review and Test

* Make sure all partials are rendering as expected.
* Test the site settings, navigation, and cookie consent.
* Check responsive behavior.

---

## Summary Table

| Feature               | File/Location                   | Description                   |
| --------------------- | ------------------------------- | ----------------------------- |
| Site Settings         | Document Type + Node            | Global values for the site    |
| Master Page           | `/Views/Shared/_Layout.cshtml`  | CSS/JS references, nav/footer |
| Bundling/Minification | Bundling tool or minified files | Performance optimization      |
| Dynamic Navigation    | Partial View `_Navigation`      | Dynamic, multi-level nav menu |
| Footer                | Partial View `_Footer`          | Shared site footer            |
| Cookie Consent        | Layout + JS                     | Cookie message with "Accept"  |

---

<p>Here’s what I found in your archive:</p>
<p><strong>Root:</strong></p>
<ul>
<li>
<p><code inline="">Web.config</code></p>
</li>
<li>
<p><code inline="">Web.Debug.config</code></p>
</li>
<li>
<p><code inline="">Web.Release.config</code></p>
</li>
</ul>
<p><strong>Views:</strong></p>
<ul>
<li>
<p><code inline="">About.cshtml</code></p>
</li>
<li>
<p><code inline="">main.cshtml</code></p>
</li>
<li>
<p><code inline="">Home.cshtml</code></p>
</li>
<li>
<p><code inline="">Web.config</code> (for views)</p>
</li>
<li>
<p><code inline="">Partials/NavBar.cshtml</code></p>
</li>
<li>
<p><code inline="">Partials/Footer.cshtml</code></p>
</li>
<li>
<p><code inline="">Partials/Grid/…</code> (various editors for grid layout)</p>
</li>
</ul>
<p>This is a classic Umbraco 8/MVC project structure.<br>
<strong>Now I’ll analyze the code inside your layout, navigation, and footer partials, then provide tailored implementation steps.</strong></p>
<hr>
<h3>1. <strong>Master Page Layout (<code inline="">main.cshtml</code>)</strong></h3>
<p>Let’s review your main layout to understand how scripts, styles, navigation, and footer are referenced.</p>

<p><strong>Your <code inline="">main.cshtml</code> layout</strong> is already using Umbraco's <code inline="">ClientDependency</code> for script and CSS bundling and minification.<br>
It pulls in Bootstrap, Font Awesome, a CookieConsent stylesheet, and all the JS via <code inline="">Html.RequiresCss</code> and <code inline="">Html.RequiresJs</code>.<br>
The layout starts with:</p>
<pre><code class="language-csharp">@inherits Umbraco.Web.Mvc.UmbracoViewPage
@using ClientDependency.Core.Mvc
@{
    Layout = null;
    var homePage = Model.AncestorOrSelf&lt;Home&gt;();
}
</code></pre>
<p>And then bundles styles/scripts in the <code inline="">&lt;head&gt;</code>.</p>
<hr>
<h3>2. <strong>Navigation Partial (<code inline="">Views/Partials/NavBar.cshtml</code>)</strong></h3>
<p>Let’s review how navigation is generated.</p>

<p><strong>Your navigation partial (<code inline="">NavBar.cshtml</code>)</strong> dynamically lists all children of the home page as menu items:</p>
<pre><code class="language-csharp">@foreach (var page in homePage.Children)
{
    &lt;li class="nav-item"&gt;
        &lt;a class="nav-link" href="@page.Url"&gt;@page.Name&lt;/a&gt;
    &lt;/li&gt;
}
</code></pre>
<p>This means your navigation will update automatically based on the child pages of your Home node—<strong>already dynamic!</strong></p>
<hr>
<h3>3. <strong>Footer Partial (<code inline="">Views/Partials/Footer.cshtml</code>)</strong></h3>
<p>Let’s check your footer for global, editable values or placeholders for future site settings.</p>

<p>Your <strong>Footer partial</strong> is simple—static social links and a copyright notice:</p>
<pre><code class="language-html">&lt;ul class="list-inline-item"&gt;
    &lt;li class="list-inline-item"&gt;
        &lt;a href="https://twitter.com/hdeveloped" ...&gt;
            &lt;i class="fab fa-twitter fa-2x text-white"&gt;&lt;/i&gt;
        &lt;/a&gt;
    &lt;/li&gt;
&lt;/ul&gt;
&lt;p class="text-white"&gt;Copyright &amp;copy; @DateTime.Now.Year Highly Developed&lt;/p&gt;
</code></pre>
<p>It <strong>could easily be improved</strong> to pull values (like copyright, social links, or footer text) from Site Settings.</p>
<hr>
<h3>4. <strong>Cookie Consent</strong></h3>
<p>You reference <code inline="">/css/CookieConsent.css</code> and probably include cookie consent logic via a script in your assets.<br>
I'll show you how to make sure this works, and how to pull its message from Site Settings.</p>
<hr>
<h2>Now, Here’s a Tailored Step-by-Step Guide <strong>(Based on Your Current Code)</strong></h2>
<hr>
<h2><strong>Step 1: Create "Site Settings" for Global Values</strong></h2>
<p><strong>a. In Umbraco Backoffice:</strong></p>
<ul>
<li>
<p>Create a <strong>Site Settings</strong> document type (not allowed at root).</p>
<ul>
<li>
<p>Add properties:</p>
<ul>
<li>
<p><strong>Footer Text</strong> (Textbox)</p>
</li>
<li>
<p><strong>Copyright Notice</strong> (Textbox)</p>
</li>
<li>
<p><strong>Cookie Message</strong> (Textarea)</p>
</li>
<li>
<p><strong>Social Links</strong> (e.g. Nested Content or Multinode Picker)</p>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p>In Content, add a Site Settings node under Home.</p>
</li>
</ul>
<hr>
<h2><strong>Step 2: Access Site Settings in Your Views</strong></h2>
<p><strong>At the top of <code inline="">main.cshtml</code>, <code inline="">NavBar.cshtml</code>, and <code inline="">Footer.cshtml</code>, add:</strong></p>
<pre><code class="language-csharp">@{
    var homePage = Model.AncestorOrSelf&lt;Home&gt;();
    var siteSettings = homePage.Children.FirstOrDefault(x =&gt; x.ContentType.Alias == "siteSettings");
}
</code></pre>
<p>You can now use <code inline="">siteSettings.Value&lt;string&gt;("propertyAlias")</code> to output values.</p>
<hr>
<h2><strong>Step 3: Make Footer Dynamic</strong></h2>
<p><strong>Edit <code inline="">Footer.cshtml</code> to use Site Settings:</strong></p>
<pre><code class="language-csharp">@inherits Umbraco.Web.Mvc.UmbracoViewPage
@{
    var homePage = Model.AncestorOrSelf&lt;Home&gt;();
    var siteSettings = homePage.Children.FirstOrDefault(x =&gt; x.ContentType.Alias == "siteSettings");
}
&lt;footer class="bg-dark"&gt;
    &lt;div class="container"&gt;
        &lt;div class="row"&gt;
            &lt;div class="col text-center py-4"&gt;
                &lt;!-- Example Social Links Loop --&gt;
                &lt;ul class="list-inline-item"&gt;
                    @* Loop through social links if configured *@
                    @{
                        var socials = siteSettings?.Value&lt;IEnumerable&lt;IPublishedElement&gt;&gt;("socialLinks");
                        if (socials != null) {
                            foreach(var link in socials) {
                                &lt;li class="list-inline-item"&gt;
                                    &lt;a href="@link.Value("url")" target="_blank" title="@link.Value("name")"&gt;
                                        &lt;i class="@link.Value("iconClass") fa-2x text-white"&gt;&lt;/i&gt;
                                    &lt;/a&gt;
                                &lt;/li&gt;
                            }
                        }
                    }
                &lt;/ul&gt;
                &lt;p class="text-white"&gt;
                  @siteSettings?.Value("footerText")&lt;br/&gt;
                  &amp;copy; @DateTime.Now.Year @siteSettings?.Value("copyrightNotice")
                &lt;/p&gt;
            &lt;/div&gt;
        &lt;/div&gt;
    &lt;/div&gt;
&lt;/footer&gt;
</code></pre>
<p><em>Adjust the property aliases to match your Site Settings setup.</em></p>
<hr>
<h2><strong>Step 4: Add Site Settings Reference to Layout</strong></h2>
<p>In your <strong><code inline="">main.cshtml</code></strong>, you already include all scripts/styles via <code inline="">Html.RequiresCss/Js</code> (bundling &amp; minification are handled by Umbraco’s ClientDependency out of the box).<br>
Just ensure you always retrieve <code inline="">siteSettings</code> as above, to make it available everywhere.</p>
<hr>
<h2><strong>Step 5: Cookie Consent from Site Settings</strong></h2>
<p>At the bottom of your <strong><code inline="">main.cshtml</code></strong> (just before <code inline="">&lt;/body&gt;</code>), add:</p>
<pre><code class="language-csharp">&lt;div id="cookieConsent" style="display:none;position:fixed;bottom:0;width:100%;background:#222;color:#fff;padding:1rem;text-align:center;z-index:999;"&gt;
    @siteSettings?.Value("cookieMessage") ?? "This website uses cookies to ensure you get the best experience."
    &lt;button onclick="acceptCookies()" style="margin-left:10px;"&gt;Accept&lt;/button&gt;
&lt;/div&gt;
&lt;script&gt;
function acceptCookies() {
    document.getElementById('cookieConsent').style.display = 'none';
    document.cookie = "cookieAccepted=true; path=/; max-age=31536000";
}
window.onload = function() {
    if (!document.cookie.includes('cookieAccepted=true')) {
        document.getElementById('cookieConsent').style.display = 'block';
    }
}
&lt;/script&gt;
</code></pre>
<p><strong>Link your <code inline="">CookieConsent.css</code> for styling.</strong></p>
<hr>
<h2><strong>Step 6: Navigation Refactoring (Dynamic &amp; Multi-level)</strong></h2>
<p><strong>Your <code inline="">NavBar.cshtml</code> is already dynamic.</strong><br>
To support sub-menus, you can enhance the loop:</p>
<pre><code class="language-csharp">@foreach (var page in homePage.Children)
{
    &lt;li class="nav-item @(page.Children.Any() ? "dropdown" : "")"&gt;
        &lt;a class="nav-link @(page.Children.Any() ? "dropdown-toggle" : "")" 
           href="@page.Url"
           @(page.Children.Any() ? "data-toggle=\"dropdown\"" : "")&gt;
            @page.Name
        &lt;/a&gt;
        @if(page.Children.Any()) {
            &lt;div class="dropdown-menu"&gt;
                @foreach(var child in page.Children) {
                    &lt;a class="dropdown-item" href="@child.Url"&gt;@child.Name&lt;/a&gt;
                }
            &lt;/div&gt;
        }
    &lt;/li&gt;
}
</code></pre>
<hr>
<h2><strong>Step 7: Bundling &amp; Minification</strong></h2>
<p>Already implemented via <code inline="">Html.RequiresCss/Js</code> with ClientDependency!<br>
To add your own assets, use:</p>
<pre><code class="language-csharp">Html.RequiresCss("/css/custom.min.css");
Html.RequiresJs("/js/custom.min.js");
</code></pre>
<hr>
<h2><strong>Summary Table (Specific to Your Code)</strong></h2>

Task | Where | Code/Logic
-- | -- | --
Site Settings Doc Type | Backoffice | Contains global values for use in all partials
Site Settings in Views | Top of each Partial/Layout | var siteSettings = ...
Dynamic Navigation | NavBar.cshtml | @foreach (var page in homePage.Children)
Dynamic Footer | Footer.cshtml | Use siteSettings properties for copyright/socials
Cookie Consent | main.cshtml (bottom) | Use siteSettings + JS for banner
Bundling/Minification | main.cshtml | Html.RequiresCss/Js (ClientDependency)


