# Create All Content Types in Umbraco

## Step 1: Understanding Document Types (And Why You Need Them)

**Imagine** you’re the admin of a growing website. You need a way to manage not just pages, but the “global” details—your site’s name, Twitter API credentials, email configuration, and spam protection keys—all in one place.

That’s where **Document Types** come in.
Think of them as **blueprints** for content in Umbraco. Every page, block, or setting is defined as a Document Type, with fields describing what editors can fill out. It ensures your site is organized, editors have structure, and developers get consistency.

---

## Step 2: Planning the “Site Settings” Document Type

**Goal:**
Build a “Site Settings” area in the backoffice, so editors can update site-wide info like the site’s name, Twitter credentials, email addresses, and reCAPTCHA keys—*all in one place*.

**Structure:**

* Main “Settings” node (in a separate, non-public area of the Content Tree)
* Fields for:

  * Site name (string)
  * “Is the site enabled?” (true/false)
  * Twitter API section
  * Email configuration section
  * ReCAPTCHA configuration

---

## Step 3: Creating the “Settings” Section in Umbraco Content

**Story:**
You want editors to find all site-wide settings under a single “Settings” node—not mixed in with website pages.

**How-To:**

1. **Login** to the Umbraco Backoffice.

2. **Go to:** Settings > Document Types.

3. **Click:** “Create new Document Type.”

4. **Name it:** `Site Settings`

   * **Alias:** `siteSettings`
   * **Description:** “Centralized settings for site-wide configuration.”

5. **Check:**

   * Is this a container for settings? **Yes**—disable “Is an element type” (you want it as a node in the Content tree).
   * Set icon (gear, wrench, or similar, for clarity).

---

## Step 4: Adding Groups and Properties (Fields)

**Narrative:**
Think of each group as a “section” in your settings panel. This helps editors find what they need quickly.

### **A. Site Basics**

* **Group name:** “Site”

  * **Property:**

    * Name: **Site Name**
      Alias: `siteName`
      Type: **Textstring**
      Description: “Display name for the site.”
    * Name: **Site Enabled**
      Alias: `siteEnabled`
      Type: **True/False**
      Description: “Toggle the site on/off for maintenance.”

### **B. Twitter API Credentials**

* **Group name:** “Twitter”

  * **Property:**

    * Name: **Twitter Access Token**
      Alias: `twitterAccessToken`
      Type: **Textstring**
    * Name: **Twitter Access Token Secret**
      Alias: `twitterAccessTokenSecret`
      Type: **Textstring**
    * Name: **Twitter Consumer Secret API**
      Alias: `twitterConsumerSecretApi`
      Type: **Textstring**

### **C. Email Settings**

* **Group name:** “Email”

  * **Property:**

    * Name: **Email From Address**
      Alias: `emailFromAddress`
      Type: **Textstring**
    * Name: **Admin Email Account**
      Alias: `adminEmailAccount`
      Type: **Textstring**
    * Name: **Test Email Accounts**
      Alias: `emailTestAccounts`
      Type: **Textarea** (or Textstring if only one address)

### **D. reCAPTCHA Settings**

* **Group name:** “ReCAPTCHA”

  * **Property:**

    * Name: **reCAPTCHA Site Key**
      Alias: `recaptchaSiteKey`
      Type: **Textstring**
    * Name: **reCAPTCHA Secret Key**
      Alias: `recaptchaSecretKey`
      Type: **Textstring**

---

## Step 5: Adding the Settings Node in the Content Tree

**Story:**
Now that your Document Type exists, you want editors to have a single “Settings” node in the Content area.

1. **Go to Content**.
2. Click “Create” and pick the “Site Settings” Document Type.
3. Name the node “Settings”.

**Tip:**
You should only have one “Settings” node. To enforce this, you can restrict allowed child nodes and/or use a content app/dashboard for strictness if needed.

---

## Step 6: Why Structure It This Way?

* **Editor-Friendly:** Editors get one place to update all global values.
* **Separation of Concerns:** Site settings are not mixed in with pages or blocks.
* **Consistent Access:** Developers can use `@Model.Value("propertyAlias")` or strongly-typed ModelsBuilder properties in code, ensuring settings are always available and type-safe.

---

## Step 7: Accessing Site Settings in Razor Views

**How do you pull these settings into your site’s templates?**
Assuming you only have one “Settings” node (and you know its location), you can query for it in your Razor views or via dependency injection in controllers.

```csharp
@{
    // Find the settings node (e.g., at root level)
    var settings = Umbraco.ContentAtRoot().FirstOrDefault(x => x.ContentType.Alias == "siteSettings");
}

@if (settings != null)
{
    <div>
        <span>Site Name: @settings.Value("siteName")</span>
        <span>Site Enabled: @(settings.Value<bool>("siteEnabled") ? "Yes" : "No")</span>
    </div>
}
```

---

## Step 8: Next Steps

**You’ve just created your first core Document Type for site-wide settings!**

* Next, use this same structured approach to create more Document Types: Home Page, Landing Page, Blog Post, etc.
* For each, decide: what info do editors need to manage? What makes sense to group together?

---

# Summary

* **Document Types** are the backbone of your content structure in Umbraco.
* A “Site Settings” Document Type centralizes global config.
* Divide fields into clear, named groups for easier editing.
* Place a single “Settings” node in the content tree.
* Access these values in your site templates for dynamic configuration.

---


