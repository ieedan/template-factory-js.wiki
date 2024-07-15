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

# util [export]
Any utility functions for this library will be exported under here.

## util.relative(relativePath, importMetaUrl) [func]
This function helps you locate a resource relative to the code being run instead of relative to where the user is calling the script.

This is helpful when trying to access files within your project. 

For example the user calls your code from `C:\projects` to create a project at the directory `./new-project` the dir passed from callbacks will be `C:\projects\new-project` but your code is actually running at `C:\node\node_modules\your-project`. In this case running a function like `fs.readFile('README.md');` will try and read the `README.md` file at `C:\projects` because thats where the code was called from. So if you wanted to access the `README.md` within the new-project directory you could get the path with `path.join(dir, 'README.md')`. 

But what if we need to get a template file that is stored where our code is actually running at `C:\node\node_modules\your-project\templates\example\template-files\README.md`? Thats where `util.relative` is useful. 

You would call `util.relative` like this:
```ts
const path = util.relative('../templates/example/template-files/README.md', import.meta.url)
console.log(path) // C:\node\node_modules\your-project\templates\example\template-files\README.md
```

### Args
- relativePath - The relative path of the resource you are trying to access (relative to the code being run NOT the root of the project)
- importMetaUrl - The node type `import.meta.url` this needs to be passed so that it is relative to where your code is running not the **template-factory** code.

### Example
```ts
{
	name: 'Example',
	flag: 'example',
        // Gets the absolute path relative to the code being run
	path: util.relative('../templates/example', import.meta.url),
}
```

