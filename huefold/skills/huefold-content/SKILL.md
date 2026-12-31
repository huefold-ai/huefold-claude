---
name: huefold-content
description: Check a web page or draft for thin content, duplicates of the site's own pages, title, meta description, alt text and internal links with HueFold, and write or illustrate content with HueFold AI models. Use when the user asks to check, audit or improve a page or post, or to write or make a picture with HueFold.
---

# HueFold content work

The HueFold MCP server (`huefold` in this plugin) gives you the tools below. Each acts with
the user's HueFold API key and can do only what its scopes allow.

## Check a page

1. Get the page's HTML: the file in this project, or the built page if it is generated.
2. Call `huefold_content_checks_run` with `title`, `description` (the meta description),
   `html` and `url` (the address the page will have). Use `kind: "help"` for short help
   answers and `indexable: false` for pages kept out of search.
3. Report each check's `status` (pass, warn, fail, info), `summary` and `fix`. The checks
   inform: do not refuse to ship a page because of them, and do not invent findings.

Duplicate checks compare the page with pages listed by `huefold_content_pages_add`. If the
user wants their published pages compared, add each one (url, html, title). Checks spend no
credits.

## Write or make a picture

1. `huefold_ai_models_list` with `mode: "text"` or `"image"` lists the models the user may
   pick, with credits; locked ones name the plan they need. Offer the choice.
2. `huefold_ai_estimate` prices the run. Tell the user the credits and ask before going on.
3. `huefold_ai_generate` with the same `mode`, `prompt` and `model_key`, and an
   `idempotency_key`, so a retry never pays twice.
4. Poll `huefold_ai_get` until `status` is `completed` (text is in `text`, pictures in
   `outputs[].url`) or `failed`.

A refusal with `key_credit_cap_reached` means the key's monthly cap is used up: tell the
user to raise it in HueFold (Settings → Developers → API keys) rather than retrying.
