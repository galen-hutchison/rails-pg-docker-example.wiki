This guide assumes you have already installed WSL2. If you have not please do so now. Check the (microsoft docs)[https://docs.microsoft.com/en-us/windows/wsl/install-win10] for more info. This installation should be done in a bash terminal running your WSL2 Ubuntu instance

## Install Ruby with Rbenv

First we need to install dependencies for Ruby and Rails.
```
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

sudo apt-get update
```
```
sudo apt-get install git-core zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev software-properties-common libffi-dev nodejs yarn
```
Then make sure you are in the Linux home directory:
```
cd ~
```

Next install rbenv - which is a version manager for Ruby

```
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
exec $SHELL
```
Next install the ruby-build scripts
```
git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
exec $SHELL
```
You should now be able to run the `rbenv` command to set a global install of ruby. You can list the available versions for install with:
```
rbenv install --list
```
Then install the desired version and set it as your global ruby
```
rbenv install 2.7.4
rbenv global 2.7.4
```
After ruby installs you should be able to use the Gem command to install a global version of rails
```
Gem install rails
```
And that's it! You should be able to use the `rails` command to start a new project. If not, try running:
```
rbenv rehash
```
then try rails again. 