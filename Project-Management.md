<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project Management</h1>
<p>How this project is run. Contributor  and coding instructions live in <a href="Link">Contributor Guidelines</a>, this page records the team's <strong>process decisions</strong>.</p>

<h2>Development workflow</h2>
<ol>
<li><strong>Fork and clone</strong> the main repository. All work happens on your fork.</li>
<li><strong>Claim an issue</strong> before you start.</li>
<li><strong>Create a feature branch</strong> from <code>main</code> using our naming scheme (below). Never commit directly to <code>main</code>.</li>
<li><strong>Make your changes</strong> on the feature branch in your local clone. If a change is large, use a feature flag and split it across multiple pull requests.</li>
<li><strong>Rebase often</strong> onto the latest <code>upstream/main</code>, don't leave it until the end.</li>
<li><strong>Test</strong>, run the full test suite, run the application, and confirm it behaves as expected. All new or modified code must come with tests.</li>
<li><strong>Open a pull request</strong> against <code>main</code> on the upstream repository. Title must describe the change, not just the issue number. Body explains what changed and references the issue, e.g. <code>Fixes product search crash on empty query, closes #123</code>.</li>
<li><strong>Get a review.</strong> At least one other team member must review and approve.</li>
<li><strong>Squash commits</strong> and resolve any merge conflicts before merging.</li>
<li><strong>Merge</strong> once approved.</li>
</ol>
<h3>Branch naming scheme</h3>
<pre><code>&lt;type&gt;/&lt;issue-number&gt;-&lt;short-description&gt;
</code></pre>
<ul>
<li><code>feature/42-store-price-comparison</code></li>
<li><code>bugfix/57-null-price-parse</code></li>
<li><code>docs/12-wiki-setup</code></li>
</ul>
<p>Types used: <code>feature</code>, <code>bugfix</code>, <code>docs</code>, <code>test</code>,.</p>

<h2>Issue coordination</h2>
<ul>
<li>Every code or documentation contribution must be linked to an open issue. If no issue exists, create one first.</li>
<li><strong>One open claimed issue per person at a time.</strong> This stops issues being reserved but not worked on.</li>
<li>If someone else has already claimed an issue, don't work on it, unless the issue is explicitly large enough for two people, in which case both contributors are recorded in the issue.
<li>All coordination happens in issue or pull request comments so it is visible and permanent.</li>
<li>If you open an issue that someone else picks up, stay responsive to requests for more detail.</li>
</ul>

<h2>Issue approval process</h2>
<p>New issues (bug reports and feature requests) must be approved by the team <strong>before anyone starts work on them</strong>.</p>
<p><strong>Our process:</strong> Issues are reviewed and approved at the weekly Monday meetings as a group".</p>
<p>Before approving, the reviewer checks that:</p>
<ul>
<li>a bug report is reproducible against the latest version</li>
<li>a feature request fits the product scope agreed in the project proposal</li>
<li>no duplicate issue already exists</li>
<li>dependencies on other issues are flagged in a comment</li>
</ul>
<p>If required information is missing, comment on the issue asking the submitter for details rather than approving it.</p>

<h2>Managing dependencies between issues</h2>
<p>Before creating or starting an issue, scan the other open issues for technical dependencies. If you find one, record it as a comment on the issue:</p>
<ul>
<li><code>Depends on #123</code> - this issue cannot be completed until #123 is merged.</li>
<li><code>Blocks #123</code> - #123 cannot proceed until this one is done.</li>
</ul>
<p>Then coordinate directly in the issue comments with whoever owns the related work, and record the outcome of that coordination in the comments.</p>

<h2>Labels</h2>
<p>Default GitHub labels are used as intended. Our additional custom labels:</p>

Label | Meaning
-- | --
A1 | Planned for the Assignment 1 release
A2 | Deferred to the Assignment 2 iteration
approved | Issue has passed team approval and is ready to be claimed
blocked | Cannot proceed until a dependency is resolved
frontend | UI / CSS / Figma-related work
backend | Java application logic, data model, scraping/parsing
security | Raised by Snyk or otherwise security-related


<h2>Code review expectations</h2>
<p>Reviewers are expected to:</p>
<ul>
<li>pull the branch and <strong>run the test suite</strong>;</li>
<li><strong>run the application</strong> and confirm the change behaves as described;</li>
<li>check the code is readable, commented where non-obvious, and consistent with the rest of the codebase;</li>
<li>check tests were added or updated for the change;</li>
<li>leave constructive comments, say what is wrong and suggest a direction.</li>
</ul>
<p>Bugs found in review are fixed on the same branch before the PR is approved; a new issue is not needed for these. Do not merge until approval has been given.</p>

</body></html><!--EndFragment-->
</body>


## Releases

Releases follow semantic versioning principles. This includes release notes describing the features, fixes and known limitations in that release.