# Introduction
**template-factory-js** is a npm package that helps you build project templates extremely easily. While it is easy to start if you want to unlock the full power of **template-factory-js** some learning is required.

> [!NOTE]
> These docs are a work in progress and may not include everything.

# `create` [func]

The main export of **template-factory-js** is a function called `create` this is the entry point for the template CLI.

## `CreateOptions` [type]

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

# Template [type]
This is the type you define to create a new template. 

When defining a template you must provide the `name`, `flag` and either the `path` or `repo`.

```ts
export type Template<State = unknown> = {
	/** Name of the template */
	name: string;
	/** Path to the template from the root of your project
	 *
	 *  To make sure paths are resolved correctly please pass them like this:
	 * 	```js
	 * 	{
	 * 		//...
	 *  	path: new URL('templates/sveltekit', import.meta.url).pathname.slice(1)
	 *  }
	 *  ```
	 */
	path?: string;
	/** Repository to clone as a template
	 *
	 *  @example
	 *  'https://github.com/ieedan/create.git
	 */
	repo?: string;
	/** The value for the `-t` / `--template` used to select this template
	 *
	 *  @example
	 *  // should include no whitespace
	 *  "sveltekit-starter"
	 */
	flag: string;
	/** Files/Directories that should be excluded from being copied
	 *
	 *  This uses .gitignore syntax. If you haven't set respectGitIgnore to false then
	 *  any files/directories in your .gitignore file will be excluded.
	 */
	excludeFiles?: string[];
	/** Specify prompts that are used to select options or features
	 *
	 *  [API Reference](https://github.com/ieedan/template-factory-js?tab=readme-ov-file#prompts)
	 */
	prompts?: Prompt<State>[];
	/** Template files allow you to use an existing file and replace code inside based on the newly created project */
	templateFiles?: TemplateFile<State>[];
	/** Runs after files have been copied and replacements made but before features have been selected
	 *
	 *  This is generally a good place to generate files.
	 */
	copyCompleted?: (opts: TemplateOptions<State>) => Promise<void>;
	/** Runs after the outro allowing you to show next steps or run final cleanup code. */
	completed?: (opts: TemplateOptions<State>) => Promise<void>;
	/** Initial state for the template */
	state?: State;
};
```

## Properties ('*' for required)
- name* - The name of the template to be displayed to the user in the prompt.
- flag* - The value of the flag used to select this template.
- path* - The local path to the template. (templates/example)
- repo* - The repository where the template is hosted. Ex: (`https://github.com/user/example.git`)
- excludeFiles - Any files that should not be copied from the template when creating the new project.
- prompts - Prompts can be run to ask the user different questions and run code based on their answers.
- templateFiles - Specify a file for which you want to replace part of its content. This is useful for renaming placeholder names to the project name such as in the `package.json`
- copyCompleted - Callback that is executed after the template has been copied and replacements have been made but before any prompts are run.
- completed - Callback that is executed after the outro is shown at the very end of the program.
- state - Allows you to specify your own state object that will be passed in any callbacks for you to access.

## Example
Copies the files from `../templates/example` excluding the `template-files` directory.
```ts
await create({
	appName: 'Example',
	version: '1.0.0',
	templates: [
		{
			name: 'Example',
			flag: 'example',
			path: util.relative('../templates/example', import.meta.url),
			excludeFiles: ['template-files'],
		},
	],
});
```

### With State
This example includes a state object that can be manipulated from each callback.

```ts
await create({
	appName: 'Example',
	version: '1.0.0',
	templates: [
		{
			name: 'Example',
			flag: 'example',
			path: util.relative('../templates/example', import.meta.url),
			excludeFiles: ['template-files'],
                        state: { copyCompleted: false },
			copyCompleted: async ({ state }) => {
				console.log(state.copyCompleted) // false
				state.copyCompleted = true;
			},
			completed: async ({ state }) => {
				console.log(state.copyCompleted) // true
			} 
		} satisfies Template<{ copyCompleted: false }>,
	],
});
```

# Prompt [type]
A prompt is essentially a question to the user where based on their choice we run arbitrary code. When creating a prompt you can hook into different callbacks to run code based on the users choice.

```ts
export type Prompt<State> = {
	/** What kind of prompt */
	kind: PromptKind;
	/** The initial value for the prompt
	 *
	 *  For multiselect prompts this will be an array of option names
	 */
	initialValue?: unknown | unknown[];
	/** Message when prompt is shown */
	message: string;
	/** Determines whether the user must select an option (only for `multiselect` prompts) */
	required?: boolean;
	/** The options available for the prompt (only for `select` or `multiselect` prompts) */
	options?: PromptOption<State>[];
	yes?: Selected<State>;
	no?: Selected<State>;
	result?: {
		/** Runs after any option or yes/no code will also run after any child prompts or
		 *  the option or yes/no code.
		 *
		 *  Useful when you need to operate with the result of a prompt.
		 *
		 * @param result Result of the parent prompt
		 * @param opts Options from the template
		 * @returns
		 */
		run: (
			result: unknown | unknown[],
			opts: TemplateOptions<State>
		) => Promise<Prompt<State>[] | void>;
		/** Message shown while `run` function is executing (not shown while running child prompts) */
		startMessage?: string;
		/** Message shown when `run` function is done (not shown while running child prompts) */
		endMessage?: string;
	};
};
```

## Properties ('*' for required)
- kind* - `'confirm' | 'select' | 'multiselect'` this determines how the prompt shows to the user and how callbacks are executed.
- message* - The question the prompt is asking.
- required - Determines whether an option must be selected (`multiselect` prompts only)
- initialValue - The initial value of the prompt (`confirm` = boolean, `select` = string, `mutliselect` = string[])
- options - The options for the prompt (`multiselect` and `select` prompts only)
- yes - What to do when answer is yes (`confirm` prompts only)
- no - What to do when answer is no (`confirm` prompts only)
- result - Callback object for the result of the prompt. This is called after any option / yes / no callbacks and also includes the prompt result allowing to operate on it directly.

### PromptOption [type]
The type for the `options` property of `Prompt`.

```ts
export type PromptOption<State> = {
	/** Name of option */
	name: string;
	select?: Selected<State>;
};
```

#### Properties ('*' for required)
- name* - Name of the option
- select - Callback object for when option is selected

### Selected [type]

```ts
export type Selected<State> = {
	/** Custom code to run when this selection was made by the user.
	 *
	 *  To run more prompts dependent on this one return a list of prompts.
	 */
	run: (opts: TemplateOptions<State>) => Promise<Prompt<State>[] | void>;
	/** Message shown while `run` function is executing (not shown while running child prompts) */
	startMessage?: string;
	/** Message shown when `run` function is done (not shown while running child prompts) */
	endMessage?: string;
};
```

#### Properties ('*' for required)
- run - Callback for when the option is selected.
- startMessage - The message that shows while awaiting `run`
- endMessage - The message that shows once `run` is complete

### TemplateOptions
This is the object passed to every callback.

```ts
export type TemplateOptions<State> = {
	/** The directory of the new project */
	dir: string;
	/** Name of the project as entered by the user */
	projectName: string;
	/** Call this to stop execution and write the message to the console */
	error: (msg: string) => void;
	/** Your template state */
	state: State;
};
```

#### Properties
- dir - The directory of the new project.
- projectName - The name of the project as chosen by the user.
- error - Call this to stop execution and write to the console. (Necessary for error handling in your code)
- state - The template state object.

# util [export]
Any utility functions for this library will be exported under here.

## `util.relative` [func]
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