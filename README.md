# GM7

独立实现的 GmSSL 兼容子集。公开头文件与本地 `Release/GmSSL` 基线同步，但**头文件存在不代表对应符号已实现**。本 README 将真正写入源码并完成验证的部分，与进行中或尚未实现的部分严格分开。

## WRITTEN：已实际编写并验证

### 密码算法与模式

- **SM3**：压缩函数、流式摘要；源码 `src/sm3.c`。
- **SM4**：密钥编排、单块/多块、CBC/PKCS#7、CTR/CTR32 与流式接口；源码 `src/sm4.c`、`src/sm4_modes.c`。
- **ZUC/ZUC-256**：密钥流、字节流加解密、EEA/EIA、32/64/128 位 MAC 与流式接口；源码 `src/zuc.c`。
- **SM4-GCM/CCM**：独立 GF(2^128)、GHASH 与认证加密；源码 `src/gf128.c`、`src/ghash.c`、`src/sm4_aead.c`。覆盖 RFC/GB 向量、参数组合、任意分块、空输入和标签篡改。一次性解密在认证成功前不发布明文。

### SM2

- 独立 256 位 Montgomery 算术、Jacobian 点运算、非压缩点解析、压缩点编码、密钥生成、Z 值、签名验签、ECDH、1–255 字节 C1C3C2/C1C2C3 加解密和严格 DER。
- **压缩点解码尚未实现**：`gm7_point_from_octets()` 接受压缩点前缀和长度，但当前压缩分支返回失败。不要依赖压缩点输入；见 [Issue #1](https://github.com/PleaseLoveFoxGirl/GM7/issues/1)。
- 私钥标量路径采用固定 256 位外层轮次；这**不等于常数时间实现**。当前模乘存在依赖数据的进位循环，点加法存在数据相关分支，可能泄露时序/微架构信息。私钥操作的侧信道风险仍待修复与独立评估；见 [Issue #2](https://github.com/PleaseLoveFoxGirl/GM7/issues/2)。
- 解密在 SM3 标签匹配前不发布明文。
- 主要源码：`src/sm2_core.c`、`src/sm2_z256.c`、`src/sm2.c`、`src/sm2_extra.c`。
- 当前测试：`tests/sm2test.c`。部分预计算、固定长度、密钥交换及完整 PEM/PKCS#8 路径仍未达到同等级覆盖。

### SM9 基础层

- 已写：基域、标量域、Fp2 加减乘除/平方/求逆/Frobenius、40 字节哈希约减、Hash1 与流式辅助。
- Fp2 采用 \(u^2=-2\)，序列化顺序为虚部在前、实部在后。
- 源码 `src/sm9_base.c`；测试位于 `tests/sm9tlstest.c`。
- **这只是已验证数学底层，不是完整 SM9。**

### 证书核心

- 已写：严格外层 DER TLV、SM2-with-SM3 签名封装/解析/验签、SM2 公钥摘要与比较、有效期检查和 DER 证书序列遍历。
- 拒绝截断、非最短长度、错误算法、非零 BIT STRING 未使用位和尾随内部字段。
- 源码 `src/x509_core.c`；测试 `tests/certtest.c`。
- **不含完整 X.509 证书链、名称约束或全部 SubjectPublicKeyInfo 类型。**

### TLS 编解码与基础记录

- 已写：整数/向量两阶段编解码、协议与密码套件名称、套件选择、记录类型/长度、握手封装、告警、应用数据、序号和随机数辅助。
- 明文、密文、完整记录和握手长度均在写入前检查；序号溢出返回失败而不回绕。
- 源码 `src/tls_codec.c`；测试 `tests/sm9tlstest.c`。
- **不含 socket 连接、密钥交换、记录保护和完整 TLS 握手状态机。**

## DOING / NOT DONE：进行中与未实现

以下项目不得视为已完成或可用于完整协议互操作：

1. **SM9**：Fp4/Fp12、BN 曲线与扭曲点、完整配对、主密钥提取、签名、密钥交换和加解密。
2. **SM2 补全**：压缩点解码、完整密钥交换、PEM/PKCS#8、全部预计算与固定长度路径的专项测试；私钥标量路径的常数时间改造和侧信道评估。
3. **X.509**：完整 TBS/SPKI 解析、扩展语义、BasicConstraints、NameConstraints、信任锚、CRL/OCSP 和链验证策略。
4. **TLS**：密钥交换、记录加密/解密、Finished 验证、密钥更新、重连与完整连接状态机。
5. **全库兼容**：大量已同步公开头中的声明尚无实现；第二阶段新增接口也尚未全部执行参考 DLL 差分。

## ABI 与安全边界

- 固定公开 `SM4_GCM_CTX` 的流式 ABI 只缓冲标签，无法撤回已经输出的历史明文；一次性接口才提供认证失败时的输出原子性。
- 高级数学研究仅用于组织兼容合同、状态机、代数不变量和验证，不改变国密标准输出，也不构成新的密码强度证明。
- 固定迭代次数不构成常数时间证明；私钥算法仍需审查数据相关分支、内存访问和编译器生成代码。
- 本仓库是明确标注边界的兼容子集，不应宣称已替代完整 GmSSL，也不应在修复上述侧信道问题前用于高敏感私钥场景。

## 已执行验证

五个测试目标：`gm7_coretest`、`gm7_aeadtest`、`gm7_sm2test`、`gm7_sm9tlstest`、`gm7_certtest`。

- Windows MSVC：完整重建，五组测试全部通过。
- Linux GCC 12.2.0：`-Wall -Wextra -Werror`、ASan、UBSan，五组测试全部通过。
- 验证环境：Windows 本机与 Debian x86-64；参考目录全程只读。
- 本次审查为静态源码审查；上述历史测试结果不是本次重新执行的结果。

## 构建

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

Windows 需在 Visual Studio 开发者命令环境中运行。
