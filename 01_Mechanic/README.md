# RP1 机械设计

[项目首页](../README_CN.md) · [整机 BOM](../04_BOM/README.md)

本目录提供 RP1 的机械设计源文件、Parasolid 整机模型和制造文件。各配置的物料数量见整机 BOM，材料与表面处理要求见 CMF 规格表。

![RP1 正面、侧面与背面视图](../assets/images/robot-overview.png)

## CAD 下载

| 整机自由度 | SolidWorks 源文件 | Parasolid 整机模型 |
| --- | --- | --- |
| **24 DOF** | [rp1.3_24dof.zip](https://github.com/Roboparty/RP1_hardware/releases/download/v0.1.1/rp1.3_24dof.zip) | [rp1.3_24dof.x_t](https://github.com/Roboparty/RP1_hardware/releases/download/v0.1.1/rp1.3_24dof.x_t) |
| **28 DOF** | [RP1_SolidWorks_Source.zip](https://github.com/Roboparty/RP1_hardware/releases/download/v0.1.1/RP1_SolidWorks_Source.zip) | [RP1_Parasolid_Model.zip](https://github.com/Roboparty/RP1_hardware/releases/download/v0.1.1/RP1_Parasolid_Model.zip) |

**Parasolid**：24 DOF 可直接打开 `.x_t` 文件；28 DOF 需先解压 ZIP，再打开其中的 `.x_t` 文件。

**SolidWorks**：完整解压源文件包，保留目录结构，打开对应的整机装配体：

- **24 DOF**：`RP1.3 24Dof/RP1.3.4 24Dof整机.SLDASM`
- **28 DOF**：`RP1_SolidWorks_Source/RP1.3.4整机.SLDASM`

许可范围见[许可说明](../LICENSES.md)，第三方文件保留原有许可条款。

## 制造文件

加工 BOM 按料号汇总单机用量，5DOF、7DOF 分列，均对应运控头配置。

| 工艺 | BOM 与文件 | 材料与表面处理 |
| --- | --- | --- |
| CNC 加工 | [加工 BOM](02_Manufacturing/01_CNC/RP1_CNC_BOM.xlsx)、[通用件](02_Manufacturing/01_CNC/Common/)、[5DOF](02_Manufacturing/01_CNC/5DOF/)、[7DOF](02_Manufacturing/01_CNC/7DOF/) | [CMF 规格表](02_Manufacturing/01_CNC/CMF说明/RP1_CNC_CMF_Specification.xlsx)、[CMF 说明](02_Manufacturing/01_CNC/CMF说明/) |
| 3D 打印 | [加工 BOM](02_Manufacturing/02_3D_Printing/RP1_3D_Print_BOM.xlsx)、[STEP 模型](02_Manufacturing/02_3D_Printing/STEP_3D模型/) | [CMF 规格表](02_Manufacturing/02_3D_Printing/CMF说明/RP1_3D_Print_CMF_Specification.xlsx)、[CMF 说明](02_Manufacturing/02_3D_Printing/CMF说明/) |
| 橡胶件 | [加工 BOM](02_Manufacturing/03_Rubber/RP1_Rubber_BOM.xlsx)、[STEP 模型](02_Manufacturing/03_Rubber/STEP_3D模型/) | [CMF 规格表](02_Manufacturing/03_Rubber/CMF说明/RP1_Rubber_CMF_Specification.xlsx)、[CMF 说明](02_Manufacturing/03_Rubber/CMF说明/) |

可按文件名中的料号和修订后缀查找对应模型。
