## commit规范介绍


#### 一、commit message格式
`<type>: <subject>`

注意冒号后面有空格。

1. `type` 用于说明 commit 的类别，只允许使用下面7个标识。

   - `feat`：新功能（feature）
   - `fix`：修补bug
   - `docs`：文档（documentation）
   - `style`： 格式（不影响代码运行的变动）
   - `refactor`：重构（即不是新增功能，也不是修改bug的代码变动）
   - `test`：增加测试
   - `chore`：构建过程或辅助工具的变动
   - 如果`type`为`feat`和`fix`，则该 `commit` 将肯定出现在 `Change log` 之中。

2. `subject` `subject`是 `commit` 目的的简短描述，不超过50个字符，且结尾不加句号（.）。

#### 二、使用工具校验commit是否符合规范
1. 安装
   `npm install --save-dev @commitlint/cli @commitlint/config-conventional`
2. 生成配置配件
这个文件在根目录下生成就可以了。

```shell
echo "module.exports = {extends: ['@commitlint/config-conventional']}" > commitlint.config.js
```
3. 在commitlint.config.js制定提交message规范
```js
"module.exports = {extends: ['@commitlint/config-conventional']}"

module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [2, 'always', [
      "feat", "fix", "docs", "style", "refactor", "test", "chore", "revert"
    ]],
    'subject-full-stop': [0, 'never'],
    'subject-case': [0, 'never']
  }
};
```

#### 三、husky使用
1. `husky`
   继承了Git下所有的钩子，在触发钩子的时候，husky可以阻止不合法的commit,push等等。注意使用husky之前，必须先将代码放到git 仓库中，否则本地没有.git文件，就没有地方去继承钩子了
2. 安装：`npm install husky --save-dev`
3. 在`package.json`中配置
  ```json
  "scripts": {
    "commitmsg": "commitlint -e $GIT_PARAMS",

  },
  "husky": {
    "hooks": {
      "commit-msg": "commitlint --env HUSKY_GIT_PARAMS"
    }
  },
  ```
