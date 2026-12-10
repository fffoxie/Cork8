# Cork8 — unofficial Cork7 mirror

This is an unofficial fan-maintained mirror project. It is not affiliated with or endorsed by Cork7.

**Play the original:** https://cork7.com/

## How it works

A GitHub Actions workflow downloads the publicly accessible Cork7 site into a temporary runner directory and deploys that generated copy to GitHub Pages. Downloaded website files are not committed to this repository; local generated copies are excluded by `.gitignore`.

The mirror refreshes daily and can also be started manually from the Actions tab.

## Important limitations

This is a static-site mirror. Features requiring Cork7's original servers, authentication, multiplayer services, APIs, or other runtime services may not work independently in the mirror.

## GitHub Pages setup

Open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. The intended site URL is https://fffoxie.github.io/Cork8/.

## Attribution

This project is unofficial. For the official experience, visit https://cork7.com/.
