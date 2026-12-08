# Masterji landing page

This is a standalone static landing page for the Masterji Class 10 Maths and Science WhatsApp tutor. It has no build step, JavaScript bundle, or backend dependency.

## Deploy to Vercel

1. Import the GitHub repository into Vercel.
2. Set **Root Directory** to `website`.
3. Select **Other** as the framework preset.
4. Leave the build command and install command empty. Set the output directory to `.` if Vercel asks for one.
5. Deploy.

The WhatsApp buttons open the configured Masterji account. Update the `wa.me` links in `index.html` if the account changes.

## Git

This folder is part of the existing repository at its root; do not initialize a second Git repository here. Commit changes from the repository root so the site and tutor code remain in one history. Vercel can deploy this folder by using it as the project root directory.

## Local preview

From this directory, run any static file server, for example:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.
