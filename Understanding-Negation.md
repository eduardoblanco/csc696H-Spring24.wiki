See [[schedule|Paper-Discussion-‐-Schedule]] and [[roles|Paper-Discussion-‐-Roles]].

# Reading List

## Background
These are papers and other resources that will help understand and frame the research topic. This readings are optional but provide context to understand the "interesting papers" listed below. 

1. Roser Morante and Walter Daelemans. 2012. [ConanDoyle-neg: Annotation of negation cues and their scope in Conan Doyle stories](http://www.lrec-conf.org/proceedings/lrec2012/pdf/221_Paper.pdf). In Proceedings of the Eighth International Conference on Language Resources and Evaluation (LREC'12), pages 1563–1568, Istanbul, Turkey. European Language Resources Association (ELRA).A paper.

   Short summary: This paper introduces ConanDoyle-neg, a corpus of English stories by Conan Doyle with negation annotations (negation cues, scope, and negated event or property). The authors detail the annotation guidelines and annotation process. They also provide many examples.

1. Eduardo Blanco and Dan Moldovan. 2011. [Semantic Representation of Negation Using Focus Detection](https://aclanthology.org/P11-1059). In Proceedings of the 49th Annual Meeting of the Association for Computational Linguistics: Human Language Technologies, pages 581–589, Portland, Oregon, USA. Association for Computational Linguistics.

   Short summary: This paper introduces the task of focus detection to represent negation. The authors only work with verbal negations from PropBank and only consider as candidate foci a semantic role of a verb. The modeling is simple classification with decision trees.

1. Md Mosharaf Hossain, Luke Holman, Anusha Kakileti, Tiffany Kao, Nathan Brito, Aaron Mathews, and Eduardo Blanco. 2022. [A Question-Answer Driven Approach to Reveal Affirmative Interpretations from Verbal Negations](https://aclanthology.org/2022.findings-naacl.37). In Findings of the Association for Computational Linguistics: NAACL 2022, pages 490–503, Seattle, United States. Association for Computational Linguistics.A paper.

   Short summary: This paper builds upon focus detection and rewrites the focus of negation with a plausible alternative that fits the affirmative counterpart. The annotation effort (AFIN) relies on annotators writing and answering questions. The experiments fine-tune transformers for detecting the focus (classification) and generating affirmative interpretations.

1. Thinh Hung Truong, Timothy Baldwin, Karin Verspoor, and Trevor Cohn. 2023. [Language models are not naysayers: an analysis of language models on negation benchmarks](https://aclanthology.org/2023.starsem-1.10). In Proceedings of the 12th Joint Conference on Lexical and Computational Semantics (*SEM 2023), pages 101–114, Toronto, Canada. Association for Computational Linguistics.

   Short Summary: This paper analyzes the ability of modern pre-trained LLMs to deal with negation. The conclusion is that they do not.

1. Salud María Jiménez-Zafra, Roser Morante, María Teresa Martín-Valdivia, and L. Alfonso Ureña-López. 2020. [Corpora Annotated with Negation: An Overview](https://aclanthology.org/2020.cl-1.5). Computational Linguistics, 46(1):1–52.

   Short Summary: This is paper is a detailed survey of all corpora available with negation annotations. They include many languages and many tasks related to negation.


## Interesting papers to be discussed
These are the main papers to be discussed. Teams will choose two papers from this list. Teams may also suggest additional papers to the instructor to be added.


1. Md Mosharaf Hossain and Eduardo Blanco. 2022. [Leveraging Affirmative Interpretations from Negation Improves Natural Language Understanding](https://aclanthology.org/2022.emnlp-main.393). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 5833–5847, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.

1. Abhilasha Ravichander, Matt Gardner, and Ana Marasovic. 2022. [CONDAQA: A Contrastive Reading Comprehension Dataset for Reasoning about Negation](https://aclanthology.org/2022.emnlp-main.598). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 8729–8755, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.

1. Rituraj Singh, Rahul Kumar, and Vivek Sridhar. 2023. [NLMs: Augmenting Negation in Language Models](https://aclanthology.org/2023.findings-emnlp.873). In Findings of the Association for Computational Linguistics: EMNLP 2023, pages 13104–13116, Singapore. Association for Computational Linguistics.

# Paper Choices
## Team A choice

> Md Mosharaf Hossain and Eduardo Blanco. 2022. [Leveraging Affirmative Interpretations from Negation Improves Natural Language Understanding](https://aclanthology.org/2022.emnlp-main.393). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 5833–5847, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.

Justification: The paper skips formalisms and instead takes an empirical approach. The approach does not require manual annotations (although it uses parallel corpora already available). The experiments demonstrate better results in a handful of natural language understanding tasks (extrinsic evaluation).

## Team B choice

> Abhilasha Ravichander, Matt Gardner, and Ana Marasovic. 2022. [CONDAQA: A Contrastive Reading Comprehension Dataset for Reasoning about Negation](https://aclanthology.org/2022.emnlp-main.598). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 8729–8755, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.

Justification: The paper presents a very cool question-answering dataset that requires reasoning with negation. The creation process is clear, and there is plenty of room of improvement for more robust models (and smaller models too).


# Team A

> Md Mosharaf Hossain and Eduardo Blanco. 2022. [Leveraging Affirmative Interpretations from Negation Improves Natural Language Understanding](https://aclanthology.org/2022.emnlp-main.393). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 5833–5847, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.


## Summarizer
(Eduardo Blanco, by the Thursday before)

1. Introduction
   * Understanding negation is crucial to build intelligent systems. Humans use negation often, yet state-of-the-art models struggle with negation. Indeed, adversarial examples with negation confused models, and BERT suggest the same words to fill examples such as "Birds can ..." and "Birds cannot ..."
   * Definition: Affirmative interpretation == semantically equivalent sentence (paraphrase?) that does not include negation. Example: "John read part of the book" is an affirmative interpretation of "John didn't read the whole book"
     * Q: Are affirmative interpretation entailments? Looks like they are not guaranteed to be true?
   * Main idea: Retrieve large amounts of (sentence with negation, affirmative interpretation) pairs to train an "affirmative interpretation generation. Then, use this generator to feed models not only the sentence with negation, but also the affirmative interpretation.
   * The authors show that is works with three natural language understanding tasks: generating affirmative interpretations from AFIN, natural language inference (RTE, SNLI, MNLI), and sentiment analysis (SST-2).
     * Are all these tasks necessary?

2. Related Work
  * This is a standard section summarizing previous work. Main structure (per paragraph):
    * Older work: scope and focus of negation detection (mostly intrinsic evaluation except last reference).
    * Newer work: commonsense and negation, fine-tuning BERT to do better with negation via self-supervision.
    * Previous work using affirmative interpretations: they require human annotations and only do intrinsic evaluation (== generate affirmative interpretations "just because", not because it is useful to do something else.

3. Collecting Sentences with Negation and Their Affirmative Interpretations
  * The goal here is to come up with a large collection of (sentence with negation, affirmative interpretation) pairs to train an "affirmative interpretation generator." It would be great to just get one from somewhere, but there is no such a collection. Another option is to get humans to do it, but that would be tedious.
  * Their solution:
    1. Start with a parallel corpus.
    2. Select parallel sentences where only one has negation.
    3. Backtranslate into English

  * In an perfect world, these steps end up with the desired pairs (see examples in Table 2). But the steps are implemented using models, so: identifying negation and backtranslating is not perfect (examples in Section 3.4).

      Q: Why can we get by with a process that is not "perfect." Why not fix this? The authors state "Despite 100% correctness is not the goal, ..." Why isn't the goal to get it right?

  * Result: 153,273 (sentence with negation, affirmative interpretation) pairs.

4. Experiments with Natural Language Understanding Tasks

   1. Generating Affirmative Interpretations from Negation
     * The authors fine-tune a T5 tranformer (sequence-to-sequence) to generate affirmative interpretations from negation. Two options for training data:
       * AFIN training split (~2.1k pairs)
       * Blending AFIN and the 153k new pairs
     * Experiments: Blending yields better results. The paper presents automatic metrics and manual validation.

        Q: Isn't manual validation subjective?

   2. Natural Language Inference
     * The (sentence with negation, affirmative) interpretation an be seen as (premise, hypothesis) pairs in the context of natural language inference, where they hypothesis is entailed by the premise.
     * The authors start with a model trained with RTE, SNLI, and MNLI. Then, they fine-tune with their ~153k pairs. The outcome is a better model (better accuracy across the three corpora.
        Q: I am confused about the difference between "dev" and "neg. P-H."

   3. Sentiment Analysis

     * The authors compare a "standard" transformer (top in figure below) with one that takes two inputs the original input (with negation) and the affirmative interpretation (bottom in figure below).
  
        <img width="510" alt="Screen Shot 2024-01-08 at 3 11 58 PM" src="https://github.com/eduardoblanco/csc696H-Spring24/assets/9103274/e7f0b2ed-9bdb-436c-8bfc-4b83551d64a7">

     * Results go up, especially when negation is present in the input.


## Presenter
(Eduardo Blanco, by Tuesday before class)

Here is the [annotated paper](https://github.com/eduardoblanco/csc696H-Spring24/files/13881637/2022.emnlp-main.393-12.pdf) used to present.


## Discussion Lead
(Eduardo Blanco, by Tuesday before class)

Here are some question I plan to discuss:

1. Section 3
   1. Why did the authors use Norwegian and Spanish? What are the requirements to use another language?
   1. How are negations identified?
   1. Better machine translation (potentially) means better results of the collection process?
   1. Is it necessary to assess the quality of the result of Sections 3.1-3.3? How much worse is the paper if we get rid of Section 3.4?
   1. What would happen if the authors reported that in 75% of their "(sentence with negation, affirmative interpretation) pairs" the affirmative interpretation contains negation (and Section 4 stays the same)?

1. Section 4
   1. Would it be interesting to investigate if the authors need 153k pairs to train the affirmative interpretation generator? Would it make sense to attempt to collect more pairs?

1. Section 4.1
   1. Table 3: What are BLEU, chrf++, and METEOR? Can they be trusted?
   1. What do you trust more, the automatic metrics or the manual validation?
   1. Where do the meaning of the scores come from? Do we know who did the manual validation?

1. Section 4.2
   1. Why three natural language inference corpora?
   1. Do you need to replicate previous work (== get their results yourself)?
   1. Why doesn't the second block of Table 5 have results with BERT and XLNet?

1. Table 6:
   1. Why report results with the "dev" split?
   1. Why is there an improvement when the input does not have negation?
   1. What are important and unimportant negation?
   1. Can you trust results without reporting statistical significance?


# Team B

> Abhilasha Ravichander, Matt Gardner, and Ana Marasovic. 2022. [CONDAQA: A Contrastive Reading Comprehension Dataset for Reasoning about Negation](https://aclanthology.org/2022.emnlp-main.598). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 8729–8755, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.


## Summarizer
(Eduardo Blanco, by Tuesday)

This paper present a new question-answering benchmark that requires reasoning with negation. Rather that attempting to come up with a formal representation of negation, the authors use a task (answering questions) where the passage (i.e., the text to get answer from) includes negation.

1. Introduction
  * Negation is fundamental to human communication.
  * Several previous work have pointed out that state-of-the-art models consistently underperform when negation is present (see examples in [[Background|Understanding-Negation#background]].
  * First large-scale reading comprehension dataset
     Q: Reading comprehension == Question answering?
     Q: What is the threshold for large-scale?
  * Figure 1 summarizes the creation process. Three modification: paraphrase the negated statement, modify the scope of the negation, undo the negation. Crowdworking; they answer the same question given the three version of the passage.
  * Size: 14,182 questions, 200 unique negation cues.
     * Q: What is a contrastive dataset? Do questions have negation or only the passages?
  * Experiments with several known / existing models on the benchmarks. There is plenty of room for improvement (== humans do much better).

2. CondaQA Data Collection
  * Desiderata:
    1. Many negations (contrast with some work in [[Background|Understanding-Negation#background]], where they only deal with verbs.
    2. Questions should "require" dealing with the negation. Counterexample: "P: A doorless shower with brown tile. Q: What color is the tile? A: brown." (There is a negation, but it is irrelevant to answer the question).
    3. Contrastive groups: closely related passages but with different answers to the same question.

       Q: How do you check for "close relatedness"?
    4. "Questions should probe the extent to which models are sensitive to how the negation is expressed."

       Q: I don't get the difference with (3): "The dataset should feature contrastive groups: passages that are closely-related, but that may admit different answers to questions, in order to reduce models’ reliance on potential spurious cues in the data and to enable more robust evaluation"

       Can you have one without the other?

  * Overview: get passages from Wikipedia, crowdworkers choose one out of ten passages, crowdworkers make three edits, crowdworkers ask questions, crowdworkers answer questions using the original passage and the three edited passages.

    1. Passage Selection. Passages from Wikipedia containing negation (one or more words (e.g., "in the absence of"). The negation cues come from previous works. It is a strength that they include many part-of-speech tags.
       Q: A list? Figure 3 in the appendices provides some details but it is unclear where the list comes from.

    1. Crowdworker recruitment. I hadn't heard of Crowdaq before. There is a nice description but no justification. The decision are sound though.
       Q: Why a small pool?

    1. Contrastive Dataset Construction. They use Amazon Mechanical Turk. This is (perhaps?) the most important part of the construction process. High-level steps:

       * Crowdworkers choose one out of ten passages shown to them. It is unclear what the benefits are and the criteria they use to make choices??

       * Crowdworkers make three edits:
          * paraphrase (rewrite without changing the meaning),
          * scope (rewrite so that the scope is different; changes meaning), and
          * affirmative (get rid of the negation and "fix" whatever else is needed (e.g., didn't go -> went).

          Q: Why these three? Where is the proof that these (and other steps) satisfies the desiderata?

       * Crowdworkers asks three questions about the "implications of the negated statement in the original Wikipedia". They pay more to "creative workers". What is a such a worker, and how do they know?

          Q: What is a "implication of the negated statement"?

          Q: They pay more to "creative workers". What is a such a worker, and how do they know?
       
       * Crowdworkers answer questions. Answers are: Yes/No/don't know (a label) OR a span from the question OR a span from the answer.

       * It took 7 months of work (employing 36 crowdworkers!). That is a lot of work.
    
    1. Data Cleaning and Validation
       * They have 5 crowdworkers verify answers. Goal: "construct a high quality evaluation with fewer ambiguous examples." It looks like targeting the ambiguous (harder??) examples would be interesting too.
       * They kept in CondaQA only the examples that are verified by four out of the five crowdworkers.

          Q: Verification vs. Validating vs. Reannotating. Q: Is it fair to give the verifier the (previously annotated) answer and ask whether it is correct? It is unclear whether they do this or ask for the answer without showing the previously annotated answer.

3. CondaQA Data Analysis
  * A new dataset deserves a good analysis. Otherwise the reader just doesn't know how "cool" it is. They make several points:
    1. Basic statistics (Table 1): number of passages and questions, length, and so on.
    1. A lot of negation cues (two hierarchies: kind (single_world, affixal, multiword) and the token type). Figure 2 is very cool and uses (relatively) little space to make their point.
    1. Many inference strategies are required to answer the question (Table 2 and 12). This is crucial to justify that the problem is hard.
    1. Many editing strategies. But I miss the frequency.

       Q: I don't understand why the affirmative edit does not change the answer. But that could actually be good to avoid spurious artifacts.
          > "We find that the affirmative edits change the answers of 77.7% of questions
from the original Wikipedia passage

    1. No edit artifacts based on "simple" models.

4. Baseline Performance on CondaQA

  * They present results with several models. They call them "baselines" because all the models are borrowed from previous work. They do run the experiments and explore several ways to train them (with CondaQA and other datasets).
  * Two evaluation metrics: accuracy and group consistency (== Do you get right all the answers in these group?)
  * "Human accuracy is 91.94%, with a consistency score of 81.58%."

5. Results
  * Table 4:
     * UnifiedQA is pre-trained with a lot of question-answering datasets
     * More parameters is not necessarily better (could be justified with better results)
     * Fully Supervised == Train with CondaQA (training / dev splits, of course)
     * Few-shot: no training with CondaQA but a handful of examples in the prompt/instruction (Recall that UnifiedQA is already trained with a lot of QA datasets)
     * Zero-shot: no training with CondaQA and no examples in the prompt/instruction (but UnifiedQA is already trained with a lot of QA datasets)
     * Summary of their numbers:
        * UnifiedQA is by far the best; the larger the better (73.26)
        * Zero-Shot with super large UnifiedQA (11B) is almost the best (73.11)
        * Consistency is bad (40.02). So models are not good at least at some point with negation. They may always default to the same answer?
        * LLMs with no QA fine-tuning underperform (66.28, most much lower).

6. Analysis
  * They look at a few errors and provide some high-level insights into the kind of errors made. This analysis can be automated: we know that the model made an error comparing with the ground truth, and then they look at question length, whether answers change within a group, etc. This analysis is very different than the one under "Commonsense inferences" (Table 2 and 12).

       

## Scribe
(Eduardo Blanco, discussion from Tuesday by Wednesday, discussion from Thursday by Friday)

### Minutes from Tuesday, 01/16/2024

Below "pair" means (sentence with negation, affirmative interpretation) pair.

1. The extrinsic evaluation using NLU tasks makes the paper much stronger.

1. 150k pairs is fine, but there is no justification for that number. The 1% yield is rather disappointing (Table 1). Idea: come up with a method that gets more pairs from the same parallel data (14M parallel sentences).

1. The paper only deals with English (except for using other languages as a proxy to get the pairs.

1. Positive vs. Affirmative. _Positive_ has an "accepted meaning" already in the field (positive sentiment == good). Affirmative means "without negation." As long as you are consistent within a paper everything is fine, but redefining a term that is generally understood to mean something else is not a good idea.

1. We clarified that the sentences in Norwegian and Spanish are only used to get (sentence with negation, affirmative interpretation) pairs, and that everything in a pair is in English. The other languages are "proxies" to get the pairs we care about.

1. Getting more (sentence with negation, affirmative interpretation) could yield better results with NLU tasks (or at least it is probably worth checking it). This could include sentiment and other NLU tasks (presumably any, but we don't know that). This is just an hypothesis. It would need to be tested.

1. The same approach to get pairs can be used with parallel corpora in another language (English - another language) as long as you have a negation cue detector, a machine translation system, and parallel corpora.

1. It is possible that larger and better transformers (compared to RoBERTa) do not benefit at all from the affirmative interpretations.

1. The approach is task-agnostic and model-agnostic. However, the paper only provides evidence for a handful of NLU tasks and RoBERTa. Showing that it works with more tasks and more models would strengthen the paper.

1. There is no empirical evidence that the 150k pairs are needed to train the affirmative interpretations generator. Does training it with 5k / 10k / however many pairs yield the same results? There is no reason to train with 150k unless it is beneficial.

1. The quality analysis of the 150k adds value despite it has no influence in the NLU results. The NLU results is what really matters; learning from noisy pairs is fine. High-quality pairs without improvements in NLU would be worse than low-quality pairs with better results in NLU tasks.

1. When it comes to the affirmative interpretation generator, the novelty is the idea to train one and getting the data to train it. The actual training is easy: huggingface and some gpus / running time.

1. "Sometimes this happens" is not a very strong statement in a paper. Is it once? 10% of the time? 99%? There was some disagreement about whether looking at a relatively small (say 100) examples and saying "in 10% of these 100 examples X happens" is much stronger. The jury is out.

1. "Gold standard" is a "perfect quality" dataset. Whether a gold standard really exists is up to discussion.

1. ChatGPT (and probaly any simple prompt with any LLM) appears to not be robust enough to get more pairs:
   <img width="686" alt="Screenshot 2024-01-16 at 4 33 31 PM" src="https://github.com/eduardoblanco/csc696H-Spring24/assets/9103274/a10f55fc-5052-44c0-ad14-e1b52dc233ee">

1. A cool (and obvious?) enhancement would be to improve machine translation. A paper under Background makes an analysis and concludes that translating sentences that contain negation is harder than sentences that do not. The "affirmative interpretation generator," if redesigned to generate the affirmative interpretations in a second language, is also a machine translation system.

1. The affirmative interpretations are fine. But it remains to be seen whether any paraphrase of the negation (regardless of whether it contains negation) is also beneficial. Showing that the output of a paraphraser (e.g., T5 fine0tuned for paraphrasing) is worse that the affirmative interpretation generator (e.g. T5 for paraphrasing and finetuned to generate affirmative interpretations) would strengthen the paper.

1. Table 4: The qualitative analysis does show that blending is beneficial. However, it is possible that a generator trained without blending (i.e., only with the 3k pairs from AFIN) yields the same or better results for sentiment analysis. If so, the whole paper would (kind of) fall apart. The whole point of the paper is that the 150k are useful.


[incomplete, to be completed by Wednesday]


### Minutes from Thursday, 01/18.2024

Main topics of discussion:

#### More discussion of "Leveraging Affirmative Interpretations"

1. There are many valid affirmative interpretations for a sentence with negation. Using more than one may be beneficial.
1. Generating the affirmative interpretation in a new language may be beneficial. Today we have multilingual models. A machine translation system that does not use negation would solve this.
1. Idea to generate as many affirmative interpretations as you want: modify the decoder to not use negation. Advantages: no need for parallel corpora, negation cue detector, or machine translation. Question: can this be learned or hard coding the words to be banned is fine?

      Keyword for those interested: Constrained decoding. [MentionFlags](https://aclanthology.org/2021.acl-long.9/) is a neat idea to ensure a token in the input also appears in the output. Can you change it to make sure certain tokens are never in the output (regardless of whether they are in the input)? There are other (and perhaps more elegant) solutions for constrained decoding.


#### CondaQA
1. This paper presents a new corpus. To justify a new workshop you need to show how it is different than others and that it is difficult (== not easily solvable with existing models).

1. The steps to create CondaQA are fine. But they have limitations:
   1. Wikipedia has only polished English, but it may not be representative of English.
   1. Crowdworkers choosing passages may mean that they choose the easiest one. But some negations should not be edited (good example in the paper)
   2. Crowdworkers writing questions and edited passages may result in "artficial" natural languages. Out there in the real world people ask questions when they do not know the answer. Crowdworkers had the answer in from of them.

      Idea: Figure out a way to get "genuine" questions whose answers require dealing with negation. "Genuine" means from reddit, quora, or any other source. The point is not to pay somebody to write a question. In [this paper](https://aclanthology.org/2022.naacl-main.345/), we have a bunch of rules to retrieve yes-no questions from dialogues. We basically make the point that this strategy is better than what previous work did (pay crowdworkers to ask and answer yes-no questions). Can you do the something similar?

1. Accuracy vs. Consistency. Accuracy per label will also be interesting. Consistency is a more restrictive metric.

1. UnifiedQA is pretrained on many question-answer pairs (~1M). Direct comparison with transformers that are not pretrained with QA data may not be fair.


#### Pretraining LMs to understand negation

Getting better results with CondaQA or any other task that requires "negation understanding" is fine. But it would be much better to figure out a way to pretrain any language model to do better with negation. That language model could be used to do better in any (all?) benchmark that requires negation understanding.

The "NLMs: Augmenting Negation in Language Models" is an approach to do this. The idea is simple:
1. Get two sentences from Wikipedia: (sent1, sent2)
2. Add negation to sent2 and call it no_sent2
3. Pretrain the transformer to figure out whether sent1 is followed (in the original text) by sent2 or no_sent2.

It is a bit more complicated in terms of defining losses and the like, but that's the general idea

The idea is cool and there are many possible improvements:
1. It seems weird that they only work with ~25k pair since they are working with the whole Wikipedia
1. Add negation via prompting or some other strategy. They rely on rules.
1. I think they only add negation to the verb. But there are many other ways to add negation (e.g., substitute the subject with "no one").
1. Remove negation in addition to add it
1. Add and remove negation in the first sentence, not only the second one.
1. You may need more context (e.g., sent3) to figure out whether sent2 or no_sent2 is the correct one
1. Create more self-supervision with the affirmative interpretations we have discussed early. If you swap a sentence with negation with an affirmative interpretation, you are getting an extra "positive" example.

#### Final thoughts
Very briefly presented an analysis paper that shows that multimodal models (vision + language) also struggle with negation. An analysis paper is a great project if you can identify serious problems. You can also get inspiration from an "analysis" paper and come up with better models to do better (i.e., partially alleviate the problem the analysis paper points out).


## Discussion Lead
(Eduardo Blanco, by Thursday before class)

I plan to use
[slides](https://github.com/eduardoblanco/csc696H-Spring24/files/13969822/02_understanding_negation_discussion.pdf) and
my annotated version of
[CondaQA](https://github.com/eduardoblanco/csc696H-Spring24/files/13969854/2022.emnlp-main.598-23.pdf)
and
[NLMs: Augmenting Negation in Language Models](https://github.com/eduardoblanco/csc696H-Spring24/files/13969843/2023.findings-emnlp.873-3.pdf).
Additionally, analysis [paper on negation and vision-and-language models](https://github.com/eduardoblanco/csc696H-Spring24/files/13969842/2021.blackboxnlp-1.27-3.pdf).


### Warm-up: More questions about Tuesday's paper

1. Why only one affirmative interpretation per negation? Aren't there many ways to convey the same meaning without negation?

   > I didn't fill the tank last time.

   Affirmative Interpretations:
      * Last time I put some gas in the tank
      * Last time I only bought a few gallons of gas
      * and so on

1. Today we have multilingual models. Generating affirmative interpretations in some languages may be easier than in others. It is possible that training with affirmative interpretations in multiple languages is beneficial.

1. Can you make the decoder of a text generator not use negation (== have a hard rule that removes negation from the vocabulary). That may be a good strategy to automatically generate as many affirmative interpretations as you want (without needing parallel corpora, a negation cue detector, or a machine translation system. In other words: Can you get a system to paraphrase to never use negation? If you can, you have a better way to generate affirmative interpretations. Here is [a paper](https://aclanthology.org/2021.acl-long.9/) that makes sure that some tokens are in the input (what you would need is to ban negation cues!). If interested on this, look for work on _contrained decoding_.


### CondaQA: Quick presentation of the paper

I will use this annotated version of the paper. Some questions are borrowed from the summary. This usually won't happen, but I have all the roles this week so it is difficult to have solid boundaries.

Points to be discussed. Good or bad?

1. CondaQA major steps:

   1. The original passage comes from Wikipedia.

   1. Crowdworkers choose which passage (out of ten they want to work on.

   1. Crowdworkers maker edits

   1. Crowdworkers write questions

   1. Crowdworkers answer questions

1. CondaQA has many negation types (Figure 2)

1. Section 4 is titled "Baseline Performance on CondaQA." Aren't baselines too simple?

1. Accuracy and Group Consistency. Which one is more informative?

1. Table 4:

   1. Which column is the most important?

   1. Understanding the requirements to get each to work (params and what was used to pretrain the models).

Working with CondaQA is a cool project. Ideas?


### More discussion topics

1. Whatever LLMs know about negation was learned without specific components for negation (masking tokens, next sentence prediction, etc.). Can we use self-supervision to do better with negation? Here is a nice paper doing this: [NLMs: Augmenting Negation in Language Models](https://aclanthology.org/2023.findings-emnlp.873). Main idea:
   1. Get pairs (sent1, sent2) from Wikipedia
   2. Add negation to sent2 (with some rules, let's call it no_sent2)
   3. Use (sent1, sent2) and (sent1, no_sent2) as a source of self-supervision to pretrain LLMs.

   Let's discuss improvements!

1. Many papers just point out what the problem with negation is. You do not need strong results (solutions) to have contributions. Pointing out issues makes for cool contributions too. And these papers are great sources of "cool research to work on." I plan to go over how we would approach the problem of whether multimodal problems / models face challenges with negation. Relevant paper: [Investigating Negation in Pre-trained Vision-and-language Models](https://aclanthology.org/2021.blackboxnlp-1.27).


### Additional papers on the topic

1. Rituraj Singh, Rahul Kumar, and Vivek Sridhar. 2023. [NLMs: Augmenting Negation in Language Models](https://aclanthology.org/2023.findings-emnlp.873). In Findings of the Association for Computational Linguistics: EMNLP 2023, pages 13104–13116, Singapore. Association for Computational Linguistics.

   Short summary: This paper presents a self-supervised approach to fine-tune LLMs to be more robust against negation

1. Arian Hosseini, Siva Reddy, Dzmitry Bahdanau, R Devon Hjelm, Alessandro Sordoni, and Aaron Courville. 2021. [Understanding by Understanding Not: Modeling Negation in Language Models](https://aclanthology.org/2021.naacl-main.102). In Proceedings of the 2021 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies, pages 1301–1312, Online. Association for Computational Linguistics.

   Short summary: This paper is an early effort with similar goals than the paper above. The authors fine-tune BERT using self-supervision with negation to make it more robust when negation is present.

1. David Kletz, Marie Candito, and Pascal Amsili. 2023. [Probing structural constraints of negation in Pretrained Language Models](https://aclanthology.org/2023.nodalida-1.54). In Proceedings of the 24th Nordic Conference on Computational Linguistics (NoDaLiDa), pages 541–554, Tórshavn, Faroe Islands. University of Tartu Library.

   Short summary: This papers probes LMs to shed light into how they represent negations. The authors target negation identification polarity of surrounding words.

1. Md Mosharaf Hossain, Venelin Kovatchev, Pranoy Dutta, Tiffany Kao, Elizabeth Wei, and Eduardo Blanco. 2020. [An Analysis of Natural Language Inference Benchmarks through the Lens of Negation](https://aclanthology.org/2020.emnlp-main.732). In Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP), pages 9106–9118, Online. Association for Computational Linguistics.

   Short summary: This papers analyzes NLI corpora when it comes to negation. The authors conclude that there are very few negations, and they few negation in these corpora are often unimportant. Unsurprisingly, models trained with this corpora are not robust when negation is present in the input

1. Md Mosharaf Hossain, Dhivya Chinnappa, and Eduardo Blanco. 2022. [An Analysis of Negation in Natural Language Understanding Corpora](https://aclanthology.org/2022.acl-short.81). In Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (Volume 2: Short Papers), pages 716–723, Dublin, Ireland. Association for Computational Linguistics.

   Short summary: This is a follow-up to the paper above. The authors expand the analysis to other natural language understanding tasks and conclude that the problem with negation is widespread.

1. Radina Dobreva and Frank Keller. 2021. [Investigating Negation in Pre-trained Vision-and-language Models](https://aclanthology.org/2021.blackboxnlp-1.27). In Proceedings of the Fourth BlackboxNLP Workshop on Analyzing and Interpreting Neural Networks for NLP, pages 350–362, Punta Cana, Dominican Republic. Association for Computational Linguistics.

   Short summary: This paper presents an analysis of multimodal models (vision and language) when the language (text) contains negation. The authors make improvements on existing corpora to incorporate negations. They "find that these models severely underperform in the presence of negation," which is good for us!