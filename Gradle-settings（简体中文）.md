# 配置你的Gradle以使用本模组

### 语言：| [English](https://github.com/GRAINALCOHOL/depression-tiantian/wiki/Gradle-settings-(English)) | > 简体中文 < |

想要使用Depression-Tiantian进行开发，你需要在`build.gradle`中进行以下配置。

在`repositories`块中：

``` groovy
// modrinth maven
maven {
    name = "Modrinth"
    url = "https://api.modrinth.com/maven"
}
// architectury maven
maven { url "https://maven.architectury.dev/" }
```

在`dependencies`块中：

``` groovy

// Architectury API
modImplementation "dev.architectury:architectury-fabric:${project.architectury_api_version}"

// Depression 及其所需依赖
modImplementation "maven.modrinth:depression:${project.depression_version}"
modImplementation "com.electronwill.night-config:core:3.6.0"
modImplementation "com.electronwill.night-config:toml:3.6.0"

// Depression-Tiantian
// --WIP--

```

注意：本模组要求Depression版本需大于等于0.2.2+1.20.1
在`gradle.properties`中填入对于依赖版本，例如：

``` groovy

architectury_api_version=9.2.14
depression_version=0.2.2+1.20.1

```

配置好后刷新运行`rebuild`命令即可。