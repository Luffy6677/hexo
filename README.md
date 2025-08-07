# Hexo

A fast, simple & powerful blog framework powered by Node.js.

## What is Hexo?

Hexo is a static site generator that helps you create blogs and websites quickly. It supports Markdown, has hundreds of themes and plugins, and can deploy to various platforms with a single command.

## Prerequisites

- Node.js 14.0 or higher
- Git (for deployment)

## Quick Setup

### 1. Install Hexo

```bash
npm install -g hexo-cli
```

Or using Homebrew (macOS/Linux):

```bash
brew install hexo
```

### 2. Create a new blog

```bash
hexo init my-blog
cd my-blog
npm install
```

### 3. Start local server

```bash
hexo server
```

Your blog is now running at http://localhost:4000

## Basic Usage

### Create a new post

```bash
hexo new "My First Post"
```

This creates a new Markdown file in `source/_posts/`. Edit it with your content.

### Generate static files

```bash
hexo generate
```

This creates static HTML files in the `public/` directory.

### Deploy your site

```bash
hexo deploy
```

Note: You need to configure deployment settings in `_config.yml` first.

### Clean generated files

```bash
hexo clean
```

## Common Commands

| Command | Description |
|---------|-------------|
| `hexo new [layout] <title>` | Create a new post |
| `hexo generate` | Generate static files |
| `hexo server` | Start local server |
| `hexo deploy` | Deploy to remote sites |
| `hexo clean` | Clean cache and generated files |
| `hexo list` | List all routes |

## Project Structure

```
.
├── _config.yml      # Site configuration
├── package.json     # Node.js dependencies
├── scaffolds/       # Post templates
├── source/          # Source files
│   ├── _posts/      # Blog posts
│   └── _drafts/     # Draft posts
└── themes/          # Theme files
```

## Configuration

Main configuration is in `_config.yml`. Key settings include:

- `title`: Your site title
- `url`: Your site URL
- `theme`: Theme name
- `deploy`: Deployment settings

## Getting Help

- **Documentation**: https://hexo.io/docs/
- **Themes**: https://hexo.io/themes/
- **Plugins**: https://hexo.io/plugins/
- **GitHub**: https://github.com/hexojs/hexo
- **Community**: [Discord](https://discord.gg/teM2Anj) | [Gitter](https://gitter.im/hexojs/hexo)

## Contributing

We welcome contributions! Please see our [contributing guide](https://hexo.io/docs/contributing).

## License

MIT License