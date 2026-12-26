<p align="center">
  <a href="https://alchemicalrabbit.ai/"><img src="https://raw.githubusercontent.com/Alchemical-Rabbit/.github/main/profile/observatory.jpg" width="460" alt="A golden rabbit asleep on violet velvet beneath a brass orrery"></a>
</p>

<h1 align="center">Alchemical Rabbit</h1>

<p align="center">
  An independent AI research lab studying how machines reason, remember, and learn from experience.
</p>

<p align="center">
  <a href="https://alchemicalrabbit.ai/">Visit the observatory</a> &nbsp; · &nbsp;
  <a href="https://alchemicalrabbit.ai/library/">Read the illustrated journals</a>
</p>

## How much can one score hide?

We gave a small network 4,000 mazes and asked which way to turn. Then we let it take four more passes over each problem. It finished with **one more correct answer**.

Its first and last answers differed on **257 mazes**. It corrected 129 mistakes and lost 128 answers it had right the first time. On another 25 mazes it changed its answer along the way and came back to its first choice.

That’s why we keep the intermediate readings. The [first journal, *De Ratione*](https://alchemicalrabbit.ai/library/), follows those turns through the pilot and five fresh training runs. Here on GitHub we share the instruments, code, and experimental records behind our research.

## Research notebooks

| Question | Experiment |
| --- | --- |
| Where does a signal go inside a model? | [Project Cartography](https://github.com/Alchemical-Rabbit/project-cartography) traces four residual streams through Qwen4 and tests whether a recurrent head’s weights predict how quickly its state decays. |
| Can a model retrieve the right memory and still give the wrong answer? | [BDH Attention](https://github.com/Alchemical-Rabbit/bdh-attention) separates storing a fact, retrieving it, and using it to answer a question. |
| How much does the depth of a problem matter? | [StepJEPA Reproduction](https://github.com/Alchemical-Rabbit/stepjepa-reproduction) rebuilds a latent reasoning model from the paper and documents where the replication succeeded and where it failed. |
| Can a neighboring question change an answer? | [Decision Model Research](https://github.com/Alchemical-Rabbit/decision-model-research) varies the order and meaning of questions that Clef and Clef-2 answer together. |
| Can we change one line of a program and know exactly which answers should change? | [Computational Assays](https://github.com/Alchemical-Rabbit/computational-assays) generates paired programs and checks their answers before any model is tested. |
| What difference did one message make? | [Project Collegium](https://github.com/Alchemical-Rabbit/project-collegium) lets us fork a research collaboration just before a message arrives and follow both versions. |

**Try a result yourself.** [Cartography’s offline check](https://github.com/Alchemical-Rabbit/project-cartography/blob/main/REPRODUCING.md) recalculates how well a predictor trained on Qwen4 ranked 1,152 recurrent heads in Qwen3-Next. All you need is Python 3.12 or newer and a copy of the repository.
