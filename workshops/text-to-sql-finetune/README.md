# Fine-Tune a Text-to-SQL Model on an H100

A one-hour, hands-on workshop. You fine-tune a small open model (Qwen2.5-Coder 1.5B) to turn
plain-English questions into SQL, and measure the difference: the same 50 held-out questions
scored before and after training.

**Audience:** Developers, data engineers, analysts and students who know basic Python and SQL.
No machine learning background needed.
**Prerequisites:** A laptop and a browser. The GPU lab is provided, with no cloud account.
**Duration:** 1 hour.

---

## What You Build

| Step | What you do | Key concepts |
|------|-------------|--------------|
| **1. Your GPU lab** | Log in to a private JupyterLab on an H100 slice and check the GPU | MIG slice, `nvidia-smi` |
| **2. Baseline** | Score the base model on 50 questions it has never seen | Exact match, valid SQL |
| **3. Fine-tune** | Train a LoRA adapter on 2,000 question-to-SQL examples and watch the loss | LoRA, SFT, loss |
| **4. Measure** | Rerun the same 50 questions, compare, then test on real tables | Held-out evaluation |
| **5. Take it home** | Download your trained adapter | Adapter file, `PeftModel` |

Data: [`b-mc2/sql-create-context`](https://huggingface.co/datasets/b-mc2/sql-create-context):
a question, a `CREATE TABLE` schema and the correct SQL.

---

## Follow Along

You will get a URL and a login for your own JupyterLab when the webinar starts. Then:

1. Get this repo into your lab. Either way works:
   * Open a terminal in JupyterLab (**File > New > Terminal**) and run
     `git clone https://github.com/becloudready/workshops.git`, or fork the repo first and clone your fork.
   * Or download [`notebooks/text2sql_finetune.ipynb`](notebooks/text2sql_finetune.ipynb) and drag it into the JupyterLab file browser.
2. Open `workshops/text-to-sql-finetune/notebooks/text2sql_finetune.ipynb`.
3. Run the cells top to bottom with **Shift+Enter**, at the pace of the session.

Your lab is removed after the session. Part 5 of the notebook downloads what you trained.

---

## Agenda

| Time | Part |
|------|------|
| 5 min | Your GPU lab: log in and check the GPU |
| 10 min | Baseline: score the base model on 50 questions |
| 20 min | Fine-tune: train with LoRA and watch the loss |
| 10 min | Measure: rerun and compare |
| 15 min | Take it home and Q&A: download the adapter, see how the labs were built |

---

## Key Terms

| Term | Meaning |
|------|---------|
| **Fine-tuning** | Continuing to train a pretrained model on your own examples so it does one job better. |
| **LoRA** | Freeze the model and train small adapter matrices beside its layers. Needs far less GPU memory, and the result is a small file. |
| **MIG slice** | A hardware partition of one H100 with its own memory (about 10 GB here). Each student gets one, so nobody can take another's GPU memory. |
| **Exact match** | The model's SQL equals the reference SQL once spacing and case are ignored. Strict: correct SQL written another way is a miss. |
| **Valid SQL** | The SQL runs on the schema in SQLite without an error. It can still return the wrong answer. |
| **Held-out** | Questions the model never trained on, so the score shows learning, not memorising. |

---

## Run It Yourself Later

* **On any NVIDIA GPU with about 10 GB or more:** run the same notebook in your own JupyterLab. The first cell installs `trl`, `peft` and `datasets` and uses the PyTorch that is already there.
* **On a rented GPU:** [labagent](https://github.com/becloudready/labagent) launches the GPU and a JupyterLab on RunPod, Shadeform, Lambda or Nebius. See the [labagent docs](https://github.com/becloudready/labagent/tree/main/docs). It bills until you destroy it.
* The same code on a full H100 can use a bigger model: change `MODEL` in the config cell.

Instructors: see [`instructor.md`](instructor.md).
