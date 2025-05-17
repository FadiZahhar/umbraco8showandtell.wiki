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
