# Interledger documentation design system

Interledger uses Starlight (powered by Astro) for all its documentation sites. We have 2 visual themes for now, teal and orange. These themes are built on top of Starlight's defaults and overrides some of the out-of-the-box styling. They are just CSS files, so use them with the path to `node_modules`. Unfortunately, we did not have enough braincells to figure out how to make it prettier than that. To use them in the `astro.config.mjs`:

```mjs
export default defineConfig({
  // Required: keep Astro's scoped styles on the `where` strategy (see below)
  scopedStyleStrategy: 'where',
  integrations: [
    starlight({
      customCss: [
        './node_modules/@interledger/docs-design-system/src/styles/teal-theme.css',
        './node_modules/@interledger/docs-design-system/src/styles/ilf-docs.css'
      ]
    })
  ]
})
```

**Set `scopedStyleStrategy: 'where'` in every site that uses this design system.** Up to version 0.42, Starlight forced this setting. From Starlight 0.43 it uses Astro's default, `'attribute'`. Under that default, a component's scoped styles no longer reach the elements of a child component that only applies the `class` prop it receives, such as a logo component inside a custom `Header`. Those styles stop applying without any error. Our sites, and this design system's `CodeBlock` component, were built for `'where'`, so set it explicitly. See the [Starlight 0.43.0 changelog](https://github.com/withastro/starlight/blob/main/packages/starlight/CHANGELOG.md#0430) and Astro's [`scopedStyleStrategy` reference](https://docs.astro.build/en/reference/configuration-reference/#scopedstylestrategy).

**Use Node.js 22.12.0 or later.** This design system depends on Mermaid 12, which requires Node 22.12.0+. On Node 20, or on Node 22 before 22.12, installing shows an engine warning, and the install fails if `engine-strict` is on. Sites on Astro 7.4.2 or later need Node 22.23.4+ anyway. If you pin an exact Node version in `.nvmrc`, CI or your hosting settings, make sure it's at least 22.12.0.

**The `Mermaid` component keeps the Mermaid 11 look.** Mermaid 12 moved most diagram types, including the sequence diagrams all our sites use, to a new theme (`redux-color`) and look (`neo`). The component sets `theme: 'default'` and `look: 'classic'` in `mermaid.initialize()` to bring back the old look. Changing these settings changes every diagram on every site, and a single diagram can override them in its frontmatter. See Mermaid's [theming docs](https://mermaid.js.org/config/theming.html).

**The layout is left at Mermaid 12's default, ELK.** Sequence diagrams ignore the layout setting, so this has no effect today. Flowchart, state, class, ER, requirement, use case and agentflow diagrams do use it. A page with one of those loads the ELK code (about 1.6 MB) and lays the diagram out differently from Mermaid 11, which used dagre. If you add one, you can switch it to dagre in its frontmatter (`config: layout: dagre`), or for all diagrams of that type in `Mermaid.astro` (for example `flowchart: { layout: 'dagre' }`). Don't set a global `layout`: it also changes mindmaps (radial becomes a tree) and swimlane diagrams.

If you are using them in an Astro layout file, then the import would look like this for the build to not fail:

```
import '/node_modules/@interledger/docs-design-system/src/styles/teal-theme.css';
```

We also have a number of documentation-specific helper components that can be imported and used where necessary. For these shared components, if you are using both `CodeBlock` and `Disclosure` on the same page, you can import them both like so:

```jsx
import { CodeBlock, Disclosure } from '@interledger/docs-design-system'
```

For more information about importing things in Javascript, please refer to [import on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import).

The available shared components are documented at our [documentation style guide](https://interledger.net).

## Contributing

As this is a shared library, it is a dependency for other projects, specifically all Interledger documentation websites. A good way to check who is using this library is via GitHub search: https://github.com/search?q=%22%40interledger%2Fdocs-design-system%22%3A+path%3Apackage.json&type=code.

Our theme does override a number of Starlight defaults, therefore it is inevitable that if the Starlight internals are modified as they continue to release new features, we will have to make the corresponding updates to this library as well, to make sure nothing breaks. The [documentation style guide](https://github.com/interledger/docs-styleguide) is a good target to determine if the proposed changes you want to make to the library work correctly or not.

This documentation design system is built to target the latest version of [Starlight](https://github.com/withastro/starlight/releases) as soon as it is released. If you want to verify which version of Starlight our design system is aligned with, you can check the starlight dependency in the [package.json](https://github.com/interledger/docs-styleguide/blob/main/package.json) file for the [documentation style guide](https://github.com/interledger/docs-styleguide).

The suggested workflow is as follows:

1. Clone both the documentation style guide and this library

```bash
git clone https://github.com/interledger/docs-design-system.git
```

```bash
git clone https://github.com/interledger/docs-styleguide.git
```

2. Make the documentation style guide read from the local version of the docs-design-system library by modifying the package.json. This will depend on the file structure of your local machine but it would look something like this:

```json
"dependencies": {
    "@interledger/docs-design-system": "../docs-design-system",
}
```

3. After you're done with your changes and have tested that all is well, feel free to make a pull request and it will get reviewed, and hopefully merged into the source code. The version will get bumped and all the sites will have to make an update to their dependencies as well.

## Local development

To work on this repo, use Node.js 22.23.4 or later: Astro, one of the dev dependencies, requires it. The repo's `.npmrc` sets `engine-strict=true`, so `pnpm install` fails on older versions.

All commands are run from the root of the project, from a terminal:

| Command           | Action                             |
| :---------------- | :--------------------------------- |
| `pnpm install`    | Installs dependencies              |
| `pnpm run format` | Format code and fix linting issues |
| `pnpm run lint`   | Check code formatting and linting  |

### 🔍 Code Formatting

This project uses [ESLint](https://eslint.org/) for code linting and [Prettier](https://prettier.io/) for code formatting. Before submitting a pull request, please ensure your code is properly formatted:

1. **Fix issues**: Run `pnpm run format` to automatically format code and fix linting issues.
2. **Check before pushing**: Run `pnpm run lint` to verify everything passes (CI will also run this).

ESLint is configured to work with TypeScript and Astro files. The configuration extends recommended rules from ESLint, TypeScript ESLint, and Astro ESLint plugins, and integrates with Prettier to avoid conflicts.
