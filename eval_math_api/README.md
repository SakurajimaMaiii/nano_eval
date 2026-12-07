Fork from https://github.com/QwenLM/QwQ.

New features

1. support changing decoding paramters in `infer_multithread.py`

2. add `GPQA-D` and `HMMT`

3. support get major and pass rates, see `eval_major_pass.py`

First, start server with vllm, you may need parameters based on different machines.

```bash
export CUDA_VISIBLE_DEVICES=0,1,2,3,4,5,6,7
vllm serve deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B \
  --host 0.0.0.0 \
  --port 8000 \
  --data-parallel-size 8
```

Generate prediction
```bash
bash run_exp.sh
```

Evaluate

```bash
sh eval_score.sh
```

Decording Parameters

| model       | temperature | top-p | top-k | max tokens | reasoning effort |
|-------------|-------------|-------|-------|------------|------------|
| Qwen3-1.7B/8B/30B-A3B    | 0.6         | 0.95  | 20    | 32k        | -|
| DeepSeek-1.5B/8B | 0.6         | 0.95  | -     | 64k        |-|
| GPTOSS-20B  | 1           | 1     | 40    | 130k       | `high` |


Results
| Model        | Metric  | AIME24 | AIME25 | GPQA-D | HMMT25 |
|--------------|---------|-------:|-------:|-------:|-------:|
| DeepSeek-1.5B | avg@64   | 28.8   | 23.2   | 33.6   | 13.91  |
|              | major@64 | 60     | 40     | 38.89  | 16.67  |
|              | pass@64  | 76.67  | 56.67  | 98.99  | 46.67  |
| Qwen3-8B     | avg@64   | 77.1   | 69.1   | 58.8   | 44.375 |
|              | major@64 | 83.33  | 83.33  | 63.64  | 56.67  |
|              | pass@64  | 93.33  | 93.33  | 87.88  | 70     |
| DeepSeek-8B  | avg@64   | 82.5   | 75.16  | 61.12  | 58.54  |
|              | major@64 | 86.67  | 83.33  | 66.67  | 63.33  |
|              | pass@64  | 96.67  | 96.67  | 95.45  | 83.33  |
| Qwen3-1.7B   | avg@64   | 47.24  | 35.99  | 37.11  | 23.33  |
|              | major@64 | 73.33  | 46.67  | 41.41  | 30     |
|              | pass@64  | 80     | 86.67  | 84.85  | 53.33  |
| GPTOSS-20B  | avg@64   | 88.85  | 88.59  | 72.32  | 76.09  |
|              | major@64 | 93.33  | 93.33  | 76.26  | 73.33  |
|              | pass@64  | 100    | 96.67  | 94.95  | 83.33  |
| Qwen3-30B-A3B| avg@64   | 80.10  | 74.01  | 62.71  | 52.19  |
|              | major@64 | 83.33  | 80     | 65.66  | 56.67  |
|              | pass@64  | 93.33  | 93.33  | 86.36  | 76.67  |









