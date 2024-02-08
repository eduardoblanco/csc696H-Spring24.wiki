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
https://drive.google.com/drive/folders/1SOlgmzst1AP90w2OqKlCxW0DKyK9SDsq?usp=sharing
Annotated paper and slide for reference.


## Discussion Lead
(Sarah Song, by Tuesday before class)

1. One reason the authors chose NLI as the task was due to its availability of the dataset. Are there other tasks in NLP that has human explanations annotated, and if so do those tasks also focus on the aspect of explainability? Which NLP tasks benefit from focusing on the faithfulness?
2. The previous ExplainThenPredict approach is not natural to test the model's sensitivity to explanations because it is possible to infer the **form** of the explanation to determine the label. Is it possible to train Gpre such that it does not have bias to the label-specific forms? 
3. During finetuning of G, why is the loss function used over only the explanation tokens?
4. To prevent bias of the explanation forms, NILE adds negative explanations and require the model to score valid instance-explanation pairs higher. How can we detect that a model is having bias, and what are some other methods to prevent biases? 
5. For LLMs, we often saw from previous papers that the performance can depend on the prompting template, or how much context you give in the prompt, making the model performance seem 'unstable'. How is the faithfulness of LLMs being measured? 
6. The performance of the append explanation processor architecture seems to be better than the others in both the in-domain and out-of-domain evaluations. What could be the reason here? apparently more information on all three labels seem to be useful for LLMS, but they could just be learning biases?
7. In the in-domain evaluation, they used only the SemBERT model for comparison. Its not immediately clear why they chose 2 as the baselines (other is ETPA). ALso why only SemBERT? Are these two enough? what other kinds of models would have provided a better evaluation?
8. When using MNLI to test NILE's generalization capability, they use Dev (matched) and Dev-mm (mismatched). What are the differences of these two dev sets?
9. Are the definitions for fatifhfullness and robustness identical? Or is there any difference? Do you think these parameters are the right choice for the problem? What else can be measured?

# Team B

> Liyan Tang, Yifan Peng, Yanshan Wang, Ying Ding, Greg Durrett, and Justin Rousseau. 2023. [Less Likely Brainstorming: Using Language Models to Generate Alternative Hypotheses](https://aclanthology.org/2023.findings-acl.794). In Findings of the Association for Computational Linguistics: ACL 2023, pages 12532–12555, Toronto, Canada. Association for Computational Linguistics.


## Summarizer
(Mayank Singh, by Tuesday)

(Summary of the paper, see [[Teams and Role Assignments|Paper-Discussion-‐-Roles]])

### Introduction
- The authors build a system to output less likely consequences of given scenarios.
- 'Less likely' can have two meanings:
  - Events that are likely to happen but less likely compared to other events.
  - Events that are impossible but become likely if there is a change in the circumstances.
- The system 'Brainstorm' is a text generation framework that generates possible outcomes when given a scenario. The authors utilize an indicator variable to tell their system when to generate a likely vs a less likely event.
-  They use two commonsense reasoning datasets for evaluation and also, build a brain MRI reasoning dataset to evaluate their system with the help of a neurologist.

### Problem Setting
- Given a premise x = "Tom goes to the gym every day", the authors want to generate a likely outcome like "he becomes healthy" and a less likely outcome like "he gets promotion" depending on a provided indicator variable.
- "Less likely" means less likely event by human standards. For the model, it is still a likely outcome given the indicator.

### Methodology
- The authors optimize for three objectives:
  - Cross Entropy Loss - This is the standard maximum likelihood estimation loss for next token prediction.
  - Margin Loss - With this loss, they want to assign a lower probability to a human reference output if the indicator is flipped compared to the assigned probability when the indicator was the original value.
  - Similarity Loss - The goal of this loss is to teach the model the relationship between an indicator and its matching human reference y by contrasting it with human references for the other indicator. When contrastive hypotheses examples aren't available, the authors modify this loss to only work with encoder representations.
- The final training objective is a linear combination of the above mentioned losses. They call their new model "Brainstorm". They also train a second model Brainstorm' when contrastive examples aren't available that uses the modified similarity loss mentioned above.
- Baselines -
  - Training-time methods - These methods depend on some logic during training-time to control output generation.
    - MLE and MLE-LL - Models trained with only the standard cross-entropy loss. MLE is trained on both 'likely' and 'less likely' events depending on an indicator variable. MLE-LL is only trained on "less likely" events data.
    - Quark - The current state-of-the-art method. It consists of an LM that is trained to generate text with fewer undesirable properties with the help of a reward function.
  - Decoding-time methods - These methods depend on changing the probability of generated text to match some constraints.
    - DExperts - This method combines the logit probabilities of multiple models to modify the probabilities of output tokens.
    - CD (Contrastive Decoding) - Two models - one trained on 'likely' events and the other trained on 'less likely' events are combined to factor out the tendency of the model trained with 'less likely' events to generate 'likely' events.

### Experimental Settings
- Commonsense Reasoning
  - ART - This dataset tests abductive reasoning skills. Each instance in the dataset consists of two observations O1 and O2 where O2 follows O1 and, a likely and a less likely event which happen between the O1 and O2. The goal is to generate a likely event given O1 and O2.
  - E-CARE - This dataset tests causal reasoning skills. Each instance consists of a premise, a likely and a less likely event, and a causal explanation of the likely event. The goal is pick the likely event of the two provided events, and provide an explanation for the choice.
- In this paper, the authors ask their models to generate "less likely" events given the instances from the two datasets and then, calculate the fraction of the outputs that are actually "less likely". The outputs are evaluated by humans for "likeliness".
- MRIInterpret
  - The authors also create a dataset from radiology reports where each instance consists of the findings from a report and a likely or less likely interpretation of those findings. The authors use phrases such "likely represents", "consistent with", "unrelated to" to identify findings that likely or less likely.

### Evaluation
- Automatic Evaluation -
  - They do automatic evaluation by training an LM (DeBerta) to predict whether a given hypothesis is likely or less likely given the premise.
  - Based on the results, the authors have some findings:
    - MLE-LL baseline which is trained only on "less likely" hypotheses, outputs "likely" hypotheses half the time. 
    - The two new losses introduced in this paper help the trained model "Brainstorm" achieve high fractions of less likely hypotheses without losing out on text quality.
    - The authors combine MLE-LL and Brainstorm with decoding-time methods CD and DExperts. They find worse text quality (measured via model perplexity).
    - Quark seems to beat the authors' model on both the datasets. To show the value of their model, the authors conduct human evaluation and show that their model generates higher quality outputs.
- Human Evaluation -
  - The authors evaluate 100 outputs from each model for relevancy and fluency with the help of crowd-workers. The relevancy criteria has five categories - Likely, Less likely, Contradictory, Repetition, and Irrelevant.
  - The authors claim to generate much more "less likely" outputs compared to other methods on both datasets. This is true for the E-CARE dataset but their model's (Brainstorm's) "less likely" fraction is slightly less than Quark on the ART dataset.
  - "Likely" Hypotheses - On the ART dataset, Quark and Brainstorm generate much less "likely" hypotheses compared to MLE-LL. However, they generate the same amount of "likely" hypotheses on E-CARE.
  - "Repetition" Hypotheses - On the ART dataset, Quark and Brainstorm generate half as much "repetition" hypotheses compared to MLE-LL. On E-CARE, the "repetition" hypotheses are much more and Brainstorm isn't as effective in reducing such hypotheses compared to Quark.
  - "Contradictory" Hypotheses - On the ART dataset, Quark model generates a significant amount of contradictory hypotheses (51%). However, the Brainstorm model isn't far at 41%.
- Human Evaluation on MRIInterpret -
  - The authors evaluate the outputs of MLE, MLE-LL, and Brainstorm' on the instances from the MRIInterpret dataset. The evaluation is performed by a radiologist. The outputs are evaluated for relevancy under three categories - Likely, Less likely, and Irrelevant. The Less likely category is further subdivided into - low, medium, and high matches depending on the rarity of the diagnosis.
  - The authors compare their models' outputs with human references and find that most human references are classified as high or medium match under the less likely category. Brainstorm' tends to output more hypotheses in the medium to low match subcategories of the same category. The model trained on all data (MLE) tends to output less irrelevant hypotheses as compared to the model that was only trained on less likely data (MLE-LL). 

### Conclusion
- Simply training on less likely data doesn't help generate less likely interpretations of MRI report findings. To this end, the authors propose a novel contrastive loss method and show that their new method is effective in generating less likely hypotheses for both daily commonsense premises and MRI report findings.

## Scribe
(MohammadHossein Rezaei, discussion from Tuesday by Wednesday, discussion from Thursday by Friday)

### Minutes from Tuesday, 01/16/2024
(Minutes of the discussion from Tuesday)

#### Presentation

- The paper is about answering questions in NLI tasks with high label accuracy and a faithful explanation of the decision.
- **Explanation's definition:** the rationale behind the decision.
  - The way they do the explanation is reasonable and provides an actual explanation.
  - Other papers: People get papers just by using a highlighter. The way they do this is by highlighting parts from both promise and hypothesis.
- Evaluate faithfulness in addition to accuracy.
- Their training dataset has the explanations for the correct label. This dataset can be used for other commonsense tasks. We have true statements that might be useful.
- The paper used GPT-2 to generate the explanations. They did not have access to newer versions of GPT by the time of the publication.
- This dataset can be used to generate true statements. The explanations for wrong labels are probably useless.
- The paper did a good job in what they did, especially Figure 1. The recipe is really about what they have in block S.
- **Q:** How did they generate explanations for instances that had the wrong labels during training?
  - ESNLI has explanations only for the correct label, and are not very complicated.
  - They just use whatever is available. You cannot have a correct explanation for a wrong label.
  - Project idea: Try to generate explanations for why this is not the correct label. Then build a processor that decides which of them makes more sense. Looks like other people have done this, this will be in discussion soon.
- The explanation for the wrong label might make sense. There is some evidence in Figure 1.
  - It is guaranteed to have non-sense explanations for the wrong labels.
- Previous work generates labels and then generates an explanation.
- The fundamental idea is that others have a tool to decide if an explanation is right or wrong.
- The architecture has an explanation generator (GPT-2 that generates text for each label), and the explanation processor to take a label and generate scores using three different strategies.
  - The loss is calculated after removing the separator token.
- It’s empirical which one is better, and the result shows that the append is the winner.
- We define a model as an architecture that has been tuned. **Q:** Do they use three different F_{ind}s or only one in the independent method? Why are they all labeled the same?
  - Since they did not use $x$, probably it’s only one model.
- You can make an argument for all three of the strategies if it's the winner. All three of them are justifiable.
- How do you test if the explanation is good or not? There is no reliable metric for that.
- Where is the proof of being faithful? There is no proof other than correct.
- If you think the dataset is small, just point out other papers with 100 samples for the reviewers.
- There should have been other models than SemBERT, it is unlikely that it has been the best model by that time.
- An ablation system removes a component to show that it is useful. This paper has two components and removing one obviously decreases the numbers. Half a page for free.
- 91.2 in the fourth column of Table 3 is very likely to be a typo as it makes the whole thing questionable.
- The goal of the paper seems not to be using explanations to make predictions but rather to come up with valid explanations for a label.

#### Discussion

- **Q1:** One reason the authors chose NLI as the task was due to its availability of the dataset. Are there other tasks in NLP that has human explanations annotated, and if so do those tasks also focus on the aspect of explainability? Which NLP tasks benefit from focusing on the faithfulness?
  - Sentiment analysis.
  - Explainability and faithfulness are important for any task not only classification.
  - For answering tricky questions (does this question have false assumptions? …) it might be useful to have an explanation like “Marie Curie did not discover Uranium” rather than “Marie Curie is not a human”.
  - Some LLMs do check for false assumptions.
- **Q:** The paper used generator GPT-2, should there be a focus on evaluating the faithfulness of LLMs?



### Minutes from Thursday, 01/18.2024
(Minutes of the discussion from Thursday)
- The brainstorming paper is focused on returning the less likely consequences, rather than the most likely. They focused on BrainMRI and common sense datasets.
  - Looks like they started with BrianMRI and worked on common sense later.
  - MRI is easier than commonsense because there are limited possibilities and you can list them.
  - The reviewers need to see results on known and publicly available datasets.
  - Publish your data for the sake of reproducibility
- Less likely means:
  - When something is less likely sequence of an event
  - When the less likely outcome is impossible but might be true if certain counterfactual assumptions hold.
    - If somebody gets into a car, the most likely next event is they start driving. But if there is no gas, they can’t drive.
- We are smart in this paper because we can generate (borderline random) output that might be true!
- Figure 1: If you generate anything that has “he” and “gym” can be true. Anything is fine as long as you don’t say something obvious.
  - It would have been better if it was still less likely but more credible.
- They are basically saying if you train a model with the less likely hypothesis, it will end up generating likely or irrelevant outputs.
- This trick can be used for anything, when it is doing something that you don’t like and you want to make it not doing it (force not to do it) you should use contrastive loss.
- Margin loss: Calculate the loss with the original and flip one.
- Positive, other negative, and hard negative examples. Are other negative the irrelevant ones?
  - This is probably from MRI where physicians labeled the data. It is also likely that it is coming from the corpora.
  - There could be multiple less likely diagnoses possible. If there are multiple of them, the physicians all agree that one of them is very unlikely (impossible).
- When using a dataset that is not so well known, you have to explain instead of just referring. Papers are supposed to be self-contained.
- They want to have very different representations of the one that you want and do not want to be.
- Table 1 is very informative and helps to understand if the models are comparable.
- Two types of evaluation:
  - Automatic using DeBERTa, accurate for 80-85%. PPL has nothing to do with content.
- They are willing to accept to lower less likely and double the contradiction. They generated half contradicting for ART. It is a problem that they have more contradictions.
- Human evaluation for the MRI dataset. They only had 1000 examples for evaluation.
- There is more potential for this work.



## Discussion Lead
(Reza (Rey) Sanayei, by Thursday before class)

(List of questions to be discussed about the paper. The Discussion Lead can also upload materials to be used (e.g., slides))


### Additional papers on the topic

(List of any papers or resources that the Discussion Lead used to prepare or plans to discuss, including short summaries)

1. (Citation)

   Short summary: (Short summary of the paper / resource)

