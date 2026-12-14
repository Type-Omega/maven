# Type-Omega Maven

[English](README.md) · **Português** · [中文](README.zh-CN.md)

Repositório Maven para os mods da organização, servido pelo GitHub Pages em **https://type-omega.github.io/maven/**. Não é necessário login para baixar.

```groovy
repositories {
    maven { url = 'https://type-omega.github.io/maven/' }
}

dependencies {
    modCompileOnly("com.raishxn.gtna:gtna:0.6.0")
}
```

| Artefato | Repositório |
| --- | --- |
| `com.raishxn.gtna:gtna` | [GregTech-Nexus-Addon](https://github.com/Type-Omega/GregTech-Nexus-Addon) |
| `com.typeomega:typeomega-lib` | [TypeOmega-Lib](https://github.com/Type-Omega/TypeOmega-Lib) |
| `com.gtinfinityascension:gtialib` (0.5.0 e anteriores, antes da renomeação) | [TypeOmega-Lib](https://github.com/Type-Omega/TypeOmega-Lib) |

Os jars são os arquivos exatos anexados a cada release do GitHub (reofuscados, como os jogadores os recebem). A cada 6 horas (ou manualmente, pela aba Actions), o workflow `Sync releases` publica qualquer nova release dos mods listados em `artifacts.json`. Para adicionar um mod, adicione uma linha lá. Uma versão publicada nunca é sobrescrita. Apenas as 5 versões mais recentes de cada artefato são mantidas (sites do GitHub Pages têm limite de cerca de 1 GB).
