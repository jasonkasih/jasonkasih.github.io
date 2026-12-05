# Jason — Jekyll travel & food blog

A self-contained Jekyll website with a travel/food profile homepage, a blog index, and four sample stories. All profile details and articles are demo content.

## Run locally

This demo is pinned to Jekyll 4.2 so it also works with the Ruby 2.6 installation on this machine.

```bash
bundle install
bundle exec jekyll serve
```

Open <http://127.0.0.1:4000>.

## Make it yours

- Update your name, bio, availability, and production `url` in `_config.yml`.
- Replace `assets/images/avatar.svg` with your own illustration or photo.
- Edit the homepage in `index.html` and the blog introduction in `blog.html`.
- Add posts in `_posts/` using the filename format `YYYY-MM-DD-title.md`.
- Adjust colors and typography in `assets/css/style.css`.

## Build for production

```bash
bundle exec jekyll build
```

The generated site is written to `_site/`.
