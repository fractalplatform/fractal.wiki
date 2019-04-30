| gas名称                   | gas   | 使用场景                                                     |
| ------------------------- | ----- | ------------------------------------------------------------ |
| ActionGas                 | 21000 | 交易基础gas（创建类交易除外）及多重签名场景下每增加一个签名所耗gas |
| ActionGasContractCreation | 53000 | 交易基础gas（创建合约，创建资产，创建账户）                  |
|                           |       |                                                              |
| TxDataNonZeroGas          | 68    | 交易payload及remark每个非零字节所耗gas                       |
| TxDataZeroGas             | 4     | 交易payload及remark每个为零的字节所耗gas                     |
|                           |       |                                                              |
| SstoreSetGas              | 20000 | 使用sstore添加内存时消耗的gas                                |
| SstoreResetGas            | 5000  | 使用sstore修改内存时消耗的gas                                |
| Sha3Gas                   | 30    | sha3 消耗的gas                                               |
| JumpdestGas               | 1     | jumpdest 所耗gas                                             |
| LogGas                    | 375   | log 操作所耗gas                                              |
| gt.ExtcodeSize            | 700   | 执行extcodesize 所耗gas                                      |
| gt.ExtcodeCopy            | 700   | 执行extcodecopy 所耗gas                                      |
| gt.Sload                  | 200   | 执行sload 所耗gas                                            |
|                           |       |                                                              |
| gt.Balance                | 400   | 执行balance和balanceex 所耗gas                               |
| gt.SetOwner               | 200   | 执行setowner 所耗gas                                         |
| gt.GetSnapshotTime        | 200   | 执行GetSnapshotTime 所耗的gas                                |
| gt.GetAssetAmount         | 200   | 执行GetAssetAmount  所耗的gas                                |
| gt.SnapBalance            | 200   | 执行SnapBalance 所耗的gas                                    |
| gt.IssueAsset             | 200   | 执行IssueAsset 所耗的gas                                     |
| gt.DestroyAsset           | 200   | 执行DestroyAsset 所耗的gas                                   |
| gt.AddAsset               | 200   | 执行AddAsset 所耗的gas                                       |
| gt.GetAccountID           | 200   | 执行GetAccountID 所耗的gas                                   |
| gt.WithdrawFee            | 700   | 执行WithdrawFee 所耗的gas                                    |
| gt.GetAccountTime         | 200   | 执行GetAccountTime 所耗的gas                                 |
| gt.GetDelegate            | 200   | 执行GetDelegate 所耗的gas                                    |
| gt.DeductGas              | 200   | 执行DeductGas 所耗的gas                                      |
| gt.CryptoCalc             | 20000 | 执行CryptoCalc 所耗的gas                                     |
|                           |       |                                                              |
| CallValueTransferGas      | 9000  | 内部交易转账金额不为0时，额外需扣的gas                       |
| gt.Calls                  | 700   | 执行内部交易基础gas                                          |
|                           |       |                                                              |
| LogDataGas                | 8     | 合约中写log时data每个字节消耗的gas                           |
| LogTopicGas               | 375   | log 操作时每个topic所耗gas                                   |
| Sha3WordGas               | 6     | 计算sha3 时，传参的每个字节所耗的gas                         |
| CreateDataGas             | 200   | 创建合约成功后，存储合约代码每个字节所耗的gas                |
| CopyGas                   | 3     | 执行returndatacopy，codecopy，extcodecopy，calldatacopy时data每个字节所耗gas |

