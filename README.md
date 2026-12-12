# kevin tamir

[website](https://www.kevintamir.me/) · [writing](https://www.kevintamir.me/blog/) · [linkedin](https://www.linkedin.com/in/kevintamir/)

i study computer science at virginia tech. i work on **world models** and **continual learning**, mostly with JEPAs.

imagine swapping `A` and `D` halfway through a game of counter-strike. your world model learns that pressing `A` now moves you right. a thousand rounds later, you swap them back.

**does the model remember how to play, or does it have to learn all over again?**

### a couple of experiments

- **[from paper to pytorch](https://github.com/erkhesiin/FP-Harbor-Task)** · i tested whether coding agents could implement forward projection from a paper. in [six runs](https://github.com/erkhesiin/FP-Harbor-Task/blob/main/writeup.md), claude passed every fitting test and failed every prediction test. it forgot to include the input in a list.
- **[attention sinks](https://github.com/erkhesiin/TDA-of-Attention-Sinks)** · i looked at which loops appear or disappear in a transformer's attention graph when you mask the first token. the pattern i [wrote about](https://www.kevintamir.me/blog/tda-attn-sinks/) didn't hold up across models and prompts.
