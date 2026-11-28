# Constellation: NLGEP Network engine

This repo hosts the NLGEP Network browser for the **NLGEP loader**.

- `NLGEP.html` is the loader (about 12 KB). It's the only file people need. The first time it's opened it
  downloads NLGEP (about 5 MB), saves it in the browser, and from then on starts it straight away, offline too,
  and updates it by itself.
- `engine/` holds the NLGEP builds (`nlgep-<n>.html`) and `manifest.json`, which names the current build and its
  SHA-256 and is signed (ECDSA P-256). The loader only runs a build whose manifest signature and SHA-256 check out.

The loader looks in three places, in order: Supabase Storage (where updates are published first), this repo on
raw.githubusercontent.com, and this repo on jsDelivr. It uses the newest correctly signed build it finds.

Publishing an update: in NLGEP, log in to Chat as the admin, open the App Store, and use
"Publish an NLGEP update… (admin)". The Supabase function `engine-publish` stores and signs it.

Credits: libcurl.js by ading2210 (LGPL), and the projects NLGEP grew from (GUST, GUST+, Vertx, Horizon).
