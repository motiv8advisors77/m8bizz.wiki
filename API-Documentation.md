<html>
<body>
<!--StartFragment--><p class="Confirmation-module__pathText__MsFz7" style="box-sizing: border-box; margin-top: 0px; margin-bottom: 8px; font-weight: 600; color: rgb(31, 35, 40); font-family: &quot;Mona Sans VF&quot;, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">wiki/API-Documentation.md</p><div class="markdown-body MarkdownRenderer-module__container__sJ8jf" data-copilot-markdown="true" style="box-sizing: border-box; font-family: &quot;Mona Sans VF&quot;, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; overflow-wrap: break-word; font-size: 16px; line-height: 1.5; position: relative; color: rgb(31, 35, 40); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; --MarkdownRenderer_streaming-fade-duration: 750ms;"><figure class="CodeBlock-module__container___ry3V" aria-labelledby="_r_kq_" style="box-sizing: border-box; display: block; margin-top: 0px !important; margin-right: 0px; margin-bottom: 16px; margin-left: 0px; --header-height: 3rem;"><div class="CodeBlock-module__header__tJzrz" style="box-sizing: border-box; background-color: rgb(246, 248, 250); height: 48px; padding-left: 16px; padding-right: 40px; align-items: center; gap: 4px; color: rgb(89, 99, 110); border-radius: 12px 12px 0px 0px; border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; display: flex;"><span class="LanguageDot-module__languageDot__WZEoH" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-radius: 9999.01px; border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; width: 10px; height: 10px; display: inline-block;"></span><span id="_r_kq_" class="CodeBlock-module__languageName__iQIeg" style="box-sizing: border-box; margin-left: 4px; font-size: 14px; flex-grow: 1;">md</span></div><div class="CodeBlock-module__copyContainer__eNjNy" style="box-sizing: border-box; top: 48px; position: sticky;"><div class="CodeBlock-module__copyContent__qV51h" style="box-sizing: border-box; right: 8px; height: 48px; align-items: center; display: flex; position: absolute; bottom: 0px;"></div></div><div class="CodeBlock-module__codeContainer___2Otq" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 1px 1px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;"><pre class="CodeBlock-module__code__N23o9" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; tab-size: 4; overflow-wrap: normal; padding: 16px 24px !important; color: rgb(31, 35, 40); background: 0px 0px !important; border-radius: 0px !important; line-height: 1.45; overflow: auto;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: pre; background: 0px 0px rgba(0, 0, 0, 0); border-radius: 6px; margin: 0px; padding: 0px; word-break: normal; border: 0px; line-height: inherit; overflow-wrap: normal; display: inline; overflow: visible;"><span class="hljs-section" style="box-sizing: border-box; font-weight: 600; color: rgb(5, 80, 174);"># API Documentation</span>

<span class="hljs-section" style="box-sizing: border-box; font-weight: 600; color: rgb(5, 80, 174);">## Overview</span>

M8 Business Suite provides a RESTful API for integrations and custom applications. The API is built on Supabase and Next.js API routes.

<span class="hljs-strong" style="box-sizing: border-box; font-weight: 600; color: rgb(31, 35, 40);">**Base URL:**</span> <span class="hljs-code" style="box-sizing: border-box; color: rgb(89, 99, 110);">`https://m8b.vercel.app/api`</span>

<span class="hljs-strong" style="box-sizing: border-box; font-weight: 600; color: rgb(31, 35, 40);">**Authentication:**</span> JWT Bearer Token

<span class="hljs-section" style="box-sizing: border-box; font-weight: 600; color: rgb(5, 80, 174);">## Authentication</span>

<span class="hljs-section" style="box-sizing: border-box; font-weight: 600; color: rgb(5, 80, 174);">### Getting an API Token</span>

<span class="hljs-bullet" style="box-sizing: border-box; color: rgb(59, 35, 0);">1.</span> Sign in to M8 Business Suite
<span class="hljs-bullet" style="box-sizing: border-box; color: rgb(59, 35, 0);">2.</span> Go to <span class="hljs-strong" style="box-sizing: border-box; font-weight: 600; color: rgb(31, 35, 40);">**Settings**</span> → <span class="hljs-strong" style="box-sizing: border-box; font-weight: 600; color: rgb(31, 35, 40);">**API Keys**</span>
<span class="hljs-bullet" style="box-sizing: border-box; color: rgb(59, 35, 0);">3.</span> Click <span class="hljs-strong" style="box-sizing: border-box; font-weight: 600; color: rgb(31, 35, 40);">**Generate New Key**</span>
<span class="hljs-bullet" style="box-sizing: border-box; color: rgb(59, 35, 0);">4.</span> Copy token (store securely)

<span class="hljs-section" style="box-sizing: border-box; font-weight: 600; color: rgb(5, 80, 174);">### Using the Token</span>

Include in request header:

<span class="hljs-code" style="box-sizing: border-box; color: rgb(89, 99, 110);">```bash
Authorization: Bearer YOUR_API_TOKEN
</span></code></pre></div></figure><figure class="CodeBlock-module__container___ry3V" aria-labelledby="_r_ku_" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem;"><div class="CodeBlock-module__header__tJzrz" style="box-sizing: border-box; background-color: rgb(246, 248, 250); height: 48px; padding-left: 16px; padding-right: 40px; align-items: center; gap: 4px; color: rgb(89, 99, 110); border-radius: 12px 12px 0px 0px; border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; display: flex;"><span class="LanguageDot-module__languageDot__WZEoH" style="box-sizing: border-box; background-color: rgb(241, 224, 90); border-radius: 9999.01px; border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; width: 10px; height: 10px; display: inline-block;"></span><span id="_r_ku_" class="CodeBlock-module__languageName__iQIeg" style="box-sizing: border-box; margin-left: 4px; font-size: 14px; flex-grow: 1;">JavaScript</span></div><div class="CodeBlock-module__copyContainer__eNjNy" style="box-sizing: border-box; top: 48px; position: sticky;"><div class="CodeBlock-module__copyContent__qV51h" style="box-sizing: border-box; right: 8px; height: 48px; align-items: center; display: flex; position: absolute; bottom: 0px;"></div></div><div class="CodeBlock-module__codeContainer___2Otq" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 1px 1px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;"><pre class="CodeBlock-module__code__N23o9" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; tab-size: 4; overflow-wrap: normal; padding: 16px 24px !important; color: rgb(31, 35, 40); background: 0px 0px !important; border-radius: 0px !important; line-height: 1.45; overflow: auto;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: pre; background: 0px 0px rgba(0, 0, 0, 0); border-radius: 6px; margin: 0px; padding: 0px; word-break: normal; border: 0px; line-height: inherit; overflow-wrap: normal; display: inline; overflow: visible;"><span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">const</span> response = <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">await</span> <span class="hljs-title function_" style="box-sizing: border-box; color: rgb(102, 57, 186);">fetch</span>(<span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'https://m8b.vercel.app/api/tasks'</span>, {
  <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">headers</span>: {
    <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Authorization'</span>: <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Bearer YOUR_API_TOKEN'</span>
  }
});
</code></pre></div></figure><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; border-bottom: 1px solid rgba(209, 217, 224, 0.7); padding-bottom: 0.3em;">API Endpoints</h2><h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25;">Projects</h3><h4 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1em; font-weight: 600; line-height: 1.25;">List Projects</h4><figure class="CodeBlock-module__container___ry3V" aria-labelledby="_r_l2_" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem;"><div class="CodeBlock-module__header__tJzrz" style="box-sizing: border-box; background-color: rgb(246, 248, 250); height: 48px; padding-left: 16px; padding-right: 40px; align-items: center; gap: 4px; color: rgb(89, 99, 110); border-radius: 12px 12px 0px 0px; border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; display: flex;"><span class="LanguageDot-module__languageDot__WZEoH" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-radius: 9999.01px; border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; width: 10px; height: 10px; display: inline-block;"></span><span id="_r_l2_" class="CodeBlock-module__languageName__iQIeg" style="box-sizing: border-box; margin-left: 4px; font-size: 14px; flex-grow: 1;">Code</span></div><div class="CodeBlock-module__copyContainer__eNjNy" style="box-sizing: border-box; top: 48px; position: sticky;"><div class="CodeBlock-module__copyContent__qV51h" style="box-sizing: border-box; right: 8px; height: 48px; align-items: center; display: flex; position: absolute; bottom: 0px;"></div></div><div class="CodeBlock-module__codeContainer___2Otq" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 1px 1px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;"><pre class="CodeBlock-module__code__N23o9" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; tab-size: 4; overflow-wrap: normal; padding: 16px 24px !important; color: rgb(31, 35, 40); background: 0px 0px !important; border-radius: 0px !important; line-height: 1.45; overflow: auto;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: pre; background: 0px 0px rgba(0, 0, 0, 0); border-radius: 6px; margin: 0px; padding: 0px; word-break: normal; border: 0px; line-height: inherit; overflow-wrap: normal; display: inline; overflow: visible;">GET /api/projects
</code></pre></div></figure><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><strong style="box-sizing: border-box; font-weight: 600;">Query Parameters:</strong></p>
Parameter | Type | Description
-- | -- | --
page | number | Page number (default: 1)
limit | number | Items per page (default: 20, max: 100)
status | string | Filter by status (active, completed, archived)

<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; border: 0px; background: 0px 0px rgb(209, 217, 224); margin: 24px 0px; padding: 0px;"><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; border-bottom: 1px solid rgba(209, 217, 224, 0.7); padding-bottom: 0.3em;">Rate Limiting</h2><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><strong style="box-sizing: border-box; font-weight: 600;">Limits:</strong></p><ul style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; padding-left: 2em;"><li style="box-sizing: border-box;"><strong style="box-sizing: border-box; font-weight: 600;">Unauthenticated:</strong><span> </span>100 requests per hour</li><li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Authenticated:</strong><span> </span>1000 requests per hour</li></ul><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><strong style="box-sizing: border-box; font-weight: 600;">Rate Limit Headers:</strong></p><figure class="CodeBlock-module__container___ry3V" aria-labelledby="_r_o2_" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem;"><div class="CodeBlock-module__header__tJzrz" style="box-sizing: border-box; background-color: rgb(246, 248, 250); height: 48px; padding-left: 16px; padding-right: 40px; align-items: center; gap: 4px; color: rgb(89, 99, 110); border-radius: 12px 12px 0px 0px; border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; display: flex;"><span class="LanguageDot-module__languageDot__WZEoH" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-radius: 9999.01px; border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; width: 10px; height: 10px; display: inline-block;"></span><span id="_r_o2_" class="CodeBlock-module__languageName__iQIeg" style="box-sizing: border-box; margin-left: 4px; font-size: 14px; flex-grow: 1;">Code</span></div><div class="CodeBlock-module__copyContainer__eNjNy" style="box-sizing: border-box; top: 48px; position: sticky;"><div class="CodeBlock-module__copyContent__qV51h" style="box-sizing: border-box; right: 8px; height: 48px; align-items: center; display: flex; position: absolute; bottom: 0px;"></div></div><div class="CodeBlock-module__codeContainer___2Otq" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 1px 1px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;"><pre class="CodeBlock-module__code__N23o9" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; tab-size: 4; overflow-wrap: normal; padding: 16px 24px !important; color: rgb(31, 35, 40); background: 0px 0px !important; border-radius: 0px !important; line-height: 1.45; overflow: auto;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: pre; background: 0px 0px rgba(0, 0, 0, 0); border-radius: 6px; margin: 0px; padding: 0px; word-break: normal; border: 0px; line-height: inherit; overflow-wrap: normal; display: inline; overflow: visible;">X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1716900000
</code></pre></div></figure><hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; border: 0px; background: 0px 0px rgb(209, 217, 224); margin: 24px 0px; padding: 0px;"><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; border-bottom: 1px solid rgba(209, 217, 224, 0.7); padding-bottom: 0.3em;">Pagination</h2><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;">All list endpoints support pagination:</p><figure class="CodeBlock-module__container___ry3V" aria-labelledby="_r_o6_" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem;"><div class="CodeBlock-module__header__tJzrz" style="box-sizing: border-box; background-color: rgb(246, 248, 250); height: 48px; padding-left: 16px; padding-right: 40px; align-items: center; gap: 4px; color: rgb(89, 99, 110); border-radius: 12px 12px 0px 0px; border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; display: flex;"><span class="LanguageDot-module__languageDot__WZEoH" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-radius: 9999.01px; border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; width: 10px; height: 10px; display: inline-block;"></span><span id="_r_o6_" class="CodeBlock-module__languageName__iQIeg" style="box-sizing: border-box; margin-left: 4px; font-size: 14px; flex-grow: 1;">Code</span></div><div class="CodeBlock-module__copyContainer__eNjNy" style="box-sizing: border-box; top: 48px; position: sticky;"><div class="CodeBlock-module__copyContent__qV51h" style="box-sizing: border-box; right: 8px; height: 48px; align-items: center; display: flex; position: absolute; bottom: 0px;"></div></div><div class="CodeBlock-module__codeContainer___2Otq" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 1px 1px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;"><pre class="CodeBlock-module__code__N23o9" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; tab-size: 4; overflow-wrap: normal; padding: 16px 24px !important; color: rgb(31, 35, 40); background: 0px 0px !important; border-radius: 0px !important; line-height: 1.45; overflow: auto;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: pre; background: 0px 0px rgba(0, 0, 0, 0); border-radius: 6px; margin: 0px; padding: 0px; word-break: normal; border: 0px; line-height: inherit; overflow-wrap: normal; display: inline; overflow: visible;">GET /api/projects?page=2&amp;limit=50
</code></pre></div></figure><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><strong style="box-sizing: border-box; font-weight: 600;">Parameters:</strong></p><ul style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; padding-left: 2em;"><li style="box-sizing: border-box;"><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px; margin: 0px; padding: 0.2em 0.4em;">page</code><span> </span>- Page number (1-based, default: 1)</li><li style="box-sizing: border-box; margin-top: 0.25em;"><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px; margin: 0px; padding: 0.2em 0.4em;">limit</code><span> </span>- Items per page (max: 100, default: 20)</li></ul><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><strong style="box-sizing: border-box; font-weight: 600;">Response Includes:</strong></p><figure class="CodeBlock-module__container___ry3V" aria-labelledby="_r_oa_" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem;"><div class="CodeBlock-module__header__tJzrz" style="box-sizing: border-box; background-color: rgb(246, 248, 250); height: 48px; padding-left: 16px; padding-right: 40px; align-items: center; gap: 4px; color: rgb(89, 99, 110); border-radius: 12px 12px 0px 0px; border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; display: flex;"><span class="LanguageDot-module__languageDot__WZEoH" style="box-sizing: border-box; background-color: rgb(41, 41, 41); border-radius: 9999.01px; border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; width: 10px; height: 10px; display: inline-block;"></span><span id="_r_oa_" class="CodeBlock-module__languageName__iQIeg" style="box-sizing: border-box; margin-left: 4px; font-size: 14px; flex-grow: 1;">JSON</span></div><div class="CodeBlock-module__copyContainer__eNjNy" style="box-sizing: border-box; top: 48px; position: sticky;"><div class="CodeBlock-module__copyContent__qV51h" style="box-sizing: border-box; right: 8px; height: 48px; align-items: center; display: flex; position: absolute; bottom: 0px;"></div></div><div class="CodeBlock-module__codeContainer___2Otq" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 1px 1px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;"><pre class="CodeBlock-module__code__N23o9" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; tab-size: 4; overflow-wrap: normal; padding: 16px 24px !important; color: rgb(31, 35, 40); background: 0px 0px !important; border-radius: 0px !important; line-height: 1.45; overflow: auto;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: pre; background: 0px 0px rgba(0, 0, 0, 0); border-radius: 6px; margin: 0px; padding: 0px; word-break: normal; border: 0px; line-height: inherit; overflow-wrap: normal; display: inline; overflow: visible;"><span class="hljs-punctuation" style="box-sizing: border-box;">{</span>
  <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">"pagination"</span><span class="hljs-punctuation" style="box-sizing: border-box;">:</span> <span class="hljs-punctuation" style="box-sizing: border-box;">{</span>
    <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">"page"</span><span class="hljs-punctuation" style="box-sizing: border-box;">:</span> <span class="hljs-number" style="box-sizing: border-box; color: rgb(5, 80, 174);">2</span><span class="hljs-punctuation" style="box-sizing: border-box;">,</span>
    <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">"limit"</span><span class="hljs-punctuation" style="box-sizing: border-box;">:</span> <span class="hljs-number" style="box-sizing: border-box; color: rgb(5, 80, 174);">50</span><span class="hljs-punctuation" style="box-sizing: border-box;">,</span>
    <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">"total"</span><span class="hljs-punctuation" style="box-sizing: border-box;">:</span> <span class="hljs-number" style="box-sizing: border-box; color: rgb(5, 80, 174);">250</span><span class="hljs-punctuation" style="box-sizing: border-box;">,</span>
    <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">"pages"</span><span class="hljs-punctuation" style="box-sizing: border-box;">:</span> <span class="hljs-number" style="box-sizing: border-box; color: rgb(5, 80, 174);">5</span>
  <span class="hljs-punctuation" style="box-sizing: border-box;">}</span>
<span class="hljs-punctuation" style="box-sizing: border-box;">}</span>
</code></pre></div></figure><hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; border: 0px; background: 0px 0px rgb(209, 217, 224); margin: 24px 0px; padding: 0px;"><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; border-bottom: 1px solid rgba(209, 217, 224, 0.7); padding-bottom: 0.3em;">Filtering</h2><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;">Use query parameters to filter results:</p><figure class="CodeBlock-module__container___ry3V" aria-labelledby="_r_oe_" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem;"><div class="CodeBlock-module__header__tJzrz" style="box-sizing: border-box; background-color: rgb(246, 248, 250); height: 48px; padding-left: 16px; padding-right: 40px; align-items: center; gap: 4px; color: rgb(89, 99, 110); border-radius: 12px 12px 0px 0px; border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; display: flex;"><span class="LanguageDot-module__languageDot__WZEoH" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-radius: 9999.01px; border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; width: 10px; height: 10px; display: inline-block;"></span><span id="_r_oe_" class="CodeBlock-module__languageName__iQIeg" style="box-sizing: border-box; margin-left: 4px; font-size: 14px; flex-grow: 1;">Code</span></div><div class="CodeBlock-module__copyContainer__eNjNy" style="box-sizing: border-box; top: 48px; position: sticky;"><div class="CodeBlock-module__copyContent__qV51h" style="box-sizing: border-box; right: 8px; height: 48px; align-items: center; display: flex; position: absolute; bottom: 0px;"></div></div><div class="CodeBlock-module__codeContainer___2Otq" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 1px 1px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;"><pre class="CodeBlock-module__code__N23o9" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; tab-size: 4; overflow-wrap: normal; padding: 16px 24px !important; color: rgb(31, 35, 40); background: 0px 0px !important; border-radius: 0px !important; line-height: 1.45; overflow: auto;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: pre; background: 0px 0px rgba(0, 0, 0, 0); border-radius: 6px; margin: 0px; padding: 0px; word-break: normal; border: 0px; line-height: inherit; overflow-wrap: normal; display: inline; overflow: visible;">GET /api/tasks?status=in_progress&amp;priority=high&amp;project_id=proj_123
</code></pre></div></figure><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;"><strong style="box-sizing: border-box; font-weight: 600;">Common Filters:</strong></p><ul style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; padding-left: 2em;"><li style="box-sizing: border-box;"><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px; margin: 0px; padding: 0.2em 0.4em;">status</code><span> </span>- Status filter</li><li style="box-sizing: border-box; margin-top: 0.25em;"><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px; margin: 0px; padding: 0.2em 0.4em;">priority</code><span> </span>- Priority filter (low, medium, high)</li><li style="box-sizing: border-box; margin-top: 0.25em;"><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px; margin: 0px; padding: 0.2em 0.4em;">assignee_id</code><span> </span>- Filter by assignee</li><li style="box-sizing: border-box; margin-top: 0.25em;"><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px; margin: 0px; padding: 0.2em 0.4em;">project_id</code><span> </span>- Filter by project</li><li style="box-sizing: border-box; margin-top: 0.25em;"><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px; margin: 0px; padding: 0.2em 0.4em;">created_after</code><span> </span>- ISO date filter</li><li style="box-sizing: border-box; margin-top: 0.25em;"><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px; margin: 0px; padding: 0.2em 0.4em;">created_before</code><span> </span>- ISO date filter</li></ul><hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; border: 0px; background: 0px 0px rgb(209, 217, 224); margin: 24px 0px; padding: 0px;"><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; border-bottom: 1px solid rgba(209, 217, 224, 0.7); padding-bottom: 0.3em;">Examples</h2><h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25;">Create and List Projects</h3><figure class="CodeBlock-module__container___ry3V" aria-labelledby="_r_oi_" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem;"><div class="CodeBlock-module__header__tJzrz" style="box-sizing: border-box; background-color: rgb(246, 248, 250); height: 48px; padding-left: 16px; padding-right: 40px; align-items: center; gap: 4px; color: rgb(89, 99, 110); border-radius: 12px 12px 0px 0px; border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; display: flex;"><span class="LanguageDot-module__languageDot__WZEoH" style="box-sizing: border-box; background-color: rgb(241, 224, 90); border-radius: 9999.01px; border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; width: 10px; height: 10px; display: inline-block;"></span><span id="_r_oi_" class="CodeBlock-module__languageName__iQIeg" style="box-sizing: border-box; margin-left: 4px; font-size: 14px; flex-grow: 1;">JavaScript</span></div><div class="CodeBlock-module__copyContainer__eNjNy" style="box-sizing: border-box; top: 48px; position: sticky;"><div class="CodeBlock-module__copyContent__qV51h" style="box-sizing: border-box; right: 8px; height: 48px; align-items: center; display: flex; position: absolute; bottom: 0px;"></div></div><div class="CodeBlock-module__codeContainer___2Otq" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 1px 1px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;"><pre class="CodeBlock-module__code__N23o9" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; tab-size: 4; overflow-wrap: normal; padding: 16px 24px !important; color: rgb(31, 35, 40); background: 0px 0px !important; border-radius: 0px !important; line-height: 1.45; overflow: auto;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: pre; background: 0px 0px rgba(0, 0, 0, 0); border-radius: 6px; margin: 0px; padding: 0px; word-break: normal; border: 0px; line-height: inherit; overflow-wrap: normal; display: inline; overflow: visible;"><span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">const</span> <span class="hljs-variable constant_" style="box-sizing: border-box; color: rgb(5, 80, 174);">API_URL</span> = <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'https://m8b.vercel.app/api'</span>;
<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">const</span> token = <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'YOUR_API_TOKEN'</span>;

<span class="hljs-comment" style="box-sizing: border-box; color: rgb(89, 99, 110);">// Create project</span>
<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">const</span> createRes = <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">await</span> <span class="hljs-title function_" style="box-sizing: border-box; color: rgb(102, 57, 186);">fetch</span>(<span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">`<span class="hljs-subst" style="box-sizing: border-box; color: rgb(31, 35, 40);">${API_URL}</span>/projects`</span>, {
  <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">method</span>: <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'POST'</span>,
  <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">headers</span>: {
    <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Authorization'</span>: <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">`Bearer <span class="hljs-subst" style="box-sizing: border-box; color: rgb(31, 35, 40);">${token}</span>`</span>,
    <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Content-Type'</span>: <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'application/json'</span>
  },
  <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">body</span>: <span class="hljs-title class_" style="box-sizing: border-box; color: rgb(102, 57, 186);">JSON</span>.<span class="hljs-title function_" style="box-sizing: border-box; color: rgb(102, 57, 186);">stringify</span>({
    <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">name</span>: <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'New Project'</span>,
    <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">description</span>: <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Project description'</span>,
    <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">start_date</span>: <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'2026-06-01'</span>,
    <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">end_date</span>: <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'2026-08-31'</span>
  })
});

<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">const</span> project = <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">await</span> createRes.<span class="hljs-title function_" style="box-sizing: border-box; color: rgb(102, 57, 186);">json</span>();

<span class="hljs-comment" style="box-sizing: border-box; color: rgb(89, 99, 110);">// List projects</span>
<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">const</span> listRes = <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">await</span> <span class="hljs-title function_" style="box-sizing: border-box; color: rgb(102, 57, 186);">fetch</span>(<span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">`<span class="hljs-subst" style="box-sizing: border-box; color: rgb(31, 35, 40);">${API_URL}</span>/projects`</span>, {
  <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">headers</span>: {
    <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Authorization'</span>: <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">`Bearer <span class="hljs-subst" style="box-sizing: border-box; color: rgb(31, 35, 40);">${token}</span>`</span>
  }
});

<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">const</span> projects = <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">await</span> listRes.<span class="hljs-title function_" style="box-sizing: border-box; color: rgb(102, 57, 186);">json</span>();
<span class="hljs-variable language_" style="box-sizing: border-box; color: rgb(207, 34, 46);">console</span>.<span class="hljs-title function_" style="box-sizing: border-box; color: rgb(102, 57, 186);">log</span>(projects.<span class="hljs-property" style="box-sizing: border-box;">data</span>);
</code></pre></div></figure><h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25;">Fetch Project Analytics</h3><figure class="CodeBlock-module__container___ry3V" aria-labelledby="_r_om_" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem;"><div class="CodeBlock-module__header__tJzrz" style="box-sizing: border-box; background-color: rgb(246, 248, 250); height: 48px; padding-left: 16px; padding-right: 40px; align-items: center; gap: 4px; color: rgb(89, 99, 110); border-radius: 12px 12px 0px 0px; border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; display: flex;"><span class="LanguageDot-module__languageDot__WZEoH" style="box-sizing: border-box; background-color: rgb(241, 224, 90); border-radius: 9999.01px; border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; width: 10px; height: 10px; display: inline-block;"></span><span id="_r_om_" class="CodeBlock-module__languageName__iQIeg" style="box-sizing: border-box; margin-left: 4px; font-size: 14px; flex-grow: 1;">JavaScript</span></div><div class="CodeBlock-module__copyContainer__eNjNy" style="box-sizing: border-box; top: 48px; position: sticky;"><div class="CodeBlock-module__copyContent__qV51h" style="box-sizing: border-box; right: 8px; height: 48px; align-items: center; display: flex; position: absolute; bottom: 0px;"></div></div><div class="CodeBlock-module__codeContainer___2Otq" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 1px 1px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;"><pre class="CodeBlock-module__code__N23o9" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; tab-size: 4; overflow-wrap: normal; padding: 16px 24px !important; color: rgb(31, 35, 40); background: 0px 0px !important; border-radius: 0px !important; line-height: 1.45; overflow: auto;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; tab-size: 4; white-space: pre; background: 0px 0px rgba(0, 0, 0, 0); border-radius: 6px; margin: 0px; padding: 0px; word-break: normal; border: 0px; line-height: inherit; overflow-wrap: normal; display: inline; overflow: visible;"><span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">const</span> analyticsRes = <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">await</span> <span class="hljs-title function_" style="box-sizing: border-box; color: rgb(102, 57, 186);">fetch</span>(
  <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">`<span class="hljs-subst" style="box-sizing: border-box; color: rgb(31, 35, 40);">${API_URL}</span>/analytics/projects/<span class="hljs-subst" style="box-sizing: border-box; color: rgb(31, 35, 40);">${project.id}</span>`</span>,
  {
    <span class="hljs-attr" style="box-sizing: border-box; color: rgb(5, 80, 174);">headers</span>: {
      <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Authorization'</span>: <span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">`Bearer <span class="hljs-subst" style="box-sizing: border-box; color: rgb(31, 35, 40);">${token}</span>`</span>
    }
  }
);

<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">const</span> analytics = <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(207, 34, 46);">await</span> analyticsRes.<span class="hljs-title function_" style="box-sizing: border-box; color: rgb(102, 57, 186);">json</span>();
<span class="hljs-variable language_" style="box-sizing: border-box; color: rgb(207, 34, 46);">console</span>.<span class="hljs-title function_" style="box-sizing: border-box; color: rgb(102, 57, 186);">log</span>(<span class="hljs-string" style="box-sizing: border-box; color: rgb(10, 48, 105);">`Completion rate: <span class="hljs-subst" style="box-sizing: border-box; color: rgb(31, 35, 40);">${analytics.completion_rate}</span>%`</span>);
</code></pre></div></figure><hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; border: 0px; background: 0px 0px rgb(209, 217, 224); margin: 24px 0px; padding: 0px;"><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; border-bottom: 1px solid rgba(209, 217, 224, 0.7); padding-bottom: 0.3em;">Webhooks (Coming Soon)</h2><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;">Subscribe to project and task events with webhooks.</p><hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; border: 0px; background: 0px 0px rgb(209, 217, 224); margin: 24px 0px; padding: 0px;"><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; border-bottom: 1px solid rgba(209, 217, 224, 0.7); padding-bottom: 0.3em;">SDK</h2><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;">Official SDKs coming soon for:</p><ul style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; padding-left: 2em;"><li style="box-sizing: border-box;">JavaScript/TypeScript</li><li style="box-sizing: border-box; margin-top: 0.25em;">Python</li><li style="box-sizing: border-box; margin-top: 0.25em;">Ruby</li></ul><hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; border: 0px; background: 0px 0px rgb(209, 217, 224); margin: 24px 0px; padding: 0px;"><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; border-bottom: 1px solid rgba(209, 217, 224, 0.7); padding-bottom: 0.3em;">Support</h2><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;">For API issues or questions:</p><ol style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; padding-left: 2em;"><li style="box-sizing: border-box;">Check this documentation</li><li style="box-sizing: border-box; margin-top: 0.25em;">Open a<span> </span><a href="https://github.com/motiv8advisors77/m8bizz/issues" target="_blank" rel="noopener noreferrer" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: rgb(9, 105, 218); text-decoration: underline; text-underline-offset: 0.2rem;">GitHub issue</a></li><li style="box-sizing: border-box; margin-top: 0.25em;">Email support</li></ol><hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; border: 0px; background: 0px 0px rgb(209, 217, 224); margin: 24px 0px; padding: 0px;"><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px;">Last updated: 2026-05-14</p><figure class="CodeBlock-module__container___ry3V" aria-labelledby="_r_oq_" style="box-sizing: border-box; display: block; margin-top: 0px; margin-right: 0px; margin-bottom: 0px !important; margin-left: 0px; --header-height: 3rem;"><div class="CodeBlock-module__header__tJzrz" style="box-sizing: border-box; background-color: rgb(246, 248, 250); height: 48px; padding-left: 16px; padding-right: 40px; align-items: center; gap: 4px; color: rgb(89, 99, 110); border-radius: 12px 12px 0px 0px; border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; display: flex;"><span class="LanguageDot-module__languageDot__WZEoH" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-radius: 9999.01px; border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; width: 10px; height: 10px; display: inline-block;"></span><span id="_r_oq_" class="CodeBlock-module__languageName__iQIeg" style="box-sizing: border-box; margin-left: 4px; font-size: 14px; flex-grow: 1;">Code</span></div><div class="CodeBlock-module__copyContainer__eNjNy" style="box-sizing: border-box; top: 48px; position: sticky;"><div class="CodeBlock-module__copyContent__qV51h" style="box-sizing: border-box; right: 8px; height: 48px; align-items: center; display: flex; position: absolute; bottom: 0px;"></div></div><div class="CodeBlock-module__codeContainer___2Otq" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 1px 1px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;"></div></figure></div><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>wiki/API-Documentation.md

md
# API Documentation

## Overview

M8 Business Suite provides a RESTful API for integrations and custom applications. The API is built on Supabase and Next.js API routes.

**Base URL:** `https://m8b.vercel.app/api`

**Authentication:** JWT Bearer Token

## Authentication

### Getting an API Token

1. Sign in to M8 Business Suite
2. Go to **Settings** → **API Keys**
3. Click **Generate New Key**
4. Copy token (store securely)

### Using the Token

Include in request header:

```bash
Authorization: Bearer YOUR_API_TOKEN
JavaScript
const response = await fetch('https://m8b.vercel.app/api/tasks', {
  headers: {
    'Authorization': 'Bearer YOUR_API_TOKEN'
  }
});
API Endpoints
Projects
List Projects
Code
GET /api/projects
Query Parameters:

Parameter	Type	Description
page	number	Page number (default: 1)
limit	number	Items per page (default: 20, max: 100)
status	string	Filter by status (active, completed, archived)
Response:

JSON
{
  "data": [
    {
      "id": "proj_123",
      "name": "Summer Campaign",
      "description": "Q3 marketing campaign",
      "status": "active",
      "start_date": "2026-05-01",
      "end_date": "2026-08-31",
      "created_at": "2026-05-14T10:30:00Z",
      "updated_at": "2026-05-14T10:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 42
  }
}
Get Project
Code
GET /api/projects/:id
Response:

JSON
{
  "id": "proj_123",
  "name": "Summer Campaign",
  "description": "Q3 marketing campaign",
  "status": "active",
  "start_date": "2026-05-01",
  "end_date": "2026-08-31",
  "budget": 50000,
  "spent": 12345,
  "created_at": "2026-05-14T10:30:00Z",
  "updated_at": "2026-05-14T10:30:00Z"
}
Create Project
Code
POST /api/projects
Request Body:

JSON
{
  "name": "New Campaign",
  "description": "Description here",
  "status": "active",
  "start_date": "2026-06-01",
  "end_date": "2026-08-31",
  "budget": 25000
}
Response: 201 Created with new project object.

Update Project
Code
PUT /api/projects/:id
Request Body: Same as Create (all fields optional)

Response: 200 OK with updated project object.

Delete Project
Code
DELETE /api/projects/:id
Response: 204 No Content

Tasks
List Tasks
Code
GET /api/tasks
Query Parameters:

Parameter	Type	Description
project_id	string	Filter by project
status	string	Filter by status (backlog, in_progress, review, completed)
assignee_id	string	Filter by assignee
page	number	Page number (default: 1)
limit	number	Items per page (default: 20, max: 100)
Response:

JSON
{
  "data": [
    {
      "id": "task_456",
      "project_id": "proj_123",
      "title": "Create landing page",
      "description": "Design and build homepage",
      "status": "in_progress",
      "priority": "high",
      "assignee_id": "user_789",
      "due_date": "2026-05-31",
      "created_at": "2026-05-14T10:30:00Z",
      "updated_at": "2026-05-14T10:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 156
  }
}
Create Task
Code
POST /api/tasks
Request Body:

JSON
{
  "project_id": "proj_123",
  "title": "New task",
  "description": "Task description",
  "status": "backlog",
  "priority": "medium",
  "assignee_id": "user_789",
  "due_date": "2026-05-31"
}
Response: 201 Created with new task object.

Update Task
Code
PUT /api/tasks/:id
Request Body: Same as Create (all fields optional)

Response: 200 OK with updated task object.

Get Task
Code
GET /api/tasks/:id
Response: 200 OK with full task object including comments and attachments.

Team Members
List Team Members
Code
GET /api/team
Response:

JSON
{
  "data": [
    {
      "id": "user_789",
      "name": "John Doe",
      "email": "john@example.com",
      "role": "manager",
      "avatar_url": "https://...",
      "joined_at": "2026-05-01T00:00:00Z"
    }
  ]
}
Get Team Member
Code
GET /api/team/:id
Response: 200 OK with team member details.

Invite Team Member
Code
POST /api/team/invite
Request Body:

JSON
{
  "email": "newuser@example.com",
  "role": "member"
}
Response: 201 Created with invitation details.

Analytics
Get Project Analytics
Code
GET /api/analytics/projects/:id
Response:

JSON
{
  "project_id": "proj_123",
  "completion_rate": 45.5,
  "tasks_completed": 20,
  "tasks_total": 44,
  "team_members": 5,
  "budget_spent": 12345,
  "budget_total": 50000,
  "timeline": [
    {
      "date": "2026-05-14",
      "tasks_completed": 2,
      "tasks_in_progress": 8
    }
  ]
}
Get Team Analytics
Code
GET /api/analytics/team
Response:

JSON
{
  "total_tasks": 156,
  "completed_tasks": 98,
  "completion_rate": 62.8,
  "team_members": 5,
  "members": [
    {
      "id": "user_789",
      "name": "John Doe",
      "tasks_assigned": 35,
      "tasks_completed": 28,
      "completion_rate": 80
    }
  ]
}
Error Handling
Error Response Format
JSON
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": [
      {
        "field": "name",
        "message": "Name is required"
      }
    ]
  }
}
HTTP Status Codes
Code	Meaning
200	OK - Request successful
201	Created - Resource created
204	No Content - Resource deleted
400	Bad Request - Invalid parameters
401	Unauthorized - Invalid/missing token
403	Forbidden - Access denied
404	Not Found - Resource doesn't exist
422	Unprocessable Entity - Validation failed
429	Too Many Requests - Rate limited
500	Internal Server Error - Server error
Common Error Codes
Code	Description
VALIDATION_ERROR	Request validation failed
UNAUTHORIZED	Missing or invalid authentication
FORBIDDEN	Access denied for resource
NOT_FOUND	Resource not found
CONFLICT	Resource already exists
RATE_LIMITED	Too many requests
INTERNAL_ERROR	Server error
Rate Limiting
Limits:

Unauthenticated: 100 requests per hour
Authenticated: 1000 requests per hour
Rate Limit Headers:

Code
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1716900000
Pagination
All list endpoints support pagination:

Code
GET /api/projects?page=2&limit=50
Parameters:

page - Page number (1-based, default: 1)
limit - Items per page (max: 100, default: 20)
Response Includes:

JSON
{
  "pagination": {
    "page": 2,
    "limit": 50,
    "total": 250,
    "pages": 5
  }
}
Filtering
Use query parameters to filter results:

Code
GET /api/tasks?status=in_progress&priority=high&project_id=proj_123
Common Filters:

status - Status filter
priority - Priority filter (low, medium, high)
assignee_id - Filter by assignee
project_id - Filter by project
created_after - ISO date filter
created_before - ISO date filter
Examples
Create and List Projects
JavaScript
const API_URL = 'https://m8b.vercel.app/api';
const token = 'YOUR_API_TOKEN';

// Create project
const createRes = await fetch(`${API_URL}/projects`, {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    name: 'New Project',
    description: 'Project description',
    start_date: '2026-06-01',
    end_date: '2026-08-31'
  })
});

const project = await createRes.json();

// List projects
const listRes = await fetch(`${API_URL}/projects`, {
  headers: {
    'Authorization': `Bearer ${token}`
  }
});

const projects = await listRes.json();
console.log(projects.data);
Fetch Project Analytics
JavaScript
const analyticsRes = await fetch(
  `${API_URL}/analytics/projects/${project.id}`,
  {
    headers: {
      'Authorization': `Bearer ${token}`
    }
  }
);

const analytics = await analyticsRes.json();
console.log(`Completion rate: ${analytics.completion_rate}%`);
Webhooks (Coming Soon)
Subscribe to project and task events with webhooks.

SDK
Official SDKs coming soon for:

JavaScript/TypeScript
Python
Ruby
Support
For API issues or questions:

Check this documentation
Open a [GitHub issue](https://github.com/motiv8advisors77/m8bizz/issues)
Email support
Last updated: 2026-05-14

Code