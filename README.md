# 刻度

**强化大脑记忆，提醒待办与记录。**

把要记住的事写进待办，到点接收提醒。完成后，到「我的来时路」按日期回看，记起自己做过什么。

## 欢迎改良合作

如果你有更顺手的待办提醒方式，或希望记录更方便回顾，欢迎在 [Issues](https://github.com/matianci666666-design/kedu-open-source/issues) 里分享使用场景。你也可以直接修改这份项目清单，通过 Pull Request 提交补充或更正。

## 使用的开源项目

刻度以两种方式导入课表。学校教务导入使用拾光的协议与适配脚本，截图导入使用本地文字识别。下列版本对应刻度 Android 1.11。

[下载 A4 可打印清单](./kedu-open-source.pdf)

### 从学校教务导入

#### 拾光课程表

刻度参照网页桥接协议和课表导入导出接口，将学校课表转换成课程与教室。

WebBridgeProtocol 和 CourseImportExport 的接口适配。

许可证 Apache-2.0 · 快照 `790f307214fe`

[ShiGuangSchedule/shiguangschedule](https://github.com/ShiGuangSchedule/shiguangschedule/tree/790f307214fe25dfd2ff3348439391ce5b02872f)

#### 拾光学校适配脚本库

刻度随包附带 307 个适配脚本。用户打开学校教务页面后，相应脚本读取课程数据。

适配索引 TIME_20261123190710_118。

许可证 MIT · 快照 `f83288ed1b46`

[ShiGuangSchedule/shiguang_warehouse](https://github.com/ShiGuangSchedule/shiguang_warehouse/tree/f83288ed1b4663304bda666468f966108abf7236)

### 从课表截图识别

#### PaddleOCR

PP-OCRv4 移动端文字识别模型读取截图中的文字行，识别结果供用户核对课程和教室。

模型 ch_PP-OCRv4_rec_infer。

许可证 Apache-2.0

[PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)

#### RapidOCR

提供项目使用的 ONNX 格式模型。刻度按其方法在 JavaScript 中处理文字行并解码识别结果。

模型取自 rapidocr-onnxruntime 1.4.4。

许可证 Apache-2.0

[RapidAI/RapidOCR](https://github.com/RapidAI/RapidOCR)

#### ONNX Runtime Web

通过 WebAssembly 在手机本地运行识别模型，截图文字识别可以离线完成。

运行时 onnxruntime-web 1.17.3。

许可证 MIT

[microsoft/onnxruntime](https://github.com/microsoft/onnxruntime/tree/v1.17.3)

各上游项目保留其原作者署名与许可。刻度的课表布局、节次编辑和待办界面属于本应用的实现。
