### Install n and Node LTS

    cd && git clone https://github.com/tj/n.git
    cd n && apt-get install -y make && make && n lts

### Install Yarn

    curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
    echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
    apt-get update && apt-get install -y yarn