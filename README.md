# zero-to-slm

Neural network, GPT and small language model (SLM) fine-tuning, implemented from scratch in Python.

## Contents

| Directory | What it contains |
|---|---|
| `phase1-neural-net/` | Autograd engine (micrograd), character-level model (makemore), NumPy-only digit classifier |
| `phase2-gpt/` | Tokenizer and GPT implementation trained on a small text corpus |
| `phase3-pytorch/` | PyTorch and Hugging Face experiments |
| `phase4-slm-finetune/` | LoRA fine-tuning of a small open model, plus evaluation against a hosted API |

## Setup

```bash
git clone https://github.com/Rudra-002/zero-to-slm.git
cd zero-to-slm
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Results

Results and evaluation notes are added to each directory as the work is completed.

## References

- Andrej Karpathy, [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html)
- Sebastian Raschka, *Build a Large Language Model (From Scratch)*
- [PyTorch tutorials](https://pytorch.org/tutorials)
- [Hugging Face LLM Course](https://huggingface.co/learn)

## Author

Rudra Sharma, [GitHub](https://github.com/Rudra-002)