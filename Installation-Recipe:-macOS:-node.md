### Install Homebrew

This is the linchpin.

Install by running the command on <https://brew.sh>.

You'll get a cert warning that the domain's cert is for github. This is fine, proceed anyway.

### Install nvm (Node Version Manager)

You *could* use brew to install node directly, however it's not as up-to-date as nvm and lack the sematic `stable` version tag.

It also may not allow easy switching of node versions, but this is less important nowadays.

	brew install nvm

It will want you to add something like

    . ~/code/ext/nvm/nvm.sh
    export PATH="$PATH:./node_modules/.bin"

To your `.bash_profile`.

### Install node stable

    nvm install stable
    
### (Re)Install any global node packages

	npm i -g eslint babel-eslint eslint-plugin-react jingo
    
You'll need to reinstall global packages again whenever `nvm install stable` ends up installing a newer version of node.

Currently I globally-install only async/await-aware eslint and jingo.