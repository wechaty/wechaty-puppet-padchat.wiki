Welcome to the wechaty-puppet-padchat wiki!

## 1. How to run a new wecahty-puppet-padchat.

### NPM

#### 1. Install
```shell
npm install wechaty
npm install wechaty-puppet-padchat
```

#### 2. Run

- Get `WECHATY_PUPPET_PADCHAT_TOKEN` from [#1296](https://github.com/Chatie/wechaty/issues/1296)
- Set `WECHATY_PUPPET_PADCHAT_TOKEN` and Set `WECHATY_PUPPET=padchat`

#### 3. Start Command
```shell
WECHATY_PUPPET_PADCHAT_TOKEN=your_padchat_token WECHATY_PUPPET=padchat node examples/ding-dong-bot.js

```

### Docker

#### 1. Install
```shell
docker pull zixia/wechaty:latest
```

#### 2. Run

- Get `WECHATY_PUPPET_PADCHAT_TOKEN` from #1296 

- Set `WECHATY_PUPPET_PADCHAT_TOKEN` and Set `WECHATY_PUPPET=padchat`

#### 3. Start Command

```shell
docker run -t -i  -e WECHATY_PUPPET="wechaty-puppet-padchat" -e WECHATY_PUPPET_PADCHAT_TOKEN="your token"  --volume="$(pwd)":/bot --name=wechaty zixia/wechaty:latest examples/ding-dong-bot.ts
```

Related issue:
* [#1361](https://github.com/Chatie/wechaty/issues/1361)
