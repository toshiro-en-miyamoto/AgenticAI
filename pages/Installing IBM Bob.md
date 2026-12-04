id:: 6b12e4f4-f5ac-44f2-b17a-e326a363b05a

- ## Bob IDE
  - ### [Installing Bob IDE](https://bob.ibm.com/docs/ide/getting-started/install)
    1. Download Bob IDE
      - Download, then open the `.pkg` file for macOS.
      - Complete the steps in the installation wizard.
    2. Sign in with your IBMid
      - Open Bob from your applications menu or desktop shortcut. On first launch, Bob will prompt you to sign in.
      - Follow the authentication flow with your browser to login with your IBMid.
      - Return to Bob after authentication is complete.
  - ### Updating Bob IDE
    - Just install the newer Bob IDE. Installer replaces the older IDE with the new one.
- ## Bob Shell
  - ### Installing Bob Schell
    - From version 2.0.8, Bob Shell is delivered through the public registry as the [`@ibm/bob` package](https://www.npmjs.com/package/@ibm/bob).
    - Bob Shell brings IBM Bob's AI coding assistant directly to your command line, enabling you to build, debug, and understand code through natural language conversations — interactive or fully headless.
    - Install the `@ibm/bob` package globally from the public npm registry with your package manager of choice. `npm`, `yarn`, and `pnpm` are supported.
      - ```
        npm install -g @ibm/bob
        ```
  - [Uninstalling Bob Shell](https://bob.ibm.com/docs/shell/getting-started/uninstalling-bobshell)
    - For Bob Shell version 2.0.8 or later (installed as `@ibm/bob`), run the uninstall command for your package manager:
      - `~ % npm uninstall -g @ibm/bob`
    - After uninstalling Bob Shell, you can remove configuration files and data:
      - `~ % rm -rf ~/.bob`
      - This permanently deletes your Bob Shell settings and any saved data.
  - ### Updating Bob Shell
    - Run `npm update -g @ibm/bob`.
    - To update `npm` itself, run `npm install -g npm@latest`.
  - ### [Authentication](https://bob.ibm.com/docs/shell/getting-started/install-and-setup#authentication)
    - Bob Shell uses the same login entry point as all other Bob clients: `bob.ibm.com/login`. When you first run Bob Shell, or after your session expires, Bob opens your browser to this page.
    - Choose from 2 authentication methods, depending on your use case.
      - | Method | Use case | Requirements |
        | ---- | ---- | ---- |
        | SSO / IBMid | Interactive sessions | (1) valid IBMid or corporate SSO account, (2) browser access |
        | API key | Automation, CI/CD pipelines, non-interactive environments | (1) an API key from the Bob web portal, (2) environment variable |
    - #### SSO / IBMid authentication (default)
      - When Bob Shell needs to authenticate, it opens `bob.ibm.com/login` in your browser. Enter your IBMid email address and click Continue to be routed to the right identity provider automatically.
        - If your organization has configured SSO, you are redirected to your company's login page.
        - Otherwise, you are redirected to IBMid.
      - After completing authentication in your browser, return to Bob Shell. Your session is established automatically.
    - #### API key authentication
      - API key authentication is ideal for automation, CI/CD pipelines, and non-interactive environments where browser-based authentication is not available.
        1. Create an API key with Scope set to Inference in the Bob web portal. For detailed instructions, see [API keys](https://bob.ibm.com/docs/ide/account/api-keys#api-key-types).
        2. After generating the key, download it or copy the key value. Store it securely as you won't be able to view it again.
        3. Set the `BOB_API_KEY` environment variable with your API key value:
          1. `~ % export BOB_API_KEY="your-api-key-here"`, or
          2. `~ % echo 'export BOB_API_KEY="your-api-key-here"' >> ~/.zshrc`
        4. Run Bob Shell with your API key set:
          1. `~ % bob run "your prompt"`, or
          2. `~ % bob chat` to start an interactive session
      - > **Requirement**: If your API key is of type general (rather than Inference), you must also pass --team-id <team-id> when running Bob Shell.
  - ### [API Keys](https://bob.ibm.com/docs/shell/account/api-keys)
    - API keys are scoped to both the user and the subscription instance. Individual users can create, list, and revoke their own API keys. Subscription instance admins can list and revoke API keys for all users in their instance.
    - You can create two kinds of API keys:
      - | Key Type | Scope and usage |
        | General | Scoped to your subscription instance and usable across multiple services. For inference requests, you must also include the team ID header. |
        | Inference | Scoped to a specific subscription instance and team, and limited to inference requests only. No additional instance or team headers are required. |
    - How to create an API key:
      1. Go to bob.ibm.com and log in.
      2. Open your subscription instance and navigate to the API key management section.
      3. Create a new API key and choose the key type you want to create.
      4. Copy the API key value and store it securely.
      - > **Warning** You cannot view the API key value again after creation.
-