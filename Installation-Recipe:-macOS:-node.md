### Install Homebrew

Install by running the command on <https://brew.sh>.

### Install n and Node LTS

    $ brew install n
    $ sudo n lts

### Install Yarn

    $ sudo npm install --global yarn

### HOWTO Create a TypeScript package from scratch

    $ mkdir my-package && cd my-package
    $ yarn init -yp
    $ yarn add --dev typescript
    % yarn run tsc --init