# 快速开始

本文将逐步讲解如何从头开始创建一个扩展，最终你将在本地的浏览器中看到一个最简单的扩展实例。

## 前置需求

在创建扩展之前请确保已满足下列条件：

1. 对 Choiceform TX 有基本的了解，知道「工作空间」、「数据表」、「字段」、「记录」、「协作者」等基础概念。
2. 对 JavaScript 语言以及 React 框架有基本的了解——别担心，你无需成为这方面的专家。
  1. 如果需要学习 JavaScript 的相关知识，推荐从 [MDN 文档](https://developer.mozilla.org/zh-CN/docs/Learn/JavaScript)开始入手。
  2. 如果需要学习 React 的相关知识，可以通过[官方文档](https://react.dev/learn)获取丰富的学习资源。
3. 对操作命令行有基本的了解，开发扩展只需要知道如何运行 CLI 命令即可。
4. 一台安装了 Node.js LTS 版本的电脑，操作系统可以是 Windows、macOS，或者大多数发行版本的 Linux。Node.js LTS 版本可以从[官网](https://nodejs.org)下载和安装，随附的 Npm 可以直接使用。如果你习惯使用其他包管理器，比如 Yarn 或者 Pnpm 也是可以支持的。
5. 一个可靠的代码文本编辑器，比如 VS Code、Atom、Sublime Text、Webstorm、Vim/Nvim，或者 Emacs 等等。

## TX 中的准备工作

## 创建工作空间

在本地开发扩展时需要在 TX 中准备一个开发用的工作空间，你可以利用这个工作空间为待开发的扩展准备测试数据，也可以用来测试各种用户交互行为通扩展之间的反馈。

![创建工作空间](images/create-workspace.gif "创建工作空间")

## 创建扩展

打开新建扩展的对话窗口并输入一个项目名称。这个名称并不是显示给扩展用户的名字，而是将扩展作为一个软件包所用的项目名称，它的命名规则和 Npm 软件包的命名规则相同。

![创建扩展](images/create-extension.gif "创建扩展")

## 安装扩展 CLI 程序

TX 为开发者准备了一个 CLI 命令行程序用于方便的创建扩展项目并在本地进行开发，首先全局安装 CLI 程序：

```shell
npm install --global @choiceform/extension-cli
```

安装成功之后该程序会提供一个 `tec` 命令，现在可尝试输入 `tec --help` 来获得一些帮助信息。

![安装 CLI](images/install-cli.png "安装 CLI")

## 创建扩展项目

`tec init` 命令用于创建一个扩展项目，它会通过指定的模版来快速创建一个代码目录，例如：

```shell
tec init hello-world --template "react-ts"
```

上述命令会在本地当前路径之下创建一个名为 `hellp-world` 的文件夹，其中所包含的文件来自于 Choiceform 提供的 React + TypeScript 官方模版。目前我们提供了四种预设模版：

- `vanilla-js` - 使用 JavaScript 的无框架模版
- `vanilla-ts` - 使用 TypeScript 的无框架模版
- `react-js` - 使用 JavaScript + React 框架的模版
- `react-ts` - 使用 TypeScript + React 框架的模版

## 运行扩展

扩展项目创建成功之后，要运行它需要启动本地开发服务，在命令行执行命令：

```shell
cd hello-world # hello-world 即为 tec init 命令创建的文件夹名称
tec run
```

服务的默认地址是 `https://localhost:1337`，把它复制下来。回到 TX 界面接着点击「本地开发扩展」并在弹出的对话窗口中粘贴或输入服务的地址，确定之后即可看见扩展运行本地了。

![运行扩展](images/cli-run.png "运行扩展")

> 提示：第一次运行该命令时会检测当前环境是否可以访问 `mkcert` 命令，如果检测不到则会自动从 GitHub 下载一份最新的 `mkcert` 命令，因此请确保你所处的网络环境可以正常访问 GitHub。
>  
> `mkcert` 是用来在本地开发时提供临时的 HTTPs 证书的工具，当开发涉及到整合第三方服务的扩展时，目标服务往往会要求开发者在安全的网络环境下进行对接，因此我们内置了 `mkcert` 来简化与之相关的配置过程。
>
> 假如你确定在本地开发时用不到 HTTPs，则可以在执行 `tec run` 之前打开 `vite.config.js/ts` 文件，并注释掉 `plugins` 中的 `mkcert()` 插件即可。