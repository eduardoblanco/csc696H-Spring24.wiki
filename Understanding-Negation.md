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

Here are the slides.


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


## Scribe
(Eduardo Blanco, discussion from Tuesday by Wednesday, discussion from Thursday by Friday)

### Minutes from Tuesday, 01/16/2024
1. Eduardo Blanco presented the paper chosen by Team A.
1. 

### Minutes from Thursday, 01/18.2024
1. Eduardo Blanco presented the paper chosen by Team A.
1. 

## Discussion Lead
(Eduardo Blanco, by Thursday before class)

Here are the slides.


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