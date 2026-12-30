# Jaideep Maddula | Engineering portfolio

A responsive static portfolio built with HTML and CSS. The endpoint workflow graphic illustrates the featured project. Project details expand using native HTML.

## Run locally
From the repository root, run `python -m http.server 8000 --directory public` and open http://localhost:8000. On Windows, use `py` if needed.

## Publish from GitHub to Vercel
1. Extract the archive. Create a GitHub repository and upload the public folder, vercel.json and this README directly to its root. Commit to main.
2. In Vercel choose Add New → Project, connect GitHub, select the repository and import it.
3. Select the Other framework preset and keep the root directory at the repository root. Leave the build command empty. The configuration sets the output directory to public. No environment variables or dependency installation are required.
4. Deploy and open the production URL. Verify the Projects link, expand a project's implementation details, and test Contact on mobile.

## Demonstrate the deployment in an interview
Create a branch, edit a sentence in public/index.html and open a pull request. Open its Vercel preview and check the edit. Merge to main, inspect the production deployment's source commit and show the same edit at the production URL. If the homepage returns 404, check that public/index.html exists under the selected root directory.

Configuration reference: https://vercel.com/docs/builds/configure-a-build
