# Introduction
**template-factory-js** is a npm package that helps you build project templates extremely easily. While it is easy to start if you want to unlock the full power of **template-factory-js** some learning is required.

# create(opts) [func]

The main export of **template-factory-js** is a function called `create` this is the entry point for the template CLI.

## CreateOptions [type]

```ts
export type CreateOptions = {
	/** Name of your application */
	appName: string;
	/** When enabled will exclude any patterns matched in the .gitignore file
	 *
	 * @default
	 * true
	 */
	respectGitIgnore?: boolean;
	/** A list of template applications or a single template application.
	 *
	 *  If only a single template is provided it will skip asking the user to select a template.
	 */
	templates: Template[];
	/** Version of your application
	 *
	 *  @example
	 *  const { version } = JSON.parse(fs.readFileSync('package.json', 'utf-8'));
	 */
	version: string;
	/** Customizations for style of the program not effecting logic */
	customization?: {
		/** Runs on program startup this allows you to customize the message shown by the `intro()` function */
		intro?: ({ appName, version }: { appName: string; version: string }) => Promise<string>;
		/** Runs on program startup this allows you to customize the message shown by the `outro()` function */
		outro?: ({ appName, version }: { appName: string; version: string }) => Promise<string>;
	};
};
```

### Properties ('*' for required)
- appName* - The name of your application (normally taken from `package.json`)
- version* - The version of your application (normally taken from `package.json`)
- templates* - The project templates configuration
- respectGitIgnore - Default (true) when false the **template-factory** will not copy files included in .gitignore.
- customization - Object to help you personalize the CLI app.

## Example 
```ts
import color from 'chalk';

await create({
	appName: 'example',
	version: '1.0.0',
	templates: [
            // ...
        ],
        respectGitIgnore: true,
        customization: {
            intro: async ({ appName, version }) => {
		const name = color.bgHex('#ff5500').black(` ${appName} `);
		const ver = color.gray(` v${version} `);
		return name + ver;
	    },
	    outro: async () => {
		return color.green('All done!');
	    }
        }
});
```
