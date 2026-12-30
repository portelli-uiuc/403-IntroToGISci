# 403-IntroToGISci

Lab materials and instructions for the Introduction to Geographic Information Science course.

## Student access

The course site is published with GitHub Pages. To turn on hosting, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source. After the first deployment succeeds, share this URL in Canvas:

<https://portelli-uiuc.github.io/403-IntroToGISci/>

Students can open the lab pages in a browser. The repository is public, so no GitHub account is needed to view the materials.

## Adding a lab

1. Add each lab's HTML file and any required images, data, CSS, or JavaScript under `labs/`. Keep related files together in a subfolder, for example `labs/lab-01/index.html` and `labs/lab-01/data/`.
2. Add a link and short description for the lab to `index.html`.
3. Commit and push to `main`. GitHub Actions will publish the updated site.
4. Open the published URL to verify the lab and its assets work, then add that URL to the relevant Canvas module.

Use relative paths for local assets so the HTML works when served from GitHub Pages. GitHub Pages serves static files only: Python code must run in the browser through the lab's embedded runtime or use an external service; server-side Python will not run on Pages. Test embedded code from the published site, since browser security and external-service requirements can differ from a local preview.
