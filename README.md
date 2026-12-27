# Awesome Explainable and Interpretable ML [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

This reading list covers two related questions. How can we explain a prediction made by an existing model? How can we design a model whose decisions are easier to inspect directly? Inspired by [awesome-php](https://github.com/ziadoz/awesome-php).

[Foundations](#foundations) · [Post-hoc explanations](#post-hoc-explanations) · [Evaluation](#evaluation) · [Interpretable models](#interpretable-models) · [Further reading](#further-reading)

## Foundations

- [Towards a Rigorous Science of Interpretable Machine Learning](https://arxiv.org/abs/1702.08608)
- [The Mythos of Model Interpretability](https://arxiv.org/abs/1606.03490)
- [Transparency — Motivations and Challenges](https://doi.org/10.1007/978-3-030-28954-6_2)

## Post-hoc explanations

Compare the kind of answer each method gives for one prediction.

| Method | What to inspect | Paper |
| --- | --- | --- |
| LIME | A simple model fitted around the example | [“Why Should I Trust You?” Explaining the Predictions of Any Classifier](https://arxiv.org/abs/1602.04938) |
| SHAP | The contribution assigned to each feature | [A Unified Approach to Interpreting Model Predictions](https://arxiv.org/abs/1705.07874) |
| Anchors | Conditions under which the prediction usually holds | [Anchors — High-Precision Model-Agnostic Explanations](https://aaai.org/papers/11491-anchors-high-precision-model-agnostic-explanations/) |

## Evaluation

What if two explanations of the same prediction disagree? These papers cover human evaluation, disagreement between methods and benchmarking.

- [Human Evaluation of Models Built for Interpretability](https://ojs.aaai.org/index.php/HCOMP/article/view/5280)
- [The Disagreement Problem in Explainable Machine Learning — A Practitioner’s Perspective](https://arxiv.org/abs/2202.01602)
- [OpenXAI — Towards a Transparent Evaluation of Model Explanations](https://arxiv.org/abs/2206.11104)

## Interpretable models

### Model choice and variable importance

- [Stop Explaining Black Box Machine Learning Models for High Stakes Decisions and Use Interpretable Models Instead](https://pmc.ncbi.nlm.nih.gov/articles/PMC9122117/)
- [All Models Are Wrong, but Many Are Useful — Learning a Variable’s Importance by Studying an Entire Class of Prediction Models Simultaneously](https://www.jmlr.org/papers/volume20/18-760/18-760.pdf)

### Rules and risk models

- [Interpretable Classifiers Using Rules and Bayesian Analysis — Building a Better Stroke Prediction Model](https://arxiv.org/abs/1511.01644)
- [Intelligible Models for HealthCare — Predicting Pneumonia Risk and Hospital 30-Day Readmission](https://people.dbmi.columbia.edu/noemie/papers/15kdd.pdf)

### Examples and prototypes

- [Deep Learning for Case-Based Reasoning through Prototypes](https://arxiv.org/abs/1710.04806)
- [This Looks Like That — Deep Learning for Interpretable Image Recognition](https://proceedings.neurips.cc/paper/2019/file/adf7ee2dcf142b0e11888e72b43fcb75-Paper.pdf)

## Further reading

- [Interpretability and Explainability in Machine Learning](https://interpretable-ml-class.github.io/) — course materials
- [Awesome Explainable AI](https://github.com/wangyongjie-ntu/Awesome-explainable-AI) and [Awesome XAI](https://github.com/altamiracorp/awesome-xai) — related lists

## Contributing

[Send a pull request](https://github.com/y12uc231/awesome-explainable-interpretable-ml-papers/pulls) with a direct link and a short note about the method or evaluation question.

[MIT license](LICENSE)
