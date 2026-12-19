| router                                  | scored on             |   accuracy |   macro-F1 |   misroutes per 1,000 | unparseable   |
|:----------------------------------------|:----------------------|-----------:|-----------:|----------------------:|:--------------|
| Classical (TF-IDF + LR)                 | held-out split, 4,000 |      0.859 |      0.68  |                   141 | n/a           |
| Classical (TF-IDF + LR)                 | eval-40               |      0.725 |      0.67  |                   275 | n/a           |
| Classical, balanced weights (B1 winner) | held-out split, 4,000 |      0.839 |      0.752 |                   161 | n/a           |
| Classical, balanced weights (B1 winner) | eval-40               |      0.825 |      0.806 |                   175 | n/a           |
| LLM (openai/gpt-oss-120b, prompt v1)    | eval-40               |      0.7   |      0.686 |                   300 | 0             |