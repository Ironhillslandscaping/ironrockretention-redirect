# ironrockretention.com redirect

GitHub Pages site whose only job is to send visitors from **ironrockretention.com** (and www) to **https://www.ironhillslandscaping.com/**. Every path, including unknown ones through `404.html`, forwards with a meta refresh and script, plus a canonical tag.

DNS is in Wix: the apex A records point to GitHub Pages (185.199.108-111.153), and `www` is a CNAME to `ironhillslandscaping.github.io`. `CNAME` here sets the custom domain to `www.ironrockretention.com`, so GitHub redirects the bare domain to www. Set up 2026-11-30. Before that, Wix handled this as a redirect domain.
