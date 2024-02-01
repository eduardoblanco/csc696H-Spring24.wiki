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


> (Citation)

Justification: (Brief justification of the choice).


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

### 


## Presenter
(Devesh Sawant Tuesday before class)

(Materials to be used in the presentation, see [[Teams and Role Assignments|Paper-Discussion-‐-Roles]]. The materials could be slides, annotated paper, etc.)


## Discussion Lead
(Sarah Song, by Tuesday before class)

(List of questions to be discussed about the paper. The Discussion Lead can also upload materials to be used (e.g., slides))


# Team B

> (Citation again)


## Summarizer
(First and Last Name, by Tuesday)

(Summary of the paper, see [[Teams and Role Assignments|Paper-Discussion-‐-Roles]])


## Scribe
(First and Last Name, discussion from Tuesday by Wednesday, discussion from Thursday by Friday)

### Minutes from Tuesday, 01/16/2024
(Minutes of the discussion from Tuesday)


### Minutes from Thursday, 01/18.2024
(Minutes of the discussion from Thursday)


## Discussion Lead
(First and Last name, by Thursday before class)

(List of questions to be discussed about the paper. The Discussion Lead can also upload materials to be used (e.g., slides))


### Additional papers on the topic

(List of any papers or resources that the Discussion Lead used to prepare or plans to discuss, including short summaries)

1. (Citation)

   Short summary: (Short summary of the paper / resource)

