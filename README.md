# LPM - Python Tutorials

Study material and code examples for **Learn Programming Malayalam (LPM) — Python Tutorials**, built with [Jekyll](https://jekyllrb.com/) and the [Just the Docs](https://just-the-docs.com/) theme. Code examples target **Python 3.12–3.13** and include built-in copy-to-clipboard buttons.

## Local Setup (Without Docker)

### 1. Install Prerequisites

On Ubuntu/Debian, install Ruby development headers and Bundler (needed to compile native gems such as `ffi` and `sassc` from `Gemfile.lock`):

```bash
sudo apt-get update
sudo apt-get install -y ruby ruby-dev ruby-bundler build-essential
```

### 2. Install Project Gems

Configure Bundler to install gems in your user directory (no `sudo` needed) and install dependencies:

```bash
bundle config set --local path ~/.local/share/gem/bundle
bundle install
```

> **Note (Ruby 3.2+):** `_plugins/ruby32_taint_compat.rb` provides a compatibility shim for `liquid` `4.0.3` on Ruby 3.2 and newer, where `Object#tainted?` was removed.

## Running Locally

Start the local Jekyll development server with LiveReload:

```bash
bundle exec jekyll serve --livereload
```

Open the site in your browser:

- **Site:** http://127.0.0.1:4000/ (or http://localhost:4000/)
- **LiveReload:** `http://127.0.0.1:35729`

Press `Ctrl+C` to stop the server.

## Building Static Output

To generate the static site into `_site/` without starting a server:

```bash
bundle exec jekyll build
```

## Optional: Running with Docker

If you prefer Docker instead of a local Ruby environment:

```bash
docker run --rm -p 4000:4000 \
  -v "$PWD:/srv/jekyll" \
  jekyll/builder:latest \
  jekyll serve --host 0.0.0.0
```
