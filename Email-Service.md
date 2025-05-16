<html><head></head><body><p>Great! You want a <strong>step-by-step tutorial</strong> on using the <strong>email service</strong> in Umbraco 8, based on the code inside your latest <code inline="">HighlyDeveloped.Core.zip</code>.<br>
I’ll extract and examine your code, then write a clear guide on best-practice email sending (and settings) for Umbraco 8, including practical usage examples.</p>
<p>Let’s start by extracting and reviewing your code.</p>

<p>Here’s what’s relevant for emailing in your codebase:</p>
<ul>
<li>
<p><strong>Services/EmailService.cs</strong> (the actual email-sending logic)</p>
</li>
<li>
<p><strong>Interfaces/IEmailService.cs</strong> (the contract/interface)</p>
</li>
<li>
<p><strong>RegisterServicesComposer.cs</strong> (dependency injection registration for Umbraco’s DI container)</p>
</li>
</ul>
<p>Let’s review these files and then I’ll walk you through using your email service in Umbraco 8, following best practices.</p>
<hr>
<h3><strong>Step 1: Review <code inline="">IEmailService.cs</code> (Interface)</strong></h3>
<p>Let’s look at the interface first.</p>

<p>Your interface is simple and clear:</p>
<pre><code class="language-csharp">public interface IEmailService
{
    void SendContactNotificationToAdmin(ContactFormViewModel vm);
}
</code></pre>
<ul>
<li>
<p>It requires an implementation to send a <strong>contact notification email</strong> to admin, given a view model.</p>
</li>
</ul>
<hr>
<h3><strong>Step 2: Review <code inline="">EmailService.cs</code> (Implementation)</strong></h3>
<p>Let’s see how the service actually sends the email.</p>

<p>Your <code inline="">EmailService</code> does the following (following <strong>best practices</strong> for an Umbraco 8 service):</p>
<ul>
<li>
<p>Uses <strong>dependency injection</strong> for Umbraco services (<code inline="">UmbracoHelper</code>, <code inline="">IContentService</code>, <code inline="">ILogger</code>).</p>
</li>
<li>
<p>Fetches <strong>email templates</strong> from Umbraco content nodes (dynamic, editable by content editors).</p>
</li>
<li>
<p>Reads email addresses (From, To, Test accounts) and a test/debug mode flag from <strong>Site Settings</strong>.</p>
</li>
<li>
<p>Uses <strong>mail merge</strong> to personalize template content (replaces <code inline="">##name##</code>, <code inline="">##email##</code>, etc).</p>
</li>
<li>
<p>Logs all sent emails as Umbraco content nodes (audit trail).</p>
</li>
<li>
<p>Sends email via <code inline="">SmtpClient</code> with HTML and plain text support.</p>
</li>
<li>
<p>Catches and logs errors robustly.</p>
</li>
</ul>
<hr>
<h3><strong>Step 3: How is the Service Registered for DI?</strong></h3>
<p>Let’s quickly check the composer to ensure you can inject <code inline="">IEmailService</code> anywhere.</p>

<p>Your <code inline="">RegisterServicesComposer</code> properly registers your service:</p>
<pre><code class="language-csharp">public class RegisterServicesComposer : IUserComposer
{
    public void Compose(Composition composition)
    {
        composition.Register&lt;IEmailService, EmailService&gt;(Lifetime.Request);
    }
}
</code></pre>
<ul>
<li>
<p>This means <strong>anywhere in Umbraco 8</strong>, you can inject <code inline="">IEmailService</code> and use it!</p>
</li>
</ul>
<hr>
<h1>📨 <strong>Step-by-Step: Using the Email Service in Umbraco 8</strong></h1>
<hr>
<h2><strong>Step 1: Set Up Content for Configuration and Templates</strong></h2>
<h3><strong>A. Site Settings</strong></h3>
<p>In your Umbraco backoffice, under <strong>Settings → Document Types</strong>, ensure you have a <code inline="">siteSettings</code> node with:</p>
<ul>
<li>
<p><strong>emailSettingsFromAddress</strong> (Textstring)</p>
</li>
<li>
<p><strong>emailSettingsAdminAccounts</strong> (Textbox Multiple, comma-separated for multiple emails)</p>
</li>
<li>
<p><strong>testMode</strong> (True/False)</p>
</li>
<li>
<p><strong>emailTestAccounts</strong> (Textbox Multiple)</p>
</li>
</ul>
<h3><strong>B. Email Template</strong></h3>
<p>Create a Document Type: <strong>emailTemplate</strong> with:</p>
<ul>
<li>
<p><strong>emailTemplateSubjectLine</strong> (Textstring)</p>
</li>
<li>
<p><strong>emailTemplateHtmlContent</strong> (Richtext Editor or Textbox)</p>
</li>
<li>
<p><strong>emailTemplateTextContent</strong> (Textbox)</p>
</li>
</ul>
<p>Create a node named <strong>"New Contact Form Notification"</strong> (or any name you want) under a folder like <strong>"Emails"</strong>.</p>
<ul>
<li>
<p>In your HTML/Text, use merge fields like <code inline="">##name##</code>, <code inline="">##email##</code>, <code inline="">##comment##</code>.</p>
</li>
</ul>
<hr>
<h2><strong>Step 2: Dependency Injection—Use the Service Anywhere</strong></h2>
<p><strong>In any SurfaceController, Composer, or Service, inject the interface:</strong></p>
<pre><code class="language-csharp">private readonly IEmailService _emailService;

public MyController(IEmailService emailService)
{
    _emailService = emailService;
}
</code></pre>
<blockquote>
<p>In SurfaceControllers, if you use parameterless constructors, you can resolve with <code inline="">Current.Factory.GetInstance&lt;IEmailService&gt;()</code>.</p>
</blockquote>
<hr>
<h2><strong>Step 3: Sending an Email (Contact Form Example)</strong></h2>
<p><strong>When you want to send an email:</strong></p>
<pre><code class="language-csharp">using HighlyDeveloped.Core.ViewModel;

public ActionResult SubmitContact(ContactFormViewModel vm)
{
    // ... your form validation, captcha, etc ...

    _emailService.SendContactNotificationToAdmin(vm);

    // Show success to user, etc.
    TempData["status"] = "OK";
    return RedirectToCurrentUmbracoPage();
}
</code></pre>
<ul>
<li>
<p>The <code inline="">SendContactNotificationToAdmin</code> method handles everything: template, merge, logging, sending.</p>
</li>
</ul>
<hr>
<h2><strong>Step 4: Best Practice Highlights</strong></h2>
<ul>
<li>
<p><strong>Email content is editable</strong> in Umbraco—no redeploy needed to change wording or design.</p>
</li>
<li>
<p><strong>All sent emails are logged</strong> as Umbraco content (you can review/audit later).</p>
</li>
<li>
<p><strong>Debug/test mode</strong> lets you redirect all emails to a test inbox safely.</p>
</li>
<li>
<p><strong>Full error logging</strong> using Umbraco’s logging abstraction.</p>
</li>
</ul>
<hr>
<h2><strong>Step 5: Configure SMTP</strong></h2>
<p>Set your SMTP settings in your <code inline="">web.config</code> (or via appSettings):</p>
<pre><code class="language-xml">&lt;system.net&gt;
  &lt;mailSettings&gt;
    &lt;smtp from="no-reply@yourdomain.com"&gt;
      &lt;network host="smtp.yourdomain.com" port="587" userName="smtpuser" password="smtppassword" enableSsl="true" /&gt;
    &lt;/smtp&gt;
  &lt;/mailSettings&gt;
&lt;/system.net&gt;
</code></pre>
<blockquote>
<p><strong>Tip:</strong> Use a transactional email service (e.g., SendGrid, Mailgun) for reliability, especially in production.</p>
</blockquote>
<hr>
<h2><strong>Step 6: Review and Test</strong></h2>
<ul>
<li>
<p>Make sure you create at least one <code inline="">emailTemplate</code> and set up your site settings node.</p>
</li>
<li>
<p>Try submitting a contact form—emails should be logged under your "Emails" folder and delivered.</p>
</li>
</ul>
<hr>
<h1><strong>Summary Table</strong></h1>

Task | Location | Details
-- | -- | --
Interface | Interfaces/IEmailService.cs | Contract for email actions
Service Implementation | Services/EmailService.cs | Fetches templates, logs, sends email
DI Registration | RegisterServicesComposer.cs | Registers service for injection
Site Settings/Template | Umbraco content nodes | Configurable by content editors
Usage | Any controller/service via injection | _emailService.SendContactNotificationToAdmin(vm)


<hr>
<h2><strong>Best Practice Email Usage in Umbraco 8</strong></h2>
<ol>
<li>
<p><strong>Configure</strong>: All addresses and templates are editable in Umbraco.</p>
</li>
<li>
<p><strong>Inject</strong>: Use the DI container to inject your service.</p>
</li>
<li>
<p><strong>Send</strong>: Call the appropriate method (<code inline="">SendContactNotificationToAdmin</code>).</p>
</li>
<li>
<p><strong>Audit</strong>: All emails are saved as Umbraco content for history/auditing.</p>
</li>
<li>
<p><strong>Safe Testing</strong>: Flip a switch in site settings to enter test mode.</p>
</li>
</ol>
<hr>
<p><strong>You now have a professional, maintainable, and testable email infrastructure in your Umbraco 8 project!</strong><br>
If you want an example of customizing a new template or sending a different kind of email (e.g., password reset, welcome message), just ask!</p></body></html>