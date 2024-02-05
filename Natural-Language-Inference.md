See [[schedule|Paper-Discussion-‐-Schedule]] and [[roles|Paper-Discussion-‐-Roles]].

# Reading List

## Background
These are papers and other resources that will help understand and frame the research topic. This readings are optional but provide context to understand the "interesting papers" listed below. 

1. Samuel R. Bowman, Gabor Angeli, Christopher Potts, and Christopher D. Manning. 2015. [A large annotated corpus for learning natural language inference](https://aclanthology.org/D15-1075). In Proceedings of the 2015 Conference on Empirical Methods in Natural Language Processing, pages 632–642, Lisbon, Portugal. Association for Computational Linguistics.

   Short summary: Widely used NLI corpus. The task is defined as given a premise (aka text) and a hypothesis (another text), decide whether the former entails, contradicts or is neutral with respect to the hypothesis.

1. Tongfei Chen, Zhengping Jiang, Adam Poliak, Keisuke Sakaguchi, and Benjamin Van Durme. 2020. [Uncertain Natural Language Inference](https://aclanthology.org/2020.acl-main.774). In Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics, pages 8772–8779, Online. Association for Computational Linguistics.

   Short Summary: Rather than a label (out of three), the authors assign a score. Same input than NLI; they bring a more nuanced idea of what is an Entailment, Contradiction, and Neutral.

1. Mobashir Sadat and Cornelia Caragea. 2022. [Learning to Infer from Unlabeled Data: A Semi-supervised Learning Approach for Robust Natural Language Inference](https://aclanthology.org/2022.findings-emnlp.351). In Findings of the Association for Computational Linguistics: EMNLP 2022, pages 4763–4776, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.

   Short Summary: Not really background on NLI, but ideas on how to learn without massive amounts of data.The authors learn a model for SNLI (classification) from little manually annotated data. Think about whether it is important that their training data is high quality and why. Similar ideas can be used (and have been used) for other problems and benchmarks.


## Interesting papers to be discussed
These are the main papers to be discussed. Teams will choose two papers from this list. Teams may also suggest additional papers to the instructor to be added.

1. Rachel Rudinger, Vered Shwartz, Jena D. Hwang, Chandra Bhagavatula, Maxwell Forbes, Ronan Le Bras, Noah A. Smith, and Yejin Choi. 2020. [Thinking Like a Skeptic: Defeasible Inference in Natural Language](https://aclanthology.org/2020.findings-emnlp.418). In Findings of the Association for Computational Linguistics: EMNLP 2020, pages 4661–4675, Online. Association for Computational Linguistics.

   Short Summary: New twist to the problem: Can you modify the premise to make the hypothesis more and less likely (strengthener and weakener). The generation is more interesting (and difficult) than the classification.

1. Sawan Kumar and Partha Talukdar. 2020. [NILE : Natural Language Inference with Faithful Natural Language Explanations](https://aclanthology.org/2020.acl-main.771). In Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics, pages 8730–8742, Online. Association for Computational Linguistics.

   Short summary: Solving the "standard" NLI classification benefits from taking into account how "easy" it is to generate explanations for each label. If it is easier to generate an explanation for a label, then that label is more likely to be correct.

1. Liyan Tang, Yifan Peng, Yanshan Wang, Ying Ding, Greg Durrett, and Justin Rousseau. 2023. [Less Likely Brainstorming: Using Language Models to Generate Alternative Hypotheses](https://aclanthology.org/2023.findings-acl.794). In Findings of the Association for Computational Linguistics: ACL 2023, pages 12532–12555, Toronto, Canada. Association for Computational Linguistics.

   Short Summary: Generating entailments is a cool problem, but generating less likely (and plausible!) inferences is also interesting. Think about the domain and potential extensions: time, space, concept properties, etc. Generaring stuff that is likely to be true is just plain cool. Can you instead generate what is not likely to be true? And what is likely to not be true?

# Paper Choices
## Team A choice

(Team A will choose a paper from "Interesting papers to be discussed" by the Tuesday before)

> Sawan Kumar and Partha Talukdar. 2020. [NILE : Natural Language Inference with Faithful Natural Language Explanations](https://aclanthology.org/2020.acl-main.771). In Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics, pages 8730–8742, Online. Association for Computational Linguistics.

Justification: The team wanted to look at techniques for improving explainability and traceability in LLM's.

## Team B choice

(Team B will choose another paper from "Interesting papers to be discussed" by the Thursday before)

> Liyan Tang, Yifan Peng, Yanshan Wang, Ying Ding, Greg Durrett, and Justin Rousseau. 2023. [Less Likely Brainstorming: Using Language Models to Generate Alternative Hypotheses](https://aclanthology.org/2023.findings-acl.794). In Findings of the Association for Computational Linguistics: ACL 2023, pages 12532–12555, Toronto, Canada. Association for Computational Linguistics.

Justification: This is more recent paper regarding finding less likely outcomes for events.

# Team A

> Sawan Kumar and Partha Talukdar. 2020. [NILE : Natural Language Inference with Faithful Natural Language Explanations](https://aclanthology.org/2020.acl-main.771). In Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics, pages 8730–8742, Online. Association for Computational Linguistics.

## Summarizer
(Elliot Justice, by the Thursday before)

(Summary of the paper, see [[Teams and Role Assignments|Paper-Discussion-‐-Roles]])
### Introduction 
- The authors explain that they want to create an LLM model that generates a natural language explanation in order to help interrogate how a model reached its conclusion. 
- They also want to make explantions is a way that they can test/verify how "faithful" a prediction (i.e final model output) when compared to the explanation
- Authors claim that they generate explanations for each possible decision (Q: what is the "decision"? this sample space seems infinite)
- They want their technique to not degrade model accuracy while also limit the models sensitivity to the explanation when making the final prediction

### Related Work
- Definition of "faithfulness": How well the generated explanations correlate with the models decision making
- `Camburu et. al (2018)` propose going from **premise -> explanation -> label**, in essence biasing their final label on the quality of their explanation  and cite a second paper that shows the explanations generated are more often not consistent with original input
- Authors complain that making interpretable models is hard, and that others works like Camburu don't impove anything in this area
- Other works cited mention how the explanation(s) can be used for Q/A systems and computer vision image classification tasks 

### Background + data and model selections
- Authors choose the Stanford NLI data set because they wanted premise-hypothesis pairs along with a agumentation of this same data set (eSNLI) which include explanations
- For generating the explanations as part of their model architecture, they choose GPT 2 (GPT 3 was released around the time the paper was published) because they liked its encoder/decoder for text generation and its pre-training ability
- For determining the explanation classification they choose RoBERTa but don't really explain why, though it seems they wanted a self-supervised learning model
- Though not mentioned in this section, they also choose a third data set `MNLI` for a test data set (section 5) while SNLI/eSNLI are used for training

### Architecture Description 
- Explain that their approach is to have a model that takes `prediction = model(premise, hypothesis, explanationGenerator(premise, hypothesis))` unlike other models described in **Related Work** which follow a `prediction = model(explanationGenerator(premise, hypothesis))` pattern
- Explanations fall under three classes: Entailment, contradiction, or neutral (see appendix B for examples of these classes)
- Authors state that the `explanattion -> label`, the explanations are not the real reason for the models prediction. Their counter arugment is that you can't really test how sensitive these models are to the quality of the explanation but their approach can
- Authors architecture (NILE) takes a (premise, hypothesis), use a model (GPT 2) to generate an explanation for each of the 3 classes, then use another model (RoBERTa) to figure out which explanation best fits the (premise, hypothesis) before finally giving (premise, hypothesis, best explanation) over to the model that preforms whatever task you want (i.e a Q/A model)
- Claim: This approach somehow prevents the architecture from producing degenerate explanation 
- They investigate a few different combinations (figure 3) for how to process the generated explanations to select a "best fit", including one that allows for missing explanations 
- They describe an alternative approach NILE-NS (ns = negative sampling) in order explore a potential majority-vote bias in the base NILE
- They describe another approach NILE-PH, where their explanation classifier does not get to use the (premise, hypotheis) to make its predictions 

### Experiments
- They test 8 different combinations of the NILE architecture and compare it against 2 baselines on the SNLI and MNLI data sets. MNLI was chosen as an additional test set to compare how well the models generalize
- They cherry pick 100 predictions from both set, and do human evaluation (5 non-experts in NLP, no discussion on how chosen/qualifications)
- Overall, their results are that NILE and its varints preform better than the ETPA baseline, and have comparable performance to the SemBERT baseline on SNLI, while NILE generally 3% better accuracy, though NILE-PH was the lowest preforming of the NILE variants
- They also report that the NILE-NS and base NILE variants have much betteraccuracy to the ETPA baseline (SemBERT not evaluated) on MNLI, while NILE-PH only preforms as well as the baseline
- The report results of how well NILE and NILE-NS behave when the explanation is modified to test how sensitive the system is the the explanations they generate (Table 3 and 4) , the explanations are modified by choosing another explanation at random and replacing it. The NILE-NS variant was least sensitive to this (i.e, preformed better)
- Though authors wanted to test "faithfulness" of the explanations for the model predictions, the only evaluation of this seems to be the 100 human evaluated samples

### Conclusion 
"NILE is great, and it makes the model results more testable/verifiable/explainable for humans"



## Presenter
(Devesh Sawant Tuesday before class)

(Materials to be used in the presentation, see [[Teams and Role Assignments|Paper-Discussion-‐-Roles]]. The materials could be slides, annotated paper, etc.)


## Discussion Lead
(Sarah Song, by Tuesday before class)

1. One reason the authors chose NLI as the task was due to its availability of the dataset. Are there other tasks in NLP that has human explanations annotated, and if so do those tasks also focus on the aspect of explainability? Which NLP tasks benefit from focusing on the faithfulness?
2. The previous ExplainThenPredict approach is not natural to test the model's sensitivity to explanations because it is possible to infer the **form** of the explanation to determine the label. Is it possible to train Gpre such that it does not have bias to the label-specific forms? 
3. During finetuning of G, why is the loss function used over only the explanation tokens?
4. To prevent bias of the explanation forms, NILE adds negative explanations and require the model to score valid instance-explanation pairs higher. How can we detect that a model is having bias, and what are some other methods to prevent biases? 
5. For LLMs, we often saw from previous papers that the performance can depend on the prompting template, or how much context you give in the prompt, making the model performance seem 'unstable'. How is the faithfulness of LLMs being measured? 
6. The performance of the append explanation processor architecture seems to be better than the others in both the in-domain and out-of-domain evaluations. What could be the reason here? apparently more information on all three labels seem to be useful for LLMS, but they could just be learning biases?
7. In the in-domain evaluation, they used only the SemBERT model for comparison. Its not immediately clear why they chose 2 (other is ETPA). ALso why only SemBERT? Are these two enough? what other kinds of models would have provided a better evaluation?

# Team B

> Liyan Tang, Yifan Peng, Yanshan Wang, Ying Ding, Greg Durrett, and Justin Rousseau. 2023. [Less Likely Brainstorming: Using Language Models to Generate Alternative Hypotheses](https://aclanthology.org/2023.findings-acl.794). In Findings of the Association for Computational Linguistics: ACL 2023, pages 12532–12555, Toronto, Canada. Association for Computational Linguistics.


## Summarizer
(Mayank Singh, by Tuesday)

(Summary of the paper, see [[Teams and Role Assignments|Paper-Discussion-‐-Roles]])


## Scribe
(MohammadHossein Rezaei, discussion from Tuesday by Wednesday, discussion from Thursday by Friday)

### Minutes from Tuesday, 01/16/2024
(Minutes of the discussion from Tuesday)


### Minutes from Thursday, 01/18.2024
(Minutes of the discussion from Thursday)


## Discussion Lead
(Reza (Rey) Sanayei, by Thursday before class)

(List of questions to be discussed about the paper. The Discussion Lead can also upload materials to be used (e.g., slides))


### Additional papers on the topic

(List of any papers or resources that the Discussion Lead used to prepare or plans to discuss, including short summaries)

1. (Citation)

   Short summary: (Short summary of the paper / resource)

