<h1>Umbraco 8 Contact Form Tutorial</h1>
<h3>Partial View &amp; MacroPartial Methods — Step-by-Step</h3>
<hr>
<h2><strong>Step 1: Decide on the Implementation</strong></h2>
<ul>
<li>
<p><strong>Partial View</strong>: You render a contact form directly in your page/template, and handle the form in a controller.</p>
</li>
<li>
<p><strong>MacroPartial</strong>: You allow editors to insert a contact form anywhere (like in RTE content), by creating a Macro based on a Partial View.</p>
</li>
</ul>
<p>Both use nearly identical code, just different integration points.</p>
<hr>
<h2><strong>Step 2: Create a Contact Form Partial View</strong></h2>
<ol>
<li>
<p><strong>In Umbraco Backoffice</strong>, go to <strong>Settings → Partial Views</strong>.</p>
</li>
<li>
<p>Click <strong>Create</strong>, and name it:<br>
<code inline="">ContactForm.cshtml</code></p>
</li>
<li>
<p><strong>Paste this code</strong> in your partial (simple version):</p>
</li>
</ol>
<pre><code class="language-csharp">@inherits Umbraco.Web.Mvc.UmbracoViewPage
@using (Html.BeginUmbracoForm("HandleContact", "ContactSurface", FormMethod.Post))
{
    &lt;div class="form-group"&gt;
        &lt;label&gt;Name&lt;/label&gt;
        &lt;input type="text" name="name" class="form-control" required /&gt;
    &lt;/div&gt;
    &lt;div class="form-group"&gt;
        &lt;label&gt;Email&lt;/label&gt;
        &lt;input type="email" name="email" class="form-control" required /&gt;
    &lt;/div&gt;
    &lt;div class="form-group"&gt;
        &lt;label&gt;Message&lt;/label&gt;
        &lt;textarea name="message" class="form-control" required&gt;&lt;/textarea&gt;
    &lt;/div&gt;
    &lt;button type="submit" class="btn btn-primary"&gt;Send&lt;/button&gt;
}
@if (TempData["success"] != null)
{
    &lt;div class="alert alert-success"&gt;@TempData["success"]&lt;/div&gt;
}
@if (TempData["error"] != null)
{
    &lt;div class="alert alert-danger"&gt;@TempData["error"]&lt;/div&gt;
}
</code></pre>
<p><strong>What’s happening:</strong></p>
<ul>
<li>
<p>This form submits to a Surface Controller named <code inline="">ContactSurfaceController</code>, method <code inline="">HandleContact</code>.</p>
</li>
<li>
<p>After submission, it can display a success or error message from TempData.</p>
</li>
</ul>
<hr>
<h2><strong>Step 3: Create the Surface Controller</strong></h2>
<ol>
<li>
<p>In your solution, <strong>add a new C# class</strong> in <code inline="">Controllers</code>:</p>
</li>
</ol>
<pre><code class="language-csharp">using System.Net.Mail;
using System.Web.Mvc;
using Umbraco.Web.Mvc;

public class ContactSurfaceController : SurfaceController
{
    [HttpPost]
    public ActionResult HandleContact(string name, string email, string message)
    {
        // Simple validation
        if (string.IsNullOrEmpty(name) || string.IsNullOrEmpty(email) || string.IsNullOrEmpty(message))
        {
            TempData["error"] = "All fields are required.";
            return RedirectToCurrentUmbracoPage();
        }
        try
        {
            // Send email (customize as needed)
            var mail = new MailMessage();
            mail.To.Add("youremail@domain.com"); // change to your admin/support address
            mail.Subject = "Contact Form Message";
            mail.Body = $"From: {name} ({email})\n\n{message}";
            // ... configure SMTP client ...
            TempData["success"] = "Thank you for contacting us!";
        }
        catch
        {
            TempData["error"] = "There was a problem sending your message.";
        }
        return RedirectToCurrentUmbracoPage();
    }
}
</code></pre>
<ul>
<li>
<p>You can extend this with real SMTP configuration, model validation, etc.</p>
</li>
</ul>
<hr>
<h2><strong>Step 4: Render the Partial View</strong></h2>
<ul>
<li>
<p><strong>In your page template</strong> (e.g., <code inline="">Contact.cshtml</code> or <code inline="">Home.cshtml</code>):</p>
</li>
</ul>
<pre><code class="language-csharp">@Html.Partial("ContactForm")
</code></pre>
<hr>
<h2><strong>Step 5: Create a MacroPartial (For RTE/Macros)</strong></h2>
<ol>
<li>
<p><strong>Copy your <code inline="">ContactForm.cshtml</code></strong> to <code inline="">Views/MacroPartials/ContactForm.cshtml</code>.</p>
</li>
<li>
<p>In Umbraco Backoffice, <strong>Settings → Partial View Macro Files → Create Macro</strong>:</p>
<ul>
<li>
<p>Choose <code inline="">ContactForm</code> (MacroPartial).</p>
</li>
<li>
<p>Optionally, add parameters if you want editors to customize (e.g., email target).</p>
</li>
</ul>
</li>
<li>
<p>Now, in the content editor, you can <strong>insert the Macro</strong> in RTE fields or the grid:</p>
<ul>
<li>
<p>Use <strong>Insert Macro</strong> &gt; select <code inline="">ContactForm</code>.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2><strong>Step 6: Macro Differences</strong></h2>
<ul>
<li>
<p>In MacroPartial, <code inline="">@inherits Umbraco.Web.Macros.PartialViewMacroPage</code> can be used, but usually the same logic as a normal partial view.</p>
</li>
<li>
<p>Parameters passed from the Macro can be accessed via <code inline="">Model.MacroParameters["parameterName"]</code>.</p>
</li>
</ul>
<hr>
<h2><strong>Bonus: Strongly Typed Form Model</strong></h2>
<p>If you want to use model binding and validation, define a model:</p>
<pre><code class="language-csharp">public class ContactFormModel
{
    [Required]
    public string Name { get; set; }
    [Required, EmailAddress]
    public string Email { get; set; }
    [Required]
    public string Message { get; set; }
}
</code></pre>
<p>In the view, change:</p>
<pre><code class="language-csharp">@model YourNamespace.ContactFormModel
@using (Html.BeginUmbracoForm&lt;ContactSurfaceController&gt;("HandleContact"))
{
    @Html.TextBoxFor(m =&gt; m.Name)
    @Html.TextBoxFor(m =&gt; m.Email)
    @Html.TextAreaFor(m =&gt; m.Message)
    &lt;button type="submit"&gt;Send&lt;/button&gt;
}
</code></pre>
<p>Update your controller to accept <code inline="">ContactFormModel model</code>.</p>
<hr>
<h2><strong>Summary Table</strong></h2>

Step | What to Do | Where
-- | -- | --
Partial View | Create ContactForm.cshtml | Views/Partials/
Controller | Add ContactSurfaceController.cs | Controllers/
Render Partial | @Html.Partial("ContactForm") | Page template
MacroPartial | Copy to MacroPartials/ContactForm.cshtml | Views/MacroPartials/
Create Macro | Register Macro using MacroPartial | Backoffice/Settings
Insert Macro | Insert via RTE/Macro picker | Content editor


<hr>
<h2><strong>Why use Partial View vs MacroPartial?</strong></h2>
<ul>
<li>
<p><strong>Partial View:</strong> For fixed form placement (e.g., always on Contact page).</p>
</li>
<li>
<p><strong>MacroPartial:</strong> For flexible placement anywhere, by editors.</p>
</li>
</ul>