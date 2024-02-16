See [[schedule|Paper-Discussion-‐-Schedule]] and [[roles|Paper-Discussion-‐-Roles]].

# Reading List

## Background
These are papers and other resources that will help understand and frame the research topic. This readings are optional but provide context to understand the "interesting papers" listed below. 

All these papers will help you think about (a) whether having a single "ground truth" makes sense and (b) how to deal with disagreements:

1. Barbara Plank. 2022. [The “Problem” of Human Label Variation: On Ground Truth in Data, Modeling and Evaluation](https://aclanthology.org/2022.emnlp-main.731). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 10671–10682, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.

1. Matthias Orlikowski, Paul Röttger, Philipp Cimiano, and Dirk Hovy. 2023. [The Ecological Fallacy in Annotation: Modeling Human Label Variation goes beyond Sociodemographics](https://aclanthology.org/2023.acl-short.88). In Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 2: Short Papers), pages 1017–1029, Toronto, Canada. Association for Computational Linguistics.

1. Mor Geva, Yoav Goldberg, and Jonathan Berant. 2019. [Are We Modeling the Task or the Annotator? An Investigation of Annotator Bias in Natural Language Understanding Datasets](https://aclanthology.org/D19-1107). In Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing and the 9th International Joint Conference on Natural Language Processing (EMNLP-IJCNLP), pages 1161–1166, Hong Kong, China. Association for Computational Linguistics.

1. Aida Mostafazadeh Davani, Mark Díaz, and Vinodkumar Prabhakaran. 2022. [Dealing with Disagreements: Looking Beyond the Majority Vote in Subjective Annotations](https://aclanthology.org/2022.tacl-1.6). Transactions of the Association for Computational Linguistics, 10:92–110.

1. Kaitlyn Zhou, Su Lin Blodgett, Adam Trischler, Hal Daumé III, Kaheer Suleman, and Alexandra Olteanu. 2022. [Deconstructing NLG Evaluation: Evaluation Practices, Assumptions, and Their Implications](https://aclanthology.org/2022.naacl-main.24). In Proceedings of the 2022 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies, pages 314–324, Seattle, United States. Association for Computational Linguistics.

   Short Summary: Unusual paper for an NLP conference, but full of insights.
      > Combining a formative semi-structured interview study of NLG practitioners (N=18) with a survey study of a broader sample of practitioners (N=61), we surface goals, community practices, assumptions, and constraints that shape NLG evaluations, examining their implications and how they embody ethical considerations.

1. Kiril Gashteovski, Mingying Yu, Bhushan Kotnis, Carolin Lawrence, Mathias Niepert, and Goran Glavaš. 2022. [BenchIE: A Framework for Multi-Faceted Fact-Based Open Information Extraction Evaluation](https://aclanthology.org/2022.acl-long.307). In Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 4472–4490, Dublin, Ireland. Association for Computational Linguistics.

   Short Summary: A (tremendous?) effort to annotate all possible valid extractions (?). What do you prefer, to annotate all possible valid answers (== manual effort) or to figure out (automatically) whether a prediction is correct?

## Interesting papers to be discussed
These are the main papers to be discussed. Teams will choose two papers from this list. Teams may also suggest additional papers to the instructor to be added.

1. Jannis Bulian, Christian Buck, Wojciech Gajewski, Benjamin Börschinger, and Tal Schuster. 2022. [Tomayto, Tomahto. Beyond Token-level Answer Equivalence for Question Answering Evaluation](https://aclanthology.org/2022.emnlp-main.20). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 291–305, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.(Citation to a paper)

   Short Summary: Whoever the presenter for Team A is, please choose this paper. There are multiple valid answers to a question and not all are the same. Yet how can we tell whether a predicted answer is correct if it doesn't match the ground truth (the ground truth only includes one answer!)

1. Esin Durmus, Faisal Ladhak, and Tatsunori Hashimoto. 2022. [Spurious Correlations in Reference-Free Evaluation of Text Generation](https://aclanthology.org/2022.acl-long.102). In Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 1443–1454, Dublin, Ireland. Association for Computational Linguistics.

   Short Summary: Reference-free evaluation (== no ground truth necessary) sounds great, but is it good enough? Can we make it better?

1. Fangyuan Xu, Yixiao Song, Mohit Iyyer, and Eunsol Choi. 2023. [A Critical Evaluation of Evaluations for Long-form Question Answering](https://aclanthology.org/2023.acl-long.181). In Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 3225–3245, Toronto, Canada. Association for Computational Linguistics.

   Short Summary: Analysis of evaluation in question answering when answers are long. Makes an argument (based on expert opinions) that correctness is not enough: factuality and completeness provide more information.

# Paper Choices
## Team A choice

(Team A will choose a paper from "Interesting papers to be discussed" by the Tuesday before)

> Jannis Bulian, Christian Buck, Wojciech Gajewski, Benjamin Börschinger, and Tal Schuster. 2022. [Tomayto, Tomahto. Beyond Token-level Answer Equivalence for Question Answering Evaluation](https://aclanthology.org/2022.emnlp-main.20). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 291–305, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.

Justification: We are interested in evaluation when multiple answers are correct and could be different from the ground truth.

## Team B choice

(Team B will choose another paper from "Interesting papers to be discussed" by the Thursday before)


> Esin Durmus, Faisal Ladhak, and Tatsunori Hashimoto. 2022. [Spurious Correlations in Reference-Free Evaluation of Text Generation](https://aclanthology.org/2022.acl-long.102). In Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 1443–1454, Dublin, Ireland. Association for Computational Linguistics.

Justification: We are interested on spurious correlations in reference-free evaluation which offers a fresh perspective on assessing text generation quality without direct comparison to a human-written reference.


# Team A

> Jannis Bulian, Christian Buck, Wojciech Gajewski, Benjamin Börschinger, and Tal Schuster. 2022. [Tomayto, Tomahto. Beyond Token-level Answer Equivalence for Question Answering Evaluation](https://aclanthology.org/2022.emnlp-main.20). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 291–305, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.

## Summarizer
(Urvika Gola, by the Thursday before)
### 1. Problem Statement:
The problem lies within the calculation of accuracy of question-answering (QA) systems. The answer by the system/model is compared with the correct answers for each question. But this list is made by humans, it’s finite and it can't include every possible way to correctly answer the question. Due to this, a problem arises when the system might give a right answer but it’s not on the list of correct answers annotated by humans. Because of this, the system might seem like it's not performing as well as it actually is.

### 2. Solution?
To try to fix this problem, there are ways beyond just checking if the answer matches exactly (Exact Match or EM). They use rules or a way of scoring based on how many of the words in the system's answer match words in the correct answer list (token-level F1). These methods help recognize more correct answers, but there's still room for improvement in accurately measuring how well QA systems are doing.

### 3. Goal of the Paper:
Authors present a detailed study that uses both 1) conceptual and 2) data-driven analysis to look into the problems with current methods of checking if answers from question-answering systems are similar based on their individual words. They're examining why these methods might not be good enough at deciding whether different answers are essentially the same.

Steps the authors took to address the limitations of current methods:

#### 3.1 Answer Equivalence (AE): 
AE is about accepting answers that are either equivalent to or an improvement on a given reference answer. This approach recognizes that there can be multiple correct ways to answer a question, some of which might even provide better clarity or information than the original answer considered as the standard.

#### 3.2 Data: 
They collected over 23K human evaluations for answers produced by various QA systems on the SQuAD dataset. It helped to evaluate how well current F1 evaluation measures are capturing the true effectiveness of QA systems.

#### 3.3 BERT Matching (BEM) Measure: 
We know that collecting human evaluations (AE annotations) for every model is expensive, they propose a new measure using a BERT matching (BEM) measure to estimate answer equivalence. This task is simpler than answering questions directly, and authors found BEM to be more effective than F1 at approximating AE. BEM also provides a closer match to human judgments about QA system performance.

#### 3.4 Practical Application: 
The authors demonstrate the usefulness of their AE and BEM concepts in creating minimal accurate prediction sets. This application involves determining the minimum number of predicted answers needed to maintain high accuracy. Their methods significantly reduce the required number of answers—by up to 2.6x compared to traditional methods.

##### For example:
Previously (without author’s methods), you might have to look through a list of humanly annotated answers (lets say 10) to find a correct one to have accuracy of 90% sure you have the correct answer. But with the methods proposed by the authors (AE and BEM), you might only need to look through about 4 answers to achieve the same level of confidence. This reduction means the new method is more efficient at identifying which answers are truly helpful, allowing to find the correct answer faster and with less effort.

#### 3.5 Limitations of the F1 Measure: 
The result of performing human evaluation was that F1 score is giving a misleading sense of accuracy (a "false impression of graduality") and not accounting for how the relevance of an answer might depend on the specific question being asked.

##### 3.5.1 False impression of graduality? 
Misleading incremental improvement of F1 measure, because F1 score can make it appear as if answers are progressively getting better or closer to the "correct" answer in a linear or gradual way, based on how many tokens match between the predicted answer and the gold answer. However, this might not accurately reflect the true accuracy. Some answers might be fundamentally correct or more informative even if they don't match as many tokens (as mentioned in Problem Statement). This graduality implied by the F1 score doesn't necessarily correspond to real improvements in answer quality from the perspective of what's actually useful to a user.

### 4. Summarizing Author's Contributions:
#### 4.1 Defining the answer equivalence (AE) task:
They introduced answer equivalence (AE), which is a new way to consider whether different answers to the same question can be seen as equally correct or even better than a reference answer. This approach acknowledges the complexity and variability of natural language and the fact that there can be multiple valid ways to answer a question.  A candidate answer that improves over the reference by either removing misleading or irrelevant information, or adding more relevant information, should receive full credit.

#### 4.2 Releasing a large dataset with AE annotations:
They compiled and made available a large dataset that includes over 23K human judgments on answers generated by QA systems. 

#### 4.3 A data-driven analysis of the shortcomings of EM and F1 as evaluation measures for QA:
Through detailed examination of their dataset, they highlighted the limitations of existing evaluation measures like Exact Match (EM) and F1 score. Their analysis shows where these measures fail to capture the true effectiveness of QA systems in providing valid answers. 
Limitations of EM and F1 include: 
##### 4.3.1 Strictness:
EM is often too strict, especially when only a few gold answers are available. (eg. Napoleon’s vs Napoleon)
##### 4.3.2 Granularity:
Both EM and F1 do not distinguish between significant and insignificant span differences. (eg. Infrequent rain vs rain)
##### 4.3.3 Assessment of numbers and units:
Answers can be equivalent when they express identical values in different units. (eg. 50–140 cm 0.5–1.4 m)

#### 4.4 learned AE measure (BEM) that better correlates with human judgments and enables practical improvements for QA-based applications:
They developed a new measure, based on BERT called BERT matching (BEM) measure, to approximate the task of determining answer equivalence. This measure has been shown to align more closely with human judgment than traditional measures, indicating it is a more accurate tool for evaluating the performance of QA systems.


### 5. Rating Task:
The Rating Task involves a systematic approach to evaluate the equivalence of answers provided by QA systems. 
- Setting Up the Task: Raters are shown a question, the context from which the question is derived (typically a Wikipedia article), a reference answer (the "first answer"), and a candidate answer (the "second answer").
- Questions Asked to Raters: They assess the candidate answer by answering several yes/no questions like:
- Is the second answer completely different from the first answer? If "yes," the evaluation stops.
- Would using the second answer in place of the first answer convey at least the same information? This includes not leaving out any important details or adding misleading information. If important information is added or unnecessary information is removed in the second answer, it still qualifies as conveying the same information.
- Does the second answer add misleading or excessive information? If "yes," the evaluation ends, and further questions are not considered.

The goal of this task is to identify whether the candidate answer can be considered equivalent to the reference answer, based on its ability to convey the same core information without introducing inaccuracies or omitting crucial details. This approach allows for a more accurate evaluation of answers, recognizing that different phrasings can still accurately answer the question.

### 6. Results:
#### 6.1 Classification Accuracy of BEM:
The BEM model showed high accuracy and correlation with human judgment across different QA systems. On the AE test set, BEM achieved an accuracy of 89.66% 
#### 6.2 Comparison of Metrics on Full Dev Set: 
The authors compared different metrics (EM, F1, BEM, and human judgment) across QA models like BiDAF, XLNet, and Luke. For XLNet, the comparison showed accuracies of 88.60% (EM), 94.15% (F1), and 96.00% (BEM) against human judgment at 96.67%. This illustrates BEM's closer alignment with human judgment.
#### 6.3 Creating Minimal Prediction Sets: 
To achieve a 90% accuracy target using SQuAD labels required an average of 11.31 answers per set, while incorporating AE labels reduced this to only 4.31 answers. 

## Presenter
(Oghenevovwe Ikumariegbe by Tuesday before class) \
Annotated paper: [tomato-annotated.pdf](https://github.com/eduardoblanco/csc696H-Spring24/files/14270286/tomato-annotated.pdf) \
[Additional info](https://colab.research.google.com/drive/1Jxvvfvs45gTNcRRJYbXRBal2cyWjzFYy?usp=sharing)

## Discussion Lead
(Saiful Islam Salim, by Tuesday before class)

(List of questions to be discussed about the paper. The Discussion Lead can also upload materials to be used (e.g., slides))

1. Why do we need the context if questions-answers pair already has the highest accuracy? (Ref. Table 3)

2. What are the practical improvements enabled by BEM for QA-based applications? Could there be other ways to measure answer equivalence beyond BEM?

3. How does BEM correlate with human judgments (Table 8 and Figure 2) compared to traditional metrics? Is there a way to incorporate more nuanced human judgments (for example, more detailed descriptions in the context of the QAs) into the evaluation process?

4. What are the computational requirements for implementing BEM, and how might this impact its use in resource-constrained environments?

5. Could the paper's methodology be applied to other types of evaluation metrics beyond question-answering? Is there potential for integrating BEM with other evaluation metrics to create a more comprehensive evaluation framework?

6. How might biases in the training data affect the performance of BEM? What are the potential limitations or drawbacks of BEM?

7. How might the dataset for measuring answer equivalence be expanded or refined in the future? How can the proposed methods be adapted for different languages or domains? 



# Team B

> Esin Durmus, Faisal Ladhak, and Tatsunori Hashimoto. 2022. [Spurious Correlations in Reference-Free Evaluation of Text Generation](https://aclanthology.org/2022.acl-long.102). In Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 1443–1454, Dublin, Ireland. Association for Computational Linguistics.

## Summarizer
Bhavya Sharma

### 1. Introduction
- Reliable automated evaluation metrics are crucial for the rapid development of better NLG systems.
- Recent proposals of reference-free evaluation metrics aim to assess the quality of generated outputs without needing human references, showing high correlations with human evaluations.
- It examines reference-free evaluation metrics for text summarization and dialog generation, revealing a potential overreliance on spurious correlations like word overlap, length, and perplexity.
- This reliance on spurious correlations may explain robustness issues observed in recent works, despite high correlations with human judgments reported.
- Analysis of reference-free faithfulness evaluation metrics shows that spurious correlations lead to errors in model selection and development. Word overlap, a spurious correlate, performs similarly to recent metrics in system-level ranking.
- Learned metrics perform poorly in ranking systems that are both abstractive and faithful, indicating a need for metrics not overly dependent on word overlap for faithfulness prediction.
- Investigating a mitigation strategy through adversarial training to avoid spurious correlates, the study finds it leads to a more robust metric, especially in ranking between abstractive and faithful systems, where existing metrics fail.

### 2. Reference-free Evaluation of Text Generation
- Reference-free evaluation metrics are used to score the quality of text output without comparing it to a reference text.
- Such a metric, F(x, y), evaluates an output sequence y based on an input sequence x, aiming to reward desirable attributes like the faithfulness of a summary.
- Challenges exist in measuring these metrics' quality, often assessed by how well they correlate with human judgments H(x, y).
- Example-level evaluation involves computing correlations between human judgments and metric scores on specific examples to test the metric's effectiveness.
- System-level evaluation looks at the metric's ability to rank different models accurately, matching human evaluations across model pairs.
- Both evaluation types can be influenced by the distribution of examples or systems used in the assessment.
- A spurious correlate is an attribute that correlates with human judgment in the evaluation set but not in carefully constructed test set, leading to misleading evaluation results.
- A metric is considered spuriously correlated if it aligns closely with human judgment in the evaluation phase but not in the test phase, and still correlates with the spurious attribute in the test phase.

### 3. Example-level Analysis of Learned Evaluation Metrics
- Examines Spearman correlations at the example-level between human judgments and reference-free evaluation metrics designed for summarization and dialog generation tasks.
- It compares these metrics with simple measures like word overlap, length, and perplexity to evaluate if the metrics offer improvements over these basic indicators and, it investigates the extent to which the proposed metrics are associated with these spurious measures.

#### 3.1 Faithfulness Evaluation in Text Summarization
- Development of Faithfulness Metrics -  New evaluation metrics like FactCC and DAE were developed to address unfaithfulness issues in text summarization models, where generated summaries often include inconsistent information not found in the source.
- Limitations of Reference-Based Metrics - Traditional reference-based metrics fail to capture the consistency errors between source texts and summaries, motivating the shift towards specialized faithfulness evaluation.
- Comparison with Spurious Correlates -  Despite their sophistication, learned metrics such as FactCC and DAE were compared to simple measures like word overlap (specifically coverage and density), revealing potential overreliance on spurious correlates.
- Performance of Learned Metrics vs Simple Measures -  The analysis showed that simple spurious correlates could achieve similar, if not better, correlation with human judgments than more complex, trained metrics, indicating a need for improvement in capturing true faithfulness.

#### 3.2 Learned Metrics for Dialog Generation
- Dialog generation evaluation has shifted towards reference-free metrics due to poor correlation of reference-based metrics with human judgments.
- DialogRPT and MAUDE are models designed for evaluating dialogue response quality without reference texts, with DialogRPT predicting human feedback types and MAUDE using pre-trained BERT to encode utterances and score responses.
- USL-H and MNLI+Adv focus on decomposing response quality into aspects or evaluating groundedness (consistency with external context), respectively, aiming for higher correlation with human judgments.
- Reference-free metrics are compared against spurious correlates like perplexity (PPL), length, and combinations thereof, revealing that these simple measures can sometimes perform similarly to or better than sophisticated learned metrics in correlation with human scores.
- Results indicate that while learned metrics show promise, they often correlate more with spurious correlates than with human judgments, suggesting an overreliance on these non-essential factors and highlighting the need for further research to distinguish genuinely effective evaluation metrics.

### 4. Learned Metrics in System-level Evaluation
#### 4.1 Pairwise Ranking of Systems
- The example-level analysis shows that learned evaluation metrics for text generation often have worse correlations with human judgments than simple spurious correlates like density and coverage.
- It then extends to system-level rankings, particularly focusing on faithfulness across 16 summarization systems, utilizing human evaluation data to assess the accuracy of these metrics in ranking systems.
- Initial findings at the system level confirm the example-level concerns: spurious correlates such as density perform comparably to, if not better than, learned metrics like FactCC and DAE in ranking accuracy.
- The more detailed analysis within a specific group of systems—AF summarization systems reveals that both learned and spurious metrics struggle, with significantly lower ranking accuracy for these high-quality systems, indicating a challenge in effectively evaluating the most advanced summarization models.

#### 4.2 Results
- Overall Performance -  Faithfulness metrics like FactCC and DAE perform well in general pairwise ranking accuracy but do not outperform the spurious correlate of density in overall accuracy.
- Challenges within AF Group- When focusing on the AF group—systems that are both abstractive and faithful—density becomes an inadequate measure, and the performance of learned metrics significantly decreases. This drop is attributed to the spurious correlation of these metrics with density.
- Importance of Diverse System Analysis- The results emphasize the necessity of evaluating metrics across various system distributions. Although DAE and FactCC seem effective at a glance, a deeper look reveals their inadequacy in ranking the most advanced and relevant group of systems—AF systems.
- Adversarial Training Success- An adversarially trained metric shows notably better performance in ranking AF systems compared to FactCC and DAE, indicating its effectiveness in overcoming the reliance on simple spurious measures like word overlap.

### 5. Adversarial Model
Learned metrics for evaluating text generation faithfulness were overly dependent on spurious correlates like density rather than aligning with human judgments, particularly at the example-level. This dependency extended to system-level analyses, where learned metrics failed to surpass the performance of density in ranking faithfulness across systems. Addressing the challenge of reducing reliance on these spurious correlates, the authors employed an adversarial training approach. They adapted a model to not only predict faithfulness but also to ensure its internal representations were poor predictors of density, effectively minimizing the influence of this spurious correlate. Utilizing an Electra model fine-tuned in this adversarial setup, they observed a marked improvement. The adversarially trained model demonstrated a significantly lower correlation with density and outperformed both the original FactCC and DAE models in ranking systems within the crucial abstractive faithful (AF) group, as well as in overall system rankings. This advancement suggests that it's indeed feasible to develop evaluation metrics for text generation that are less dependent on spurious correlates, achieving more reliable assessments of system faithfulness.

### 6. Related Work
The existing research on evaluation metrics has largely focused on reference-based metrics, highlighting issues such as sensitivity to outliers, the impact of uninformed use on deployment decisions, and robustness problems where automated metrics might overrate machine-generated texts over human-written ones. Critics have analyzed these metrics within various contexts, including machine translation and text summarization, across different datasets and application scenarios. In contrast, this work shifts attention to learned, reference-free evaluation metrics for summarization and dialog generation, particularly examining the role of spurious correlates in these evaluation tasks. Recent studies have assessed the effectiveness of reference-free metrics, but this research differentiates itself by explicitly investigating spurious correlations, suggesting they significantly affect metric robustness. Through initial findings, it proposes that addressing these spurious factors could lead to the development of more reliable evaluation metrics.

### 7. Conclusion 
The limitations of current reference-free evaluation metrics in summarization and dialog generation, demonstrating their inability to outperform simple spurious correlates and inadequacy in system-level rankings, particularly for state-of-the-art abstractive and faithful systems. It underscores the need for future metric development to consider evaluation data distribution, suggesting robustness tests across different systems and emphasizing large-scale human evaluation datasets for comprehensive metric analysis.

## Scribe
(Jacob Quintero, discussion from Tuesday by Wednesday, discussion from Thursday by Friday)

### Minutes from Tuesday, 01/16/2024
# Tuesdays Meeting Notes

## Paper: TTT

- Asymmetric notion of answers equivalence:
  - Confusing choice of words, later clarified in Section 2.2
- Token F1 is not enough 
- The data might be inconsistent because annotating is too expensive 
- Model interpretability is a problem, how can you compare which between two models is better because answer sets are too large for any model
- A project idea: Their model makes a task of how close two answers are equivalent, but it would be better to have that number and an interpretation
- We don’t know what fused-head construction is: noun phrase where the head noun is missing and is said to be “fused” with its dependent modifier
- Def 3.1: (ii) is very ambiguous, it is later shown in the process bit thee guidelines are not enough
  - Here they kept repeating themselves, too long for what they are describing
- In 3.1 “For XLNet predictions we collect up to 4 annotations’ confusing where annotations are coming from. 
  - Clarified, discussion about whether for one question are 4 people being asked to annotate?
  - If it is this then they need to show inter-annotator agreement
- All the models that they use are old, is that okay?
  - State of the art models can already answer Squad questions very accurately
  - They define success as having models that correlate with human labels
  - Or does that metric still work with other datasets
- Why do they use BERT?
- Is it beneficial to have smaller models, maybe they tried BERT first and it solved the problem so they didn’t use anything else.
- In other similar harder tasks have other test metrics but their model would probably perform worse because the answers they look at are only extracted answers from the context, in other tasks, the answer could come from anything.
  - Project: How do we define success when the answer comes from anywhere or for questions that have no answer
- Figure 1: The chart shows that the problem is not solved. Inconsistent between reporting F1 as a percentage or float
- Table 3: Do the numbers show that the context harms or is not helpful, 
  - Empirically they show that the context is not useful but only in this case and how they use it.
  - If you work with a harder QA dataset, then context might be more helpful, 
  - Project: Use a harder dataset that shows if context is necessary.
- They mention BERTScore which is a sim score between text, obviously does worse.
- Table 4: What is BEM symmetrized, 
  - Also what is F1 tuned, Answer: Changing the threshold for binary classification to be optimal.
- Table 7: which column is better 1 or All
- Table 6: Shows that F1 and EM are not that bad actually even though they trash it. They both show roughly the same correlation to human. 
- The metric will not work with other languages or other domains, why does this happen? Kind of obvious no reason to believe it would work.

### Minutes from Thursday, 01/18.2024
(Minutes of the discussion from Thursday)
# Meeting notes

- Anything that generates text (rather than extracting) a reference-free means that generated text has no gold label, i.e., the task is to test if something is correct without having a ground truth.

- Some confusion on the notation of H(x,y) on why they need to use function notation when all they are doing is asking a human to give a score.

- Argument: the automatic metrics such as perplexity are 

- Example-based evaluation: give an example to both a human and a model and get the correlation to the human.

- System-based

- Section 3 title does not make sense.

- Density is basically coverage at the sequence level, how much of the context is in the answer.

- Figure 1: Word-overlap (coverage and density) does about the same as Models (DAE and FastCC), so these baselines are good enough.

- Some questions on what is perplexity?

- Table 2: What is the significance of combining 

- Figure 2: D-RPT is so bad
    - Maude does a better job 
    - USL-H does even better
    - All this hard work was for nothing as PP+L does way better.

- Some people think that the whole range of a y needs to be shown.

- Why these datasets? Probably because these datasets already have human evaluations. Then they just use some automatic metrics so they can show that they are not actually good.

- Figure 3: Again Coverage and density are better than learned models.

- Figure 4: What does it mean? 

- What is the best evaluation of evaluation is best, example-based, All pairs systems, or Within AF?

**BAD project Idea:**
```
                        ┌───────────────────────┐
DAE    ────────────────►│                       │
                        │                       │
                        │           NN          │
 PPL   ────────────────►│                       ├──────────► NUMBER
                        │                       │
Length ────────────────►│                       │
                        │                       │
                        └───────────────────────┘
```
**Better Project Idea:**
```
                        ┌───────────────────────┐
TEXT    ───────────────►│                       │
                        │                       │
                        │          DAE          │
SUMMARY    ────────────►│                       ├──────────► NUMBER
                        │                       │
                        │                       │
                        │                       │
                        └───────────────────────┘
```
Define loss so it does not correlate with length.

- Has there been any work in general that perplexity is correlated to human scores?
    - Do humans just score differently when fancier words are used?
    - Does comparing with humans makes sense?


## Discussion Lead
(Jay Schaffer)

(List of questions to be discussed about the paper. The Discussion Lead can also upload materials to be used (e.g., slides))


### Additional papers on the topic

(List of any papers or resources that the Discussion Lead used to prepare or plans to discuss, including short summaries)

1. (Citation)

   Short summary: (Short summary of the paper / resource)

