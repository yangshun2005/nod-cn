# Nod desktop

Electron 应用将 Nod 打包为 Mac、Windows 和 Linux（Flatpak 预览版）版本。它在私有虚拟机内启动服务器、Web 应用、工作区和浏览器。

- [安装桌面应用](../docs/src/content/docs/get-started/install-desktop.mdx)
- [桌面应用内部机制](../docs/src/content/docs/deploy/desktop-app.mdx)：本地运行的内容、数据位置、更新和限制
- [桌面发布版本](../docs/src/content/docs/contribute/desktop-releases.mdx)：版本如何构建、签名和发布

```sh
pnpm install --frozen-lockfile
pnpm --dir desktop install --frozen-lockfile
pnpm run desktop:prepare
pnpm run build
pnpm run desktop:test
pnpm run desktop:dev       # unpackaged development run
pnpm run desktop:build     # app, DMG and runtime pack in dist/desktop
```

将 `NOD_DESKTOP_USER_DATA` 设置为新目录，以获得全新的开发配置。