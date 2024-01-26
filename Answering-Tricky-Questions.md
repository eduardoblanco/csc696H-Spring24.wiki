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
(First and Last Name, by the Thursday before)

(Summary of the paper, see [[Teams and Role Assignments|Paper-Discussion-‐-Roles]])


## Presenter
(Jacob Quintero by Tuesday before class)

(Materials to be used in the presentation, see [[Teams and Role Assignments|Paper-Discussion-‐-Roles]]. The materials could be slides, annotated paper, etc.)


## Discussion Lead
(First and Last Name, by Tuesday before class)

(List of questions to be discussed about the paper. The Discussion Lead can also upload materials to be used (e.g., slides))


# Team B

> Eunsol Choi, He He, Mohit Iyyer, Mark Yatskar, Wen-tau Yih, Yejin Choi, Percy Liang, and Luke Zettlemoyer. 2018. [QuAC: Question Answering in Context](https://aclanthology.org/D18-1241). In Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing, pages 2174–2184, Brussels, Belgium. Association for Computational Linguistics.


## Summarizer
(Urvika Gola, by Tuesday)

(Summary of the paper, see [[Teams and Role Assignments|Paper-Discussion-‐-Roles]])


## Scribe
(Oghenevovwe Ikumariegbe, discussion from Tuesday by Wednesday, discussion from Thursday by Friday)

### Minutes from Tuesday, 01/16/2024
(Minutes of the discussion from Tuesday)


### Minutes from Thursday, 01/18.2024
(Minutes of the discussion from Thursday)


## Discussion Lead
(Saiful Islam Salim, by Thursday before class)

(List of questions to be discussed about the paper. The Discussion Lead can also upload materials to be used (e.g., slides))


### Additional papers on the topic

(List of any papers or resources that the Discussion Lead used to prepare or plans to discuss, including short summaries)

1. (Citation)

   Short summary: (Short summary of the paper / resource)

