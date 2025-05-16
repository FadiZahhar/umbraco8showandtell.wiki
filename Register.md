<html><head></head><body><p>Great! You want a <strong>narrative, step-by-step tutorial</strong> focused on how user registration is implemented in Umbraco 8, based on the code in your latest <code inline="">HighlyDeveloped.Core.zip</code>.<br>
Let’s extract and analyze the code, focusing on registration logic, then I’ll explain each step as a best-practice guide for Umbraco 8 member registration.</p>
<hr>
<p><strong>Let’s begin by extracting and searching for registration logic (e.g., controllers, view models, or services with "register", "member", or "account").</strong></p>

<p>Your core registration logic is in these files:</p>
<ul>
<li>
<p><code inline="">ViewModel/RegisterViewModel.cs</code></p>
</li>
<li>
<p><code inline="">Controllers/RegisterController.cs</code></p>
</li>
</ul>
<p>Let’s review these and then write a <strong>clear, narrative Umbraco 8 registration tutorial</strong> based on them.</p>
<hr>
<h3><strong>Step 1: Review <code inline="">RegisterViewModel.cs</code></strong></h3>

<p>Your <code inline="">RegisterViewModel</code> ensures strong <strong>server-side validation</strong> for registration:</p>
<ul>
<li>
<p><strong>FirstName, LastName, Username, EmailAddress, Password, ConfirmPassword</strong> — all required.</p>
</li>
<li>
<p>Username &amp; password have minimum length.</p>
</li>
<li>
<p>ConfirmPassword must match Password.</p>
</li>
</ul>
<hr>
<h3><strong>Step 2: Review <code inline="">RegisterController.cs</code></strong></h3>
<p>Now let’s check your registration workflow logic.</p>

<p>Your <code inline="">RegisterController</code> implements a robust <strong>Umbraco 8 member registration</strong> system with email verification.<br>
Here's what it does:</p>
<ul>
<li>
<p><strong>Renders the registration form</strong> using a strongly-typed view model.</p>
</li>
<li>
<p><strong>On submit:</strong></p>
<ul>
<li>
<p>Validates the form with DataAnnotations.</p>
</li>
<li>
<p>Checks for <strong>duplicate email</strong> and <strong>duplicate username</strong>.</p>
</li>
<li>
<p><strong>Creates a new Umbraco member</strong> (with type "Member").</p>
</li>
<li>
<p>Sets password and assigns a role ("Normal User").</p>
</li>
<li>
<p>Generates an <strong>email verification token</strong>, saves it as a custom member property.</p>
</li>
<li>
<p><strong>Sends a verification email</strong> with the token using your injected <code inline="">IEmailService</code>.</p>
</li>
<li>
<p>Provides success feedback to the user.</p>
</li>
</ul>
</li>
<li>
<p><strong>Verification Action:</strong></p>
<ul>
<li>
<p>Accepts a token (from a link in the verification email).</p>
</li>
<li>
<p>Looks up the member by token.</p>
</li>
<li>
<p>If found, marks the member as verified.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h1>🎓 <strong>Step-by-Step Tutorial: Member Registration in Umbraco 8</strong></h1>
<p><em>(Based on your real code and best practices)</em></p>
<hr>
<h2><strong>Step 1: Create the Member Properties in Umbraco</strong></h2>
<ul>
<li>
<p>In <strong>Members &gt; Member Types</strong>, edit the <strong>Member</strong> type.</p>
</li>
<li>
<p>Add these properties:</p>
<ul>
<li>
<p><strong>emailVerifyToken</strong> (Textstring) — stores the unique verification token</p>
</li>
<li>
<p><strong>emailVerified</strong> (True/False) — has the member verified their email?</p>
</li>
<li>
<p><strong>emailVerifiedDate</strong> (Date/Time) — when did verification occur?</p>
</li>
</ul>
</li>
<li>
<p>Add any others you wish (e.g., First Name, Last Name if you want to store separately).</p>
</li>
<li>
<p>In <strong>Members &gt; Member Groups</strong>, create a group named <strong>"Normal User"</strong> if it doesn't already exist.</p>
</li>
</ul>
<hr>
<h2><strong>Step 2: Create the Register ViewModel</strong></h2>
<p><strong>File:</strong> <code inline="">/Core/ViewModel/RegisterViewModel.cs</code></p>
<p>Already provided above; handles all fields and validation.</p>
<hr>
<h2><strong>Step 3: Create the Registration Form Partial View</strong></h2>
<p><strong>File:</strong> <code inline="">/Views/Partials/Register.cshtml</code></p>
<pre><code class="language-csharp">@model HighlyDeveloped.Core.ViewModel.RegisterViewModel

@using (Html.BeginUmbracoForm("HandleRegister", "Register"))
{
    @Html.AntiForgeryToken()
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.FirstName)
        @Html.TextBoxFor(m =&gt; m.FirstName, new { @class = "form-control" })
        @Html.ValidationMessageFor(m =&gt; m.FirstName)
    &lt;/div&gt;
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.LastName)
        @Html.TextBoxFor(m =&gt; m.LastName, new { @class = "form-control" })
        @Html.ValidationMessageFor(m =&gt; m.LastName)
    &lt;/div&gt;
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.Username)
        @Html.TextBoxFor(m =&gt; m.Username, new { @class = "form-control" })
        @Html.ValidationMessageFor(m =&gt; m.Username)
    &lt;/div&gt;
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.EmailAddress)
        @Html.TextBoxFor(m =&gt; m.EmailAddress, new { @class = "form-control" })
        @Html.ValidationMessageFor(m =&gt; m.EmailAddress)
    &lt;/div&gt;
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.Password)
        @Html.PasswordFor(m =&gt; m.Password, new { @class = "form-control" })
        @Html.ValidationMessageFor(m =&gt; m.Password)
    &lt;/div&gt;
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.ConfirmPassword)
        @Html.PasswordFor(m =&gt; m.ConfirmPassword, new { @class = "form-control" })
        @Html.ValidationMessageFor(m =&gt; m.ConfirmPassword)
    &lt;/div&gt;
    &lt;button type="submit" class="btn btn-primary"&gt;Register&lt;/button&gt;
}
@Html.ValidationSummary(true)
@if (TempData["status"] != null &amp;&amp; TempData["status"].ToString() == "OK")
{
    &lt;div class="alert alert-success"&gt;Thank you for registering! Please check your email to verify your account.&lt;/div&gt;
}
</code></pre>
<hr>
<h2><strong>Step 4: Surface Controller Logic</strong></h2>
<p><strong>File:</strong> <code inline="">/Core/Controllers/RegisterController.cs</code></p>
<p>Key steps:</p>
<ul>
<li>
<p>Renders the form.</p>
</li>
<li>
<p>On POST:</p>
<ul>
<li>
<p>Checks for existing email/username.</p>
</li>
<li>
<p>Creates member, sets password and role.</p>
</li>
<li>
<p>Generates and saves a unique verification token.</p>
</li>
<li>
<p>Sends verification email (<code inline="">_emailService.SendVerifyEmailAddressNotification</code>).</p>
</li>
<li>
<p>Returns feedback to user.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>Step 5: Email Verification Logic</strong></h2>
<ul>
<li>
<p>The member receives an email with a <strong>link</strong> containing the token.</p>
</li>
<li>
<p>When they visit this link, the <code inline="">RenderEmailVerification</code> action marks them as verified (sets <code inline="">emailVerified</code> to true, and the date).</p>
</li>
</ul>
<p><strong>Example verification link:</strong><br>
<code inline="">https://yourdomain.com/verify/?token=abcdef12345</code></p>
<hr>
<h2><strong>Step 6: Render the Registration Form Anywhere</strong></h2>
<p><strong>A. In your Register page template:</strong></p>
<pre><code class="language-csharp">@Html.Action("RenderRegister", "Register")
</code></pre>
<p>This ensures the form uses your ViewModel and server-side logic.</p>
<p><strong>B. (Optional) As a MacroPartial:</strong><br>
You can adapt the rendering method if you wish to allow RTE/grid placement.</p>
<hr>
<h2><strong>Step 7: Email Service</strong></h2>
<p>Your controller expects an <code inline="">IEmailService</code> with a method <code inline="">SendVerifyEmailAddressNotification(email, token)</code>.<br>
This service should generate an email with a verification link (see previous email service answer for patterns).</p>
<hr>
<h2><strong>Step 8: Member Login/Access</strong></h2>
<p>Once a user is verified, they can log in (build a similar controller/view model for login, and check <code inline="">emailVerified</code> on login if you want to enforce verification).</p>
<hr>
<h2><strong>Step 9: Summary Table</strong></h2>

Step | What/Where | Why
-- | -- | --
Member Properties | Member Type in Umbraco Backoffice | Store verification info per member
ViewModel | /ViewModel/RegisterViewModel.cs | Enforce validation for input
Partial View | /Views/Partials/Register.cshtml | Render the registration form
Controller | /Controllers/RegisterController.cs | Process registration, create member, email
Email Service | /Services/EmailService.cs | Send verification and notifications
Render Form | Template or macro usage | Allow placement anywhere needed
Verification | Link in email, handled by controller | Confirm identity before access


<hr>
<h1><strong>Narrative: How It Works</strong></h1>
<ol>
<li>
<p><strong>User fills out the registration form.</strong></p>
</li>
<li>
<p>The backend <strong>validates input</strong> and checks for duplicate accounts.</p>
</li>
<li>
<p>If all checks pass, it <strong>creates the member</strong> and assigns them a "Normal User" role.</p>
</li>
<li>
<p>A <strong>unique verification token</strong> is generated, saved to the member record, and a <strong>verification email</strong> is sent.</p>
</li>
<li>
<p>The user <strong>clicks the link</strong> in their email. If valid, they’re marked as verified in Umbraco.</p>
</li>
<li>
<p>User can now log in and use the site!</p>
</li>
</ol>
<hr>
<p><strong>This pattern gives you a secure, scalable, and user-friendly registration workflow in Umbraco 8.</strong><br>
If you want to see the code for the email verification email, login, or member profile management, just ask!</p></body></html>