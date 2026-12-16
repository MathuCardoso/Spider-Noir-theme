# Spider Noir Themes

A collection of dark VS Code themes built around deep black and crimson accents, with options ranging from expressive color to minimal monochrome.

![Spider Noir Darker preview](images/preview.png)

## Highlights

- **Spider Noir Dark** — deep charcoal backgrounds with the original accent palette.
- **Spider Noir Darker** — pure-black backgrounds with crimson, muted rose and blue-gray accents.
- **Spider Noir Darker Minimal** — a more restrained, near-monochrome palette with crimson highlights.
- Semantic highlighting for classes, functions, variables, properties and parameters
- Customized terminal ANSI palette
- Colors for Git decorations, diagnostics, diff editor, minimap and suggestions

## Local installation

### From a VSIX file

1. Open VS Code.
2. Run **Extensions: Install from VSIX...** from the Command Palette.
3. Select the generated `.vsix` file.
4. Run **Preferences: Color Theme** and choose **Spider Noir Dark**, **Spider Noir Darker**, or **Spider Noir Darker Minimal**.

### Development mode

1. Open this folder in VS Code.
2. Press `F5`.
3. In the Extension Development Host window, choose one of the Spider Noir themes from the color-theme picker.

## Packaging

Install dependencies and generate a VSIX:

```bash
npm install
npm run package
```

## Publishing

Before publishing, replace the `publisher` field in `package.json` with your exact Visual Studio Marketplace publisher ID.

```bash
npm run publish
```

<p align="center">
  <a href="https://github.com/sponsors/MathuCardoso">
    <img src="images/sponsor-banner.png" alt="Support Spider Noir Darker on GitHub Sponsors" width="100%">
  </a>
</p>

## License

MIT
