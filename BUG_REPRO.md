# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

排程员复制发布活动的设备列表做临时排序，修改副本第一项后，数据库层下一次返回的活动也出现 device-x，原活动历史不再可信。请修复活动快照的 slice 隔离。既有设备列表测试文件维持原样，不能略过副本变更或削弱存储值与输入值均不变的断言。

## 含 Bug 版本

- 仓库：vance1028/firmwareguard-17
- 仓库地址：https://github.com/vance1028/firmwareguard-17.git
- parent SHA：2d0357c0b96d3f5797d03d6c9878b0e53e3548c2

## 复现步骤

```bash
git clone -- https://github.com/vance1028/firmwareguard-17.git bug-repro
cd bug-repro
git checkout --detach 2d0357c0b96d3f5797d03d6c9878b0e53e3548c2
go test ./internal/service -run ^TestCampaignSnapshotDoesNotShareDevices$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestCampaignSnapshotDoesNotShareDevices$ -count=1
--- FAIL: TestCampaignSnapshotDoesNotShareDevices (0.00s)
    firmware_control_contract_test.go:239: devices leaked: stored=[device-x device-2] input=[device-x device-2]
FAIL
FAIL	firmware-rollout-control/internal/service	0.002s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestCampaignSnapshotDoesNotShareDevices$ -count=1
--- FAIL: TestCampaignSnapshotDoesNotShareDevices (0.01s)
    firmware_control_contract_test.go:239: devices leaked: stored=[device-x device-2] input=[device-x device-2]
FAIL
FAIL	firmware-rollout-control/internal/service	0.182s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

本题以“题面记录的触发条件必须得到其明确要求的业务结果，原异常不再出现：排程员复制发布活动的设备列表做临时排序，修改副本第一项后，数据库层下一次返回的活动也出现 device-x，原活动历史不再可信。请修复活动快照的 slice 隔离。既有设备列表测试文件维持原样，不能略过副本变更或削弱存储值与输入值均不变的断言”作为修复完成标志。TestCampaignSnapshotDoesNotShareDevices 在含 Bug 基线上给出 red，修复后的独立会话用原命令得到 green；通过应来自生产行为恢复，而不是改写测试、放宽断言或避开目标分支。
