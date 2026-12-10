# 快速接入

## 环境要求

| 项目 | 要求 |
|---|---|
| Android | API 24+，Java 8 |
| 依赖 | `androidx.annotation:1.3.0`、`tensorflow-lite:2.16.1` |
| NPU | RK3566 / RK3568 的 64 位进程自动用 NPU（AAR 自带 RKNN Runtime），其他设备和 32 位进程自动用 TFLite CPU，宿主无需改代码 |

## 1. 放入 AAR

```groovy
dependencies {
    implementation files('libs/mego-goods-core-<版本>.aar')   // 试用包内提供
    implementation 'androidx.annotation:annotation:1.3.0'
    implementation 'org.tensorflow:tensorflow-lite:2.16.1'
}
```

若宿主同时集成了其他自带 `librknnrt.so` 的 SDK，需要配置 `pickFirst`，试用包文档有说明。

## 2. 调用顺序（后台线程串行）

```java
GoodsRecognitionManager sdk = GoodsRecognitionManager.getInstance(context);
if (!sdk.isActivated()) {
    ActivationResult activation = sdk.activate("<激活码>");
    if (!activation.success) return;
}
try {
    sdk.initEngines(EnginePreference.AUTO, EnginePreference.AUTO);
    // 只有 initEngines 正常返回后，才允许标定、识别和反馈
    RecognizedResult result = sdk.recognize(jpegBytes, weightGram, 5);
} catch (IllegalStateException error) {
    // 初始化失败：提示重试，不要继续调用 recognize()
}
```

## 3. 必须遵守的几条

1. **先标定，再识别和学习**：四点标定秤面，宿主在标定完成前不要开放识别和学习入口。
2. **一次一件商品**：当前版本不做主体检测和数量检测。
3. **首次使用要先学习**：包里没有预置商品库，通过一次识别会话 + `feedback()` 注册商品。
4. **候选反馈**：店员点选候选、补充样本、注册新品，都走反馈接口。

## 4. 排查时请带上

SDK 二进制版本号和对外资料版本号（两个都要）、设备型号、是否已标定。

完整 API 与集成资料随试用包提供，申请方式见 [README](../README.md#申请试用)。
