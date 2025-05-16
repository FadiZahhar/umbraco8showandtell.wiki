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

---

<p>Let’s extract and examine the core code now.</p>

<p>Here’s what I found in your core code that’s directly related to the contact form:</p>
<ul>
<li>
<p><strong>ViewModel/ContactFormViewModel.cs</strong></p>
</li>
<li>
<p><strong>Controllers/ContactController.cs</strong></p>
</li>
</ul>
<p>Now, I’ll read and explain both files, then show you exactly how to wire them into your Umbraco 8 solution (both as a partial and as a macro), giving you a robust and modern contact form workflow.</p>
<hr>
<h3>Let’s check <code inline="">ContactFormViewModel.cs</code> first.</h3>

<p>Your <code inline="">ContactFormViewModel</code> is a <strong>strongly-typed view model</strong> with server-side validation using DataAnnotations:</p>
<ul>
<li>
<p><strong>Name</strong>: required, max 80 chars</p>
</li>
<li>
<p><strong>EmailAddress</strong>: required, valid email</p>
</li>
<li>
<p><strong>Comment</strong>: required, max 500 chars</p>
</li>
<li>
<p><strong>Subject</strong>: optional, max 255 chars</p>
</li>
<li>
<p><strong>RecaptchaSiteKey</strong>: (for reCAPTCHA integration, if needed)</p>
</li>
</ul>
<hr>
<h3>Now, let’s check <code inline="">ContactController.cs</code>.</h3>

<p>Your code already demonstrates a <strong>robust, enterprise-level contact form workflow</strong> for Umbraco 8. Here’s a summary of what your core logic does:</p>
<ul>
<li>
<p><strong>ContactFormViewModel</strong>: Strongly-typed model with DataAnnotations for validation.</p>
</li>
<li>
<p><strong>ContactController</strong> (<code inline="">SurfaceController</code>):</p>
<ul>
<li>
<p><strong>RenderContactForm</strong>: Renders the form with optional reCAPTCHA.</p>
</li>
<li>
<p><strong>HandleContactForm</strong>: Handles POST, validates model, checks reCAPTCHA, saves submission to Umbraco (under "Contact Forms"), and sends an admin email.</p>
</li>
<li>
<p><strong>SendContactFormReceivedEmail</strong>: Reads site settings for email addresses and uses <code inline="">SmtpClient</code>.</p>
</li>
<li>
<p><strong>IsCaptchaValid</strong>: Calls Google reCAPTCHA API for validation.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>Final, Narrative Step-by-Step Tutorial</h2>
<h3>"How to Implement a Modern Contact Form in Umbraco 8"</h3>
<p><strong>(Based on your HighlyDeveloped.Core code)</strong></p>
<hr>
<h3><strong>Step 1: Build the Contact Form ViewModel</strong></h3>
<p>Create <code inline="">ContactFormViewModel.cs</code> in your Core project:</p>
<pre><code class="language-csharp">public class ContactFormViewModel
{
    [Required]
    [MaxLength(80, ErrorMessage = "Please try and limit to 80 characters")]
    public string Name { get; set; }
    [Required]
    [EmailAddress(ErrorMessage = "Please enter a valid email address")]
    public string EmailAddress { get; set; }
    [Required]
    [MaxLength(500, ErrorMessage = "Please try and limit your comments to 500 characters")]
    public string Comment { get; set; }
    [MaxLength(255, ErrorMessage = "Please try and limit to 255 characters")]
    public string Subject { get; set; }
    public string RecaptchaSiteKey { get; set; }
}
</code></pre>
<p>This ViewModel handles all form data and provides server-side validation.</p>
<hr>
<h3><strong>Step 2: Create the Contact Surface Controller</strong></h3>
<p>Add <code inline="">ContactController.cs</code> to your Core/Controllers folder:</p>
<ul>
<li>
<p><strong>RenderContactForm</strong> action prepares the view model, injects the reCAPTCHA site key from Site Settings, and returns the Partial View for the form.</p>
</li>
<li>
<p><strong>HandleContactForm</strong> POST action validates input, verifies reCAPTCHA, saves data as Umbraco content, and sends a notification email.</p>
</li>
</ul>
<p>The controller should be registered as a SurfaceController so Umbraco recognizes it for form posting.</p>
<hr>
<h3><strong>Step 3: Create the Contact Form Partial View</strong></h3>
<p>In <strong>Views/Partials/Contact Form.cshtml</strong>:</p>
<pre><code class="language-csharp">@model HighlyDeveloped.Core.ViewModel.ContactFormViewModel

@using (Html.BeginUmbracoForm("HandleContactForm", "Contact"))
{
    @Html.AntiForgeryToken()
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.Name)
        @Html.TextBoxFor(m =&gt; m.Name, new { @class = "form-control" })
        @Html.ValidationMessageFor(m =&gt; m.Name)
    &lt;/div&gt;
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.EmailAddress)
        @Html.TextBoxFor(m =&gt; m.EmailAddress, new { @class = "form-control" })
        @Html.ValidationMessageFor(m =&gt; m.EmailAddress)
    &lt;/div&gt;
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.Subject)
        @Html.TextBoxFor(m =&gt; m.Subject, new { @class = "form-control" })
        @Html.ValidationMessageFor(m =&gt; m.Subject)
    &lt;/div&gt;
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.Comment)
        @Html.TextAreaFor(m =&gt; m.Comment, new { @class = "form-control" })
        @Html.ValidationMessageFor(m =&gt; m.Comment)
    &lt;/div&gt;

    @* reCAPTCHA, if configured *@
    @if (!string.IsNullOrWhiteSpace(Model.RecaptchaSiteKey))
    {
        &lt;div class="g-recaptcha" data-sitekey="@Model.RecaptchaSiteKey"&gt;&lt;/div&gt;
        &lt;script src="https://www.google.com/recaptcha/api.js" async defer&gt;&lt;/script&gt;
    }

    &lt;button type="submit" class="btn btn-primary"&gt;Send&lt;/button&gt;
}

@if (TempData["status"] != null &amp;&amp; TempData["status"].ToString() == "OK")
{
    &lt;div class="alert alert-success"&gt;Thank you for your message. We will be in touch soon.&lt;/div&gt;
}
@Html.ValidationSummary(true)
</code></pre>
<hr>
<h3><strong>Step 4: Render the Contact Form</strong></h3>
<ul>
<li>
<p>In your contact page template (<code inline="">Contact.cshtml</code> or similar), render the form using:</p>
</li>
</ul>
<pre><code class="language-csharp">@Html.Action("RenderContactForm", "Contact")
</code></pre>
<p>Or, if you wish to insert the partial directly:</p>
<pre><code class="language-csharp">@Html.Partial("Contact Form", new HighlyDeveloped.Core.ViewModel.ContactFormViewModel())
</code></pre>
<p>But using the controller is preferred as it injects the reCAPTCHA key.</p>
<hr>
<h3><strong>Step 5: Enable Macro Usage (for RTE/Editors)</strong></h3>
<ol>
<li>
<p><strong>Copy</strong> your <code inline="">Contact Form.cshtml</code> to <code inline="">Views/MacroPartials/Contact Form.cshtml</code>.</p>
</li>
<li>
<p>In <strong>Umbraco Backoffice &gt; Settings &gt; Partial View Macro Files</strong>, create a Macro and link it to the partial.</p>
</li>
<li>
<p>Editors can now insert the Contact Form anywhere using "Insert Macro" in RTE/Grid.</p>
</li>
</ol>
<p><strong>If you need to pass parameters, access them via</strong><br>
<code inline="">Model.MacroParameters["parameterName"]</code><br>
in your macro partial.</p>
<hr>
<h3><strong>Step 6: Configure Site Settings for Emails and reCAPTCHA</strong></h3>
<ul>
<li>
<p>In your Site Settings document type, add properties:</p>
<ul>
<li>
<p><strong>recaptchaSiteKey</strong> (Textstring)</p>
</li>
<li>
<p><strong>recaptchaSecretKey</strong> (Textstring)</p>
</li>
<li>
<p><strong>emailSettingsFromAddress</strong> (Textstring)</p>
</li>
<li>
<p><strong>emailSettingsAdminAccounts</strong> (Textbox Multiple, comma-separated for multiple emails)</p>
</li>
</ul>
</li>
</ul>
<p>Fill these out in the Content section under your Site Settings node.</p>
<hr>
<h3><strong>Step 7: Validation, Storage, and Email</strong></h3>
<ul>
<li>
<p>The controller stores each submission as a "contactForm" under a "contactForms" content node.</p>
</li>
<li>
<p>The admin receives an email with form details.</p>
</li>
<li>
<p>reCAPTCHA is verified if configured.</p>
</li>
</ul>
<hr>
<h2><strong>Summary Table</strong></h2>

Step | File/Location | Purpose
-- | -- | --
ViewModel | Core/ViewModel/ContactFormViewModel.cs | Data & validation for the contact form
Controller | Core/Controllers/ContactController.cs | Handles form logic, reCAPTCHA, storage, emailing
Partial View | Views/Partials/Contact Form.cshtml | Razor form, renders UI, does model binding
MacroPartial | Views/MacroPartials/Contact Form.cshtml (optional) | Enables editors to insert via Macro in Umbraco
Site Settings | Site Settings DocType | Stores keys/addresses for email & reCAPTCHA


<hr>
<h3><strong>How it Works End-to-End</strong></h3>
<ol>
<li>
<p><strong>Visitor sees the contact form</strong> (with optional reCAPTCHA).</p>
</li>
<li>
<p><strong>Submits</strong> the form, which posts to <code inline="">ContactController.HandleContactForm</code>.</p>
</li>
<li>
<p><strong>Validation</strong> runs. If valid, submission is:</p>
<ul>
<li>
<p>Saved as content in Umbraco (so you always have a record)</p>
</li>
<li>
<p>Emailed to admin addresses</p>
</li>
</ul>
</li>
<li>
<p><strong>Success/Failure</strong> feedback is shown to user.</p>
</li>
<li>
<p><strong>reCAPTCHA</strong> blocks spam if enabled.</p>
</li>
</ol>
<hr>
<p><strong>This is a professional, scalable way to implement contact forms in Umbraco 8. Your code is already set up for best practices!</strong><br>

Here is a **complete code pack** for your Umbraco 8 contact form, using your `HighlyDeveloped.Core` logic and following best practices. This includes:

* **ViewModel**
* **Surface Controller**
* **Partial View**
* **MacroPartial**
* **Site Settings Doc Type Properties**
* **How to render on a page**

---

# 🗂️ **Contact Form Complete Code Pack for Umbraco 8**

---

## **1. ViewModel**

**File:** `HighlyDeveloped.Core/ViewModel/ContactFormViewModel.cs`

```csharp
using System.ComponentModel.DataAnnotations;

namespace HighlyDeveloped.Core.ViewModel
{
    public class ContactFormViewModel
    {
        [Required]
        [MaxLength(80, ErrorMessage = "Please try and limit to 80 characters")]
        public string Name { get; set; }

        [Required]
        [EmailAddress(ErrorMessage = "Please enter a valid email address")]
        public string EmailAddress { get; set; }

        [Required]
        [MaxLength(500, ErrorMessage = "Please try and limit your comments to 500 characters")]
        public string Comment { get; set; }

        [MaxLength(255, ErrorMessage = "Please try and limit to 255 characters")]
        public string Subject { get; set; }

        public string RecaptchaSiteKey { get; set; }
    }
}
```

---

## **2. Surface Controller**

**File:** `HighlyDeveloped.Core/Controllers/ContactController.cs`

```csharp
using HighlyDeveloped.Core.ViewModel;
using System;
using System.Linq;
using System.Web.Mvc;
using Umbraco.Web.Mvc;
using System.Net.Mail;
using System.Net.Http;
using Newtonsoft.Json.Linq;

namespace HighlyDeveloped.Core.Controllers
{
    public class ContactController : SurfaceController
    {
        public ActionResult RenderContactForm()
        {
            var vm = new ContactFormViewModel();

            // Set reCAPTCHA site key from Site Settings
            var siteSettings = Umbraco.ContentAtRoot().DescendantsOrSelfOfType("siteSettings").FirstOrDefault();
            if (siteSettings != null)
            {
                vm.RecaptchaSiteKey = siteSettings.Value<string>("recaptchaSiteKey");
            }
            return PartialView("~/Views/Partials/Contact Form.cshtml", vm);
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public ActionResult HandleContactForm(ContactFormViewModel vm)
        {
            if (!ModelState.IsValid)
            {
                ModelState.AddModelError("Error", "Please check the form.");
                return CurrentUmbracoPage();
            }
            var siteSettings = Umbraco.ContentAtRoot().DescendantsOrSelfOfType("siteSettings").FirstOrDefault();
            if (siteSettings != null)
            {
                var secretKey = siteSettings.Value<string>("recaptchaSecretKey");
                if (!string.IsNullOrEmpty(secretKey) && !string.IsNullOrEmpty(Request.Form["g-recaptcha-response"]))
                {
                    var isCaptchaValid = IsCaptchaValid(Request.Form["g-recaptcha-response"], secretKey);
                    if (!isCaptchaValid)
                    {
                        ModelState.AddModelError("Captcha", "The captcha is not valid. Are you human?");
                        return CurrentUmbracoPage();
                    }
                }
            }

            try
            {
                // Store in Umbraco as a "contactForm" under "contactForms"
                var contactForms = Umbraco.ContentAtRoot().DescendantsOrSelfOfType("contactForms").FirstOrDefault();
                if (contactForms != null)
                {
                    var newContact = Services.ContentService.Create("Contact", contactForms.Id, "contactForm");
                    newContact.SetValue("contactName", vm.Name);
                    newContact.SetValue("contactEmail", vm.EmailAddress);
                    newContact.SetValue("contactSubject", vm.Subject);
                    newContact.SetValue("contactComments", vm.Comment);
                    Services.ContentService.SaveAndPublish(newContact);
                }

                SendContactFormReceivedEmail(vm);

                TempData["status"] = "OK";
                return RedirectToCurrentUmbracoPage();
            }
            catch (Exception exc)
            {
                // Log error (optionally use Umbraco's logger)
                ModelState.AddModelError("Error", "Sorry there was a problem noting your details. Would you please try again later?");
            }
            return CurrentUmbracoPage();
        }

        private bool IsCaptchaValid(string token, string secretKey)
        {
            using (var httpClient = new HttpClient())
            {
                var res = httpClient
                    .GetAsync($"https://www.google.com/recaptcha/api/siteverify?secret={secretKey}&response={token}")
                    .Result;
                if (res.StatusCode != System.Net.HttpStatusCode.OK)
                    return false;

                string jsonRes = res.Content.ReadAsStringAsync().Result;
                dynamic jsonData = JObject.Parse(jsonRes);
                return jsonData.success == true;
            }
        }

        private void SendContactFormReceivedEmail(ContactFormViewModel vm)
        {
            var siteSettings = Umbraco.ContentAtRoot().DescendantsOrSelfOfType("siteSettings").FirstOrDefault();
            if (siteSettings == null)
            {
                throw new Exception("There are no site settings");
            }

            var fromAddress = siteSettings.Value<string>("emailSettingsFromAddress");
            var toAddresses = siteSettings.Value<string>("emailSettingsAdminAccounts");

            if (string.IsNullOrEmpty(fromAddress))
                throw new Exception("There needs to be a from address in site settings");
            if (string.IsNullOrEmpty(toAddresses))
                throw new Exception("There needs to be a to address in site settings");

            var emailSubject = "There has been a contact form submitted";
            var emailBody = $"A new contact form has been received from {vm.Name} ({vm.EmailAddress}).\nSubject: {vm.Subject}\n\nTheir comments were:\n{vm.Comment}";

            var smtpMessage = new MailMessage();
            smtpMessage.Subject = emailSubject;
            smtpMessage.Body = emailBody;
            smtpMessage.From = new MailAddress(fromAddress);

            var toList = toAddresses.Split(',');
            foreach (var item in toList)
            {
                if (!string.IsNullOrEmpty(item))
                    smtpMessage.To.Add(item.Trim());
            }

            using (var smtp = new SmtpClient())
            {
                smtp.Send(smtpMessage);
            }
        }
    }
}
```

---

## **3. Partial View**

**File:** `/Views/Partials/Contact Form.cshtml`

```csharp
@model HighlyDeveloped.Core.ViewModel.ContactFormViewModel

@using (Html.BeginUmbracoForm("HandleContactForm", "Contact"))
{
    @Html.AntiForgeryToken()
    <div class="form-group">
        @Html.LabelFor(m => m.Name)
        @Html.TextBoxFor(m => m.Name, new { @class = "form-control" })
        @Html.ValidationMessageFor(m => m.Name)
    </div>
    <div class="form-group">
        @Html.LabelFor(m => m.EmailAddress)
        @Html.TextBoxFor(m => m.EmailAddress, new { @class = "form-control" })
        @Html.ValidationMessageFor(m => m.EmailAddress)
    </div>
    <div class="form-group">
        @Html.LabelFor(m => m.Subject)
        @Html.TextBoxFor(m => m.Subject, new { @class = "form-control" })
        @Html.ValidationMessageFor(m => m.Subject)
    </div>
    <div class="form-group">
        @Html.LabelFor(m => m.Comment)
        @Html.TextAreaFor(m => m.Comment, new { @class = "form-control" })
        @Html.ValidationMessageFor(m => m.Comment)
    </div>

    @* Render reCAPTCHA if configured *@
    @if (!string.IsNullOrWhiteSpace(Model.RecaptchaSiteKey))
    {
        <div class="g-recaptcha" data-sitekey="@Model.RecaptchaSiteKey"></div>
        <script src="https://www.google.com/recaptcha/api.js" async defer></script>
    }

    <button type="submit" class="btn btn-primary">Send</button>
}

@if (TempData["status"] != null && TempData["status"].ToString() == "OK")
{
    <div class="alert alert-success">Thank you for your message. We will be in touch soon.</div>
}
@Html.ValidationSummary(true)
```

---

## **4. MacroPartial (for Rich Text Editor or Grid Editor usage)**

**File:** `/Views/MacroPartials/Contact Form.cshtml`
*Copy the same code as above!*

**Backoffice Setup:**

1. Go to **Settings → Partial View Macro Files**.
2. Create a new Macro called "Contact Form".
3. Link it to `/Views/MacroPartials/Contact Form.cshtml`.
4. Now editors can insert the contact form as a macro in RTEs or grids.

---

## **5. Site Settings Document Type**

**(In Umbraco Backoffice > Settings > Document Types, add these fields to your "Site Settings" doc type:)**

* **recaptchaSiteKey** (Textstring)
* **recaptchaSecretKey** (Textstring)
* **emailSettingsFromAddress** (Textstring, e.g. `noreply@yourdomain.com`)
* **emailSettingsAdminAccounts** (Textbox Multiple, comma-separated email addresses)

---

## **6. How to Render the Form**

### **A. On a Contact Page (Template or View)**

```csharp
@Html.Action("RenderContactForm", "Contact")
```

*This ensures the form is always initialized with the reCAPTCHA key and model.*

---

### **B. As a Macro (RTE, Grid, etc.)**

* Use the Umbraco content editor to **insert the Macro** "Contact Form" wherever needed.

---

## **7. Ensure Email and SMTP is Configured**

* Set up your SMTP settings in `web.config` or with your hosting provider.
* Make sure your site’s "from" and "to" addresses are set in Site Settings.

---

## **Recap: What Happens**

* The form is shown to users, with validation and optional reCAPTCHA.
* On submit, Umbraco validates and stores the submission, then emails your admins.
* Works as a partial view, or as a Macro anywhere on the site.
* All error and status feedback is handled and shown to the user.
