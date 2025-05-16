<p>You’d like a narrative, step-by-step tutorial focused on <strong>account management</strong> (member account/profile) in Umbraco 8, using the logic from your <code inline="">HighlyDeveloped.Core</code> code. I’ll extract, scan for relevant “account” code (controller/viewmodel), then walk you through how to implement a user profile/account area following your project’s approach.</p>
<hr>
<h3><strong>Step 1: Extract and Scan for Account-Related Code</strong></h3>

<p>Your account management logic is in:</p>
<ul>
<li>
<p><code inline="">ViewModel/AccountViewModel.cs</code></p>
</li>
<li>
<p><code inline="">Controllers/AccountController.cs</code></p>
</li>
</ul>
<p>Let’s break these down, then write you a <strong>best-practice, step-by-step guide for user profile/account management in Umbraco 8</strong>.</p>
<hr>
<h3><strong>Step 2: Review <code inline="">AccountViewModel.cs</code></strong></h3>

<p>Your <code inline="">AccountViewModel</code> is designed for a <strong>"My Account" or profile page</strong> and includes:</p>
<ul>
<li>
<p><strong>Name</strong> (required)</p>
</li>
<li>
<p><strong>Email</strong> (required, email format)</p>
</li>
<li>
<p><strong>Username</strong> (readonly/display only)</p>
</li>
<li>
<p><strong>Password</strong> and <strong>ConfirmPassword</strong> (for password change, with validation)</p>
</li>
</ul>
<hr>
<h3><strong>Step 3: Review <code inline="">AccountController.cs</code></strong></h3>
<p>Now let’s look at the logic for displaying and updating account information.</p>

<p>Your <code inline="">AccountController</code> provides robust <strong>profile/account management</strong> for logged-in Umbraco members:</p>
<ul>
<li>
<p><strong>RenderMyAccount</strong>:</p>
<ul>
<li>
<p>Checks if the member is logged in.</p>
</li>
<li>
<p>Fetches their details (name, email, username) and populates the view model.</p>
</li>
</ul>
</li>
<li>
<p><strong>HandleUpdateDetails</strong>:</p>
<ul>
<li>
<p>Validates the form.</p>
</li>
<li>
<p>Updates the member’s name and email if logged in.</p>
</li>
<li>
<p>Saves changes and returns confirmation.</p>
</li>
</ul>
</li>
<li>
<p><strong>HandlePasswordChange</strong>:</p>
<ul>
<li>
<p>Validates the form.</p>
</li>
<li>
<p>Checks the member is logged in.</p>
</li>
<li>
<p>Attempts to change the password.</p>
</li>
<li>
<p>Shows success or error feedback.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h1>📝 Step-by-Step: "My Account" (Profile) Management in Umbraco 8</h1>
<p><em>(With code and best practices from your project)</em></p>
<hr>
<h2><strong>Step 1: Ensure Member Type Has the Required Fields</strong></h2>
<ul>
<li>
<p>In <strong>Umbraco Backoffice &gt; Members &gt; Member Types ("Member")</strong>, make sure the standard properties (Name, Email, Username, Password) exist.</p>
</li>
<li>
<p>Optionally, add any custom profile fields you want your users to manage.</p>
</li>
</ul>
<hr>
<h2><strong>Step 2: Create the Account ViewModel</strong></h2>
<p><strong>File:</strong> <code inline="">/ViewModel/AccountViewModel.cs</code><br>
<em>(You already have this)</em></p>
<ul>
<li>
<p>Name (required)</p>
</li>
<li>
<p>Email (required, email format)</p>
</li>
<li>
<p>Username (read-only)</p>
</li>
<li>
<p>Password &amp; ConfirmPassword (for changing password, not required for detail changes)</p>
</li>
</ul>
<hr>
<h2><strong>Step 3: Create "My Account" Partial View</strong></h2>
<p><strong>File:</strong> <code inline="">/Views/Partials/MyAccount/MyAccount.cshtml</code></p>
<pre><code class="language-csharp">@model HighlyDeveloped.Core.ViewModel.AccountViewModel

@using (Html.BeginUmbracoForm("HandleUpdateDetails", "Account"))
{
    @Html.AntiForgeryToken()
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.Name)
        @Html.TextBoxFor(m =&gt; m.Name, new { @class = "form-control" })
        @Html.ValidationMessageFor(m =&gt; m.Name)
    &lt;/div&gt;
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.Email)
        @Html.TextBoxFor(m =&gt; m.Email, new { @class = "form-control" })
        @Html.ValidationMessageFor(m =&gt; m.Email)
    &lt;/div&gt;
    &lt;div class="form-group"&gt;
        @Html.LabelFor(m =&gt; m.Username)
        @Html.TextBoxFor(m =&gt; m.Username, new { @class = "form-control", @readonly = "readonly" })
    &lt;/div&gt;
    &lt;button type="submit" class="btn btn-primary"&gt;Update Details&lt;/button&gt;
}
@if (TempData["status"] != null &amp;&amp; TempData["status"].ToString() == "Updated Details")
{
    &lt;div class="alert alert-success"&gt;Your details were updated!&lt;/div&gt;
}

&lt;hr/&gt;

@using (Html.BeginUmbracoForm("HandlePasswordChange", "Account"))
{
    @Html.AntiForgeryToken()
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
    &lt;button type="submit" class="btn btn-warning"&gt;Change Password&lt;/button&gt;
}
@if (TempData["status"] != null &amp;&amp; TempData["status"].ToString() == "Updated Password")
{
    &lt;div class="alert alert-success"&gt;Your password was updated!&lt;/div&gt;
}

@Html.ValidationSummary(true)
@if (!User.Identity.IsAuthenticated)
{
    &lt;div class="alert alert-danger"&gt;You must be logged in to manage your account.&lt;/div&gt;
}
</code></pre>
<hr>
<h2><strong>Step 4: Controller Logic</strong></h2>
<p><strong>File:</strong> <code inline="">/Controllers/AccountController.cs</code></p>
<ul>
<li>
<p><strong>RenderMyAccount</strong>:</p>
<ul>
<li>
<p>Loads the current logged-in member, populates and returns the view model.</p>
</li>
</ul>
</li>
<li>
<p><strong>HandleUpdateDetails</strong>:</p>
<ul>
<li>
<p>Only updates details if the model is valid and the user is logged in.</p>
</li>
</ul>
</li>
<li>
<p><strong>HandlePasswordChange</strong>:</p>
<ul>
<li>
<p>Validates new password (min length, matches confirm).</p>
</li>
<li>
<p>Saves the new password securely.</p>
</li>
</ul>
</li>
<li>
<p><strong>All methods return the user to the current page with success/error messages.</strong></p>
</li>
</ul>
<hr>
<h2><strong>Step 5: Render "My Account" on the Site</strong></h2>
<p><strong>In your "My Account" or "Profile" page template:</strong></p>
<pre><code class="language-csharp">@Html.Action("RenderMyAccount", "Account")
</code></pre>
<ul>
<li>
<p>This will load the form with the logged-in user’s details and let them update or change their password.</p>
</li>
</ul>
<hr>
<h2><strong>Step 6: Security Best Practices</strong></h2>
<ul>
<li>
<p>All account actions are protected with <code inline="">[ValidateAntiForgeryToken]</code> and check the user is authenticated.</p>
</li>
<li>
<p>The password is never shown or stored in plain text.</p>
</li>
<li>
<p>Username is read-only (not editable for security and consistency).</p>
</li>
</ul>
<hr>
<h2><strong>Step 7: User Experience</strong></h2>
<ul>
<li>
<p>The user logs in, then can access the "My Account" page.</p>
</li>
<li>
<p>They can update their name and email, and set a new password if desired.</p>
</li>
<li>
<p>If not logged in, they see a clear error.</p>
</li>
<li>
<p>Feedback for successful or failed updates is shown with <code inline="">TempData</code> and <code inline="">ModelState</code> messages.</p>
</li>
</ul>
<hr>
<h2><strong>Step 8: Summary Table</strong></h2>

Step | What/Where | Why
-- | -- | --
ViewModel | /ViewModel/AccountViewModel.cs | Structure/profile validation
Partial View | /Views/Partials/MyAccount/MyAccount.cshtml | Edit details & password
Controller | /Controllers/AccountController.cs | Handles all update logic
Render Form | Page template | Place profile anywhere needed


<hr>
<h2><strong>Step 9: Extending the Profile</strong></h2>
<ul>
<li>
<p>To add more fields (e.g. address, bio, phone), add them to both the <strong>Member Type</strong> and <strong>AccountViewModel</strong>, and update the controller and view accordingly.</p>
</li>
<li>
<p>For GDPR or privacy compliance, consider adding an "account delete" request or export data option.</p>
</li>
</ul>
<hr>
<h1><strong>Narrative Flow: How “My Account” Works</strong></h1>
<ol>
<li>
<p><strong>User logs in</strong> and accesses the My Account/Profile page.</p>
</li>
<li>
<p>The site <strong>loads their data</strong> from Umbraco’s Members system.</p>
</li>
<li>
<p>The user can <strong>edit their name/email</strong> and submit, or set a <strong>new password</strong>.</p>
</li>
<li>
<p>The backend <strong>validates, saves, and confirms</strong> changes.</p>
</li>
<li>
<p><strong>All updates are secure</strong>, with feedback for the user.</p>
</li>
</ol>
<hr>
<p><strong>You now have a robust, secure, and extensible profile/account area for your Umbraco 8 site!</strong><br>