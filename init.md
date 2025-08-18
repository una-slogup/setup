(with Terminal)

1. homebrew 설치
- https://brew.sh/

```
# zsh 환경 변수 설정
echo 'export PATH="/opt/homebrew/bin:$PATH"' >> ~/.zshrc

# 설치 확인
brew --version
```

<br/>

2. nvm 설치 및 노드 버전 관리

  [NVM 설치]

```
# 홈에 nvm 폴더 생성
mkdir ~/.nvm

# brew를 통해 nvm 설치
brew install nvm

# zsh 환경 변수 파일 열기
vi ~/.zshrc

# 입력 후 저장
export NVM_DIR=~/.nvm
source $(brew --prefix nvm)/nvm.sh

# zsh 적용
source ~/.zshrc

# 설치 확인
nvm -v

```

  [노드 설치 및 버전 관리]
```
# 노드 버전 설치
nvm install 22.0.0

# 노드 버전 리스트 조회
nvm ls

# 노드 버전 적용
nvm use 22.0.0

# 노드 버전 확인
node -v

```

<br/>
<br/>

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
