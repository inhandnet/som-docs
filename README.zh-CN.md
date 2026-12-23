# InHand 核心板文档

[English](README.md)

这里维护 InHand 核心板（SoM）和评估板的软件指南、硬件规格、插图及下载文件。**developer** 项目负责文档网站的构建、搜索、预览和部署。

## Core62L

| 要做的事 | 从这里开始 |
| --- | --- |
| 首次使用 Core62L-EVK | [准备工作](docs/core62l/getting-started/index.mdx)和[首次启动](docs/core62l/getting-started/first-boot.mdx) |
| 连接外设 | [硬件接口](docs/core62l/hardware-development/hardware-interfaces.mdx)和 [GPIO 与外设](docs/core62l/application-development/gpio-and-peripherals.mdx) |
| 查找规格书、用户手册和评估板图纸 | [下载文件目录](hardware/products/core62l/files/)和 [SHA-256 校验清单](hardware/products/core62l/files/SHA256SUMS.txt) |
| 编译或下载系统镜像 | [从源码构建](docs/core62l/low-level-development/build-from-source.mdx)和 [Core62L 发布页](https://github.com/inhandnet/Core62L/releases) |

[测试站的 Core62L 文档](https://developer.inhand.online/docs/core62l/)包含网站生成的导航、表格和下载链接。GitHub 上可以查看对应的源文件。

## som-docs 目录

| 位置 | 内容 |
| --- | --- |
| [docs/core62l/](docs/core62l/) | 按主题组织的 MDX 产品指南 |
| [static/img/core62l/](static/img/core62l/) | 插图、接线图和操作截图 |
| [hardware/products/core62l/](hardware/products/core62l/) | 硬件页面映射、下载文件及[文件清单](hardware/products/core62l/files/files.json) |
| [validation/](validation/) | 与网站指定版本一致的内容校验规则 |
| [scripts/](scripts/) 和 [tests/](tests/) | 内容检查、本地预览、发布打包脚本和测试 |

硬件下载文件由 Git LFS 管理。下载后，按对应版本的校验清单核对 SHA-256。文件清单记录各文件的名称、版本、日期、字节数和校验值。

## 相关仓库

[Core62L](https://github.com/inhandnet/Core62L) 维护板级支持包并发布系统镜像。[som-tools](https://github.com/inhandnet/som-tools) 用于开发工具，[som-models](https://github.com/inhandnet/som-models) 用于 AI 模型，[som-examples](https://github.com/inhandnet/som-examples) 用于应用示例。各仓库的 README 说明了当前可用的资源。

## 本地编写

按 [.nvmrc](.nvmrc) 使用 Node.js 24。克隆前先安装 Git LFS，进入仓库根目录后执行以下命令，拉取下载文件、安装依赖并检查内容。

```sh
git lfs pull
nvm use
npm ci
npm test
```

预览页面需要单独检出 **developer** 并安装网站依赖。预览脚本默认从 `../developer` 加载网站，放在其他位置时请设置 `DEVELOPER_DIR`。选择一个空闲端口启动预览。

```sh
npm run preview -- --port 8051
```

在电脑和手机上检查受影响的页面、图片和下载。验证证据和审阅步骤见[贡献指南](CONTRIBUTING.zh-CN.md)。

## 从修改到发布

1. 在独立分支修改，向 `master` 提交拉取请求。请求标题和每条提交标题均采用英文 Conventional Commits 格式，最多 72 个字符，例如 `docs(core62l): clarify the serial console wiring`。
2. 拉取请求会触发内容检查和提交检查。管理员在审阅完成、必需检查通过后合并。
3. 管理员从 `master` 选择验收过的提交，创建附注标签，例如 `V1.0.0`。候选版本由网站项目管理。
4. [发布流程](.github/workflows/release.yml)校验并打包文档。每个[内容版本](https://github.com/inhandnet/som-docs/releases)包含归档包、文件清单、发布元数据、中英文变更日志、发布说明和校验清单。
5. **developer** 项目选择文档版本，单独构建并部署网站。

## 安全

发现漏洞时，请按[安全说明](SECURITY.md)私下报告。

## 许可证

文档内容采用 [CC BY-SA 4.0](LICENSE)。第三方资料沿用文件旁标注的许可。
