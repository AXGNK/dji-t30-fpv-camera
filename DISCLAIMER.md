# 免责声明与使用条款

> 本文件是技术记录的一部分，**不构成法律意见**。使用本仓库内容前请自行咨询当地专业人士。

## 1. 非官方声明

本项目由个人独立完成，**与大疆创新（DJI，深圳市大疆创新科技有限公司及其关联公司）没有任何隶属、合作、授权、赞助或背书关系**。

本项目：

- 未获得大疆的任何官方支持、许可或技术资料
- 不代表大疆的立场或观点
- 不声称发现大疆产品存在设计缺陷或安全问题
- 所有结论仅对作者手中**同一批次、同一料号**的样品有效

## 2. 商标声明

`DJI`、`Agras`、`T30`、`MG-1P` 等名称、标识、产品型号为深圳市大疆创新科技有限公司的商标或注册商标。

本仓库使用这些名称**仅用于客观描述、识别所讨论的硬件**（描述性合理使用 / nominative fair use），不表示任何关联、认可或授权，也不用于任何商业目的。

## 3. 不包含任何专有内容

本仓库**不包含、不分发、不提供**以下内容：

| 项目 | 状态 |
|---|---|
| 大疆固件（`.bin` / `.fw` / 镜像） | ❌ 无 |
| 大疆专有代码、SDK、头文件 | ❌ 无 |
| 大疆驱动、上位机、工具链 | ❌ 无 |
| 厂商原理图、BOM、内部技术文档 | ❌ 无 |
| 任何绕过授权、破解、解锁的方法 | ❌ 无 |
| 加密密钥、签名、证书 | ❌ 无 |

本仓库包含的全部内容为：

- 作者对**自己合法持有**的硬件所做的**外部物理观察**与**标准接口测量**
- 使用**通用公开工具**（Windows 设备管理器、ffmpeg、OpenCV、万用表）得到的测量数据
- 公开可查的 USB 规范、UVC 规范中的通用信息

这些观察的目的是实现**互操作性**与**维修再利用**，即让已脱离整机的硬件继续作为标准 UVC 摄像头工作。

## 4. 不提供规避技术措施的方法

本项目明确**不涉及、不协助、不鼓励**：

- 绕过或破解固件签名、加密、校验
- 解锁、root、越狱、刷写非官方固件
- 绕过飞行限制、地理围栏（Geo-fence）、高度限制、禁飞区策略
- 破解电池、云台、飞控的认证机制
- 干扰、欺骗或规避遥控链路与身份识别（如远程识别 RID）

事实上，作者在排查中确认：该模组**不存在可通过软件访问的固件更新或读取通道**，本项目也未尝试任何此类操作。

## 5. 硬件改装风险自担

按本仓库内容操作可能导致：

- **失去官方保修**（拆机即刻失效）
- **破坏 IP67 防护等级**，且**不可恢复**
- 模组、电脑 USB 口、电源的**永久性损坏**
- 电池、电源短路的**起火风险**
- 若装回整机，可能导致**飞行事故、人身伤害或财产损失**

作者已尽力标注「已验证」与「待验证」的区别，但**不保证任何数据的准确性、完整性或适用性**。

**进行任何供电实验前，必须使用限流电源，并自行确认接线无误。**

## 6. 合规使用

使用者应自行确保其行为符合所在地法律法规，包括但不限于：

- 民用无人驾驶航空器相关管理规定（如中国的《无人驾驶航空器飞行管理暂行条例》）
- 无线电管理、频谱使用规定
- 产品安全、电磁兼容相关要求
- 出口管制与制裁相关规定

**严禁**将本仓库内容用于：

- 规避监管的飞行器改装
- 军事、武器化用途
- 侵犯他人隐私的偷拍、监视
- 任何违法活动

## 7. 无担保

本仓库内容按「**现状**」（AS IS）提供，不附带任何明示或默示的担保，包括但不限于适销性、特定用途适用性、不侵权的担保。

## 8. 责任限制

在适用法律允许的最大范围内，作者**不对**因使用或无法使用本仓库内容而产生的任何直接、间接、偶然、特殊、惩罚性或后果性损害承担责任，包括但不限于设备损坏、数据丢失、利润损失、人身伤害。

## 9. 权利人通知

本项目无意侵犯任何一方的合法权益。若权利人认为本仓库内容存在问题，请通过 GitHub Issue 提出，作者将在核实后**及时修改或删除**相关内容，无需进入法律程序。

## 10. 适用法律

本声明适用中华人民共和国法律。若本声明任何条款被认定为无效或不可执行，其余条款仍保持完全效力。

---

## English Summary

This is an **unofficial**, personal technical record. It is **not affiliated with, authorized by, sponsored by, or endorsed by DJI**.

- No DJI firmware, proprietary code, SDK, drivers, schematics, or BOMs are included or distributed.
- No methods for bypassing signatures, encryption, flight restrictions, geofencing, or authentication are provided — and none were attempted.
- All content derives from external physical observation of hardware legally owned by the author, using generic public tools.
- Trademarks are used descriptively only, to identify the hardware under discussion.
- Use at your own risk. Teardown voids warranty and permanently breaks IP67 sealing. Improper power experiments may destroy hardware or cause fire.
- Provided "AS IS", without warranty of any kind. The author accepts no liability for any damages.
- Rights holders may open an Issue to request modification or removal; the author will comply promptly.

---

<div align="center">

**如果你不同意上述任何条款，请立即停止使用本仓库内容。**

</div>
