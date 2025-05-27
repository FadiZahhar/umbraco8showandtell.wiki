## 🧰 Prerequisites

Ensure you have:

* An Umbraco 8 project set up and running.
* Access to the project's file system and the Umbraco backoffice.
* Basic knowledge of Razor syntax and Umbraco's templating system.

---

## 📁 Step 1: Create the Sitemap Template

1. In the Umbraco backoffice, navigate to **Settings** > **Templates**.
2. Create a new template named `XmlSitemap`.
3. Replace the default content with the following Razor code:([[www.helloblake.com on Notion](https://letswritecode.net/articles/umbraco-razor-xml-sitemap/?utm_source=chatgpt.com)][1])

```csharp
@inherits Umbraco.Web.Mvc.UmbracoTemplatePage
@using System.Xml.Linq
@{
    Layout = null;
    Response.ContentType = "text/xml";
    var nodes = Umbraco.ContentAtRoot().DescendantsOrSelf().Where(x => x.IsVisible());
    var urlset = new XElement("urlset",
        new XAttribute(XNamespace.Xmlns + "xsi", "http://www.w3.org/2001/XMLSchema-instance"),
        new XAttribute("xmlns", "http://www.sitemaps.org/schemas/sitemap/0.9"),
        new XAttribute(XNamespace.Get("http://www.w3.org/2001/XMLSchema-instance") + "schemaLocation",
            "http://www.sitemaps.org/schemas/sitemap/0.9 " +
            "http://www.sitemaps.org/schemas/sitemap/0.9/sitemap.xsd")
    );

    foreach (var node in nodes)
    {
        var url = new XElement("url",
            new XElement("loc", node.Url(mode: UrlMode.Absolute)),
            new XElement("lastmod", node.UpdateDate.ToString("yyyy-MM-ddTHH:mm:sszzz"))
        );
        urlset.Add(url);
    }

    var sitemap = new XDocument(new XDeclaration("1.0", "utf-8", "yes"), urlset);
    @sitemap.Declaration
    @sitemap
}
```



This code:

* Sets the response content type to XML.
* Retrieves all visible content nodes.
* Generates an XML sitemap with `<loc>` and `<lastmod>` elements for each node.([[Stack Overflow](https://stackoverflow.com/questions/67468800/build-complex-sitemap-with-umbraco?utm_source=chatgpt.com)][2], [[Swimburger](https://swimburger.net/blog/umbraco/crawling-through-umbraco-with-sitemaps?utm_source=chatgpt.com)][3])

---

## 📄 Step 2: Create the Sitemap Document Type

1. Navigate to **Settings** > **Document Types**.
2. Create a new document type named `Sitemap`.
3. Under the **Templates** tab, associate it with the `XmlSitemap` template you just created.
4. Ensure this document type is allowed at the root level if you plan to place it at the root of your content tree.([[Nicola Ayan](https://blog.nicolaayan.com/2018/03/05/generate-an-umbraco-sitemap/?utm_source=chatgpt.com)][4], [[v8.codeshare.co.uk](https://v8.codeshare.co.uk/blog/umbraco-html-sitemap-template-example-using-razor/?utm_source=chatgpt.com)][5])

---

## 🧱 Step 3: Create the Sitemap Content Node

1. Navigate to **Content**.
2. Create a new content node using the `Sitemap` document type.
3. Name it `sitemap` (this will result in a URL like `https://www.yoursite.com/sitemap/`).
4. Publish the node.([[Gist](https://gist.github.com/jondjones/331bd1bb25e0339fe3c21d1b6d2de80e?utm_source=chatgpt.com)][6], [[Nicola Ayan](https://blog.nicolaayan.com/2018/03/05/generate-an-umbraco-sitemap/?utm_source=chatgpt.com)][4], [[docs.umbraco.com](https://docs.umbraco.com/umbraco-cms/10.latest/tutorials/creating-an-xml-site-map?utm_source=chatgpt.com)][7])

---

## 🔁 Step 4: Configure URL Rewriting (Optional)

To serve the sitemap at `https://www.yoursite.com/sitemap.xml`, you can set up a URL rewrite rule.

1. Open your site's `web.config` file.
2. Locate the `<system.webServer>` section.
3. Add the following rewrite rule:([[Nicola Ayan](https://blog.nicolaayan.com/2018/03/05/generate-an-umbraco-sitemap/?utm_source=chatgpt.com)][4])

```xml
<rewrite>
  <rules>
    <rule name="Sitemap XML" stopProcessing="true">
      <match url="^sitemap\.xml$" />
      <action type="Rewrite" url="/sitemap/" />
    </rule>
  </rules>
</rewrite>
```



This rule rewrites requests from `/sitemap.xml` to `/sitemap/`, allowing search engines to access your sitemap at the standard URL.

---

## ✅ Step 5: Submit Your Sitemap to Search Engines

* **[Google Search Console](https://search.google.com/search-console)**:

  1. Log in to your [Google Search Console](https://search.google.com/search-console).
  2. Select your property.
  3. Navigate to **Sitemaps**.
  4. Enter `sitemap.xml` and click **Submit**.([[Seer Interactive](https://www.seerinteractive.com/insights/how-to-create-and-submit-a-xml-sitemap?utm_source=chatgpt.com)][8], [[www.helloblake.com on Notion](https://letswritecode.net/articles/umbraco-razor-xml-sitemap/?utm_source=chatgpt.com)][1], [[Nicola Ayan](https://blog.nicolaayan.com/2018/03/05/generate-an-umbraco-sitemap/?utm_source=chatgpt.com)][4])

* **Bing Webmaster Tools**:

  1. Log in to [[Bing Webmaster Tools](https://www.bing.com/webmasters/)](https://www.bing.com/webmasters/).
  2. Select your site.
  3. Navigate to **Sitemaps**.
  4. Enter the full URL to your sitemap and submit.

---

## 🛠️ Optional Enhancements

* **Exclude Specific Pages**: Add a boolean property (e.g., `excludeFromSitemap`) to your document types. Modify the Razor code to filter out nodes where this property is true.([[v8.codeshare.co.uk](https://v8.codeshare.co.uk/blog/umbraco-html-sitemap-template-example-using-razor/?utm_source=chatgpt.com)][5])

* **Multilingual Support**: For multilingual sites, ensure your sitemap includes alternate URLs for each language variant using the `<xhtml:link>` tag.([[Umbraco](https://umbraco.com/knowledge-base/sitemap/?utm_source=chatgpt.com)][9])

* **Caching**: Implement caching to reduce server load, especially for large sites.

---

Feel free to customize the sitemap generation logic to fit your site's specific needs. If you need assistance with advanced features like handling multilingual content or integrating with SEO tools, don't hesitate to ask!

[1]: https://letswritecode.net/articles/umbraco-razor-xml-sitemap/?utm_source=chatgpt.com "Umbraco Razor XML Sitemap - LetsWriteCode"
[2]: https://stackoverflow.com/questions/67468800/build-complex-sitemap-with-umbraco?utm_source=chatgpt.com "Build complex sitemap with Umbraco - Stack Overflow"
[3]: https://swimburger.net/blog/umbraco/crawling-through-umbraco-with-sitemaps?utm_source=chatgpt.com "Crawling through Umbraco with Sitemaps - Swimburger - .NET"
[4]: https://blog.nicolaayan.com/2018/03/05/generate-an-umbraco-sitemap/?utm_source=chatgpt.com "How to generate an Umbraco XML Sitemap dynamically – Nicola Ayan"
[5]: https://v8.codeshare.co.uk/blog/umbraco-html-sitemap-template-example-using-razor/?utm_source=chatgpt.com "Umbraco HTML Sitemap Template Example Using Razor | codeshare.co.uk ..."
[6]: https://gist.github.com/jondjones/331bd1bb25e0339fe3c21d1b6d2de80e?utm_source=chatgpt.com "How To Build A Sitemap.XML Using Umbraco 8 - 3 - GitHub Gist"
[7]: https://docs.umbraco.com/umbraco-cms/10.latest/tutorials/creating-an-xml-site-map?utm_source=chatgpt.com "Creating an XML Sitemap | Umbraco CMS"
[8]: https://www.seerinteractive.com/insights/how-to-create-and-submit-a-xml-sitemap?utm_source=chatgpt.com "How to Create and Submit a XML Sitemap | Seer Interactive"
[9]: https://umbraco.com/knowledge-base/sitemap/?utm_source=chatgpt.com "What is a Sitemap? Updated intro to XML sitemaps [2022] - Umbraco"