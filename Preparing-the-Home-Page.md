
<h1>Umbraco 8: Building a Modern Site with Hero, CTA, News, and Twitter Integration</h1>
<h2><strong>Step 1: Define Your Document Types</strong></h2>
<h3><strong>1. Home</strong></h3>
<p>Properties:</p>
<ul>
<li>
<p><strong>heroHeading</strong>: Textstring</p>
</li>
<li>
<p><strong>heroSubheading</strong>: Textstring</p>
</li>
<li>
<p><strong>heroBackgroundImage</strong>: Media Picker</p>
</li>
<li>
<p><strong>callToActionText</strong>: Textstring</p>
</li>
<li>
<p><strong>callToActionButtonText</strong>: Textstring</p>
</li>
<li>
<p><strong>callToActionButtonUrl</strong>: Textstring or Content Picker</p>
</li>
<li>
<p><strong>mainNews</strong>: Multinode Picker (NewsArticle)</p>
</li>
<li>
<p><strong>mainTweets</strong>: Textstring (for Twitter handle, e.g. "highlydeveloped")</p>
</li>
<li>
<p>Add other global fields as needed (e.g., Site Settings node as discussed earlier).</p>
</li>
</ul>
<h3><strong>2. NewsArticle</strong></h3>
<p>Properties:</p>
<ul>
<li>
<p><strong>title</strong>: Textstring</p>
</li>
<li>
<p><strong>summary</strong>: Textbox</p>
</li>
<li>
<p><strong>bodyText</strong>: Richtext Editor</p>
</li>
<li>
<p><strong>publishDate</strong>: Date Picker</p>
</li>
<li>
<p><strong>thumbnail</strong>: Media Picker</p>
</li>
</ul>
<h3><strong>3. (Optional) Site Settings</strong></h3>
<p>Properties for global use, as before.</p>
<hr>
<h2><strong>Step 2: Partial Views Overview</strong></h2>
<p><strong>In <code inline="">/Views/Partials/</code></strong> you’ll use:</p>
<ul>
<li>
<p><strong>Hero.cshtml</strong>: renders hero section</p>
</li>
<li>
<p><strong>Call To Action.cshtml</strong>: renders CTA area</p>
</li>
<li>
<p><strong>Latest News.cshtml</strong>: renders news summary/listing</p>
</li>
<li>
<p><strong>Latest Tweets.cshtml</strong>: renders Twitter feed (could use embed or API)</p>
</li>
<li>
<p><strong>Footer.cshtml</strong>, <strong>NavBar.cshtml</strong></p>
</li>
</ul>
<hr>
<h2><strong>Step 3: Build the Hero Partial View</strong></h2>
<p><strong>Hero.cshtml:</strong></p>
<pre><code class="language-csharp">@inherits Umbraco.Web.Mvc.UmbracoViewPage
@{
    var heading = Model.Value&lt;string&gt;("heroHeading");
    var subheading = Model.Value&lt;string&gt;("heroSubheading");
    var backgroundImage = Model.Value&lt;IPublishedContent&gt;("heroBackgroundImage");
}
&lt;section class="hero" style="background-image:url('@backgroundImage?.Url()');"&gt;
    &lt;div class="container text-center text-white"&gt;
        &lt;h1&gt;@heading&lt;/h1&gt;
        &lt;p class="lead"&gt;@subheading&lt;/p&gt;
    &lt;/div&gt;
&lt;/section&gt;
</code></pre>
<p><strong>Usage:</strong><br>
In <code inline="">Home.cshtml</code>, render the partial:</p>
<pre><code class="language-csharp">@Html.Partial("Partials/Hero", Model)
</code></pre>
<hr>
<h2><strong>Step 4: Build the Call To Action Partial View</strong></h2>
<p><strong>Call To Action.cshtml:</strong></p>
<pre><code class="language-csharp">@inherits Umbraco.Web.Mvc.UmbracoViewPage
@{
    var text = Model.Value&lt;string&gt;("callToActionText");
    var buttonText = Model.Value&lt;string&gt;("callToActionButtonText");
    var buttonUrl = Model.Value&lt;string&gt;("callToActionButtonUrl");
}
&lt;section class="cta text-center my-5"&gt;
    &lt;p class="lead"&gt;@text&lt;/p&gt;
    @if (!string.IsNullOrEmpty(buttonText) &amp;&amp; !string.IsNullOrEmpty(buttonUrl)) {
        &lt;a href="@buttonUrl" class="btn btn-primary"&gt;@buttonText&lt;/a&gt;
    }
&lt;/section&gt;
</code></pre>
<p><strong>Usage:</strong><br>
In <code inline="">Home.cshtml</code>, render the partial:</p>
<pre><code class="language-csharp">@Html.Partial("Partials/Call To Action", Model)
</code></pre>
<hr>
<h2><strong>Step 5: News Listing and Detail</strong></h2>
<ul>
<li>
<p><code inline="">NewsArticles.cshtml</code>: lists news using a filter or just a loop through all NewsArticle children.</p>
</li>
<li>
<p><code inline="">NewsArticle.cshtml</code>: displays the full content of a single article.</p>
</li>
<li>
<p><code inline="">Latest News.cshtml</code> (partial): shows a news summary (last 3 or 5 articles).</p>
</li>
</ul>
<p>Example for Latest News:</p>
<pre><code class="language-csharp">@inherits Umbraco.Web.Mvc.UmbracoViewPage
@{
    var news = Model.Root().DescendantsOrSelfOfType("newsArticle")
        .OrderByDescending(x =&gt; x.Value&lt;DateTime&gt;("publishDate"))
        .Take(3);
}
&lt;section class="latest-news"&gt;
    &lt;h2&gt;Latest News&lt;/h2&gt;
    &lt;ul&gt;
    @foreach (var article in news) {
        &lt;li&gt;
            &lt;a href="@article.Url"&gt;@article.Value("title")&lt;/a&gt;
            &lt;p&gt;@article.Value("summary")&lt;/p&gt;
            &lt;small&gt;@article.Value&lt;DateTime&gt;("publishDate"):d&lt;/small&gt;
        &lt;/li&gt;
    }
    &lt;/ul&gt;
&lt;/section&gt;
</code></pre>
<p><strong>Usage:</strong></p>
<pre><code class="language-csharp">@Html.Partial("Partials/Latest News", Model)
</code></pre>
<hr>
<h2><strong>Step 6: Embedding a Twitter Timeline</strong></h2>
<p><strong>a) Easiest: Twitter Widget/Embed</strong></p>
<ul>
<li>
<p>In the partial or where you want the timeline, add:</p>
</li>
</ul>
<pre><code class="language-html">&lt;a class="twitter-timeline" data-height="400" href="https://twitter.com/highlydeveloped?ref_src=twsrc%5Etfw"&gt;Tweets by Highly Developed&lt;/a&gt;
&lt;script async src="https://platform.twitter.com/widgets.js" charset="utf-8"&gt;&lt;/script&gt;
</code></pre>
<p>Or make it dynamic:</p>
<pre><code class="language-csharp">@{
    var twitterHandle = Model.Value&lt;string&gt;("mainTweets") ?? "highlydeveloped";
}
&lt;a class="twitter-timeline" data-height="400" href="https://twitter.com/@twitterHandle?ref_src=twsrc%5Etfw"&gt;Tweets by @twitterHandle&lt;/a&gt;
&lt;script async src="https://platform.twitter.com/widgets.js" charset="utf-8"&gt;&lt;/script&gt;
</code></pre>
<ul>
<li>
<p>Place this in <code inline="">Latest Tweets.cshtml</code> and render it in your layout or Home page.</p>
</li>
</ul>
<hr>
<p><strong>b) Twitter Macro (Umbraco MacroPartial)</strong></p>
<p>Your file: <code inline="">MacroPartials/Get Latest Tweets.cshtml</code></p>
<p>You can register this as a Macro in the Umbraco backoffice:</p>
<ul>
<li>
<p>Go to <strong>Settings → Partial View Macro Files</strong></p>
</li>
<li>
<p>Create new Macro, pick <code inline="">Get Latest Tweets</code></p>
</li>
<li>
<p>Add parameters as needed (<code inline="">twitterHandle</code>, count, etc.)</p>
</li>
<li>
<p>Insert the macro in an RTE or template:</p>
<pre><code class="language-csharp">@Umbraco.RenderMacro("GetLatestTweets", new { twitterHandle = "highlydeveloped" })
</code></pre>
</li>
</ul>
<hr>
<p><strong>c) Twitter API Integration (Advanced/Optional)</strong></p>
<p>If you want to call Twitter’s API and render tweets dynamically, you need:</p>
<ol>
<li>
<p>A backend C# service to fetch tweets using Twitter API (requires bearer token and setup)</p>
</li>
<li>
<p>A Partial View to render the fetched tweets</p>
</li>
<li>
<p>Ideally, a caching layer to avoid hitting API limits</p>
</li>
</ol>
<p>You can use <a href="https://github.com/linvi/Tweetinvi">Tweetinvi</a> NuGet package.</p>
<p><strong>Example (pseudo-code, you’ll need to secure keys):</strong></p>
<pre><code class="language-csharp">@functions {
    IEnumerable&lt;string&gt; GetTweets(string handle) {
        // Use Tweetinvi or HttpClient to call Twitter API and parse JSON results
        // Return a list of tweet texts or objects
    }
}
@{
    var tweets = GetTweets("highlydeveloped");
}
&lt;ul&gt;
@foreach(var tweet in tweets) {
    &lt;li&gt;@tweet&lt;/li&gt;
}
&lt;/ul&gt;
</code></pre>
<p>For production, put all API logic in a C# service/controller, not Razor, and cache the results!</p>
<hr>
<h2><strong>Step 7: Render Everything in Home.cshtml</strong></h2>
<pre><code class="language-csharp">@Html.Partial("Partials/Hero", Model)
@Html.Partial("Partials/Call To Action", Model)
@Html.Partial("Partials/Latest News", Model)
@Html.Partial("Partials/Latest Tweets", Model) &lt;!-- Embed or macro as above --&gt;
</code></pre>
<hr>
<h2><strong>Summary Table</strong></h2>

Area | Document Type | Partial View | Example Usage
-- | -- | -- | --
Hero | Home | Partials/Hero | @Html.Partial("Partials/Hero", Model)
Call to Action | Home | Partials/Call To Action | @Html.Partial("Partials/Call To Action", Model)
News | NewsArticle | Partials/Latest News | @Html.Partial("Partials/Latest News", Model)
Twitter | Home | Partials/Latest TweetsMacroPartials/Get Latest Tweets | @Html.Partial("Partials/Latest Tweets", Model) or @Umbraco.RenderMacro("GetLatestTweets")


<hr>
<h2><strong>Conclusion</strong></h2>
<p>With these steps and partials, you can create a modular Umbraco 8 website with a dynamic hero section, call-to-action, news, and real-time Twitter integration.<br>
This makes your site easy to manage, scalable, and interactive for visitors.</p>
<hr>
<p><strong>Would you like me to provide actual code samples for Twitter API integration, or focus more on backoffice/Umbraco Macro setup for Twitter?</strong><br>
Or do you want a detailed step-by-step for any specific partial (news, hero, Twitter)? Just ask!</p></body></html>Perfect! I’ll extract your `Views.zip`, analyze your actual Razor views, and provide a full **step-by-step Umbraco 8 tutorial**.
The tutorial will cover:

* Document Types to create in Umbraco
* Required Partial Views (with a focus on Hero, Call To Action, News, Twitter)
* Twitter:

  * Embedded timeline
  * Macro usage
  * API call basics
  * Rendering tweets

Let’s start by extracting and reviewing your files.


Your `Views` folder contains these relevant files:

* **main.cshtml**: main layout
* **Home.cshtml, About.cshtml**
* **NewsArticles.cshtml, NewsArticle.cshtml**: news listing/detail
* **Partials/**:

  * **Hero.cshtml**
  * **Call To Action.cshtml**
  * **Footer.cshtml**
  * **Latest News.cshtml**
  * **NavBar.cshtml**
  * **Latest Tweets.cshtml**
* **MacroPartials/Get Latest Tweets.cshtml**: Twitter macro
* Grid/Editors and more

Let’s map out the full step-by-step tutorial you requested, referencing the real files and focusing on best practices for Umbraco 8.

---

# Umbraco 8: Building a Modern Site with Hero, CTA, News, and Twitter Integration

## **Step 1: Define Your Document Types**

### **1. Home**

Properties:

* **heroHeading**: Textstring
* **heroSubheading**: Textstring
* **heroBackgroundImage**: Media Picker
* **callToActionText**: Textstring
* **callToActionButtonText**: Textstring
* **callToActionButtonUrl**: Textstring or Content Picker
* **mainNews**: Multinode Picker (NewsArticle)
* **mainTweets**: Textstring (for Twitter handle, e.g. "highlydeveloped")
* Add other global fields as needed (e.g., Site Settings node as discussed earlier).

### **2. NewsArticle**

Properties:

* **title**: Textstring
* **summary**: Textbox
* **bodyText**: Richtext Editor
* **publishDate**: Date Picker
* **thumbnail**: Media Picker

### **3. (Optional) Site Settings**

Properties for global use, as before.

---

## **Step 2: Partial Views Overview**

**In `/Views/Partials/`** you’ll use:

* **Hero.cshtml**: renders hero section
* **Call To Action.cshtml**: renders CTA area
* **Latest News.cshtml**: renders news summary/listing
* **Latest Tweets.cshtml**: renders Twitter feed (could use embed or API)
* **Footer.cshtml**, **NavBar.cshtml**

---

## **Step 3: Build the Hero Partial View**

**Hero.cshtml:**

```csharp
@inherits Umbraco.Web.Mvc.UmbracoViewPage
@{
    var heading = Model.Value<string>("heroHeading");
    var subheading = Model.Value<string>("heroSubheading");
    var backgroundImage = Model.Value<IPublishedContent>("heroBackgroundImage");
}
<section class="hero" style="background-image:url('@backgroundImage?.Url()');">
    <div class="container text-center text-white">
        <h1>@heading</h1>
        <p class="lead">@subheading</p>
    </div>
</section>
```

**Usage:**
In `Home.cshtml`, render the partial:

```csharp
@Html.Partial("Partials/Hero", Model)
```

---

## **Step 4: Build the Call To Action Partial View**

**Call To Action.cshtml:**

```csharp
@inherits Umbraco.Web.Mvc.UmbracoViewPage
@{
    var text = Model.Value<string>("callToActionText");
    var buttonText = Model.Value<string>("callToActionButtonText");
    var buttonUrl = Model.Value<string>("callToActionButtonUrl");
}
<section class="cta text-center my-5">
    <p class="lead">@text</p>
    @if (!string.IsNullOrEmpty(buttonText) && !string.IsNullOrEmpty(buttonUrl)) {
        <a href="@buttonUrl" class="btn btn-primary">@buttonText</a>
    }
</section>
```

**Usage:**
In `Home.cshtml`, render the partial:

```csharp
@Html.Partial("Partials/Call To Action", Model)
```

---

## **Step 5: News Listing and Detail**

* `NewsArticles.cshtml`: lists news using a filter or just a loop through all NewsArticle children.
* `NewsArticle.cshtml`: displays the full content of a single article.
* `Latest News.cshtml` (partial): shows a news summary (last 3 or 5 articles).

Example for Latest News:

```csharp
@inherits Umbraco.Web.Mvc.UmbracoViewPage
@{
    var news = Model.Root().DescendantsOrSelfOfType("newsArticle")
        .OrderByDescending(x => x.Value<DateTime>("publishDate"))
        .Take(3);
}
<section class="latest-news">
    <h2>Latest News</h2>
    <ul>
    @foreach (var article in news) {
        <li>
            <a href="@article.Url">@article.Value("title")</a>
            <p>@article.Value("summary")</p>
            <small>@article.Value<DateTime>("publishDate"):d</small>
        </li>
    }
    </ul>
</section>
```

**Usage:**

```csharp
@Html.Partial("Partials/Latest News", Model)
```

---

## **Step 6: Embedding a Twitter Timeline**

**a) Easiest: Twitter Widget/Embed**

* In the partial or where you want the timeline, add:

```html
<a class="twitter-timeline" data-height="400" href="https://twitter.com/highlydeveloped?ref_src=twsrc%5Etfw">Tweets by Highly Developed</a>
<script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>
```

Or make it dynamic:

```csharp
@{
    var twitterHandle = Model.Value<string>("mainTweets") ?? "highlydeveloped";
}
<a class="twitter-timeline" data-height="400" href="https://twitter.com/@twitterHandle?ref_src=twsrc%5Etfw">Tweets by @twitterHandle</a>
<script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>
```

* Place this in `Latest Tweets.cshtml` and render it in your layout or Home page.

---

**b) Twitter Macro (Umbraco MacroPartial)**

Your file: `MacroPartials/Get Latest Tweets.cshtml`

You can register this as a Macro in the Umbraco backoffice:

* Go to **Settings → Partial View Macro Files**
* Create new Macro, pick `Get Latest Tweets`
* Add parameters as needed (`twitterHandle`, count, etc.)
* Insert the macro in an RTE or template:

  ```csharp
  @Umbraco.RenderMacro("GetLatestTweets", new { twitterHandle = "highlydeveloped" })
  ```

---

**c) Twitter API Integration (Advanced/Optional)**

If you want to call Twitter’s API and render tweets dynamically, you need:

1. A backend C# service to fetch tweets using Twitter API (requires bearer token and setup)
2. A Partial View to render the fetched tweets
3. Ideally, a caching layer to avoid hitting API limits

You can use [[Tweetinvi](https://github.com/linvi/Tweetinvi)](https://github.com/linvi/Tweetinvi) NuGet package.

**Example (pseudo-code, you’ll need to secure keys):**

```csharp
@functions {
    IEnumerable<string> GetTweets(string handle) {
        // Use Tweetinvi or HttpClient to call Twitter API and parse JSON results
        // Return a list of tweet texts or objects
    }
}
@{
    var tweets = GetTweets("highlydeveloped");
}
<ul>
@foreach(var tweet in tweets) {
    <li>@tweet</li>
}
</ul>
```

For production, put all API logic in a C# service/controller, not Razor, and cache the results!

---

## **Step 7: Render Everything in Home.cshtml**

```csharp
@Html.Partial("Partials/Hero", Model)
@Html.Partial("Partials/Call To Action", Model)
@Html.Partial("Partials/Latest News", Model)
@Html.Partial("Partials/Latest Tweets", Model) <!-- Embed or macro as above -->
```

---

## **Summary Table**

| Area           | Document Type | Partial View                                              | Example Usage                                                                             |
| -------------- | ------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Hero           | Home          | Partials/Hero                                             | @Html.Partial("Partials/Hero", Model)                                                     |
| Call to Action | Home          | Partials/Call To Action                                   | @Html.Partial("Partials/Call To Action", Model)                                           |
| News           | NewsArticle   | Partials/Latest News                                      | @Html.Partial("Partials/Latest News", Model)                                              |
| Twitter        | Home          | Partials/Latest Tweets<br>MacroPartials/Get Latest Tweets | @Html.Partial("Partials/Latest Tweets", Model) or @Umbraco.RenderMacro("GetLatestTweets") |

---

## **Conclusion**

With these steps and partials, you can create a modular Umbraco 8 website with a dynamic hero section, call-to-action, news, and real-time Twitter integration.
This makes your site easy to manage, scalable, and interactive for visitors.

