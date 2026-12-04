# congenial-couscous

## Node.js setup

Use a Node version manager such as nvm. This repository pins its supported Node.js
release in `.nvmrc` so local development and CI can resolve the same toolchain:

```sh
nvm install
nvm use
node --version
npm --version
```

Pinning the runtime avoids repeated version resolution and reduces install and build
variation caused by incompatible Node.js releases.
