
## 升级 MAC 系统上的 Ruby

### 方案1

```sh
curl -L https://get.rvm.io | bash -s stable –ruby
run rvm list known
run rvm install ruby-2.4.0
rvm use ruby-2.4.0
rvm use ruby-2.4.0 --default

```

### 方案2

优点：方便指定各种 ruby 版本

```sh
#先安装 http://brew.sh
brew update
brew install rbenv ruby-build

# 添加 rbenv 到你经常使用 .bash_profile 或 .zshrc 等
echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bash_profile
source ~/.bash_profile

rbenv install --list # 查看
rbenv install 2.4.0

# 配置全局版本 
rbenv global 2.4.0
ruby -v
# 可以配置某个项目制定的ruby 版本
cd ~/whatevs/projects/new_repo
echo "2.3.1" > .ruby-version
```

[[prefix-attribute|tag]]

## 参考
[Link 1](https://gorails.com/setup/osx/10.12-sierra)  
[Link 2](http://stackoverflow.com/questions/38194032/how-to-update-ruby-version-2-0-0-to-the-latest-version-in-mac-osx-yosemite)


[[dsgou|gouds|dsoug]]