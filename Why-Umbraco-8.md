Umbraco 8 is a major version of the Umbraco CMS (Content Management System) that was officially released in February 2019. Here’s <strong>why you might encounter or work with Umbraco 8</strong>:</p>
<hr>
<h3><strong>Why Umbraco 8?</strong></h3>
<ol>
<li>
<p><strong>Widespread Adoption (Legacy Projects):</strong></p>
<ul>
<li>
<p>Many businesses and agencies launched sites on Umbraco 8 between 2019–2021. If you’re maintaining, upgrading, or inheriting projects, there’s a high chance they’re built on Umbraco 8.</p>
</li>
</ul>
</li>
<li>
<p><strong>Modernized Architecture:</strong></p>
<ul>
<li>
<p>Umbraco 8 introduced significant architectural improvements over Umbraco 7:</p>
<ul>
<li>
<p><strong>Infinite Editing:</strong> Allowed content editors to work on related content without losing context.</p>
</li>
<li>
<p><strong>Language Variants:</strong> Built-in multilingual content editing and management.</p>
</li>
<li>
<p><strong>Content Apps:</strong> Custom add-ons for editors, such as dashboards and analytics, inside the editing experience.</p>
</li>
<li>
<p><strong>Improved Cache &amp; Performance:</strong> More efficient caching and lazy loading for better performance.</p>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Developer Experience:</strong></p>
<ul>
<li>
<p>Still based on .NET Framework (not .NET Core/.NET 5+), which made it easy for teams invested in .NET Framework to build and maintain.</p>
</li>
<li>
<p>Strong documentation and community support, especially during its peak years.</p>
</li>
</ul>
</li>
<li>
<p><strong>Training and Documentation:</strong></p>
<ul>
<li>
<p>Many tutorials, courses, and agency playbooks still use Umbraco 8 as their basis. If you’re learning Umbraco or working with teams, you’ll encounter lots of Umbraco 8 resources.</p>
</li>
</ul>
</li>
<li>
<p><strong>Stability:</strong></p>
<ul>
<li>
<p>By late 2020, Umbraco 8 had reached a stable, mature state with lots of bug fixes and available packages.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>Why Not Umbraco 8 for New Projects?</strong></h3>
<ul>
<li>
<p><strong>Newer versions (Umbraco 9, 10, 11, 12, 13, 14, and now 15)</strong> run on .NET 5/6/7/8 (cross-platform, faster, better security).</p>
</li>
<li>
<p><strong>Long-term support</strong>: Umbraco 8 is no longer the recommended version for new builds.</p>
</li>
<li>
<p><strong>Modern features</strong>: Newer versions offer headless capabilities, better APIs, improved backoffice UX, and are future-proof.</p>
</li>
</ul>
<hr>
<h3><strong>Summary Table</strong></h3>

Use Umbraco 8 If... | Use Umbraco 10+ If...
-- | --
Maintaining an existing Umbraco 8 project | Starting a new project from scratch
Need .NET Framework support | Want cross-platform .NET 6+ support
Using legacy plugins only available on v8 | Need best performance, modern features, security


<hr>
<p><strong>TL;DR:</strong><br>
Umbraco 8 is still very relevant for maintenance, upgrades, or when dealing with established enterprise solutions, but for greenfield projects, Umbraco 10+ is the best choice.</p>
<hr>

<p>Absolutely! Here’s a clear rundown of what’s <strong>new and improved in Umbraco 10+</strong> compared to Umbraco 8. I’ll highlight the most important changes and why they matter for developers and editors.</p>
<hr>
<h2><strong>What’s New in Umbraco 10+ vs. Umbraco 8?</strong></h2>
<h3><strong>1. .NET Core and Cross-Platform Support</strong></h3>
<ul>
<li>
<p><strong>Umbraco 10+</strong> is built on <strong>.NET 6/7/8 (LTS)</strong> — cross-platform (Windows, Linux, Mac), faster, more secure.</p>
</li>
<li>
<p><strong>Umbraco 8</strong> runs only on the legacy <strong>.NET Framework (Windows only)</strong>.</p>
</li>
<li>
<p><strong>Why it matters:</strong> You can now host Umbraco sites anywhere and take advantage of modern .NET tech.</p>
</li>
</ul>
<hr>
<h3><strong>2. Headless Capabilities &amp; Modern APIs</strong></h3>
<ul>
<li>
<p><strong>Umbraco 10+</strong> offers a robust <strong>Content Delivery API</strong> (headless) and a modern <strong>OpenAPI/Swagger</strong> endpoint for integrations.</p>
</li>
<li>
<p><strong>Umbraco 8</strong> had only basic APIs, mostly for backoffice extensions.</p>
</li>
<li>
<p><strong>Why it matters:</strong> Easily build SPA apps, mobile apps, or multi-channel experiences.</p>
</li>
</ul>
<hr>
<h3><strong>3. Package Ecosystem:</strong></h3>
<ul>
<li>
<p><strong>Umbraco 10+</strong> supports <strong>NuGet-based package management</strong> and “Composable DXP” architecture.</p>
</li>
<li>
<p>Packages are easier to install, update, and develop.</p>
</li>
<li>
<p><strong>Why it matters:</strong> Faster dev workflow, safer updates.</p>
</li>
</ul>
<hr>
<h3><strong>4. Modern Backoffice &amp; Improved UX</strong></h3>
<ul>
<li>
<p>Backoffice UI is faster, more accessible, and is being actively improved.</p>
</li>
<li>
<p>More extensible, with a move towards <strong>Web Components and AngularJS phase-out</strong>.</p>
</li>
<li>
<p><strong>Why it matters:</strong> Editors get a smoother experience, devs can build cleaner customizations.</p>
</li>
</ul>
<hr>
<h3><strong>5. Long-Term Support (LTS) Releases</strong></h3>
<ul>
<li>
<p><strong>Umbraco 10, 13, etc.</strong> are LTS releases — guaranteed security and bug fixes for years.</p>
</li>
<li>
<p><strong>Umbraco 8</strong> is no longer LTS.</p>
</li>
<li>
<p><strong>Why it matters:</strong> Peace of mind for business-critical sites.</p>
</li>
</ul>
<hr>
<h3><strong>6. Stronger Multilingual Support</strong></h3>
<ul>
<li>
<p>Multi-language (“Variants”) editing is even smoother and improved in 10+.</p>
</li>
<li>
<p>Better UI for language management and translation workflows.</p>
</li>
</ul>
<hr>
<h3><strong>7. Stronger Typing and ModelsBuilder</strong></h3>
<ul>
<li>
<p>Uses modern <strong>source generators</strong> for ModelsBuilder, resulting in better performance and type safety.</p>
</li>
<li>
<p>No more “AppData” folder pollution — models can be generated in-memory or to a desired location.</p>
</li>
</ul>
<hr>
<h3><strong>8. Cloud Native &amp; Modern DevOps</strong></h3>
<ul>
<li>
<p>Easier to containerize (Docker/Kubernetes support), better CI/CD pipeline compatibility.</p>
</li>
<li>
<p>Azure, AWS, and other cloud platforms fully supported.</p>
</li>
</ul>
<hr>
<h3><strong>9. Dependency Injection (DI) by Default</strong></h3>
<ul>
<li>
<p>Everything is built to use .NET Core’s DI — services, controllers, etc.</p>
</li>
<li>
<p>Makes code more testable and maintainable.</p>
</li>
</ul>
<hr>
<h3><strong>10. Better Performance &amp; Security</strong></h3>
<ul>
<li>
<p>Massive improvements in performance and memory usage.</p>
</li>
<li>
<p>Security updates flow faster, aligning with .NET LTS.</p>
</li>
</ul>
<hr>
<h3><strong>11. Upgrade Path</strong></h3>
<ul>
<li>
<p>Tools and guidance available for migrating from v8 → v10+.</p>
</li>
<li>
<p>Umbraco is investing in making major upgrades less painful going forward.</p>
</li>
</ul>
<hr>
<h2><strong>Quick Table: Major Differences</strong></h2>

Feature | Umbraco 8 | Umbraco 10+
-- | -- | --
Framework | .NET Framework | .NET 6/7/8 (cross-plat)
Hosting | Windows only | Windows, Linux, Mac
Headless API | Basic | Full Content API
Backoffice UI | AngularJS | Modernized/ongoing
Dependency Injection | Manual | Built-in (native)
Packages | Old installer | NuGet, modern tooling
LTS Support | Ended | Yes (10, 13, etc.)
ModelsBuilder | T4 templates | Source generators
Performance/Security | Good (for time) | Best


<hr>
<h2><strong>TL;DR</strong></h2>
<p><strong>Umbraco 10+ is faster, safer, cloud-ready, cross-platform, and future-proof, with better APIs, backoffice, and developer experience.</strong></p>
<hr>

Absolutely! Here’s a quick **response template** you can use to offer help planning a migration from Umbraco 8 to 10+ (feel free to adjust the tone as you like):

---

**Let me know if you need help planning a migration from Umbraco 8 to 10+.**
The upgrade process introduces many benefits, including improved performance, cross-platform hosting, and long-term support, but it does require a careful approach. I can help with:

* **Assessing your current Umbraco 8 setup** (content types, custom code, packages)
* **Identifying breaking changes** and compatibility issues
* **Creating a step-by-step migration plan** to move your solution safely to Umbraco 10+ (or latest LTS)
* **Testing and validating the migration** to ensure everything works smoothly
* **Optimizing your new Umbraco instance** for performance, security, and modern best practices

If you’d like to discuss migration options or need a tailored plan for your project, just let me know!

---


