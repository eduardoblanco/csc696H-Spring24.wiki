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
## Team A choice:

> Md Mosharaf Hossain and Eduardo Blanco. 2022. [Leveraging Affirmative Interpretations from Negation Improves Natural Language Understanding](https://aclanthology.org/2022.emnlp-main.393). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 5833–5847, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.

Justification: The paper skips formalisms and instead takes an empirical approach. The approach does not require manual annotations (although it uses parallel corpora already available). The experiments demonstrate better results in a handful of natural language understanding tasks (extrinsic evaluation).

## Team B choice:

> Abhilasha Ravichander, Matt Gardner, and Ana Marasovic. 2022. [CONDAQA: A Contrastive Reading Comprehension Dataset for Reasoning about Negation](https://aclanthology.org/2022.emnlp-main.598). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 8729–8755, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.

Justification: The paper presents a very cool question-answering dataset that requires reasoning with negation. The creation process is clear, and there is plenty of room of improvement for more robust models (and smaller models too).


# Team A

> Md Mosharaf Hossain and Eduardo Blanco. 2022. [Leveraging Affirmative Interpretations from Negation Improves Natural Language Understanding](https://aclanthology.org/2022.emnlp-main.393). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 5833–5847, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.


## Summarizer
(Eduardo Blanco, by the Thursday before)

## Presenter
(Eduardo Blanco, by Tuesday before class)

## Discussion Lead
(Eduardo Blanco, by Tuesday before class)


# Team B

> Abhilasha Ravichander, Matt Gardner, and Ana Marasovic. 2022. [CONDAQA: A Contrastive Reading Comprehension Dataset for Reasoning about Negation](https://aclanthology.org/2022.emnlp-main.598). In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 8729–8755, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.


## Summarizer
(Eduardo Blanco, by Tuesday)

## Scribe
(Eduardo Blanco, by Wednesday)

## Discussion Lead
(Eduardo Blanco, by Thursday before class)


### Additional papers on the topic:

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