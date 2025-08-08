with Terminal

1. node 설치
2. nvm 설치 및 노드 버전 관리

```
vi ~/.zshrc
```

```
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/opt/homebrew/bin"

export JAVA_HOME=/opt/homebrew/opt/openjdk@17
export PATH=$JAVA_HOME/bin:$PATH
          
export NVM_DIR=~/.nvm
source $(brew --prefix nvm)/nvm.sh
         
eval $(/opt/homebrew/bin/brew shellenv)

             
export ANDROID_SDK_ROOT=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_SDK_ROOT/emulator
export PATH=$PATH:$ANDROID_SDK_ROOT/tools
export PATH=$PATH:$ANDROID_SDK_ROOT/tools/bin
export PATH=$PATH:$ANDROID_SDK_ROOT/platform-tools
```

```
source ~/.zshrc
```
