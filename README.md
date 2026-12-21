# Business Models — Field Notes

A minimal Chinese-language personal blog about the economics behind business models.

## Read the blog

https://xxminyuexx.github.io/Personal-blog/

## Publish

The site is a static HTML page. Changes pushed to the `main` branch trigger the GitHub Actions workflow in `.github/workflows/deploy.yml`, which deploys the repository to GitHub Pages.

## Add an episode

Edit `index.html` and add an entry to the `posts` array. Each entry contains an episode ID, title, subtitle, date label, and HTML article body. The navigation is generated automatically from that array.
