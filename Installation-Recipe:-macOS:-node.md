### Install n and Node LTS

    cd ~/code/ext && git clone https://github.com/tj/n.git
    cd n && make && n lts

### Install Homebrew

Install by running the command on <https://brew.sh>.

You'll get a cert warning that the domain's cert is for github. This is fine, proceed anyway.
    
### Install Yarn

    brew update && brew install --ignore-dependencies yarn
    
### (Re)Install any global node packages

	yarn global add standard
    
You'll need to reinstall global packages again whenever `n lts` ends up installing a newer version of node.