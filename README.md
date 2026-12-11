# SOYA 商品识别 SDK · 商品秤 / 分拣秤 / 留样秤 · Android 端侧识别与现场学习

> 秤上放一件商品，设备本地给出 Top-K 候选。新品上架在设备上采样就能认，不用等后台重新训练和新版模型下发。
> 面向商品秤、分拣秤、留样秤、自助收银等 Android 设备厂商与方案商。

[申请试用](#申请试用) ｜ [接入步骤](docs/quickstart.md) ｜ [能力边界与数据说明](docs/boundaries.md)

---

## 它解决什么问题

散装果蔬、烘焙、熟食这类没有条码的商品，传统视觉方案的流程是：采样 → 送回后台 → 重新训练 → 下发新模型。一个新品上架往往要等几天。

SOYA 商品识别 SDK 把识别、学习、标定三件事放回设备：

- **本地识别**：取图和推理在设备上完成，断网时识别不中断，对不能停的称重、收银环节是上线前提。
- **现场学习**：新品在设备上采样入库；识别错了，店员点选候选即可纠正并沉淀。
- **秤面四点标定**：标定参数自动持久化，只识别秤面区域，减少背景干扰。
- **学习库同步（可选）**：设备按授权关联同一组织后，一台录入的商品，其他设备可复用，连锁门店不必每台重复采集。

## 规格

| 项目 | 内容 |
|---|---|
| 平台 | Android API 24+；RK3566 / RK3568 的 64 位进程自动用 NPU 推理，其他设备自动用 TFLite CPU |
| 交付 | 原生 AAR，另有原生 Java Demo（含预编译 APK）和 Flutter 适配层 |
| 输入 | JPEG/PNG 图像 + 重量，输出 Top-K 商品候选与拒识状态 |
| 授权 | 一机一码，支持在线激活，1.2.0 起支持离线激活 |
| 升级 | NPU 与 CPU 输出同一套商品特征，旧版本升级不用重新学习，新旧设备可混用 |

## 能力边界（先看这个）

- 发布包**不预置商品特征库**，首次使用要通过一次识别会话和反馈注册商品。
- 当前版本**不提供商品主体检测和数量检测**：宿主必须保证标定秤面内一次只放一件待识别商品。
- **未标定时 SDK 使用整帧画面，背景变化会导致已学商品大面积拒识**，宿主必须在标定完成后才开放识别和学习。
- 联网行为（激活、学习库同步、反馈质量改进）各不相同，接入前请先读 [数据说明](docs/boundaries.md)。

我们公开写这些，是因为商品识别能不能用，取决于现场条件和摆放方式，不取决于一个准确率数字。官网和这里**不公布**准确率；请在你的设备、你的商品上用试用包评估。

## 快速接入

```java
GoodsRecognitionManager sdk = GoodsRecognitionManager.getInstance(context);
if (!sdk.isActivated()) {
    ActivationResult a = sdk.activate("<激活码>");       // 试用码向我们申请
    if (!a.success) return;
}
sdk.initEngines(EnginePreference.AUTO, EnginePreference.AUTO);
RecognizedResult result = sdk.recognize(jpegBytes, weightGram, 5);   // Top-5
```

完整步骤见 [docs/quickstart.md](docs/quickstart.md)。

## 申请试用

把下面信息发给我们，回复试用激活码、AAR 和 Demo APK：

- 公司名称、设备类型（商品秤 / 分拣秤 / 留样秤 / 收银）、预计数量
- 主板和系统版本、要识别的商品类型

| 方式 | 联系 |
|---|---|
| 电话 / 微信 | 13318843949 |
| 邮箱 | sanxian.li@qq.com |
| 官网 | [www.soya-ai.com/product-recognition](https://www.soya-ai.com/product-recognition/?utm_source=github&utm_medium=readme&utm_campaign=goods) |
| GitHub | 提 [试用申请 Issue](../../issues/new?template=trial.yml)（不要在公开 Issue 里留手机号） |

## 关于我们

算芽 SOYA AI，专注视觉识别与边缘 AI 的算法公司，位于广州。产品线覆盖人脸识别、菜品识别、商品识别、明厨亮灶 AI 盒子、晨检手部检测、餐余浪费检测，算法自研，已在食堂、零售、食品安全监管等场景的 1000+ 客户现场落地运行。

本仓库只放文档和示例，SDK 本体与模型不开源，按设备授权。
