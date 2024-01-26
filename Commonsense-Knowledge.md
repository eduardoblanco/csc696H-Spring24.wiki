See [[schedule|Paper-Discussion-‐-Schedule]] and [[roles|Paper-Discussion-‐-Roles]].

# Reading List

## Background

These are papers and other resources that will help understand and frame the research topic. This readings are optional but provide context to understand the "interesting papers" listed below. 

1. Ernest Davis and Gary Marcus. 2015. Commonsense reasoning and commonsense knowledge in artificial intelligence. Commun. ACM 58, 9 (September 2015), 92–103. https://doi.org/10.1145/2701413

   Short Summary: High-level introduction to the topic, including a discussion of why the problem is difficult and unsolved. Plenty of nice thoughts without hype.

1. Lenat, Douglas B. "CYC: A large-scale investment in knowledge infrastructure." Communications of the ACM 38.11 (1995): 33-38. [paper](https://dl.acm.org/doi/abs/10.1145/219717.219745)

   Lenat, Douglas B., Mayank Prakash, and Mary Shepherd. "CYC: Using common sense knowledge to overcome brittleness and knowledge acquisition bottlenecks." AI magazine 6.4 (1985): 65-65. [paper](https://ojs.aaai.org/aimagazine/index.php/aimagazine/article/view/510/0).

   Short Summary: Cyc. The above are obviously old papers. Everybody has an opinion about Cyc and you should at least know what it is. Podcast [interview](https://www.youtube.com/watch?v=3wMKoSRbGVs) (for what is worth, some statements seem inaccurate to me), and [the company](https://cyc.com/).

1. Robyn Speer, Joshua Chin, and Catherine Havasi. 2017. "[ConceptNet 5.5: An Open Multilingual Graph of General Knowledge](https://arxiv.org/abs/1612.03975)." In proceedings of AAAI 31.

   Short summary: ConceptNet. Another classic. [Browse](https://conceptnet.io/) the knowledge base andd play with it with [HuggingFace](https://huggingface.co/datasets/conceptnet5) if you are going to use it (easy Python interface).

1. Sap, Maarten, et al. "Atomic: An atlas of machine commonsense for if-then reasoning." Proceedings of the AAAI conference on artificial intelligence. Vol. 33. No. 01. 2019. [paper](https://dl.acm.org/doi/10.1609/aaai.v33i01.33013027)

   Short Summary: Large effort to crowdsource commonsense (== human effort) knowledge. Think about what kind of knowledge is not in ATOMIC.

1. Liwei Jiang, Antoine Bosselut, Chandra Bhagavatula, and Yejin Choi. 2021. [“I’m Not Mad”: Commonsense Implications of Negation and Contradiction](https://aclanthology.org/2021.naacl-main.346). In Proceedings of the 2021 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies, pages 4380–4397, Online. Association for Computational Linguistics.

   Shore Summary: Enhances ATOMIC to include commonsense rules including negation. They also crowdsource. Think about what else you can do with commonsense and negation.


## Interesting papers to be discussed

These are the main papers to be discussed. Teams will choose two papers from this list. Teams may also suggest additional papers to the instructor to be added.

1. Raghav Jain, Daivik Sojitra, Arkadeep Acharya, Sriparna Saha, Adam Jatowt, and Sandipan Dandapat. 2023. [Do Language Models Have a Common Sense regarding Time? Revisiting Temporal Commonsense Reasoning in the Era of Large Language Models](https://aclanthology.org/2023.emnlp-main.418). In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, pages 6750–6774, Singapore. Association for Computational Linguistics.

   Justification: Some people appear to think that Large Language Models are super smart. This paper proves otherwise, at least when it comes to temporal commonsense reasoning. It has plenty of references and ideas about how to check if "model X has capability Y." An obvious topic of discussion is how to make models better.

1. Peter West, Chandra Bhagavatula, Jack Hessel, Jena Hwang, Liwei Jiang, Ronan Le Bras, Ximing Lu, Sean Welleck, and Yejin Choi. 2022. [Symbolic Knowledge Distillation: from General Language Models to Commonsense Models](https://aclanthology.org/2022.naacl-main.341). In Proceedings of the 2022 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies, pages 4602–4625, Seattle, United States. Association for Computational Linguistics.

   Justification: Rather than ask crowdworkers to write commonsense knowledge for us, we can get it from a Large Language Model if we are careful. Getting it from humans is fine, but it is tedious. On paper it is better to get it from a machine. But how can you trust what the model says? Doesn't the paper above claims that they are not good?

1. Zhou, W., Lee, D. H., Selvam, R. K., Lee, S., & Ren, X. (2020, October). Pre-training Text-to-Text Transformers for Concept-centric Common Sense. In International Conference on Learning Representations. [paper](https://openreview.net/forum?id=3k20LAiHYL2)

   Justification: Neat (and not too complicated!) pre-training (self-supervision) ideas to make LLMs more robust when it comes to commonsense. Coming up with better ways could be a project. Coming up with a more thorough evaluation could be a project too. Why only "concept-sentric common sense"? [Note: This is an ICLR paper, so we get to see the reviews and all the revisions.]


### More interesting papers

These papers are also interesting, but I think the three above will make a more productive discussion. They will be relevant if you choose to work on this topic for your project. All of them are doable project after we discuss the topic.

1. Xin Miao, Yongqi Li, and Tieyun Qian. 2023. [Generating Commonsense Counterfactuals for Stable Relation Extraction](https://aclanthology.org/2023.emnlp-main.344). In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, pages 5654–5668, Singapore. Association for Computational Linguistics.

   Short Summary: Commonsense knowledge, specifically counterfactuals, is beneficial to extract relations.

1. Yash Kumar Lal, Niket Tandon, Tanvi Aggarwal, Horace Liu, Nathanael Chambers, Raymond Mooney, and Niranjan Balasubramanian. 2022. [Using Commonsense Knowledge to Answer Why-Questions](https://aclanthology.org/2022.emnlp-main.79). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 1204–1219, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.

   Short Summary: Automatically generated commonsense is useful to answer why-questions. Also relevant to [[Answering-Tricky-Questions]]

1. Hyounghun Kim, Abhay Zala, and Mohit Bansal. 2022. [CoSIm: Commonsense Reasoning for Counterfactual Scene Imagination](https://aclanthology.org/2022.naacl-main.66). In Proceedings of the 2022 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies, pages 911–923, Seattle, United States. Association for Computational Linguistics.

   Short Summary: Generating commonsense from text is cool, but from text and images is cooler. Not only that, they actually reason about what would happen if something else happens (counterfactuasls). Also relevant to [[Language-and-Other-Modalities]]

1. Mehar Bhatia and Vered Shwartz. 2023. [GD-COMET: A Geo-Diverse Commonsense Inference Model](https://aclanthology.org/2023.emnlp-main.496). In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, pages 7993–8001, Singapore. Association for Computational Linguistics.

   Short Summary: Commonsense is not universal. The authors adapt methods to generate commonsense to be location-aware.

2. Wenting Zhao et al. 2023. [UNcommonsense Reasoning: Abductive Reasoning about Uncommon Situations](https://arxiv.org/pdf/2311.08469.pdf). Preprint.

   Short Summary: The idea is to generate a natural language text to explain an unexpected outcome given some context.


# Paper Choices
## Team A choice

(Team A will choose a paper from "Interesting papers to be discussed" by the Tuesday before)

> Peter West, Chandra Bhagavatula, Jack Hessel, Jena Hwang, Liwei Jiang, Ronan Le Bras, Ximing Lu, Sean Welleck, and Yejin Choi. 2022. [Symbolic Knowledge Distillation: from General Language Models to Commonsense Models](https://aclanthology.org/2022.naacl-main.341). In Proceedings of the 2022 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies, pages 4602–4625, Seattle, United States. Association for Computational Linguistics.

Justification: (Brief justification of the choice).

## Team B choice

(Team B will choose another paper from "Interesting papers to be discussed" by the Thursday before)


> Raghav Jain, Daivik Sojitra, Arkadeep Acharya, Sriparna Saha, Adam Jatowt, and Sandipan Dandapat. 2023. [Do Language Models Have a Common Sense regarding Time? Revisiting Temporal Commonsense Reasoning in the Era of Large Language Models](https://aclanthology.org/2023.emnlp-main.418). In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, pages 6750–6774, Singapore. Association for Computational Linguistics.

Justification: (Brief justification of the choice).


# Team A

> Peter West, Chandra Bhagavatula, Jack Hessel, Jena Hwang, Liwei Jiang, Ronan Le Bras, Ximing Lu, Sean Welleck, and Yejin Choi. 2022. [Symbolic Knowledge Distillation: from General Language Models to Commonsense Models](https://aclanthology.org/2022.naacl-main.341). In Proceedings of the 2022 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies, pages 4602–4625, Seattle, United States. Association for Computational Linguistics.

## Summarizer
(Rey Sanayei)

### 1. Introduction
  - Symbolic commonsense knowledge graphs have supplemented pre-trained language models with commonsense capabilities, enabling many downstream applications (e.g., interactive learning).
  - The Common pipeline for commonsense model construction is from–human–to–corpus–to–machine (commonsense models trained from human-authored knowledge graphs). High-quality, human-authored knowledge is expensive to scale. Thus, a cheaper yet effective alternative is highly sought after.
  - Main idea: Transfer knowledge from a large, general language model (the "teacher") to a smaller, more specialized commonsense model (the "student"). This pipeline goes from–machine–to–corpus–to–machine.
  - The authors show that their machine-generated corpus exceeds the human-generated corpus in scale, accuracy, and diversity for 7 commonsense inference types that the study has focused on.
  - The resulting commonsense model surpasses the human-trained equivalent while being smaller and more efficient. It is even more accurate in commonsense production than its teacher(GPT-3).

### 2. Overview and Key Findings
  - **Definition**: Knowledge Distillation = a method for compressing a large or complicated teacher distribution into a smaller/simpler student distribution. Knowledge is transferred to the student by encouraging it to match teacher predictions.
  - The ideal teacher is a commonsense expert, but GPT-3 can approximate such a teacher off-the-shelf via prompting. Thus, The paper calls this the loose teacher, where the knowledge is generated and transferred from GPT-3 without critically assessing correctness.
  - The authors introduce a critic model, a textual classifier learned from human judgments, to assess the correctness and confidence of the transferred knowledge.
  - **Findings**:
    1. Learning symbolic knowledge from language models can be framed as a symbolic extension of knowledge distillation.
    2. Symbolic knowledge distillation constructs a high-quality knowledge graph at scale (an effective critic model is vital).
    3. A critical teacher results in a higher quality student (quality matters).
    4. Critical teacher or not, a student can outperform the knowledge source.
    5. Machines can win over humans for automatic knowledge graph construction (in scale, quality, and diversity).

### 3. Machine-to-Corpus Verbalization
  - The process starts with using few-shot prompting a loose teacher (GPT-3) on the ATOMIC if-then corpus. The corpus links events to relations, so the goal is to generate a resulting inference.
  - The authors have used only 7 of the 23 relations in the corpus for their investigation.
  - **Verbalization** is applied to the data in 2 steps: generating underlying events, then full examples (inference given the event).
  - The resulting knowledge graphs were diverse both in lexical and information-theoretic measures. Furthermore, the manual qualitative assessment of the resulting corpora shows that although they are somewhat less acceptable by human ratings, their larger scale translates to a significantly higher number of accurate examples.

### 4. Making the Teacher More Critical
  - Since we need a robust teacher model to maximize the quality of the generated knowledge graph and resulting student model, the authors multiply in a critic model, resulting in a critical teacher product of experts.
  - Surprisingly, the filtered corpora have proportionally more diverse examples.

### 5. Corpus-to-Machine: Distillation
  - The final step is to train a compact model (GPT2-XL) on the generated natural language knowledge graph.
  - Surprisingly, the smallest student model outperforms its parent model.
  - While the critic-less student model is slightly outperformed by COMET 2022 (the model trained on human-authored graphs), the critic-enhanced models were able to surpass it.
  - For the on-demand inference task, where a single high-quality inference for some input event/relation is required, the resulted model COMET DISTIL is the best available model.
  - **Future work**: the feasibility of generation for other aspects of commonsense and knowledge (e.g., physical or temporal commonsense) needs to be studied.

### 6. Related Work
  - **Commonsense Knowledge Graphs (CKG)** were previously either generated manually (like ATOMIC) or were extracted using syntactic parses (TransOMCS ) or pattern matching (CausalBank). This paper offers a generative solution.
  - **Extracting Knowledge from LMs**: Previous works used models for automatic knowledge graph completion but trained the models on existing resources; this paper's corpora were generated without these. Other works mine commonsense knowledge directly from off-the-shelf LMs but lack in quality at scale.
  - **Knowledge Distillation**: While other works utilize knowledge distillation for generation, the work here is unique in distilling specific information from a general language model.
  - **Data Generation**: Manual data generation is expensive. Previous works on automatic generation were focused on extractive methods that scale but are noisy and limited in format. Some works try automatic data synthesis by fine-tuning LMs on existing labeled data but are limited by data quality.


## Presenter
(MohammadHossein Rezaei by Tuesday before class)

Here is the [annotated paper](https://github.com/eduardoblanco/csc696H-Spring24/files/14028735/2022.naacl-main.341.2.pdf) used to present.

## Discussion Lead
(Mayank Singh, by Tuesday before class)
- The paper is framed as Knowledge Distillation but the basic idea is simpler. They do further crowd-worker annotations for ATOMIC through GPT-3. The paper could have been framed as "ATOMIC expansion through GPT-3". But I guess this is a better way to sell the paper. As expected through automatic expansion, the quality isn't good so they apply a trick to improve this quality.
- What is the point of ATOMIC completion? Where does it help? There are no extrinsic evaluations in this paper.
- The authors only work with 7 relations from ATOMIC. Why? They say because they are causal. What are the other relations in ATOMIC?
- "Unfortunately Y is an exponential set, intractable to sum over in Eq 1. Kim and Rush (2016) address this problem by simply taking the mode of P_t over Y, truncating most of the teacher distribution to the most likely sequence and discarding information." Why do they mention the work of Kim and Rush? How is the sampling interpretation better/different?
- "This ability to select information is one explicit benefit of the sampling-based interpretation of Eq. 2: while Eq. 1 uses continuous logits over existing data, sampling gives discrete control over transferred information, by selecting which samples are elicited and used." Are you really sampling if you are selecting? Does the Eq. 2 still follow? What is the meaning of "Eq. 1 uses continuous logits over existing data"?
- "For the general language model GPT-3, We encourage domain/quality with prompting, and sample truncation (Holtzman et al., 2020)." Where are they doing this? Do they mention anywhere in the paper?
- "Using a Product of Experts (Hinton, 2002) between the loose teacher P_t_L and and the critic A(x), we define a critical teacher: P_t(x) ∝ P_t_L(x|p) · A(x)." What is p?
- The authors measure diversity using BLEU, entropy and unique tokens. Are there other methods to do this?  
- The key part in the paper is the critic model. If it wasn't there, the results were sub-par. Couldn't one build a critic model for ATOMIC20? "The resulting commonsense model achieves the most accurate commonsense KG completions." Is this true?
- They build a model to critic the output of the loose teacher. The new model is much smaller, but it's trained to detect errors. It's checking for logical misalignments, and implausible events. How does this model learn to detect implausibility, logical misalignments from human inputs? Could GPT-3 itself do the job? After producing the output, we could ask GPT-3 to critic itself.
- They ablate the critic model which is very nice. In Table 5, why does the random predictor have such a high average precision? 
- Diversity of filtered output
    - "One concern is that the critic may keep only similar “safe” examples, lacking novelty." Why would filtering only lead to safe examples?
    - "As we filter, we surprisingly observe proportionally more diverse examples." Why?
- "Some CKGs are automatically constructed: TransOMCS (Zhang et al., 2020a) extracts 18.48M tuples from syntactic parses and CausalBank (Li et al., 2020) extracts 314M cause-effect pairs by pattern-matching. In contrast, we generate commonsense." Is this true? Are they "generating" commonsense? Why are other methods not "generating"?
- "Yet, models are trained on existing resources; ATOMIC10x is generated without these." Is this a valid statement to make?

# Team B

> Raghav Jain, Daivik Sojitra, Arkadeep Acharya, Sriparna Saha, Adam Jatowt, and Sandipan Dandapat. 2023. [Do Language Models Have a Common Sense regarding Time? Revisiting Temporal Commonsense Reasoning in the Era of Large Language Models](https://aclanthology.org/2023.emnlp-main.418). In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, pages 6750–6774, Singapore. Association for Computational Linguistics.


## Summarizer
(Sarah Song, by Tuesday)

### 1. Introduction
- Temporal reasoning = awareness of time + understanding of time with respect to different events, actions 
- Enhancing temporal reasoning of language models is important : Natural language comprehension requires deep understanding of time, and having robust temporal reasoning can help performance on various downstream tasks
- Yet, no comprehensive analysis on benchmarking exists. 
- Paper proposes to do (1) Benchmarking : evaluate with 8 LMs on 6 datasets (2) Analysis across different temporal reasoning categories (3) Analysis of LLMs on temporal aspects 
- Research questions : General performance of LLMs on temporal commonsense reasoning, analysis on different temporal commonsense task performance, ambiguity / long time frames impact on performance 

### 2. Related Works
- Temporal Reasoning : Recent expansion in temporal reasoning -- new datasets to improve temporal understanding (NLI, QA), developing time awareness in training process, representations for LM, knowledge graphs 
- Benchmarking LLMs: Benchmarking done in various tasks, but temporal common sense is not yet explored 

### 3. Benchmark Setup
- Datasets and Tasks: 6 datasets that cover most of the temporal commonsense reasoning styles (Event Duration, Event Ordering, Frequency,  Stationary, Typical Time)
- Prompting techniques: Zero-shot, Few-shot, Chain-of-Thought(CoT), Code Prompts; to prompt Code Gen LM 
- Language Models: 
  - Models for in-context learning: GPT-J, GPT Neo, Llama, OPT 
  - Instruction find tuned models: FLAN-T5, BLOOMZ, Dolly
  - RLHF model: GPT-3.5
  - Code Generation LMs: SantaCoder, CodeGen2

### 4. Results
- Model-based analysis 
  - GPT-3.5 performs well, FLAN-T5 and BLOOMZ performs well : trained on larger dataset is likely to be reason, also previous studies shows multilingual LLMs are better at instruction following and in-context learning. 
  - Code Generation LMs : does not do well compared to normal text prompts.
- Prompt-based analysis: CoT helps in complex temporal reasoning tasks like BIG-bench.
- Temporal Task-based analysis
  - Event frequency, duration : Used MC-TACO dataset. LLMs perform well on these tasks
  - Event ordering : low performance, but improvement when CoT is used -> reasoning is required to successfully do this task
  - Stationary task : performance drop across all models, CoT prompting does not help
  - Typical Time : most difficult for all models, struggles with reasoning over exact timing.
- Temporal Aspect-based analysis
  - Future event reasoning is more challenging than past event reasoning: 200 random instances for past, future events were extracted from TimeDial dataset. Better performance on past events could be due to the fact that the training data contains more past events
  - Reasoning over longer timeframes show better performance: Extract 200 random instances from sec/min/hour/day/>day from TimeDial. Better performance with longer timeframes 
  - Reasoning over longer context is difficult: Based on # of words in context, extract 200 instances from TimeDial. Performance decreases as context length increases. 
  - Exact temporal expressions is more challenging than ambiguous ones: Extract 200 instances from MC-TACO of exact timings vs. ambiguous temporal expressions. Shows that models struggle reasoning over specific time periods. 
  - Multiple events ordering, state understanding is challenging: Extract 200 instances from MC-TACO dataset for each combination of (single/multiple) events and type of temporal reasoning. Models struggle at stationary and event ordering tasks when there are multiple events, compared to other temporal reasoning tasks. 

### 5. Comparison with Fine-Tuned models and Human Performance
- Human Evaluation: Use 100 random samples for TNLI, BIG-bench, TimeQA. 3 annotators created baselines. For other datasets, use existing human baseline. As result, except MC-TACO, most of the tasks show that human baseline outperforms LLMs substantially.
- Fine Tuned Model Baselines: For MC-TACO, the LLMs perform better than the fine tuned models (I wonder how this is possible, what are some characteristics of this dataset that causes the LLM to be better than doing task specific training?). For rest of the datasets, finetuned models excel the LLMs. 

### 6. Conclusion
- Identified areas that LLMs struggle : temporal state of events, precise timings, multiple temporal events, prediction of future events
- This benchmarking and analysis will help us have better understanding of the strength/weaknesses of the LLMs in temporal reasoning 




## Scribe
(Devesh Sawant, discussion from Tuesday by Wednesday, discussion from Thursday by Friday)
Note that **Q** is short for Question. **POV** is short for Point of view.

### Minutes from Tuesday, 01/23/2024
* What they call "_Knowledge distillation_" (fancy terminology) has been done some time ago – they use a language model as a classifier and they use some 10k samples for training instead of whole dataset. 
* Looks like they  tried this student learning teacher method but found the performance wasn't good enough so they tried to patch it by using a critic model later.
*  **"Low hanging fruit"** criticisms in paper:
   * Not  a knowledge graph, just generated text
   *  Symbolic means "reasoning with symbols" not just if then relation in ATOMIC.
   * Title is complicated with critic model but it is much simpler than that
   * Did not release the data/model on GitHub etc
   * Many typos/grammatical errors
   * Description like the 2.1 section is bit more complicated than was described. _eg_: sampling objective, critical teacher formula.
   * KL divergence/entropy terms not explained at all in the caption of table 3.
   * Table 4 – does not explain the difference in sizes between the row 2 and 3 -  caption not explained very well. GPT-J/T5 explanation. Captioning to avoid confusion is important. 

* **Q**: Why they don’t use the GPT3 model for classifying? Use GPT3 for prompting
* Point: They claim – scale, accuracy and diversity is better– accuracy is sketchy since they only manually validated 3000 examples of ATOMIC(10x) not the whole dataset.
   * **Question**: What's a **better way to validate a large dataset** too huge for manual validation?  
   * Another **question**: Better quality data is good, but is it useful for downstream tasks/applications? Is there evidence that generating such large quantity of data would be consistently useful?
 * Not entirely **automatic** in section 2 (automatic knowledge graph )– training the classifier requires manual validation of 3000 examples. **Counter point**: Automatic only at prediction.

* Q: Why use sampling based objective over the mode based distribution?
   * They decided with the sampling strategy, but not really clarified clearly.
   * They also don't know the distribution of GPT-3.
* Commonsense data is not perfect, even human annotated data has got weird instances as shown in some example on the GitHub. A hard problem as there is no ground truth – the **most viable solution is to show extrinsic evaluation** – it works well enough or not. 
* **Weak point of paper**: for generating the common sense dataset (ATOMIC10x) they **cherry picked 100 high quality examples and randomly sampled 10 events for every batch**  in the few shot prompting procedure for the teacher model.
   * No comparison about which prompting is better or worse. Only few shot prompting is reported. 
* **Q:** if 5 more relations are added to the dataset analysis along with the 7 types of causal relations, would that be a good paper? 
   * **Answer:** not really a paper but an okay project. 
* Why did they choose 7 causal relations when there are 23 relations common sense?  
   * Probably didn't get good results on those so did not report it?
* **Q**: Why only 165K events? Why not generate a  million or so? Not clarified.
* **Interesting observation**: the sampled generic name replacement in the event relations during prompting improved quality. 
* **Q**: Any other better method for measuring diversity instead of BLEU/cross entropy. 

* **Unique tokens** in machine generated ATOMIC10x – not as impressive as it looks as the **unique tails** count is not as large as the unique tokens for the generated events compared to the original human authored dataset (ATOMIC20). 
* Discussion on the **diversity analysis** of the dataset – need to justify the metrics chosen and their actual impact. 
    *One way is to pick the usual metrics used by previous researchers even though not necessarily appropriate  for the task or measuring what the researchers intend to measure.

* **Q**: Which one matters more  no. of accurate examples or high percentage of accuracy? 
    * **One Answer**: they cannot claim to be more accurate as no extrinsic evaluation. They filtered out the bad stuff and obtain a high number of good examples if they can obtain better performance.  
    * **Discussion**: is there any direct application of such a common sense knowledge graph? Other than answer QA that can be done through GPT3?
    * **Point Of view**: From a business perspective, hard to justify due to business constraints and established LLMs with polished APIs working well enough.  
    * Another **point Of view**: Showing that the data is useful in terms of intrinsic evaluation has utility which might not necessarily be applicable directly. Also makes explicit the knowledge for benchmarking.

 

* **Discussion lead Questions**: 
    * Why can't  the critic model filter  the original ATOMIC 2020 dataset? 
       * **Answer** 1#: Don't see a point for a critic that represents a human (essentially a machine model) to filter a  human authored model. 
       * **Answer** 2#: There is utility since the human authored dataset might have noise, inconsistencies etc.  
    * "As we filter, we surprisingly observe proportionally more diverse examples." Why would filtering only filter out safe examples? Whats the intuition? 
       * **Answer** 1#: Probably Safe answers are similarly generated events that won't be filtered by critic. However, they observed the opposite result. They theorize that the bad examples are similar issues and the critic are flltering that. 
    * Could GPT-3 act as a critic? 
       * **Answer** 1#: TO a certain extent, yes – has been demonstrated for some tasks (negation) 
       * The critic demonstrates 94% accuracy on evaluation – but it is weird that performance on a common sense task will be _that_ accurate. Some questions are hard to answer in common sense even for humans.











### Minutes from Thursday, 01/25/2024
* Point about approach - They evaluate each dataset separately with its own types of temporal aspects. Would it  better to combine them into one? or measure the frequency since there is imbalance of dataset.
* Discussion: They used a couple of code generation LLMs for common sense tasks which seemed weird. The performance was subpar compare to others, and not surprising for some. The authors may have thought the different code format for the prompts might produce something different.
* One possible issue: THe LLMs (GPT-3) might  have already seen the task data ( like wikihow) in their training which might explain the higher performance? This phenomenon is called data leakage and is a pressing issue in NLP/ML.  One possible way to counter it to prompt the model if the task instance has already been see. Another interesting related approach is to figure out the training set of a model and use it to train another one (probably called weight stealing).
* **Q**: How much programming is needed for this evaluation paper? Not much, NLP tasks are wrapped up in libraries. If doing your project,
* Can perform similar evaluations on different slice of common sense like spatial common sense
* **Q**: Why didn't they choose more encoder and decoder models like FLAN-T5 / BERT? only one encoder and decoder model was tested which gave better results than the other autoregressive models. 
* **Q**: How to balance out dataset with varied event (temporal types) count so that the dataset is better? Answer 1: The way MC-TACO did it was balanced.
* People in ML/NLP don't perform multiple runs and analyze confidence interval. 
* **Idea** -A simpler model but come up with a self-supervision task – fine tune a ROBERTA or a smaller model – if it can do better than GPT3 would be a paper. Also if you can come up with a general pre-training strategy for a model that does well on temporal commonsense or another slice of common sense.
* **Q** : How to generate dataset from  a small dataset – in a coherent manner as training/tuning data for other models to improve training accuracy? Such that the data is tied together and makes sense in context. Whether some object is found at some place (beer is in the fridge not in the sink). Past work like COMET and ATOMIC haven't dealt with that.
* **Q** :Is there any benchmark and dataset for spatial common sense? Also need to examining about other types of common sense dataset. Social Norms dataset is one kind of common sense. Also Common sense rules are  not universal. rules change based on the location ,dataset depends on location. 
* Can add irrelevant information to the dataset to 'defeat'  the model and investigate. eg: can add some stuff to the left hand side of a relation in ATOMIC-likely that rule wouldn't be true/ fail evaluations. Another interesting relate work is in multimodal models that use computer vision models along with Language models to perform natural language tasks.
* 
* Q: How to assemble/generate a free dataset better than knowledge distilling approach? Scan/scrape the web but still need to find a way to filter out junk. An approach is to use predefined templates and find instances from the dataset. **Counterargument**: how does that scale? would require some work and possible complications and gotchas in the text.
*  If a paper points out a problem, can present an approach as the project and solve it without spending time explaining the difficulty of common sense. Also evaluate it on multiple datasets and then make claims, instead of do good on one dataset.
* **Problem:** how to prompt data such that the dependency between performance and prompt is reduced? The variation in prompt to the same model causes high variance in performance. Usually if your prompt does not match your data then performance will suffe.
*  Some cool ideas for common sense reasoning project. List of papers in here [https://github.com/eduardoblanco/csc696H-Spring24/wiki/Commonsense-Knowledge#more-interesting-papers](Interesting papers).  
One of them is location aware commonsense.
Another paper that explore questions in what context would common sense be uncommon that's posted in the discussion.

## Discussion Lead
(Elliot Justice , by Thursday before class)

(List of questions to be discussed about the paper. The Discussion Lead can also upload materials to be used (e.g., slides))
Temporal Reasoning QA

1. In their analysis for Code Generation LLMs, the authors only use zero shot prompting and not few-shot prompting and don't explain the omission, why would you omit this for a CG LLM? Is it something the models don't easily capture (see appendix B for sample CGLLM Prompts used). In a similar vein, they also only evaluate 3 models with the TimeQA Data set 

2. In an appendix, the authors say they chose the LLM's mostly because they were newer. However most of the models fall under an **Autoregressive Decoder** architecture and they don't examine any BERT derived models (which I believe is an encoder/decoder). Throughout most of their tables, FLAN-T5 does (encoder-decoder) reasonably better than the AR-Decoders. Could their choice of model architecture be negatively impacting their results? They also briefly mention how Unified QA is the current best model for Q/A prompting but never examine it which is strange for similar reasons
3. Of the data sets used for benchmarking , only one set (MC-TAC) contains all 5 temporal types mentioned in the paper and its also the only set with Frequency and Event Duration types. The authors don't to any breakdown on how the models preform by each event type but since Event Ordering and Typical They mention in 4.2 that Event Ordering that mixed results across the board, but Frequency and Duration have some of the best? This seems strange to me
4. "Table 6 also includes evaluation results for the best-performing fine-tuned models from the papers introducing each dataset" This part makes it sound like the authors also evaluated additional models not reported/itemized under any of their figures. Why not just fine tune the models they actually chose to evaluate here? There is also not discussion as far as I can see about how they approach fine tuning, while the section they do have just mentions some of the models they already evaluate? What were they actually fine tuning?
5. For Past/Future analysis, they only metric a single data set, and even then only using 200 samples and then claim that "past reasoning is better than future reasoning". This hardly seems enough to make any conclusion
6. The authors mention that for the MC-TACO dataset GPT-3.5 matches human performance and even surpasses the finetuned baseline, which suggests under certain conditions LLMs are better. What could be the possible conditions? Could it be the dataset or the finetuned model that causes this difference?

Compare/Contrast QA
1. The Temporal Common sense paper is primarily about benchmarking and they don't do any pre-training/tuning from what I can tell. Since they can't do any pre-training on GPT 3.5, would engaging in pre-training have allowed the models to out-preform GPT like it does in the Distilling paper?
2. The results of both papers are likely highly dependent on the quality of their prompts, and from examples on social media one can often see that models respond very differently to different prompts for the same question. Temporal Common sense briefly mentions a technique called Dynamic Prompting (see Citation 1 below) that may help deal with this. What other way could we do to address the static nature of the prompts used in these works?
3. The pair of works focus on two types of common sense, conceptual and temporal, though there is also a third type for spatial not discussed. What other types of reasoning can we identify that don't fit under these three categories? 
4. Would it be possible to apply the Knowledge Distillation approach to generate a corpus that covers various temporal reasoning types? 
5.


### Additional papers on the topic

(List of any papers or resources that the Discussion Lead used to prepare or plans to discuss, including short summaries)

1. Jiachang Liu, Dinghan Shen, Yizhe Zhang, Bill Dolan,
Lawrence Carin, and Weizhu Chen. 2021. What
makes good in-context examples for gpt-3? [arXiv
preprint arXiv:2101.06804](https://arxiv.org/abs/2101.06804)

   Short summary: "In practice, we observe that the
performance of GPT-3 tends to fluctuate with different choices of in-context examples. As shown
in Table 1, the variance of the empirical results with distinct in-context examples can be significant. The results are highly sensitive to the examples. Our work aims to carefully examine this issue to gain a deeper understanding on how to better select in-context examples to unleash GPT-3’s
few-shot capabilities and further improve its performance."




