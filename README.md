# ANSYS FEA Lab · 有限元实验报告 + PointerCoach 操作数据集

浙江海洋大学《有限元分析》课程实验整理：**ANSYS Mechanical APDL 2025 R1** 实操报告（详细版 / 精简版）、APDL 命令流，以及给「小鼠标 PointerCoach」用的 81 步操作截图数据集。

## 一、实验一览

| 实验 | 教材 | 关键结果 | 报告 |
|---|---|---|---|
| 螺栓蠕变分析 | 蠕变 | 蠕变应变随时间变化曲线 | reports/有限元实验报告-螺栓蠕变分析（详细版）.docx |
| 铆钉非线性分析 | 塑性分析-铆钉 | 多线性弹性 + 塑性，S EQV 云图 | reports/铆钉与连轴体（详细版 / 精简版）.docx |
| 连轴体建模 | 建模-连轴体-自顶向下 | 圆柱体 + 键槽 + 阶梯孔，最终实体 | 同上 |
| 销孔接触 | 非线性分析-销孔接触 | 接触对 μ=0.2，预应力 + 拔拉接触压力 | reports/销孔接触与冷却栅管（详细版 / 精简版）.docx |
| 冷却栅管热分析 | 热分析-冷却栅管 | 温度 45.5~161.8 ℃，热流密度 68356 | 同上 |
| 机翼模态分析 | 动力学-机翼模态 | 5 阶频率 2.1831 / 5.7298 / 12.0611 / 13.7773 / 32.1672 Hz | reports/机翼模态分析（详细版 / 精简版）.docx |

> 内六角扳手（教材 7.2）尚未实操，暂无内容。

## 二、仓库结构

```
reports/                             7 份 docx（详细版含菜单路径+对话框逐项输入+命令流+整窗截图）
pointercoach_dataset_ansys_fea.zip   81 步 PointerCoach 数据集（screenshot.png + step.json）
apdl_inputs.zip                      ANSYS 命令流 .inp / .mac 输入文件
README.md                            本文件
```

## 三、PointerCoach 数据集（dataset）

每个实验按步骤拆成 `实验/step_XX/`：`screenshot.png`（1920×1040 整窗截图） + `step.json`：

```json
{
  "id": "wing_modal/step_02",
  "title": "读入第 1 阶结果",
  "action": "展开 General Postproc > Read Results，点 First Set",
  "why": "先读入模态结果才能画振型云图",
  "en": "Read Results > First Set",
  "menu_path": "Main Menu > General Postproc > Read Results > First Set",
  "command": "SET,FIRST",
  "target": {"kind": "menu", "bbox": [84, 429, 206, 452], "rx": 0.0755, "ry": 0.4236,
             "source": "auto:menu_highlight"},
  "label_status": "done"
}
```

- 81 步 = 机翼模态 8 + 铆钉 20 + 连轴体 13 + 销孔接触 20 + 冷却栅管 20
- `target.bbox` 为屏幕像素框 `[x1,y1,x2,y2]`，`rx/ry` 为相对屏幕坐标（0~1）
- 标注来源：68 条落在蓝色高亮菜单/列表项，1 条对话框白底区，12 条绘图区
- 可直接映射 PointerCoach 剧本字段：`title / action / why / en / command / rx / ry`
- 仅 81 张，适合评测集 + 小规模微调；同机同分辨率（1920×1040）采集
