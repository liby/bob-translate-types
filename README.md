# @bob-translate/types

Type definitions for [Bob translate](https://bobtranslate.com/plugin/api/intro.html).

## Installation

```bash
npm install --save-dev @bob-translate/types
```

## TypeScript Configuration

To ensure TypeScript correctly recognizes the types from `@bob-translate/types`, you may need to add it to your _tsconfig.json_:

```json
{
  "compilerOptions": {
    "types": ["@bob-translate/types"]
  }
}
```

This step is necessary if TypeScript doesn't automatically include the types from this package.

## Usage

```ts
// main.ts
import { PluginValidate } from '@bob-translate/types';

const pluginValidate: PluginValidate = (completion) => {
  // do something
}
```

## 发布流程

本项目使用 GitHub Actions 发布到 npm。发布流程如下：

1. 开一个 PR，把 `package.json` 中的 `version` 改为新版本号（例如 `1.2.1`）
2. 合并该 PR 后，`Release` workflow 会通过 npm trusted publishing 发布到 npm，然后在合并提交上创建 `v<版本号>` 标签和 GitHub Release

`main` 上的推送只要版本号已在 npm 上就不会发布。发布中途失败时，重新运行失败的那次 workflow run，它会跳过已完成的步骤。

### 手动发布

如需手动发布，请按照以下步骤操作：

```bash
# 安装依赖
pnpm install

# 运行类型检查
pnpm run prepublishOnly

# 发布到NPM
pnpm publish
```

需要确保您有正确的NPM权限来发布此包。