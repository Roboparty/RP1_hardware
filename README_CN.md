# RP1 硬件

[English](README.md) | 简体中文

RoboParty RP1 人形机器人的硬件设计与制造资料，包括机械结构、PCB 生产文件、线束图纸和物料清单。

![RP1 正面、侧面与背面视图](assets/images/robot-overview.png)

## 项目资料

[硬件系统架构（PDF）](00_Docs/RP1_Hardware_Architecture.pdf)

| 资料 | 内容 |
| --- | --- |
| [机械结构](01_Mechanic/README.md) | SolidWorks 源文件、Parasolid 整机模型及制造文件 |
| [PCB](02_PCB/README.md) | 板级 BOM、Gerber、贴装坐标、3D 模型与加工要求 |
| [线束](03_Harness/README.md) | 线束 BOM、加工图纸与制作规范 |
| [整机 BOM](04_BOM/README.md) | 各配置的物料料号与数量 |

### BOM 配置

| 配置 | BOM |
| --- | --- |
| 5DOF + 运控头 | [RP1.3.4 （五自由度+运控头）BOM表.xlsx](<04_BOM/RP1.3.4 （五自由度+运控头）BOM表.xlsx>) |
| 7DOF + 运控头 | [RP1.3.4 （七自由度+运控头）BOM表.xlsx](<04_BOM/RP1.3.4 （七自由度+运控头）BOM表.xlsx>) |

## CAD 下载

| 整机自由度 | SolidWorks 源文件 | Parasolid 整机模型 |
| --- | --- | --- |
| **24 DOF** | [rp1.3_24dof.zip](https://github.com/Roboparty/RP1_hardware/releases/download/v0.1.1/rp1.3_24dof.zip) | [rp1.3_24dof.x_t](https://github.com/Roboparty/RP1_hardware/releases/download/v0.1.1/rp1.3_24dof.x_t) |
| **28 DOF** | [RP1_SolidWorks_Source.zip](https://github.com/Roboparty/RP1_hardware/releases/download/v0.1.1/RP1_SolidWorks_Source.zip) | [RP1_Parasolid_Model.zip](https://github.com/Roboparty/RP1_hardware/releases/download/v0.1.1/RP1_Parasolid_Model.zip) |

**Parasolid**：24 DOF 可直接打开 `.x_t` 文件；28 DOF 需先解压 ZIP，再打开其中的 `.x_t` 文件。

**SolidWorks**：完整解压源文件包，保留目录结构，打开对应的整机装配体：

- **24 DOF**：`RP1.3 24Dof/RP1.3.4 24Dof整机.SLDASM`
- **28 DOF**：`RP1_SolidWorks_Source/RP1.3.4整机.SLDASM`

## 图纸预览

### BACKHUB PCB 板图

[![BACKHUB V2.1 器件位号布局图](assets/images/pcb-layout.png)](02_PCB/12_RBE_PWR_BACKHUB/06_PCB_PDF_BACKHUB_V2.1.pdf)

[查看板图 PDF](02_PCB/12_RBE_PWR_BACKHUB/06_PCB_PDF_BACKHUB_V2.1.pdf)

### BODY01 线束图纸

[![BODY01 线束加工图纸](assets/images/harness-drawing.png)](03_Harness/Drawings/RP1-BODY01-0线材.pdf)

[查看线束图纸 PDF](03_Harness/Drawings/RP1-BODY01-0线材.pdf)

## 参与贡献

发现文件错误或有设计改进建议，欢迎提交 [Issue](https://github.com/Roboparty/rp1_hardware/issues)，注明料号或板卡修订，以及对应的文件路径。

## 开源协议

RoboParty 自有硬件设计采用 [CERN-OHL-W-2.0](LICENSE)，说明文档采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。第三方文件保留原有许可条款，具体适用范围见 [LICENSES.md](LICENSES.md)。
