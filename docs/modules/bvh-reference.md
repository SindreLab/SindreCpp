# BVH 碰撞检测研究快照

[原工程](../../3rdparty/BVH-based-Collision-Detection-Scheme/README.md) 来自 [littlemine](https://github.com/littlemine/BVH-based-Collision-Detection-Scheme)，基线为 79d8318，含本地 VS 工程、场景、日志、CUDA 辅助函数、基准配置修改及样例和结果。保留原文件字节与目录层级。未接入 SindreCpp 构建或安装。

使用前请阅读[许可](../../3rdparty/BVH-based-Collision-Detection-Scheme/LICENSE.md)。仅供教育、研究及非营利用途，商业集成需联系浙江大学获取许可。请勿随产品打包。

重现实验需自行准备匹配的 Assimp、CUDA 和 VS 工具链，并更新 CDBenchmarkSettings.cpp 中的本机路径。未收录预编译库、可执行文件、调试符号和个人 IDE 配置。附带的单帧模型和历史输出不足以重跑完整基准。
