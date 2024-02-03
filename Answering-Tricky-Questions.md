See [[schedule|Paper-Discussion-‐-Schedule]] and [[roles|Paper-Discussion-‐-Roles]].

# Reading List

## Background
These are papers and other resources that will help understand and frame the research topic. This readings are optional but provide context to understand the "interesting papers" listed below. 

1. Shengding Hu, Yifan Luo, Huadong Wang, Xingyi Cheng, Zhiyuan Liu, and Maosong Sun. 2023. [Won’t Get Fooled Again: Answering Questions with False Premises](https://aclanthology.org/2023.acl-long.309). In Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 5626–5643, Toronto, Canada. Association for Computational Linguistics.

   Short Summary: Simiar to QA1 and CREPE (see below), but different. Getting a model that solves al three benchmarks would be a great project. A computer should be good at detecting "stuff that does not hold water in the question," regardless of specific benchmarks.

1. Najoung Kim, Ellie Pavlick, Burcu Karagol Ayan, and Deepak Ramachandran. 2021. [Which Linguist Invented the Lightbulb? Presupposition Verification for Question-Answering](https://aclanthology.org/2021.acl-long.304). In Proceedings of the 59th Annual Meeting of the Association for Computational Linguistics and the 11th International Joint Conference on Natural Language Processing (Volume 1: Long Papers), pages 3932–3945, Online. Association for Computational Linguistics.

   Short Summary: Earlier work on questions and pressuppositions. Understanding this paper and the differences between this paper and newer one should give us a good idea about what is considered "novel enough" to publish a paper.

1. Pranav Rajpurkar, Robin Jia, and Percy Liang. 2018. [Know What You Don’t Know: Unanswerable Questions for SQuAD](https://aclanthology.org/P18-2124). In Proceedings of the 56th Annual Meeting of the Association for Computational Linguistics (Volume 2: Short Papers), pages 784–789, Melbourne, Australia. Association for Computational Linguistics.

   Short Summary: Older paper but very cool. I believe it was one of the first (the first one?) to work with questions that don't have answers. Desiderata (/relevance/ and /Existence of plausible answers/) is clear; many unanswerable questions would be to naive. The goal is to come up with questions that "appear" to have an answer (but don't).

1. Elior Sulem, Jamaal Hay, and Dan Roth. 2022. [Yes, No or IDK: The Challenge of Unanswerable Yes/No Questions](https://aclanthology.org/2022.naacl-main.79). In Proceedings of the 2022 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies, pages 1075–1085, Seattle, United States. Association for Computational Linguistics.

   Short Summary: Related to the other papers, but they deal with polar questions. The answer now can be /yes/, /no/, or /I don't know/. 

1. Annie Louis, Dan Roth, and Filip Radlinski. 2020. [“I’d rather just go to bed”: Understanding Indirect Answers](https://aclanthology.org/2020.emnlp-main.601). In Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP), pages 7411–7425, Online. Association for Computational Linguistics.

   Short Summary: Answers to polar questions (those that expect a /yes/ or /no/ for an answer) are hard to interpret because the answers rarely contain /yes/, /no/ or similar keywords (we call those indirect answers). We have done work on this problem in the lab, some of which spun off from a similar class last year. See [here](https://aclanthology.org/2022.naacl-main.345/), [here](https://aclanthology.org/2023.findings-emnlp.146/), and [here](https://aclanthology.org/2023.findings-emnlp.942/) if interested in more work on this topic. A crucial difference between these work is that the problem is not to find an answer (the answer is given). The problem is to figure out what the answer means.

## Interesting papers to be discussed
These are the main papers to be discussed. Teams will choose two papers from this list. Teams may also suggest additional papers to the instructor to be added.



1. Najoung Kim, Phu Mon Htut, Samuel R. Bowman, and Jackson Petty. 2023. [(QA)2: Question Answering with Questionable Assumptions: Question Answering with Questionable Assumptions](https://aclanthology.org/2023.acl-long.472). In Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 8466–8487, Toronto, Canada. Association for Computational Linguistics.

   Short summary: This paper presents a collection of questions with "questionable" assumptions and experimental results demonstrating that LLMs are unable to figure out where the assumption is.


1. Xinyan Yu, Sewon Min, Luke Zettlemoyer, and Hannaneh Hajishirzi. 2023. [CREPE: Open-Domain Question Answering with False Presuppositions](https://aclanthology.org/2023.acl-long.583). In Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 10457–10480, Toronto, Canada. Association for Computational Linguistics.

   Short summary: Similar to QA2, this paper presents another collection of questions that cannot be answered (== with false presuppositions) and experiments to check how hard the problem is. The specific tasks in QA2 and CREPE are different. Comparing both would make for a good in-class discussion.

1. Eunsol Choi, He He, Mohit Iyyer, Mark Yatskar, Wen-tau Yih, Yejin Choi, Percy Liang, and Luke Zettlemoyer. 2018. [QuAC: Question Answering in Context](https://aclanthology.org/D18-1241). In Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing, pages 2174–2184, Brussels, Belgium. Association for Computational Linguistics.

   Short summary: This paper tackles the problem of answering questions asked as part of a dialogue. This requires looking at the whole dialogue (not just the previous conversation turn).


# Paper Choices
## Team A choice

(Team A will choose a paper from "Interesting papers to be discussed" by the Tuesday before)

> Najoung Kim, Phu Mon Htut, Samuel R. Bowman, and Jackson Petty. 2023. (QA)2: Question Answering with Questionable Assumptions: Question Answering with Questionable Assumptions. In Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 8466–8487, Toronto, Canada. Association for Computational Linguistics

Justification: We are interested in how AI deals with ambiguity and uncertainty in questions, especially when the premise of a question might not be accurate or is open to interpretation.

## Team B choice

> Eunsol Choi, He He, Mohit Iyyer, Mark Yatskar, Wen-tau Yih, Yejin Choi, Percy Liang, and Luke Zettlemoyer. 2018. [QuAC: Question Answering in Context](https://aclanthology.org/D18-1241). In Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing, pages 2174–2184, Brussels, Belgium. Association for Computational Linguistics.

Justification: We are interested in the QuAC dataset paper as it provides a unique insight into the challenges of contextual, conversational question-answering in NLP.



# Team A

> Najoung Kim, Phu Mon Htut, Samuel R. Bowman, and Jackson Petty. 2023. [(QA)2: Question Answering with Questionable Assumptions: Question Answering with Questionable Assumptions](https://aclanthology.org/2023.acl-long.472). In Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 8466–8487, Toronto, Canada. Association for Computational Linguistics.

## Summarizer
Bhavya Sharma

## 1. Introduction 
- Explains the challenge in QA systems when encountering questions based on false or unverifiable assumptions.
- Questionable assumptions  were also seems to remain challenging even for extremely capable general-purpose models.
- Introduces the concept and development of the (QA)² dataset, which focus on naturally occuring information seeking questionswhich have questionable assumptions and are based on frequent search engines like NQ.
- Tested models such as Flan-T5-XXL and GPT 3 & 3.5 which moderately perfromed and GPT 3.5 performed best among all.

## 2. Questions with Questionable Assumptions
- Define presuppositions as assumptions or implications that are taken for granted within a statement or question. They are the background beliefs or understandings that are implicitly accepted as true by a speaker or writer in the course of making an explicit statement or asking a question.
- Questionable Assumptions of the question are the one which are false and are believed by the asker.
- Grouped the presuppositions and knowledge related biased propositions together to find the difference between the both and it is challenging and also they share the applicability of the solution.
- Tabulated the question types , questionable assumptions and acceptable abstractive answers collected from the crowworkers.

## 3. (QA)² Dataset
- The (QA)² dataset comprises 602 naturally occurring questions, half with questionable assumptions and half typical information-seeking queries which does not have any questionable assumption.
- A subset of 32 examples is reserved for few-shot tuning.
- Question Collection - Questions were sourced using API on prefix strings, targeting English "wh-" questions and then an automatic algorithm filtered out duplicates and inappropriate questions, while stylistic issues like lack of punctuation were preserved.
- Crowdsourcing for Assumption Identification: A binary classification task was designed for crowdsourced workers to flag questionable assumptions.
- 12,000 questions were annotated, with each divided into sets of 20. Five annotators evaluated each question for the presence of questionable assumptions.
- Sets included 18 unlabeled and 2 gold-labeled questions for quality control. One gold-labeled question always contained a false assumption, the other did not.
- Workers underwent a qualification round and were recruited based on performance, with a payment system encouraging accurate and consistent annotations.
-  After crowdsourcing, expert annotators provided detailed analysis, including verification of questionable assumptions and provision of abstractive answers.
- Also, annotators provided extractive evidence from online sources for each question, especially for those with questionable assumptions, to support their answers. This included URLs of evidence sources.
- The annotation process involved transforming questions with questionable assumptions into Yes/No verification queries to assess their validity.
- A rigorous verification process was applied, with two annotators per question and a third verifier for disagreements. A significant portion of questions (12%) underwent label changes post-adjudication.
- The final (QA)² dataset contains 602 questions, equally split between those with and without questionable assumptions. Among the questionable ones, most are false, and a few are unverifiable. A subset of 32 questions is set aside for adaptation and diagnostic evaluation.
- Discussed the need for topical expertise in detecting questionable assumptions and categorizes the types of these assumptions.

## 4. Evalaution 
- End-to-End Abstractive QA: Evaluates models on providing adequate answers to questions, with a focus on handling questionable assumptions in various ways. Human raters judge the acceptability of model-generated answers.

- Questionable Assumption Detection: A binary task where models determine if a question contains questionable assumptions. It's formatted as a yes/no question, aiding in easier model evaluation.

- Questionable Assumption Verification: Further simplifies the task by assuming the presence of a questionable assumption and asking models to answer a factual yes/no question derived from this assumption.

## 5. Experiments
- A range of QA-specific and general-purpose language models, including Macaw, REALM, GPT-3, T0, Flan-T5, PaLM, and T-Few, were evaluated in zero-shot, in-context learning, and few-shot tuning settings on three tasks: end-to-end QA, assumption detection, and verification.
- QA-Specific Models: Macaw and REALM, each with unique features like generating explanations and a Wikipedia-based retriever, were tested in a zero-shot evaluation.
- General-Purpose Models: Models like GPT-3, T0, and Flan-T5 were evaluatef and shown competitive performance on QA through prompt based approach.

## 6. Results and Discussion 
- End-to-End Abstractive QA Results: In end-to-end QA, the top-performing model, text-davinci-003, obtained 56% human-judged acceptability. In zero-shot circumstances, the text-davinci series outperformed other models with notable improvements.

- Subtask Performance: Models generally performed around chance level in detecting questionable assumptions. PaLM showed the best performance (64%) but with room for improvement. For verification tasks, models generally performed better, with Flan-PaLM achieving 72% accuracy.

- Correlation with End-to-End Performance: The effectiveness of the detection task as a proxy in model development was demonstrated by the strong correlation it showed with end-to-end QA acceptability.

- Error Analysis: The majority of the errors from the top-performing models were factual errors, followed by answers that were deceptive or lacking in context.

## 7. Related work 
- Benchmark QA datasets often categorize questions with questionable assumptions as unanswerable. Recent research by Kim et al. (2021) criticizes this categorization, advocating for a more nuanced approach using presuppositions.
- The (QA)² dataset is seen as a robustness check for QA models, similar to Ribeiro et al. (2020), but with a focus on questions with questionable assumptions.
- Acknowledges related research in implicit reasoning, fact verification in QA, and other NLP domains. It also notes the relevance of cooperative response generation literature.
- Concurrent work by Yu et al. (2022) on an open-domain QA dataset further supports the challenges identified in handling questionable assumptions, highlighting the generalizability of these challenges across different question sources.

## 8. Conclusion 
- The (QA)² dataset is introduced as an evaluation set for QA systems to robustly handle questions with questionable assumptions in open-domain settings.
- It includes a small adaptation set for few-shot tuning or in-context demonstrations, along with a main evaluation set.
- Evaluations of existing QA models on tasks derived from (QA)² reveal significant challenges posed by questionable assumptions.
- Better performance in assumption verification does not always lead to improved end-to-end QA performance, indicating a gap in applying knowledge in models.
- Detection of underlying assumptions is identified as a key area for improvement in QA systems, as its performance closely correlates with end-to-end QA.
- The (QA)² dataset aims to serve as a benchmarking tool for advancing QA systems, emphasizing sensitivity to implicit meanings in questions.


## Presenter
(Jacob Quintero by Tuesday before class)

Here is the [annotated paper](https://github.com/eduardoblanco/csc696H-Spring24/files/14076985/2023.acl-long.472.pdf).



## Discussion Lead
(Jay Schaffer, by Tuesday before class)

- A human performance score is usually provided as a sort of benchmark to meet in other tasks. Why isn’t there one here? Should there be one?
- Ultimately, is a dataset of 602 examples, only half of which containing questionable assumptions, large enough?
- Why such poor performance on the verification tasks? Aren't these just straightforward questions?
- Some questions in the dataset are arguably too general or ambiguous. For example, one question asks “when did horses stop being used,” and they flag this with a false assumption, explaining that “Horses are still used recreationally,” etc. This is fine, except for the fact that the initial question is missing context: used for what? Could there be merit to keeping such ambiguous questions, alongside other questions whose questionable assumptions are more black and white?
- An emphasis on evaluating LLMs on new datasets or datasets concerning certain concepts has been the theme of a few papers so far. What qualities constitute a good/bad dataset? Do we always hope for a dataset to display more room for improvement?


# Team B

> Eunsol Choi, He He, Mohit Iyyer, Mark Yatskar, Wen-tau Yih, Yejin Choi, Percy Liang, and Luke Zettlemoyer. 2018. [QuAC: Question Answering in Context](https://aclanthology.org/D18-1241). In Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing, pages 2174–2184, Brussels, Belgium. Association for Computational Linguistics.


## Summarizer
(Urvika Gola, by Tuesday)

### QuAC Overview
- Dataset Name: QuAC 
- Content: 14,000 dialogues (dialogs is a a sequence of QnA pairs), 100,000 questions.
- Participants: Crowd workers imitating the role of students and teachers.
- Goal: The primary goal for the models trained on the QuAC dataset is to effectively handle nuanced, context-rich conversations.

### Dataset Creation
Source: Wikipedia articles.

#### How is their dataset creation method unique?
- Interactive way.
The student can only see the section's title and the first paragraph of the main article, whereas the teacher has full access to the entire section text. This setup creates a dynamic where the student explores the topic based on limited information, while the teacher guides and informs based on a more comprehensive view.
- Realistic dialogue creation by crowd workers playing role of students and teachers.
The authors do not follow previous dialog style QA datasets that semi-automatically generate questions.
- Students do not know the answers to their questions prior to asking them, which lessens the role of string matching and simple paraphrasing in answering their questions. 

#### Unique Challenges
- Due to the Nature of Questions: Open-ended, context-dependent, sometimes unanswerable.
- Due to real-life conversational and contextual nuances.

#### Teacher's Role
- The teache has full access to the section text, responds by selecting a specific span of text from the section instead of free text. This approach restricts the expressiveness of the teacher's answers but at the same time it simplifies the reliability of the evaluation process.
- In addition to the answer, teachers adds three dialogue indicators:
  1. Continuation (deciding whether to encourage follow-ups)
  2. Affirmation (indicating 'yes', 'no', or 'neither')
  3. Answerability (whether the question can be answered or not)

#### Dialog Termination Condition
Dialog terminates when there is no further relevant questions or specfically when the following conditions are met:
- Until either twelve questions are answered.
- Or, either the teacher or students opts to end the conversation.
- Or, more than two questions are categorized unanswerable.

#### Responses
- Teachers are restricted to answering with specific excerpts from Wikipedia, not free text. They must select an answer as a continuous text span, defined by start and end points (i, j), within the section text.
- To ensure the responses don't reveal too much information at once, the maximum length of an answer is set to 30 tokens.

### Model’s performance on two different datasets:
- On SQuAD, the model is close to human performance, lagging by only 6 F1 points. However, on QuAC, the gap widens significantly, with the model trailing 20 F1 points behind the human upper bound. 
- Being "20 F1 points below" on QuAC suggests a significant performance drop. The model is less accurate in understanding QuAC's dialogues, which are more complex than the SQuAD dataset.
- There's considerable room for improvement in handling the complexities of QuAC's context-rich, open-ended dialogue scenarios. 

### Collection Details

#### How was the data collected? 
- Wikipedia articles with catergories such as people, culture, animal, people associated with event, geography, health, celebrity. 
- Their pilot experiments showed that crowd workers had an easier time asking questions about
people than about arbitrary topics, in large part because many topics require specialized knowledge to intelligently converse about.

#### How were the dialogs collected?
- The dialogs were collected using Amazon Mechanical Turk, with criteria for workers being fluency in English.
- Quantity: Workers were incentivized to engage in longer dialogues as they were paid based on the number of dialogs. Dialogues with fewer than three question-answer pairs were discarded. On average, they paid $0.33 per question, increasing pay per question as dialogs got longer to encourage completion.
- Quality: To ensure quality, the authors created a qualification task and allowed workers to report their partner for various problems. 

### Train / Dev / Test Differences
The number of questions in the training set is ~10X as compared to the development and test sets. This is because in the training phase, multiple dialogues about the same section are allowed, and since shorter sections are preferred by the workers. Workers tend to engage more with shorter sections, resulting in a greater quantity of data for model training.

### Dataset Analysis
- Answer Length: Answers in QuAC average 15 tokens, longer than SQuAD's 3-token answers, due to more open-ended questions in QuAC.
- Question Complexity: Despite shorter questions than SQuAD, QuAC's questions are complex, requiring context and disallowing paraphrasing from the text.
- Question Types: QuAC features a mix of question types, with a substantial portion being non-factoid (Factoid questions have simple facts as answers)  and contextually rich.
- Dialog Context: The context of the dialog strongly influences the location of answers within the text, with early questions focusing on the start of the section. As students generally asked questions from beginning of a section. 
- General to Specific: Dialogs tend to move from general to more specific questions, reflecting the information-seeking nature of the task.
- Strategies for Unanswerable Questions: Students may ask for any interesting information when previous questions go unanswered, affecting the strategy for dialog continuation.

### Evaluation
This setup aims to predict not only the answer spans but also the dialogue acts that are critical for a model's success in simulating human-ly conversational abilities. The introduction of a new metric, the Human Equivalence Score (HEQ) provides a novel way to benchmark system outputs against human performance.

### Results
The results show that models incorporating dialogue context perform better, but there's still a significant gap compared to human performance, indicating room for improvement.

### Related Work
- QuAC builds on existing reading comprehension research, focusing on innovations like reducing lexical overlap and handling unanswerable questions.
- QuAC differs from traditional models by using student curiosity to drive question sequences. 
- QuAC’s distinctive use of asymmetric information between participants. This approach encourages more exploratory questioning, contrasting with datasets where both participants have equal information access.

## Scribe
(Oghenevovwe Ikumariegbe, discussion from Tuesday by Wednesday, discussion from Thursday by Friday)

### Minutes from Tuesday, 01/30/2024
QA2: Question Answering with Questionable Assumptions
* Natural questions comes preloaded with questionable assumptions - presuppositions that are false or unable to be verified. Refer to Marie Curie example in the paper.

> To motivate something, state things clearly. Captions should be written explicitly.
* Work done with Wikipedia article - fixed in context. This paper instead worked in an open-domain setting (support: so the QA model is more robust). They did not give a text to the model to retrieve answers from but instead expected the QA and general purpose LLMS to know the answer.\
QA2 input: Question, verify assumption \
Wiki paper input: Question & passage, verify assumption from the passage 
* Definition: Expert annotators - the authors themselves. They additionally verify annotation by the crowdworkers.

> Reviewers' focus on payment of crowdworkers and what counts as a good pay.

* CREPE paper - published around the same time, presented in the same conference, and better than current paper.

* Evaluation tasks: E2E (end-to-end QA), and binary classification tasks - assumption detection and verification (assume an oracle). Difficulty goes down in that order. Best models underperform in E2E
* Section 2 defines questionable assumptions - bias a question author has that is taken as true. Examples in the section.

* Definition: Answer type - a classifier telling what kind of answer is expected for a question, for example, a number, a named entity, a date e.t.c . Back in the day, questions "always" had answers and it helped to know the type prior to answering the question.

* Questionable assumptions: false presuppositions or unverifiable ones.

* Definition: Epistemically biased - knowledge based or subjective, ingrained thoughts. For example, flat Earthers bias.

* Weak point to say- it's difficult to distinguish between the presuppositions. "...distinguishing genuine presuppositions from epistemically biased propositions is empirically challenging."
Rightly so, to just state that it does not matter distinguishing between them. 

* Linguists: wh-questions include how

* Definition: Naturalistic question - a question a human wrote because they genuinely wanted to know the answer, not being paid to ask a question

* Issues with choice to use Google autocomplete API:
    * Small sample size. Questions extracted are not representative of the billions of questions asked to Google. It's not explicitly stated how the API goes from the billions of questions to the one shown
    * Several good questions with questionable assumptions are likely filtered out due to low frequency by the API
    * The more frequent questions are likely answerable.

* CREPE: crawled Reddit instead. An argument for the autocomplete API - Reddit is likely to be used as training corpus for most LLMS.
* Why use the API instead of existing QA datasets when the the dataset ended up being really small?

* Are future events unverifiable? Example from paper : "when is steven universe s5 coming to hulu", even if a credible source posted that the show will be streamed on hulu on a certain date, plans change. Hence, it's probably unverifiable until it actually happens.
More likely verifiable future events: independent sources quoting each other, elections. However, things could still happen.  
A verifiable future event: when the next leap year is? However, it does not have a questionable assumption. Past events could also be unverifiable - how did dinosaurs die out?, what did George Washington do on a particular day?  
Argument: Perhaps an additional category called planned / promised for future events with possible questionable assumptions.

> Work showing the more you pay crowdworkers, the less quality of the dataset due to increased number of spammers.

* The paper did not make a training set also, but just a test set (hypothesize that it might be due to the small size of extracted questions - 6%). To their advantage, a smaller test set helps to evaluate faster.

* CREPE had a training set. The benefit of having a training set is that you get better results with a model that is supervised for a particular task. \
However, there's no need to train if it's really not needed.

* The questions are gotten from a certain year and they picked models trained before then (Section 5.1).

* Slight ambiguity in this sentence: Two annotators each annotated half of the data, and the two sets of annotations were additionally verified by the other annotator as well as a different third annotator (the verifier).
Explained: The data is divided into two halves, say section 1 and section 2. Annotator A annotated section 1, annotator B annotated section 2. A checks section 2, B checks section 1 and annotator C checks section 1 and 2. 

* Better ways to compute agreement (e.g. kappa) than raw agreement. A raw agreement score of 88% is not much higher when random chance accounts for 50%.


* Of the 12,000 examples, only about 6% had a questionable assumption. A majority baselines classifier that detects questionable assumption would have gotten a high accuracy. Analogy: a classifier to predict the weather in Tucson that states "sunny" always would get a high accuracy. 

* Hence, they artificially controlled size and created a balanced dataset- half of the questions have questionable assumptions and the other half does not. However, most of the questionable assumptions are false assumptions, not unverifiable assumptions.

> Observation of topical expertise is obvious.

* E2E answers compared to the gold output might not necessarily have follow up supporting points as in the example in Table 3. "They were held in 2018 and 2022."

* E2E answers can be phrased in a variety of ways, hence the need for human evaluation. A human reviews the answer and decides if it is satisfactory.

* Assumption detection - given a question, does it contain a questionable assumption?

* Assumption verification - given a questionable assumption, can it be verified?

> Ground truth evaluation - how do you know that two different answers are equally correct? Next week's theme on evaluation. All classification tasks do some mapping (putting things into labels).

* Evaluating the models should have been simple. It's running experiments.
Their goal is not to solve the problem, so no attempt to get better results with the models. Good outcome for them to show that the models are poor at the task.
Similar to the temporal commonsense paper.

> Baselines as fancy model. Many models evaluated in the first block. Argument: could be a response to a reviewer's comment.

* Authors state that there's correlation between detection and E2E (do good on detection, likely to do good on E2E), but no significant correlation between verification and E2E. Argument : likely to just be a wild guess, no empirical evidence. Not recommended to write in a paper 

* CREPE paper - good idea for comparison for the next class. Similar tasks but vey independent solutions.

* Argument: Their work (evaluation of off-the-shelf models) could still be on the weaker side because the test set is very small.

> Papers have been rejected for a small test set. 

* Getting better numbers could be an interesting problem.
* Problem idea: Detecting false assumptions about events the models have not seen (never pretrained on). Freezing models at a date and evaluate on facts seen beyond that date. For example, the Wikipedia page on Marie Curie would have likely been included in the pretraining data of the models evaluated on in the paper.

* PS: Marie Curie example is a easy misunderstanding - she worked on radioactivity.


### Minutes from Thursday, 02/01/2024
Comparison between QA2 and QUAC and some questions.

**QA2 paper**
* Questions where assumptions in the question is false. Refer to Marie Curie example from the paper.
* To prepare the dataset, they
    * collected questions with Google Autocomplete API
    * did some filtering while obtaining the questions
    * crowdsourced to identify assumptions
    * verified by expert annotation
        - provided extractive evidence from online sources
        - transformed questions for verification

> Can get additional free data by swapping wh-question type in the QA2 dataset. For example, where or why instead of when in the Marie Curie example. Argument: might have filtered out such questions since authors claimed to filter out duplicates.\
Also, we do not know if most questions were on scientists discovering things.

* Evaluation (in order of difficulty, most difficult first)
    * End-to-end abstractive QA: the actual question
    * Detection: detect if there's a questionable assumption in a question
    * Verification: verify the assumption factually
Most models perform badly, around 50%

* Conclusion:
    * Introduced an evaluation set for QA systems to robustly handle questions with questionable assumptions in an open-domain setting. Argument: No distribution shown for the domains their dataset encompasses.
    * Serves as a benchmark
    * Most models perform badly on detection.

**QUAC**
* In comparison with QA2, crowdworkers create the questions.
* Two types of crowdworkers: 
    * teachers: guides the dialog and answers questions. The teachers have access to the whole Wikipedia section that's being discussed.
    * students: ask questions. The students have access to only the title of the section and the first paragraph of the main article.
* Three dialog acts to guide the conversation: follow up, maybe follow up, no follow up
* Answers are considered gold answers because teacher's answers are spans from the section.

> Evaluation metric considering that teacher's answers could have been different, that is, two teachers could select different spans. For example, in response to first question in the Daffy Duck example, one teacher's answer could have been "first appeared in Porky’s Duck Hunt", while another could say "Porky’s Duck Hunt".  
In the real world, people do not just quote Wikipedia. Instead, abstractive answers (one's own wordings) are more common.

> Make sure you define success early on in your project

* Comment: Later in the paper, teachers just gave start and end indices instead of spans. Also, students initially started with just knowing the title of the Wikipedia section. Was not very helpful since students didn't know what to ask.

> Evaluation could be tricky in cases where using exact match does not apply easily. Tomayto, tomayto paper on evaluation (in 2 weeks according to the schedule).

* Follow-up choices guide the dialog which also has an effect of the number of turns.

> Table 1. As an author, you get to define all columns, just make sure you are the only one that checks all, as in QUAC's Table 1.

> Stretch of word : dialog acts. Back in the day, dialog acts were categorization of underlying reasons of the turn, for example, if a turn is asking for more details or is providing an example. According to Table 1, multi turn does not entail dialog acts, so it's something different.
Argument: No follow-up could have led to end of scene in a dialog (reference to plays), might be why it's called dialog acts. What is referred to as Dialog Acts in QUAC could have just been called Change of Topic, the categories are pretty short for dialog acts.

* Suspicious point: average tokens/question is the same across all dataset splits - what are the chances? Also questions/dialog and % unanswerable have numbers that are very close across all splits.

* Reiterating: sections refer to sections in a Wikipedia article. Answer chunks refer to splits of the section. Each section is divided into 12 answer chunks. Section chunk might have been a less confusing term compared to answer chunk (probably called that way because the answer to a question is in that chunk).

> Statistics for datasets, demography is usually used for people.

> If you display a figure, you need to able to explain it for others to follow

* Figure 5 - importance of context.
    * (a) shows that most of the questions asked in the first few turns have answers in the first parts of the paragraph (first few chunks). Turns 4&5 always have no answers response from teachers - strange. Argument: The teacher-student dialog does not guide the conversation well enough to be informative (completely missing the middle chunks). There might also not be enough domain knowledge for the students to ask questions effectively.  
The remaining turns usually have answers in the last few chunks of the section or no answers. 
    * (b) shows diagonal steps - they do not go back-and-forth across the answer chunks for answers to a question. Argument: students are limited in context and therefore likely do not dig deep. Sections could be made up of paragraphs. Choice of section is likely because it is easier to work with.
    * (c) is a compressed version of (a)
    * (d) Reading: 21.6% of dialog visited 4 unique answer chunks

* The graph in Figure 6 mostly flat. Other than yes/no questions, other questions are not impacted by turn number.

* Evaluation between different models, and human performance as well.
    * Which column is the best? Possibly F1 (all)
    * Table 4. Columns 2-4 are the different subtasks. F1 column is done over filtered data to remove pairs with low agreement. F1 (all) does not have this filter. (Section 5.4)
    * Human performance is quite low (74.6 F1). There could be reviews that say that the task isn't very good if humans can't solve it.
    * Why do they use F1 instead of accuracy when the gold answer is a span from the Wikipedia article? 
 > Could be problematic because the token-level F1 penalizes based on overlaps with the gold answer. For example, in the first question from the Daffy Duck section, if a system answers "first appeared in" and the gold answer is "first appeared in Porky’s Duck Hunt", the system would get a precision of 1 (all tokens in the span are relevant) and a recall of 3/7 (3 relevant tokens retrieved out of all relevant tokens - tokenized) resulting in an F1 score of 0.6. However, such an answer should receive a score of 0, as it does not contain any truly useful information.

* Question on page 6, last few lines starting on the left side: "...however, since many questions have multiple valid answers, this metric varies significantly with the number of reference annotations. To make oracle human and system performance comparable, given n references, we report the average of the maximum F1 computed from each n − 1 subset with respect to the heldout reference." What does it mean?
> Multiple valid answers is good, even with spans. For example, answers to when was Marie Curie born? Valid answers from a Wikipedia section are "on 7 November 1867", "7 November 1867", "November 1867", "1867".  
> Not good practice to write sentences longer than 3 lines.
Question in training have one gold answer but dev and test have multiple. Argument: likely in an effort to save money. However, it is good to train with whatever and evaluate with more realistic samples as they did. In real world, answers to questions can be phrased in multiple ways.    
> Empirical question as to if it's better to have more dialogs with a teacher-student pair as they did or to have a longer dialog with one teacher and multiple students.  \
Comment: Parallelized the process of asking and answering questions because it took too much time for students to ask and for teachers to answer back.

> It's way cooler to get dialog because people genuinely want to learn, not because they are paid to.

Back to the question about page 6's sentence, why have a n-1 holdout when computing maximum validation?
Comment: To do a form of cross validation. There are n responses and a single system answer, so the maximum F1 is computed for each n-1 subset and an average is computed. 
* Oracle human is the human upper bound (human performance in Table 4), n references refer to gold answers.
> Not a good idea to refer to the same thing differently in the same paper.
> Rephrasing the sentence: "in order to compare the n references in QUAC and a single prediction by the system, we report the average of the maximum F1 computed from each n-1 subset with respect to the heldout reference".

* Are there false assumptions in the dataset?
    * Teachers get to say "no answer" (unverifiable in context - Wikipedia section). However, no answer could include more than just unverifiable assumption.
    * In contrast, QA2 did not have a reference passage.
    * Can get questions with questionable assumption cheaply by transforming their questions that have No as their answer (probably on other QA datasets as well). For example, the question, Was he the star (still referring to the dialog from the Daffy Duck section) to When was Daffy Duck the star in Porky’s Duck Hunt? However, an automatic system for this would be difficult as the transformations can lead to nonsensical questions. Each question would need to be reviewed. So, while it's easier than collection QUAC (crowdsourcing), there's still some work to be done.

**Discussion Lead's Questions**
* How diverse should QA datasets be?
   * QA2 does not mention its domain distribution
   * QUAC has filters to remove non-person entities, so its domain is limited to people or anthropomorphic characters. Its questions likely do not apply to a company, for example. A model trained on QUAC would likely also not do so well with questions on countries, for example, because it has never seen such example while training.
   * Comment: Students find it easier to ask questions about people.
   * Comment: Could also depend on the end goal. For example, a healthcare model (eg one to assist an oncologist in detecting cancer) likely does not need sports news data.
   > Idea: Adapt QUAC to include other topics, that is, make its domain much broader. Wikipedia has different topics, not just on people.

* Is the size of the dataset enough for training the models to handle questionable assumptions?
    * QA2 had 602 questions
    * QUAC had about 14K dialogs, and close to 100K questions. Pays them that they train on the questions not the dialogs.
    * A good size for a dataset in general:
        * Empirical choice - go into training blindly and test
        * Test set is more important, 500-1000 examples is reasonable.. You can get by without a training set but not without a test set.  The test set is needed as a benchmark, while after training the model, the training set is not used.
        * No rule of thumb really. In principle, as long as you see benefits it's worth annotating. 
        * CREPE is substantially more, in the thousands. 
* What qualities constitute a good/bad dataset?
    * Sanity checks need to show a bad performance for a new dataset to be worth it.
    * New datasets need to show that cookie-cutter models do not solve their tasks.
    > Do not include a model that solves the problem in your paper while writing it.

* QA2: Why such poor performance on the verification tasks? 
    * Need good knowledge of the world to answer. 72 percent is pretty high. Comment: The model was able to compress the knowledge of the world somewhat.
    > Idea: Lack of entailments of an assumption with a respective section or article can be a way of verifying that the assumption is false. \
Idea 2: Can search on Google and use the resulting Wikipedia page as context. The model can then be prompted, given this Wikipedia article, is this statement true. The accuracy should go up.  \
Idea 3: The question can be broken into atomic statements and verification could be done based on that. For example, in the Marie Curie example, "discovered Uranium" is an atomic statement that could be used in a Google search "who discovered uranium". The answer of this would have helped to verify the false assumption that Marie Curie discovered Uranium.

## Discussion Lead
(Saiful Islam Salim, by Thursday before class)

(List of questions to be discussed about the paper. The Discussion Lead can also upload materials to be used (e.g., slides))

This is the [slide](https://github.com/eduardoblanco/csc696H-Spring24/files/14145098/csc696_discussion_ans_tricky_questions.pdf) I use for the discussion.

1. How diverse the QA dataset should be in terms of different topic inclusion? Is the size of the dataset enough for training the models to handle questionable assumptions?
2. What qualities constitute a good/bad dataset? Do we always hope for a dataset to display more room for improvement?
3. Why such poor performance on the verification tasks? Aren't these just straightforward questions? How to improve the models’ performance on (QA)2 dataset?
4. Why topical expertise is needed in detecting questionable assumptions and categorizes the types of these assumptions?
5. Why the performance on HEQ-Q and HEQ-D is low comparative to other cases?
6. What are the other types of questions where the LLMs may fail to provide correct or justifiable answers?

### Additional papers on the topic

(List of any papers or resources that the Discussion Lead used to prepare or plans to discuss, including short summaries)

1. (Citation)

   Short summary: (Short summary of the paper / resource)

