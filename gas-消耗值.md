## `GAS` 消耗值

执行普通交易或者合约交易消耗的`gas`数量。

| `gas`名称                   | `gas`   | 使用场景                                                     |
| ------------------------- | ----- | ------------------------------------------------------------ |
| `ActionGas`                 | 21000 | 交易基础`gas`（创建类交易除外）及多重签名场景下每增加一个签名所耗`gas` |
| `ActionGasContractCreation` | 53000 | 交易基础`gas`（创建合约，创建资产，创建账户）                  |
|                           |       |                                                              |
| `TxDataNonZeroGas`          | 68    | 交易`payload`及`remark`每个非零字节所耗`gas`                       |
| `TxDataZeroGas`            | 4     | 交易`payload`及`remark`每个为零的字节所耗`gas`                     |
|                           |       |                                                              |
| `SstoreSetGas`              | 20000 | 使用`sstore`添加内存时消耗的`gas`                                |
| `SstoreResetGas`            | 5000  | 使用`sstore`修改内存时消耗的`gas``                                |
| `Sha3Gas`                 | 30    | `sha3` 消耗的`gas`                                               |
| `JumpdestGas`               | 1     | `jumpdest` 所耗`gas`                                             |
| `LogGas`                    | 375   | `log` 操作所耗`gas`                                              |
| `gt.ExtcodeSize`            | 700   | 执行`extcodesize` 所耗`gas`                                      |
| `gt.ExtcodeCopy`            | 700   | 执行`extcodecopy` 所耗`gas`                                      |
| `gt.Sload`                  | 200   | 执行`sload` 所耗`gas`                                            |
|                           |       |                                                              |
| `gt.Balance`                | 400   | 执行`balance`和`balanceex` 所耗`gas`                               |
| `gt.SetOwner`               | 200   | 执行`setowner` 所耗`gas`                                         |
| `gt.GetSnapshotTime`        | 200   | 执行`GetSnapshotTime` 所耗的`gas`                                |
| `gt.GetAssetAmount`         | 200   | 执行`GetAssetAmount`  所耗的`gas`                                |
| `gt.SnapBalance`            | 200   | 执行`SnapBalance` 所耗的`gas`                                    |
| `gt.IssueAsset`             | 200   | 执行`IssueAsset` 所耗的`gas`                                     |
| `gt.DestroyAsset`           | 200   | 执行`DestroyAsset` 所耗的`gas`                                   |
| `gt.AddAsset`               | 200   | 执行`AddAsset` 所耗的`gas`                                       |
| `gt.GetAccountID`           | 200   | 执行`GetAccountID` 所耗的`gas`                                   |
| `gt.WithdrawFee`            | 700   | 执行`WithdrawFee` 所耗的`gas`                                    |
| `gt.GetAccountTime`         | 200   | 执行`GetAccountTime` 所耗的`gas`                                 |
| `gt.GetDelegate`            | 200   | 执行`GetDelegate` 所耗的`gas`                                    |
| `gt.DeductGas`              | 200   | 执行`DeductGas` 所耗的`gas`                                      |
| `gt.CryptoCalc`             | 20000 | 执行`CryptoCalc` 所耗的`gas`                                     |
|                           |       |                                                              |
| `CallValueTransferGas`      | 9000  | 内部交易转账金额不为0时，额外需扣的`gas`                       |
| `gt.Calls`                  | 700   | 执行内部交易基础`gas`                                          |
|                           |       |                                                              |
| `LogDataGas`                | 8     | 合约中写`log`时`data`每个字节消耗的`gas`                           |
| `LogTopicGas`               | 375   | `log` 操作时每个`topic`所耗`gas`                                   |
| `Sha3WordGas`               | 6     | 计算`sha3` 时，传参的每个字节所耗的`gas`                         |
| `CreateDataGas`             | 200   | 创建合约成功后，存储合约代码每个字节所耗的`gas`                |
| `CopyGas`                   | 3     | 执行`returndatacopy`，`codecopy`，`extcodecopy`，`calldatacopy`时data每个字节所耗`gas` |

