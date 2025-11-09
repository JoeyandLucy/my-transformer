```python
transformer-small/
├── README.md
├── requirements.txt
├── data/
│   ├── README.md
│   └── datasets.zip       # 在代码仓库中提供压缩包（若允许）或提供下载脚本
├── src/
│   ├── __init__.py
│   ├── main.py            # 程序入口（exact 命令行）
│   ├── model.py           # Transformer 模型：encoder/decoder block 等
│   ├── dataset.py         # 数据加载/Tokenizer（HF datasets 支持）
│   ├── train.py           # 训练循环、保存检查点
│   ├── eval.py            # 评估（perplexity / loss / generation）
│   ├── utils.py           # 工具函数（seed、保存/加载）
│   └── plots.py           # 结果绘图（训练曲线、消融对比）
├── experiments/
│   ├── logs/              # 训练日志 & checkpoint 存放
│   └── results/           # 保存最终结果图表和表格
└── report/
    └── report_template.md # 报告模板（包含实验设置、消融结果）
```

```css
# 完整训练（小模型，Tiny Shakespeare，单 GPU）
python -m src.main --dataset tiny_shakespeare --seq-len 128 --batch-size 64 --epochs 10 --d-model 256 --d-ff 512 --num-heads 4 --enc-layers 4 --dec-layers 4 --lr 1e-3 --seed 12345 --save-dir ./experiments/logs/run1

# Encoder-only LM（训练语言模型）
python -m src.main --dataset tiny_shakespeare --seq-len 128 --batch-size 64 --epochs 8 --d-model 256 --encoder-only --dec-layers 0 --seed 2025 --save-dir ./experiments/logs/enc_only_run

# 消融实验样例：关闭位置编码
python -m src.main --dataset tiny_shakespeare --seq-len 128 --batch-size 64 --epochs 8 --d-model 256 --encoder-only --no-pos --seed 2026 --save-dir ./experiments/logs/no_pos
```"# my-transformer" 
