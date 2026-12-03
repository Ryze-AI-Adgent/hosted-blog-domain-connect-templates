<!-- ryze-readme-header-v7 -->

<p align="center">
  <a href="https://www.get-ryze.ai/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=ryze-hosted-blog-domain-connect-templates&amp;utm_content=readme_logo">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/ryze-wordmark-dark.png">
      <img alt="Ryze AI" src="assets/ryze-wordmark-light.png" width="270">
    </picture>
  </a>
</p>

<h1 align="center">Domain Connect Templates with Ryze Hosting</h1>

<p align="center">Use these Domain Connect DNS templates to point a root domain or a blog subdomain to <a href="https://www.get-ryze.ai/">Ryze</a> Hosting. Choose the template that matches the address you want to connect.</p>

<p align="center"><a href="#workflow-preview">Workflow preview</a> · <a href="#choose-a-template">Templates</a> · <a href="#related-ryze-repositories">Related repositories</a></p>

<p align="center">
  <a href="https://www.get-ryze.ai/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=ryze-hosted-blog-domain-connect-templates&amp;utm_content=readme_badge"><img alt="Ryze AI" src="https://img.shields.io/badge/Ryze_AI-FF6B35"></a>
</p>

## Workflow preview

<p align="center"><img src="assets/features/skill-and-ryze.gif" width="1280" height="640" alt="Domain Connect Templates with Ryze Hosting workflow comparison"></p>

| Capability | Without [Ryze](https://www.get-ryze.ai/) | With [Ryze](https://www.get-ryze.ai/) |
| --- | :---: | :---: |
| Inspect the required DNS records before applying them | ✅ | ✅ |
| Configure an A record for a [Ryze](https://www.get-ryze.ai/)-hosted root domain | ✅ | ✅ |
| Configure a CNAME for a [Ryze](https://www.get-ryze.ai/)-hosted blog subdomain | ✅ | ✅ |
| Apply the provider template in a compatible Domain Connect flow | ❌ | ✅ |
| Look up the target hostname for a blog provisioned on [Ryze](https://www.get-ryze.ai/) Hosting | ❌ | ✅ |
| Check whether the mapped domain is marked connected in [Ryze](https://www.get-ryze.ai/) Hosting | ❌ | ✅ |

Enter the DNS records manually, or [connect Ryze Hosting](https://help.get-ryze.ai/integrations/ryze-hosting) with a compatible Domain Connect provider to set them up in fewer steps.

## Choose a template

| Your blog address | Template | DNS record |
| --- | --- | --- |
| Root domain, such as example.com | [Root domain template](get-ryze.ai.hosted-blog-apex.json) | A |
| Subdomain, such as blog.example.com | [Subdomain template](get-ryze.ai.hosted-blog-subdomain.json) | CNAME |

## Set up your domain

1. Open [Ryze Hosting](https://help.get-ryze.ai/integrations/ryze-hosting) and choose the domain you want to connect.
2. If your DNS provider supports Domain Connect, follow the prompts to authorize and review the change.
3. For manual setup, open the matching template above and copy its record type and target into your DNS provider's editor. Use the root domain or exact subdomain as the record name, as required by your provider.

## Validate a template

Open the [Domain Connect editor](https://domainconnect.paulonet.eu/dc/free/templateedit) to check a template against the [JSON schema](template.schema). The [full template catalog and contribution guide](https://github.com/Ryze-AI-Adgent/ryze-hosted-blog-domain-connect-templates/tree/master) are available on the master branch.

## Related [Ryze](https://www.get-ryze.ai/) repositories

- [Ryze AI - SEO Claude Skills for Google Search Console](https://github.com/Ryze-AI-Adgent/ryze-ai-agent-seo-skills): Claude skills for Google Search Console audits, traffic drops, indexing, and keyword research, with optional [Ryze AI](https://www.get-ryze.ai/) access.
- [Ryze AI - Google Search Console MCP and Claude Skills](https://github.com/Ryze-AI-Adgent/ryze-ai-agent-google-search-console-mcp): Claude skills to review Search Console traffic, queries and indexing, with an offline CSV path.
- [Ryze AI - Technical SEO Claude skills](https://github.com/Ryze-AI-Adgent/ryze-ai-agent-technical-seo-claude-skills): Claude skills to audit crawl findings, indexing, internal links and Product schema with local examples.

---

<p align="center"><a href="https://www.get-ryze.ai/">Ryze AI</a> · <a href="https://help.get-ryze.ai/">Help Center</a></p>
