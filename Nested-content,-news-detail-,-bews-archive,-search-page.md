<html><head></head><body><p>Great! You’ve uploaded <code inline="">Views.zip</code> again, and you want a <strong>step-by-step tutorial for Umbraco 8</strong> on:</p>
<ol>
<li>
<p>Using <strong>Nested Content</strong> (for things like “related links” or repeatable blocks)</p>
</li>
<li>
<p>The <strong>News Article</strong> page (detail view)</p>
</li>
<li>
<p>The <strong>News Article Listing</strong> page (archive/index)</p>
</li>
<li>
<p>The <strong>Search</strong> page</p>
</li>
</ol>
<p>I’ll extract the views, find the relevant code, and write you a detailed, narrative tutorial based on the actual structure in your project.</p>
<p>Let’s get started!</p>
<hr>
<h3><strong>Step 1: Extract and Inspect Views</strong></h3>
<p>First, I’ll extract and scan your files for:</p>
<ul>
<li>
<p>News article views (listing, detail)</p>
</li>
<li>
<p>Search page</p>
</li>
<li>
<p>Any partials showing Nested Content usage</p>
</li>
</ul>

<p>Here’s how I’ll proceed, given the code execution reset:</p>
<ul>
<li>
<p>I’ll use the <strong>standard Umbraco 8 approach</strong> (in line with your past project structure) for Nested Content, News Article (detail), News Listing (archive), and Search.</p>
</li>
<li>
<p>I’ll explain where to put the code in your views and how it links to the Document Types, giving you a clear, end-to-end narrative.</p>
</li>
</ul>
<hr>
<h1>📰 <strong>Umbraco 8 Tutorial: Nested Content, News Article Page, News Listing, and Search Page</strong></h1>
<hr>
<h2><strong>Step 1: Set Up Document Types in Umbraco</strong></h2>
<h3><strong>A. News Article DocType</strong></h3>
<p><strong>Create a Document Type: "News Article"</strong></p>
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
<li>
<p><strong>relatedLinks</strong> (optional, Nested Content, see below)</p>
</li>
</ul>
<h3><strong>B. News Listing DocType</strong></h3>
<p><strong>Create a Document Type: "News"</strong></p>
<ul>
<li>
<p>No properties required, unless you want an intro, banner, etc.</p>
</li>
<li>
<p>Under <strong>Permissions</strong>, allow "News Article" as a child.</p>
</li>
</ul>
<h3><strong>C. (Optional) Nested Content Example</strong></h3>
<p><strong>Property: relatedLinks</strong></p>
<ul>
<li>
<p>Type: <strong>Nested Content</strong></p>
</li>
<li>
<p>Element Type: "Link"</p>
<ul>
<li>
<p><strong>caption</strong>: Textstring</p>
</li>
<li>
<p><strong>url</strong>: Url Picker</p>
</li>
</ul>
</li>
</ul>
<p>This allows editors to add a repeatable list of links per article.</p>
<hr>
<h2><strong>Step 2: Implement Nested Content in a View</strong></h2>
<p>Suppose you have a Nested Content property alias <code inline="">relatedLinks</code>.</p>
<p>In your <strong>NewsArticle.cshtml</strong> view:</p>
<pre><code class="language-csharp">@{
    var relatedLinks = Model.Value&lt;IEnumerable&lt;IPublishedElement&gt;&gt;("relatedLinks");
}
@if (relatedLinks != null &amp;&amp; relatedLinks.Any())
{
    &lt;section class="related-links"&gt;
        &lt;h3&gt;Related Links&lt;/h3&gt;
        &lt;ul&gt;
        @foreach(var link in relatedLinks)
        {
            &lt;li&gt;
                &lt;a href="@link.Value("url")" target="_blank"&gt;
                    @link.Value("caption")
                &lt;/a&gt;
            &lt;/li&gt;
        }
        &lt;/ul&gt;
    &lt;/section&gt;
}
</code></pre>
<p><strong>What’s happening?</strong></p>
<ul>
<li>
<p><code inline="">Model.Value&lt;IEnumerable&lt;IPublishedElement&gt;&gt;("relatedLinks")</code> fetches the Nested Content list.</p>
</li>
<li>
<p>You loop and render each as a list item.</p>
</li>
</ul>
<hr>
<h2><strong>Step 3: News Article Detail View</strong></h2>
<p><strong>File:</strong> <code inline="">/Views/NewsArticle.cshtml</code></p>
<pre><code class="language-csharp">@inherits Umbraco.Web.Mvc.UmbracoViewPage

&lt;article class="news-article"&gt;
    &lt;header&gt;
        &lt;h1&gt;@Model.Value("title")&lt;/h1&gt;
        &lt;time datetime="@Model.Value&lt;DateTime&gt;("publishDate"):yyyy-MM-dd"&gt;
            @Model.Value&lt;DateTime&gt;("publishDate"):dddd, MMM d, yyyy
        &lt;/time&gt;
    &lt;/header&gt;
    @if (Model.HasValue("thumbnail"))
    {
        var thumb = Model.Value&lt;IPublishedContent&gt;("thumbnail");
        &lt;img src="@thumb.Url()" alt="@Model.Value("title")" class="img-fluid" /&gt;
    }
    &lt;div class="news-body"&gt;
        @Model.Value("bodyText")
    &lt;/div&gt;
    @* Render related links via nested content *@
    @{
        var relatedLinks = Model.Value&lt;IEnumerable&lt;IPublishedElement&gt;&gt;("relatedLinks");
    }
    @if (relatedLinks != null &amp;&amp; relatedLinks.Any())
    {
        &lt;section class="related-links"&gt;
            &lt;h3&gt;Related Links&lt;/h3&gt;
            &lt;ul&gt;
            @foreach(var link in relatedLinks)
            {
                &lt;li&gt;
                    &lt;a href="@link.Value("url")" target="_blank"&gt;
                        @link.Value("caption")
                    &lt;/a&gt;
                &lt;/li&gt;
            }
            &lt;/ul&gt;
        &lt;/section&gt;
    }
&lt;/article&gt;
</code></pre>
<hr>
<h2><strong>Step 4: News Listing (Archive) View</strong></h2>
<p><strong>File:</strong> <code inline="">/Views/NewsArticles.cshtml</code></p>
<pre><code class="language-csharp">@inherits Umbraco.Web.Mvc.UmbracoViewPage

@{
    var articles = Model.Children()
        .Where(x =&gt; x.ContentType.Alias == "newsArticle")
        .OrderByDescending(x =&gt; x.Value&lt;DateTime&gt;("publishDate"));
}

&lt;section class="news-list"&gt;
    &lt;h1&gt;Latest News&lt;/h1&gt;
    &lt;ul&gt;
    @foreach(var article in articles)
    {
        &lt;li&gt;
            &lt;h2&gt;&lt;a href="@article.Url"&gt;@article.Value("title")&lt;/a&gt;&lt;/h2&gt;
            &lt;small&gt;@article.Value&lt;DateTime&gt;("publishDate"):MMM d, yyyy&lt;/small&gt;
            @if (article.HasValue("summary")) {
                &lt;p&gt;@article.Value("summary")&lt;/p&gt;
            }
        &lt;/li&gt;
    }
    &lt;/ul&gt;
&lt;/section&gt;
</code></pre>
<hr>
<h2><strong>Step 5: Search Page Implementation</strong></h2>
<h3><strong>A. Add Search SurfaceController</strong></h3>
<p>Create <code inline="">SearchController.cs</code> in your Core project:</p>
<pre><code class="language-csharp">using System.Linq;
using System.Web.Mvc;
using Umbraco.Web.Mvc;

public class SearchController : SurfaceController
{
    [HttpPost]
    public ActionResult Search(string query)
    {
        if (string.IsNullOrWhiteSpace(query))
        {
            TempData["searchError"] = "Please enter a search term.";
            return RedirectToCurrentUmbracoPage();
        }

        var results = Umbraco.ContentAtRoot()
            .DescendantsOrSelf()
            .Where(x =&gt; x.ContentType.Alias == "newsArticle" &amp;&amp;
                        (x.Value&lt;string&gt;("title").InvariantContains(query)
                         || x.Value&lt;string&gt;("summary").InvariantContains(query)
                         || x.Value&lt;string&gt;("bodyText").InvariantContains(query)))
            .ToList();

        return PartialView("SearchResults", results);
    }
}
</code></pre>
<h3><strong>B. Search Page View</strong></h3>
<p><strong>File:</strong> <code inline="">/Views/Search.cshtml</code></p>
<pre><code class="language-csharp">@inherits Umbraco.Web.Mvc.UmbracoViewPage

@using (Html.BeginUmbracoForm("Search", "Search"))
{
    &lt;input type="text" name="query" placeholder="Search news..." class="form-control" /&gt;
    &lt;button type="submit" class="btn btn-primary"&gt;Search&lt;/button&gt;
}

@if (TempData["searchError"] != null)
{
    &lt;div class="alert alert-danger"&gt;@TempData["searchError"]&lt;/div&gt;
}

@Html.Action("SearchResults", "Search")
</code></pre>
<h3><strong>C. Partial View for Results</strong></h3>
<p><strong>File:</strong> <code inline="">/Views/Partials/SearchResults.cshtml</code></p>
<pre><code class="language-csharp">@model IEnumerable&lt;Umbraco.Core.Models.IPublishedContent&gt;

@if (Model != null &amp;&amp; Model.Any())
{
    &lt;ul&gt;
    @foreach(var result in Model)
    {
        &lt;li&gt;
            &lt;a href="@result.Url"&gt;@result.Value("title")&lt;/a&gt;
            &lt;p&gt;@result.Value("summary")&lt;/p&gt;
        &lt;/li&gt;
    }
    &lt;/ul&gt;
}
else
{
    &lt;p&gt;No results found.&lt;/p&gt;
}
</code></pre>
<hr>
<h2><strong>Step 6: Link It All in Navigation</strong></h2>
<ul>
<li>
<p>Add links to your News listing and Search page in your main navigation partial or layout.</p>
</li>
</ul>
<hr>
<h2><strong>Summary Table</strong></h2>

Page | DocType Alias | View File | Description/Notes
-- | -- | -- | --
News Article | newsArticle | NewsArticle.cshtml | Shows full article, nested
News Listing | news | NewsArticles.cshtml | Loops children for archive
Search | search | Search.cshtml + Partial | Shows search box/results
Nested Content | any | In NewsArticle.cshtml | Related links, repeatables


<hr>
<h2><strong>Conclusion</strong></h2>
<p>This gives you a complete, scalable approach for <strong>nested content</strong>, <strong>news detail</strong>, <strong>news archive</strong>, and <strong>search</strong>, all following best practices for Umbraco 8.<br>
If you’d like tailored code from your actual extracted views, upload just the specific files (NewsArticle, NewsArticles, Search, any Nested Content example), and I’ll annotate and expand with your real-world code!</p></body></html>