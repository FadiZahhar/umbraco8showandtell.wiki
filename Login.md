<p>Your login logic is in:</p>
<ul>
<li>
<p><strong>ViewModel/LoginViewModel.cs</strong></p>
</li>
<li>
<p><strong>Controllers/LoginController.cs</strong></p>
</li>
</ul>
<p>Let’s read and break down these files, then walk through a step-by-step Umbraco 8 login guide using your architecture.</p>
<hr>
<h3><strong>Step 2: Review <code inline="">LoginViewModel.cs</code></strong></h3>

<p>Your <code inline="">LoginViewModel</code> is straightforward:</p>
<ul>
<li>
<p><strong>Username</strong> (required)</p>
</li>
<li>
<p><strong>Password</strong> (required)</p>
</li>
<li>
<p><strong>RedirectUrl</strong> (optional, for post-login redirection)</p>
</li>
</ul>
<hr>
<h3><strong>Step 3: Review <code inline="">LoginController.cs</code></strong></h3>
<p>Let’s see how the login workflow is handled.</p>

<p>Your <code inline="">LoginController</code> implements a <strong>best-practice, secure login process</strong> for Umbraco 8 Members, including:</p>
<ul>
<li>
<p><strong>Login with username and password</strong></p>
</li>
<li>
<p>Checks for:</p>
<ul>
<li>
<p>User existence</p>
</li>
<li>
<p>Account locked</p>
</li>
<li>
<p>Email verified (<code inline="">emailVerified</code> custom property)</p>
</li>
</ul>
</li>
<li>
<p>If successful, logs in the member and redirects.</p>
</li>
<li>
<p><strong>Forgotten password</strong> and <strong>reset password</strong> workflows, each with view models, secure tokens, expiry dates, and email notifications.</p>
</li>
</ul>
<hr>
<h1><strong>Step-by-Step: Secure Member Login in Umbraco 8</strong></h1>
<p><em>(Based on your project’s architecture and code)</em></p>
<hr>
<h2><strong>Step 1: Prepare Member Type and Properties</strong></h2>
<p>In <strong>Umbraco Backoffice &gt; Members &gt; Member Types ("Member")</strong>, ensure these properties:</p>
<ul>
<li>
<p><strong>emailVerified</strong> (True/False)</p>
</li>
<li>
<p><strong>resetLinkToken</strong> (Textstring)</p>
</li>
<li>
<p><strong>resetExpiryDate</strong> (Date/Time)</p>
</li>
</ul>
<p>You’ll also want standard member fields: Username, Email, Password, and any profile fields you require.</p>
<hr>
<h2><strong>Step 2: Create the Login ViewModel</strong></h2>
<p><strong>File:</strong> <code inline="">/ViewModel/LoginViewModel.cs</code></p>
<pre><code class="language-csharp">public class LoginViewModel
{
    [Display(Name = "Username")]
    [Required]
    public string Username { get; set; }

    [Display(Name = "Password")]
    [Required]
    public string Password { get; set; }

    public string RedirectUrl { get; set; }
}
</code></pre>
<hr>
<h2><strong>Step 3: Create the Login Partial View</strong></h2>
<p><strong>File:</strong> <code inline="">/Views/Partials/Login/Login.cshtml</code></p>
<pre><code class="language-csharp">@model HighlyDeveloped.Core.ViewModel.LoginViewModel

@using (Html.BeginUmbracoForm("HandleLogin", "Login"))
{
    @Html.AntiForgeryToken()
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.Username)
        @Html.TextBoxFor(m =&gt; m.Username, new { @class = "form-control" })
        @Html.ValidationMessageFor(m =&gt; m.Username)
    &lt;/div&gt;
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.Password)
        @Html.PasswordFor(m =&gt; m.Password, new { @class = "form-control" })
        @Html.ValidationMessageFor(m =&gt; m.Password)
    &lt;/div&gt;
    @Html.HiddenFor(m =&gt; m.RedirectUrl)
    &lt;button type="submit" class="btn btn-primary"&gt;Login&lt;/button&gt;
}
@Html.ValidationSummary(true)
@if (TempData["status"] != null &amp;&amp; TempData["status"].ToString() == "OK")
{
    &lt;div class="alert alert-success"&gt;Login successful!&lt;/div&gt;
}
</code></pre>
<hr>
<h2><strong>Step 4: Login Controller Logic</strong></h2>
<p><strong>File:</strong> <code inline="">/Controllers/LoginController.cs</code></p>
<p><strong>Key points:</strong></p>
<ul>
<li>
<p>Renders the login form.</p>
</li>
<li>
<p>On POST:</p>
<ul>
<li>
<p>Validates the form.</p>
</li>
<li>
<p>Checks for user existence and locked status.</p>
</li>
<li>
<p>Checks if email is verified (<code inline="">emailVerified</code> property).</p>
</li>
<li>
<p>Attempts login using <code inline="">Members.Login(username, password)</code>.</p>
</li>
<li>
<p>If login is successful, redirects to the originally requested page.</p>
</li>
</ul>
</li>
</ul>
<p><strong>Failure at any point results in a clear ModelState error for the user.</strong></p>
<hr>
<h2><strong>Step 5: Render the Login Form Anywhere</strong></h2>
<p>Add to your login page template:</p>
<pre><code class="language-csharp">@Html.Action("RenderLogin", "Login")
</code></pre>
<p>Or, in the grid/RTE as a MacroPartial if you adapt rendering.</p>
<hr>
<h2><strong>Step 6: Forgotten Password Workflow</strong></h2>
<p><strong>(Optional, but strongly recommended for real-world apps)</strong></p>
<ul>
<li>
<p><strong>Forgotten Password:</strong></p>
<ul>
<li>
<p>Form collects email address.</p>
</li>
<li>
<p>Controller checks for member and sends an email with a reset link (token &amp; expiry).</p>
</li>
</ul>
</li>
<li>
<p><strong>Reset Password:</strong></p>
<ul>
<li>
<p>User visits link with token; enters new password.</p>
</li>
<li>
<p>Controller checks token and expiry; updates password if valid.</p>
</li>
</ul>
</li>
</ul>
<p>This protects user accounts and helps users recover access.</p>
<hr>
<h2><strong>Step 7: Summary Table</strong></h2>

Step | What/Where | Why
-- | -- | --
Member Properties | Member Type + custom properties | Support verification, password reset
ViewModel | /ViewModel/LoginViewModel.cs | Structure and validation
Partial View | /Views/Partials/Login/Login.cshtml | Render login form
Controller | /Controllers/LoginController.cs | Handles login, forgot/reset logic
Render Form | Page template or macro | Place login anywhere you need it


<hr>
<h2><strong>Step 8: How it Works—Narrative Flow</strong></h2>
<ol>
<li>
<p><strong>User visits the login page.</strong></p>
</li>
<li>
<p>The login form is shown, collecting username and password.</p>
</li>
<li>
<p>On submit:</p>
<ul>
<li>
<p>Form validation runs.</p>
</li>
<li>
<p>System checks for:</p>
<ul>
<li>
<p>User existence</p>
</li>
<li>
<p>Locked account</p>
</li>
<li>
<p>Email verification</p>
</li>
</ul>
</li>
<li>
<p>Credentials are checked with <code inline="">Members.Login</code>.</p>
</li>
<li>
<p>If successful, user is logged in and redirected.</p>
</li>
<li>
<p>If not, the user sees helpful feedback.</p>
</li>
</ul>
</li>
<li>
<p>If the user forgets their password, they can use the "Forgotten Password" form.</p>
<ul>
<li>
<p>A secure email with a reset link and expiry is sent.</p>
</li>
<li>
<p>The user can set a new password using the reset page.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2><strong>Best Practice Tips</strong></h2>
<ul>
<li>
<p><strong>Always use anti-forgery tokens</strong> on forms.</p>
</li>
<li>
<p><strong>Provide clear feedback</strong> for errors (user not found, locked out, not verified).</p>
</li>
<li>
<p><strong>Support secure password reset</strong>.</p>
</li>
<li>
<p><strong>Use roles/groups</strong> for member authorization if needed.</p>
</li>
<li>
<p><strong>Consider adding brute-force lockout</strong> or CAPTCHA on repeated failures.</p>
</li>
</ul>
<hr>
<p><strong>This matches modern, secure login patterns and is built to scale with your Umbraco 8 project.</strong></p>