# University of Guelph Web Components Library

Before you begin, it's recommended to familiarize yourself with the following resources. These will provide you with a good understanding of the tools and concepts used in the development of these components:

- [Svelte Tutorial](https://learn.svelte.dev/tutorial/welcome-to-svelte)
- [Svelte Documentation](https://svelte.dev/docs/introduction)
- [TailwindCSS Documentation](https://tailwindcss.com)
- [Svelte Custom Elements Documentation](https://svelte.dev/docs/custom-elements-api)
- [Web Components Overview](https://developer.mozilla.org/en-US/docs/Web/API/Web_components)

## Getting Started

To begin, clone the repository into a new directory:

    git clone git@github.com:ccswbs/web-components.git
    cd web-components

### Installing Dependencies

This project uses [npm](https://www.npmjs.com/) for dependency management. If you don't have npm installed, download it [here](https://www.npmjs.com/get-npm).

Once npm is installed, run the following command to install the project's dependencies:

    npm install

This may take some time, depending on your network and system speed. Once completed, you're ready to begin developing the components.

## Folder Structure

Here’s an overview of the key directories and files in the repository:

- `src/components`: Contains all the components as individual Svelte files.
- `src/styles/global.css`: Holds global styles, including CSS variables and placeholder styles for components as they load (e.g., a temporary black bar for `uofg-header`).
- `src/styles/tailwind.css`: The base TailwindCSS stylesheet. You can define layers here. For more information, refer to the [TailwindCSS documentation](https://tailwindcss.com/docs/functions-and-directives#layer).
- `index.html`: The demo page HTML. Use this file to add components and test them in a browser.
- `src/main.js`: The entry point for the component library. Any new components should be imported and exported here unless you intend for them to be excluded from the main library and bundled separately.
- `src/lib`: Utility code shared across components. For instance, the `font-awesome-icon.tsx` component facilitates the use of Font Awesome icons.
- `tailwind.config.js`: The TailwindCSS configuration file that defines the project's theme. Modify it only if necessary.
- `dist/uofg-web-components`: The directory where built components are output. This should not be modified directly.
- `docs`: Documentation for each component is stored here.

## Building the Components

During development, you can launch a local server with the following command:

    npm dev

This will open a demo page in your browser. As you update components, the page will automatically reload to reflect the changes.

The demo page can be found in the `index.html` file.

To build the components for production, use the following command:

    npm run build

This will build the components and place them in the `dist/uofg-web-components` directory.

## Adding a New Component

To add a new component:

1.  Create a new Svelte file in the `src/components` directory.
2.  Name the file using kebab-case and begin with `uofg-` (e.g., `uofg-my-component.svelte`).

Here’s an example of a basic component setup:

    <svelte:options
      customElement={{
        tag: 'uofg-my-component',
        extend: customElementConstructor => {
          return class extends customElementConstructor {
            constructor() {
              super();
              attachTailwind(this.shadowRoot);
            }
          }
        }
      }} />

    <script lang="ts">
      import { attachTailwind } from '../../utils/tailwind';
    </script>

For more details on building components, refer to the existing components in the `src/components` folder.

## Documenting a Component

Good documentation is essential whenever you add a new component or update an existing one. To document a component:

1.  Create a new page in the [Wiki](https://github.com/ccswbs/web-components/wiki), named after the component.
2.  Follow this template for the documentation:

    # COMPONENT NAME

    Provide a clear description of the component.

    ## Usage

    Provide an example of how to use the component.

    ## Properties

    | Property | Attribute | Description | Type | Default |
    | -------- | --------- | ----------- | ---- | ------- |

    ## Events

    | Event | Description | Type |
    | ----- | ----------- | ---- |

    ## Methods

    ### `methodName(parameter: parameterType) => returnType`

    Description of the method.

    #### Parameters

    | Name | Type | Description |
    | ---- | ---- | ----------- |

    #### Returns

    Type: `RETURN_TYPE`

    ## CSS Custom Properties

    | Property | Description | Default |
    | -------- | ----------- | ------- |

    ## Shadow Parts

    | Part | Description |
    | ---- | ----------- |

    ***

    [University of Guelph Web Components](https://github.com/ccswbs/web-components)

## Publishing to npm

### Steps to Publish

1.  **Ensure npm Access**  
    Make sure you have an npm account with access to the organization hosting the package: [@uoguelph/uofg-styles](https://www.npmjs.com/package/@uoguelph/uofg-styles).
2.  **Update Version**  
    Increment the version number according to [semantic versioning](https://docs.npmjs.com/about-semantic-versioning). To do this, run the [npm version command](https://docs.npmjs.com/cli/v8/commands/npm-version):

    ```bash
    npm version NEW_VERSION_NUMBER_HERE
    ```

    You can also use predefined version increments like `major`, `minor`, `patch`, or pre-release versions such as `premajor`, `preminor`, `prepatch`, or `prerelease`. For pre-release versions, specify the `--preid` flag, for example:

    ```bash
    npm version preminor --preid=rc
    ```

3.  **Publish to npm**  
    After updating the version, publish the package:

    ```bash
    npm publish
    ```

---

### Important Considerations

- **Test Before Production**  
  Always publish a beta version (using `premajor`, `preminor`, `prepatch`, or `prerelease`) before publishing a stable release.

  You should test on multiple different environments such as [the Content Hub](https://app.netlify.com/sites/ugconthub). You can modify the `UOFG_WC_VERSION` environment variable on a branch build on Netlify to test beta versions on content hub pages.

  Another method is using the [Requestly Chrome extension](https://app.tango.us/app/workflow/Using-Requestly-to-Test--uoguelph-web-components-06b2ee0c63c0416d8c31080a767222ef) for local testing.

- **Don't Overwrite Production Version**  
  When publishing a pre-release version, ensure the `--preid` flag is used to avoid overwriting the current production version. For example, if the current version is `1.0.0` and you want to create a pre-release version of `1.1.0`, run:

  ```bash
  npm version preminor --preid=rc
  ```

  The preid doesn't nessessarily need to be `rc` but it must NOT be left blank. Other fitting preids are `alpha` or `beta`

- **Verify Version**  
  Double-check the `package.json` file to ensure the correct version number is set before publishing.

- **Publishing a Test Version**

  When publishing, make sure to include `--tag YOUR_PREID`. This will ensure that your pre-release version doesn't get tagged as the latest release. For example, if I created my package version with `--preid=rc`, then I would publish using the command

  ```bash
  npm publish --tag rc
  ```
