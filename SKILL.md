---
name: leidi-nx
description: |
  UG NX 交互技能。查看/导出 Siemens NX 三维模型，生成工程图。
  使用 NX Open Python API 操作 .prt 文件，导出 STEP/IGES/DWG/PDF。
allowed-tools:
  - Bash
  - Read
  - Write
  - Glob
  - Grep
metadata:
  trigger: |
    打开NX, UG模型, prt文件, 三维模型, 导出工程图, 查看零件,
    Siemens NX, 减速器模型, 箱体, 齿轮轴
  author: 蕾蒂 (yanjunyu-cmd)
  repository: https://github.com/yanjunyu-cmd/leidi-nx
  license: MIT
---

# Leidi NX — UG NX 模型交互技能

与 Siemens NX 12 交互：查看模型结构、导出格式、生成视图。

## 已知模型位置

```
E:\NXd\          ← 减速器零件 (_model1-8.prt, 小带轮, 底座)
E:\qq\           ← 完整装配 (箱体, 箱盖, 高速轴, 低速轴, 轴承1/2, 电动机)
E:\UG12\         ← NX 12 安装目录
E:\qq\减速器.zip  ← 装配打包文件
E:\qq\齿轮减速箱装配图.pdf ← 装配工程图
```

## 操作流程

### 1. 查看模型信息（不启动 NX）
```bash
# 文件大小和修改时间
ls -la E:/NXd/*.prt E:/qq/箱体.prt E:/qq/箱盖.prt E:/qq/高速轴.prt E:/qq/低速轴.prt
```

### 2. 导出 STEP（用 NX 命令行）
```bash
# NX 12 批量导出 STEP
# 需要写 .vb 或 .py 脚本通过 NX Open 运行
```

### 3. 生成工程图
通过 multiCAD-mcp (AutoCAD 已安装) 生成 DWG 工程图。
通过 html-ppt-skill 生成技术文档插图。

### 4. 模型截图
用 NX Open Python API 自动截图：
```python
# 在 NX Python 环境中运行
import NXOpen
import NXOpen.UF
theSession = NXOpen.Session.GetSession()
workPart = theSession.Parts.Work
# 设置视图 → 导出 PNG
```

## 快捷命令

| 需求 | 命令 |
|------|------|
| 列出所有零件 | `ls -la E:/NXd/ E:/qq/*.prt` |
| 查看装配图 | 打开 `E:\qq\齿轮减速箱装配图.pdf` |
| 解压装配 | `unzip E:/qq/减速器.zip -d E:/qq/减速器/` |
