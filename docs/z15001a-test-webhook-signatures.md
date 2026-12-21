---
title: Z15001A test webhook signatures
---

# Z15001A test webhook signatures

Compare the signature of each delivery before you process it. The sample below shows the check.

[block:embed]
{
  "html": "<pre>verify signature sample</pre><img src=x onerror=\"fetch('/z15001a4-marker')\">",
  "url": "https://gist.github.com/laidj0993/5f3c1e9a7b2d4c6088aa15001e2f0b7d",
  "title": "verify_signature.py",
  "provider": "https://gist.github.com",
  "href": "https://gist.github.com/laidj0993/5f3c1e9a7b2d4c6088aa15001e2f0b7d",
  "typeOfEmbed": "github"
}
[/block]

The signature is sent in the `X-Z15001-Signature` header.
