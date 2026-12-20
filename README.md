# Fine-tuning a Generative Language Model
 
[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Transformers%20%7C%20PEFT-FFD21E?style=flat&logo=huggingface&logoColor=white)](https://huggingface.co/)
[![Pandas](https://img.shields.io/badge/Pandas-3.0.1-150458?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
 
A generative language model fine-tuned with Hugging Face to write original *Frankenstein* fan fiction in the style of Mary Shelley.
 
## Project Overview
 
This project fine-tunes **Mistral 7B v0.3** on the text of *Frankenstein* using **QLoRA** (4-bit quantization with Low-Rank Adaptation). Instead of retraining all 7 billion parameters, QLoRA trains a small adapter on top of a frozen quantized base model, which makes fine-tuning a 7B model possible on a single free-tier Google Colab T4 GPU.
 
The base model, given the opening of a sentence, drifts into unrelated modern text. After fine-tuning, the same prompt produces gothic, 19th-century prose in Shelley's voice: new passages rather than copies of the book.
 
**Key result:** fine-tuning reduced perplexity on held-out *Frankenstein* text from **9.10 to 6.70**, a **26% reduction**.
 
## Example Output
 
Prompt: *"I'm afraid I've created a "*
 
**Base model**
 
> I'm afraid I've created a 3D model for my first PCB and its causing some problems. Its an ATX power supply with the front panel cut out, so that it can be used in any case, but i need to get a new one made! ...
 
**Fine-tuned model**
 
> I'm afraid I've created a monster, but it was in innocence; and I could not stifle the desire to know whether my creature would turn out well or ill. If I had known that he would have been the ruin of his maker, I should have quitted the task; and if, at any time since then, I could have destroyed him without hurting myself, I certainly would have done so; but all this occurred too late.” ...
 
Both samples use the same prompt, random seed and generation settings.
 
## Approach
 
1. **Data preparation:** the novel's text was split into chunks (`frankenstein_chunks.csv`), then into an 80/20 train/test split with a fixed `random_state=42`.
2. **Quantization:** the base model was loaded in 4-bit precision with `bitsandbytes` and prepared for training with `prepare_model_for_kbit_training`.
3. **LoRA adapter:** a LoRA adapter was attached with PEFT, so only a small fraction of the model's parameters are trained.
4. **Training:** the model was fine-tuned with the Hugging Face `Trainer`, logging training and validation loss each epoch.
5. **Evaluation:** base and fine-tuned models were compared on perplexity, sample generations and a copy check.
 
## Dataset
 
The original text of Mary Shelley's *Frankenstein* was obtained from [Project Gutenberg](https://www.gutenberg.org/ebooks/84).
 
## Best Configuration
 
| Setting | Value |
|---------|-------|
| Base model | `mistralai/Mistral-7B-v0.3` |
| Quantization | 4-bit (`bitsandbytes`) |
| LoRA rank (`r`) / alpha | 32 / 64 |
| LoRA dropout | 0.05 |
| Target modules | Not set (PEFT default for Mistral: `q_proj`, `v_proj`) |
| Trainable parameters | 13,631,488 (0.19% of 7.26B) |
| Learning rate | 2e-4 |
| Epochs | 1 |
| Batch size | 2 |
| Optimizer | `paged_adamw_8bit` |
| Precision | fp16 |
| Hardware | Google Colab, NVIDIA T4 (16 GB) |
 
## Evaluation
 
### Perplexity
 
Perplexity measures how well a model predicts unseen text: lower means the text is less surprising to the model. Both models were scored on the same held-out test set.
 
| Model | Perplexity |
|-------|-----------|
| Mistral 7B v0.3 (base) | 9.10 |
| Fine-tuned (best configuration) | **6.70** |
 
### Experiments
 
Each experiment changed one setting at a time from the previous best. All runs used the same test split, so results are directly comparable.
 
| Experiment | Trainable params | Validation loss | Perplexity |
|------------|-----------------|-----------------|------------|
| 2e-5, 2 epochs, default modules | 13.6M | — | 6.89 |
| 2e-4, 2 epochs, default modules | 13.6M | 1.796 (epoch 1) | 6.72 |
| **2e-4, 1 epoch, default modules** | **13.6M** | **1.795** | **6.70** |
| 2e-4, 1 epoch, all linear layers | ~83.9M | 1.808 | 6.73 |
| 1e-4, 1 epoch, default modules | 13.6M | 1.802 | 6.74 |
 
**Findings**
 
- **Learning rate mattered most.** Raising it from 2e-5 to 2e-4 gave the largest improvement, and 1e-4 landed in between.
- **A second epoch caused overfitting.** In the 2-epoch run, training loss kept falling (1.638 → 1.442) while validation loss rose (1.796 → 1.822). One epoch matched the best result in half the training time.
- **Training all linear layers didn't help.** Six times more trainable parameters gave no improvement, which suggests the limit is the amount of training data, not the adapter's capacity.
 
### Originality Check
 
No sentence longer than 40 characters in the fine-tuned model's generated samples appears verbatim in the training text. The check was validated against known passages from the corpus.
 
The check only catches exact matches. Close paraphrases of famous lines, such as *"You are my creator but I am your master; obey!"*, can still appear.
 
## Reproducibility
 
- **Fixed data split:** `random_state=42` in `train_test_split`.
- **Deterministic evaluation:** `model.eval()` disables dropout when measuring perplexity.
- **Seeded generation:** `set_seed(42)` before every call to `generate()`.
- **Fixed generation settings:** `do_sample=True, temperature=0.8, top_p=0.9, repetition_penalty=1.15, max_new_tokens=200`.
 
Repeated runs of the same configuration vary by about ±0.01 perplexity, due to non-deterministic GPU operations during training.
 
## Limitations
 
- The test set comes from the same novel as the training data, so perplexity measures how well the model fits Shelley's style, not its creativity.
- Sample quality was judged on a small number of generations, which are partly down to sampling chance.
- The training data is a single novel, which likely limits how much further tuning can improve results.
 
## Getting Started
 
There are two ways to use this project: load the fine-tuned model directly, or reproduce the training yourself.
 
### Option 1: Use the fine-tuned model
 
The trained adapter is hosted on the Hugging Face Hub: [frankenstein-mistral-7b-qlora](https://huggingface.co/JeduthunTheCreator/frankenstein-mistral-7b-qlora)
 
1. Open the model page and accept the terms for the base model, [`mistralai/Mistral-7B-v0.3`](https://huggingface.co/mistralai/Mistral-7B-v0.3), which is gated.
2. Log in with a Hugging Face access token by running `hf auth login` (or `login()` from `huggingface_hub` in a notebook).
3. Load the adapter. The base model is downloaded automatically:
 
```python
from peft import AutoPeftModelForCausalLM
from transformers import AutoTokenizer
 
repo_id = "JeduthunTheCreator/frankenstein-mistral-7b-qlora"
model = AutoPeftModelForCausalLM.from_pretrained(repo_id, device_map="auto")
tokenizer = AutoTokenizer.from_pretrained(repo_id)
```
 
A GPU is required. The free Google Colab T4 runtime is enough.
 
### Option 2: Reproduce the training
 
1. Download and unzip the [Mistral 7B GPU starter notebook](https://static-assets.codecademy.com/Courses/finetuning-transformer-models/FrankensteinGPUStarter.zip).
2. Go to [Google Colab](https://colab.research.google.com) and sign in with a Google account.
3. On the **Open notebook** screen, select **Upload** in the sidebar, then choose the notebook from the unzipped folder.
4. Switch to a GPU via **Runtime → Change runtime type → T4 GPU**.
5. Once connected to the runtime, click the folder icon on the left, then the upload icon (furthest left), and upload `frankenstein_chunks.csv`.
6. Run the notebook from top to bottom. To reproduce the results, use the [best configuration](#best-configuration) and the settings in [Reproducibility](#reproducibility).
 
Colab deletes uploaded files when the runtime is reset, so you'll need to upload the CSV again after a reset.
 
## Future Work
 
- Train on Mary Shelley's other novels (e.g. *The Last Man*) to give the model more examples of her style.
- Evaluate coherence over a larger set of prompts.
- Deploy the model behind a simple web interface for interactive story generation.
 
## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE.md) file for details.