# Zekeeparm 六轴机械臂实训指导书定稿

完整十项目的定稿文档、随书配套资料和教学工程源码。三份文件保持独立，夹爪电机上限为 1.30 rad，对应总开口 62 mm，单指行程 31 mm。

| 文件 | 内容与部署 |
| --- | --- |
| [定稿文档](./Zekeeparm-定稿修订版.docx) | 十项目 Word 实训指导书 |
| [实训配套包](./实训配套包-定稿修订版.zip) | 解压为 `~/zk_lab`，包含练习源码、样本及部署说明 |
| [Zekeeparm v1.0 源码包](./Zekeeparm-定稿源码包.zip) | 解压到 `~/Desktop`，在 `~/Desktop/Zekeeparm` 中按工程 README 执行 `bash setup.sh all`，安装 `zekeeparm` 和 `openpi` 两套环境 |

源码包更新于 2026-12-30。使用 Ubuntu 22.04，先安装 Conda。解压后可用 `sha256sum --quiet -c MANIFEST.sha256` 核对源码。

v1.0 已通过 166 项离线测试和 7 个 ROS 包的构建。ACT 在 RTX 5060 上通过单步训练和推理测试。系统依赖已模拟安装，USB 权限和真机联调须在现场验证。
