# 分支说明

* **main**
    基于QtCreator-4.14.0的精简版，仅保留插件系统最小的代码，只留下coreplugin和helloworld插件

* **pluginframework**
    将QtCreator-4.14.0中的插件系统剥离出来，从零重新搭建一个插件系统，从QtCreator-4.14.0中摘取出最小代码构建成一个插件框架系统，删除了coreplugin插件。精简后的pluginframework插件框架可用于实际的项目开发中，主应用程序需要根据项目自定义一个基础的核心插件，类似coreplugin插件。目前仅在 win10 + vs2019 + Qt5.14.2 + QtCreator4.11.1下编译通过，能正常运行。
