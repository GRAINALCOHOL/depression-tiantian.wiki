# 配置你的Gradle以使用本模组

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

// Depression 及其所需依赖
modImplementation "maven.modrinth:depression:${project.depression_version}"
modImplementation "com.electronwill.night-config:core:3.6.0"
modImplementation "com.electronwill.night-config:toml:3.6.0"

// Depression-Tiantian
// --WIP--

```

配置好后刷新运行`rebuild`命令即可。