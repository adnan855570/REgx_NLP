# Regular Expressions for NLP

Using Python's `re` module to pull structured information out of messy text, a common first step in NLP pipelines.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

## What's inside

| Notebook | What it covers | |
|---|---|---|
| [`regEx_NLP.ipynb`](regEx_NLP.ipynb) | Extracting phone numbers, emails and order numbers from chat messages, and facts such as age and birthplace from a biography | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/adnan855570/REgx_NLP/blob/main/regEx_NLP.ipynb) |
| [`Regular_Expressions_Exercise.ipynb`](Regular_Expressions_Exercise.ipynb) | Regular expression practice exercises | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/adnan855570/REgx_NLP/blob/main/Regular_Expressions_Exercise.ipynb) |

## Example

```python
import re
chat = "codebasics: yes, phone: 1235678912 email: abc@xyz.com"
re.findall(r"[a-z0-9A-Z]*@[a-z0-9A-Z]*\.com", chat)   # ['abc@xyz.com']
```

---

Made by [Adnan Khan](https://github.com/adnan855570) · AI / ML Engineer
