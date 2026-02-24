# Awesome Manuel Morales Plugin

A simple WordPress block plugin created by Manuel Morales using the WordPress Create Block tool.

## About

This plugin is my first step into WordPress block development. I created it using the official WordPress Create Block tool with the command:

```bash
npx @wordpress/create-block@latest awesome variant dinamic --target-dir .
```

The plugin currently provides a basic "Awesome" block that I'm using to learn WordPress block development. As I continue learning, I plan to extend this plugin with more advanced features.

## Features

- **Simple Block**: Provides a basic "Awesome" block in the WordPress editor
- **Modern Development**: Built with WordPress block editor APIs and modern JavaScript
- **Learning Project**: Created as a learning tool for WordPress development

## Requirements

- WordPress 6.8 or higher
- PHP 7.4 or higher
- Node.js and npm (for development)

## Installation

### For Production Use

1. Download the plugin files
2. Upload the `my-plugin` folder to your WordPress `/wp-content/plugins/` directory
3. Activate the plugin through the WordPress admin panel

### For Development

1. Clone or download this repository to your WordPress plugins directory
2. Navigate to the plugin directory: `cd /wp-content/plugins/my-plugin`
3. Install dependencies: `npm install`
4. Start development server: `npm start`

## Development

This plugin uses the WordPress Scripts package for development.

### Available Scripts

- `npm start` - Start the development build process
- `npm run build` - Build the plugin for production
- `npm run format` - Format code with Prettier
- `npm run lint:js` - Lint JavaScript files
- `npm run lint:css` - Lint CSS/SCSS files
- `npm run plugin-zip` - Create a distributable ZIP file

### Project Structure

```
my-plugin/
├── awesome.php           # Main plugin file
├── package.json          # Node.js dependencies and scripts
├── src/                  # Source files
│   └── awesome/         # Block source files
│       ├── block.json   # Block configuration
│       ├── edit.js      # Editor component
│       ├── save.js      # Save component
│       ├── view.js      # Frontend view component
│       └── *.scss       # Styling files
├── build/               # Built files (generated)
└── README.md           # This file
```

## How to Use

1. After activation, go to any page or post in WordPress
2. Click the "+" button to add a new block
3. Search for "Awesome" or find it in the "Widgets" category
4. Add the block to your content

## Learning Journey

This plugin represents my learning journey in WordPress development. I started with the basic Create Block boilerplate and have begun customizing it with my identity. As I learn more about:

- WordPress block development
- Modern JavaScript (React)
- WordPress APIs
- Plugin architecture

I plan to extend this plugin with more functionality and features.

## License

This plugin is licensed under GPL-2.0-or-later.

## Author

**Manuel Morales** - Learning WordPress development one block at a time.

---

*This plugin is a work in progress and part of my WordPress development learning journey.*
