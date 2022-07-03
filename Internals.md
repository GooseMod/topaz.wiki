Topaz primarily comprises of a few components, each with some subcomponents:
- Execution handler/environment ("Onyx"): handles and creates the execution environment for each plugin
  - SafeWebpack: intercepts Webpack APIs to sandbox them
  - Permissions: handles allowed/disallowed permissions, UI to ask the user
- Bundler: bundles plugin/theme source code into usable code for the browser
  - Manager: handles input and passes into bundler, passes return code to Onyx, uses handlers (start, stop, etc)
  - Source map generator ("mapgen"): generates source maps from generated output from bundler