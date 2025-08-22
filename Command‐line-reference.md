# Command-line Reference

**Usage:**  
```
mcbundle <command> [options]
```

## Commands

### build | bundle

Builds the project.

Building bundles the JavaScript code (including all dependencies) and copies all resources and data into the `dist/build` directory.

#### Options
- `--release`  
  Builds the project in **release mode** (minified, without debug information).

#### Examples
```
mcbundle build
mcbundle bundle --release
```

### dev | local-deploy

Deploys the project locally into `com.mojang`.

This command first builds the project in **debug mode**, then copies all files into the `com.mojang` directory.  

#### Options

*No specific options.*

#### Example
```
mcbundle dev
```

### dist | pack

Packages the project into a `.mcaddon` or `.mcpack`.

This command builds the project in **release mode** and then creates the distributable package.

#### Options
- `--debug`  
  Packages the **debug build** instead of release.  
  Adds a `.debug` suffix to the filename (e.g., `awesome_1.5.3.mcaddon` → `awesome_1.5.3.debug.mcaddon`).

#### Examples
```
mcbundle dist
mcbundle dist --debug
```
