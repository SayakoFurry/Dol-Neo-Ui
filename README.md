# Neo-Ui 1

ModLoader Neo 的独立界面包与基础管理器。仓库只包含一个可侧加载的 `.mod.zip` 和 Neo-Ui 1 的构建源码

## Neo-Ui 1 包含什么

- 四页侧栏：Mod 管理、日志管理、Loader 设置、关于 UI
- Mod 搜索、拖动排序、启停、删除与详情
- 日志筛选与导出
- 言灵控制台
- 外观设置：Neo / 经典界面切换、缩放、边框、圆角、光效
- 关于 UI：设备 CPU、GPU、内存、分辨率与 Neo-Ui 版本信息；顶部使用 Mod 管理页同款渐变横幅，仅显示“NeoUi 1”
- 反馈与交流入口

## 安装

1. 游戏需要已经带有 ModLoader（Neo 加载器或原版 ModLoader 均可，内部版本需满足 `2.100.0` 以上）。
2. 加入 `ModLoaderNeoUI.mod.zip`。
3. 重新载入页面。

## 构建

需要 Node.js 18+，在仓库根目录执行：

```powershell
node theme/build-theme.cjs
```

产物：

- `theme/dist/ModLoaderNeoUI.js`
- `dist/ModLoaderNeoUI.mod.zip`

把 `dist/ModLoaderNeoUI.mod.zip` 复制到 `packs/ModLoaderNeoUI.mod.zip` 即可发布。`theme/dist` 与 `dist` 是生成目录，已在 `.gitignore` 中忽略。发布 zip 只需 `boot.json` 与 `dist/ModLoaderNeoUI.js` 两个文件。

## 源码结构

```text
theme/
├─ boot.json          Neo-Ui 1 的 mod 元数据，依赖 ModLoaderGui ^1.9.0
├─ build-theme.cjs    构建脚本，把 CSS 注入 inject.js 并打包 zip
├─ gui-neo.css        Neo 浅色界面样式
├─ gui-classic.css    原版灰色界面样式（界面模式切换用）
└─ inject.js          管理器前端逻辑（已移除灯台、热重载、缓存清除、性能埋点与检查更新）
packs/
├─ ModLoaderGui.mod.zip    原版基础管理器
├─ ModLoaderNeoUI.mod.zip  Neo-Ui 1 界面包
└─ README.md               包说明与校验值
```