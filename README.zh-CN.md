# Type-Omega Maven

[English](README.md) · [Português](README.pt-BR.md) · **中文**

本组织模组的 Maven 仓库，通过 GitHub Pages 托管于 **https://type-omega.github.io/maven/**。下载无需登录。

```groovy
repositories {
    maven { url = 'https://type-omega.github.io/maven/' }
}

dependencies {
    modCompileOnly("com.raishxn.gtna:gtna:0.6.0")
}
```

| 工件 | 仓库 |
| --- | --- |
| `com.raishxn.gtna:gtna` | [GregTech-Nexus-Addon](https://github.com/Type-Omega/GregTech-Nexus-Addon) |
| `com.typeomega:typeomega-lib` | [TypeOmega-Lib](https://github.com/Type-Omega/TypeOmega-Lib) |
| `com.gtinfinityascension:gtialib`（0.5.0 及更早版本，更名前） | [TypeOmega-Lib](https://github.com/Type-Omega/TypeOmega-Lib) |

这些 jar 文件与每次 GitHub Release 中附带的文件完全一致（经过重混淆，与玩家获取的相同）。每 6 小时（或通过 Actions 标签页手动触发），`Sync releases` 工作流会发布 `artifacts.json` 中所列模组的任何新版本。如需添加模组，请在其中新增一行。已发布的版本不会被覆盖。每个工件仅保留最新的 5 个版本（GitHub Pages 站点的容量上限约为 1 GB）。
