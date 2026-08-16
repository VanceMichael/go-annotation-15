# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

批量核算跑完一件都没出结果，但过程里没有任何报错。

```
$ ./ecoctl docket settle --workers 3 --settle 20ms
{
  "requested": 7,
  "completed": 0,
  "failed": 0,
  "outcomes": 0,
  "complete": false,
  "workers": 3,
  "summary": { "claims": 0, "total_yuan": 0, ... },
  "elapsed_ms": 0
}
$ echo $?
1
```

请求 7 件，产出 0 件，汇总金额全是 0，而且 elapsed_ms 是 0 —— 明明每件案件我设了 20ms 的核算耗时，7 件怎么也不可能 0 毫秒跑完。整个过程没有任何一条失败记录。

`POST /api/docket/settle?workers=3&settle_ms=20` 表现一样，返回 200 但 outcomes 是 0。

对照：单件核算（claim assess）是好的，能算出金额；把 --settle 设成 0 有时能凑出几件结果，但件数还是飘。

按约定，批量核算返回前要等所有工作协程结束，结果条数必须等于传入的案件件数。

请先不要改代码。先帮我定位根因，讲清楚为什么结果是空的、为什么 elapsed_ms 会是 0、以及为什么没有任何失败记录，并给出实际执行过的复现命令和观察到的输出作为证据。结论确认后再讨论修法。

## 含 Bug 版本

- 仓库：VanceMichael/go-annotation-15
- 仓库地址：https://github.com/VanceMichael/go-annotation-15.git
- parent SHA：947d83e8221264044bce8c714fd169f4681a2ea8

## 复现步骤

```bash
git clone -- https://github.com/VanceMichael/go-annotation-15.git bug-repro
cd bug-repro
git checkout --detach 947d83e8221264044bce8c714fd169f4681a2ea8
go test ./internal/docket/ -run "TestRunCoversEveryClaim|TestRunCoversEveryClaimWithSettleDelay|TestRunSummaryTotalsMatchOutcomes|TestRunOutcomesSortedAndUnique|TestRunWithSeedClaims" -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/docket/ -run "TestRunCoversEveryClaim|TestRunCoversEveryClaimWithSettleDelay|TestRunSummaryTotalsMatchOutcomes|TestRunOutcomesSortedAndUnique|TestRunWithSeedClaims" -count=1
--- FAIL: TestRunCoversEveryClaim (0.00s)
    docket_test.go:52: n=1: 产出结果 0 件, 期望 1 件（不得在部分协程未完成时提前返回）
--- FAIL: TestRunCoversEveryClaimWithSettleDelay (0.00s)
    docket_test.go:73: 产出结果 0 件, 期望 8 件
--- FAIL: TestRunSummaryTotalsMatchOutcomes (0.00s)
    docket_test.go:96: 产出结果 0 件, 期望 10 件
--- FAIL: TestRunOutcomesSortedAndUnique (0.00s)
    docket_test.go:112: 产出结果 0 件, 期望 9 件
--- FAIL: TestRunWithSeedClaims (0.00s)
    docket_test.go:140: 产出结果 0 件, 期望 7 件
FAIL
FAIL	ecoclaim/internal/docket	0.034s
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
$ go test ./internal/docket/ -run "TestRunCoversEveryClaim|TestRunCoversEveryClaimWithSettleDelay|TestRunSummaryTotalsMatchOutcomes|TestRunOutcomesSortedAndUnique|TestRunWithSeedClaims" -count=1
--- FAIL: TestRunCoversEveryClaim (0.00s)
    docket_test.go:52: n=1: 产出结果 0 件, 期望 1 件（不得在部分协程未完成时提前返回）
--- FAIL: TestRunCoversEveryClaimWithSettleDelay (0.00s)
    docket_test.go:73: 产出结果 0 件, 期望 8 件
--- FAIL: TestRunSummaryTotalsMatchOutcomes (0.00s)
    docket_test.go:96: 产出结果 0 件, 期望 10 件
--- FAIL: TestRunOutcomesSortedAndUnique (0.00s)
    docket_test.go:112: 产出结果 0 件, 期望 9 件
--- FAIL: TestRunWithSeedClaims (0.00s)
    docket_test.go:140: 产出结果 0 件, 期望 7 件
FAIL
FAIL	ecoclaim/internal/docket	0.002s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

目标仓库零改动（git status 干净，无新增、修改或删除文件）。
准确指出出问题的 Go 文件与具体符号。
说明该符号缺失的等待动作如何导致主协程在工作协程写入结果之前就收集并返回，从而产出空结果、耗时接近 0、且不产生任何失败记录。
给出实际执行过的复现命令与观察到的输出作为证据，而非仅凭阅读代码推断。
