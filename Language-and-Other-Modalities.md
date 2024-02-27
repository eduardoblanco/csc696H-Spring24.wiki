See [[schedule|Paper-Discussion-‐-Schedule]] and [[roles|Paper-Discussion-‐-Roles]].

# Reading List

## Background
These are papers and other resources that will help understand and frame the research topic. This readings are optional but provide context to understand the "interesting papers" listed below. 

1. Antol, S., Agrawal, A., Lu, J., Mitchell, M., Batra, D., Zitnick, C. L., & Parikh, D. (2015). Vqa: Visual question answering. In Proceedings of the IEEE international conference on computer vision (pp. 2425-2433). [paper](https://openaccess.thecvf.com/content_iccv_2015/html/Antol_VQA_Visual_Question_ICCV_2015_paper.html)

   Short summary: Answering (written) questions about images. Old but it is good to know the early(ish) work. More (follow-up papers, more benchmarks, leaderboars, etc.) [here](https://visualqa.org/).

1. Chris Dongjoo Kim, Byeongchang Kim, Hyunmin Lee, and Gunhee Kim. 2019. [AudioCaps: Generating Captions for Audios in The Wild](https://aclanthology.org/N19-1011). In Proceedings of the 2019 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies, Volume 1 (Long and Short Papers), pages 119–132, Minneapolis, Minnesota. Association for Computational Linguistics. Paper and examples](https://audiocaps.github.io/)

1. Jing Gu, Eliana Stefani, Qi Wu, Jesse Thomason, and Xin Wang. 2022. [Vision-and-Language Navigation: A Survey of Tasks, Methods, and Future Directions](https://aclanthology.org/2022.acl-long.524). In Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 7606–7623, Dublin, Ireland. Association for Computational Linguistics.

   Shot summary: Survey of benchmarks and tasks that are about getting a computer to follow natural language instructions (== act).

1. [Invited Talk](https://us06web.zoom.us/rec/play/zVY0g0L3khSZ4NML4EjKw8M3TvMHEKl1LRouAtEyJl8WfTT7Qu1yavsyfW3VLuVB-70OPGzmUo2bW-51.lh2VfJJW-iHATvqw) at CoNLL 2023 by Mohit Bansal.

## Interesting papers to be discussed
These are the main papers to be discussed. Teams will choose two papers from this list. Teams may also suggest additional papers to the instructor to be added.

1. David Chan, Austin Myers, Sudheendra Vijayanarasimhan, David Ross, and John Canny. 2023. [IC3: Image Captioning by Committee Consensus](https://aclanthology.org/2023.emnlp-main.556). In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, pages 8975–9003, Singapore. Association for Computational Linguistics.

   Short summary: Simple idea to generate better captions. The authors define what a "good" caption is. This paper is also related to [[Ground-Truth, Ground-Truths, and-Evaluation]]

1. Arushi Goel, Basura Fernando, Frank Keller, and Hakan Bilen. 2023. [Semi-supervised multimodal coreference resolution in image narrations](https://aclanthology.org/2023.emnlp-main.682). In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, pages 11067–11081, Singapore. Association for Computational Linguistics.

   Short summary: Coreference resolution across images and text. New losses and semi-supervised strategies to learn from limited data. Hard problem so far from perfect results.

1. Anwen Hu, Shizhe Chen, Liang Zhang, and Qin Jin. 2023. [InfoMetIC: An Informative Metric for Reference-free Image Caption Evaluation](https://aclanthology.org/2023.acl-long.178). In Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 3171–3185, Toronto, Canada. Association for Computational Linguistics.

   Short summary: Looks like the perfect metric for image caption evaluation: reference-free and more details than whether it is correct. Also relevant to [[Ground-Truth, Ground-Truths, and-Evaluation]]

# Paper Choices
## Team A choice

(Team A will choose a paper from "Interesting papers to be discussed" by the Tuesday before)

> Arushi Goel, Basura Fernando, Frank Keller, and Hakan Bilen. 2023. [Semi-supervised multimodal coreference resolution in image narrations](https://aclanthology.org/2023.emnlp-main.682). In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, pages 11067–11081, Singapore. Association for Computational Linguistics.

Justification: Interesting task!

## Team B choice

(Team B will choose another paper from "Interesting papers to be discussed" by the Thursday before)


> David Chan, Austin Myers, Sudheendra Vijayanarasimhan, David Ross, and John Canny. 2023. [IC3: Image Captioning by Committee Consensus](https://aclanthology.org/2023.emnlp-main.556). In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, pages 8975–9003, Singapore. Association for Computational Linguistics.

   Short summary: Simple idea to generate better captions. The authors define what a "good" caption is. This paper is also related to [[Ground-Truth, Ground-Truths, and-Evaluation]]

Justification: (Brief justification of the choice).


# Team A

> Arushi Goel, Basura Fernando, Frank Keller, and Hakan Bilen. 2023. [Semi-supervised multimodal coreference resolution in image narrations](https://aclanthology.org/2023.emnlp-main.682). In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, pages 11067–11081, Singapore. Association for Computational Linguistics.

## Summarizer
(MohammadHossein Rezaei, by the Thursday before)

### Proposed Method
* Vision-Language Framework: Integrates visual and textual data for MCR, leveraging a semi-supervised learning approach to improve mention grounding and disambiguation.
* Semi-Supervised Learning: Combines a small set of annotated data with a larger set of unannotated data, enhancing the model's ability to learn from complex multimodal contexts.
* Task-Specific Losses: Introduces novel loss functions tailored to the unique challenges of MCR, focusing on improving the precision of coreference chains and the accuracy of visual grounding.

### Experiments and Evaluation
* Dataset and Metrics: Utilizes the Coreferenced Image Narratives (CIN) dataset, employing comprehensive metrics to evaluate the performance of coreference resolution and mention grounding.
* Baseline Comparisons: Benchmarks against existing models and approaches, demonstrating significant improvements in accuracy and efficiency.
* Qualitative Analysis: Presents detailed case studies to illustrate the model's effectiveness in challenging scenarios, highlighting its ability to resolve ambiguous references and accurately link textual mentions to visual entities.

### Discussion and Future Work
* Insights and Implications: Discusses the implications of the findings for the field of multimodal coreference resolution, emphasizing the potential for semi-supervised learning in advancing MCR research.
* Limitations and Challenges: Acknowledges current limitations, including the dependency on high-quality visual data and the need for further refinement of task-specific losses.
* Future Directions: Exploring more diverse datasets, refining the learning framework, and extending the model to other languages and modalities.


## Presenter
(Reza (Rey) Sanayei by Tuesday before class)

Here is the [annotated paper](https://github.com/eduardoblanco/csc696H-Spring24/files/14378529/2023.emnlp-main.682.pdf) used to present.


## Discussion Lead
(Mayank Singh, by Tuesday before class)

(List of questions to be discussed about the paper. The Discussion Lead can also upload materials to be used (e.g., slides))

1. How are mentions found? Not "mentioned" anywhere.
2. Are the parameters of the text and visual encoders frozen or learned? I believe they are learned as they wouldn't need the ITC and MLM loss otherwise.
3. The coreference loss (CR) seems to degrade performance in the ablation experiments. Why are the authors still using it?
1. What is the point of the MLM loss? The authors are already initializing the text encoder with BERT parameters. They don't show an independent ablation for MLM. Probably, they want to learn the new data distribution of image narrations? What if we remove MLM and ITC from the final model?
6. They don't define MUC, B^3 and CEAF anywhere in the paper. 
4. The authors only conduct experiments with 20% labeled samples and get a score of 60.04 CoNLL F1 (Table 3) . This is almost equivalent to their final score of 61.79 (Table 1). Considering, the F1 for text-only model is 50.67 (Table 1), are we sure that the gain of almost 10 F1 is coming from labeled data (could it be coming from unlabeled data instead and labeled data is useless)? If my suspicion is correct, their assertion that they learnt a considerable amount from very few labeled data is wrong. Why did they not test with 0 labeled data? Similarly, what is the effect of labeled and unlabeled data separately on narrative grounding?
5. What is the motivation behind the order of ablations? Why was BBR ablated before GD? Why were MLM and ITC not separately ablated? Why PCR before PGD? I think the ablations need more principled experiments.
8. What is a singleton (in section 5.1)?
9. There is no study provided on the mention-mention similarity threshold used to calculate pseudo-positives (U1).

# Team B

> David Chan, Austin Myers, Sudheendra Vijayanarasimhan, David Ross, and John Canny. 2023. [IC3: Image Captioning by Committee Consensus](https://aclanthology.org/2023.emnlp-main.556). In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, pages 8975–9003, Singapore. Association for Computational Linguistics.

   Short summary: Simple idea to generate better captions. The authors define what a "good" caption is. This paper is also related to [[Ground-Truth, Ground-Truths, and-Evaluation]]


## Summarizer
(Devesh Sawant, by Tuesday)

* Introduction 
   * Authors intend to solve the question of generating a comprehensive summary of the image covering all the information from individual captions covering different viewpoints of that image. 
   * Existing work generate single viewpoint summaries that contain a subset of the relevant information, but not all. 
   * Propose a human expert consider a set of captions and generate new captions that utilize all the relevant info while filtering incorrect information. 
   * Use off the shelf VLMs for the sample captions along with LLMs to generate the 'multi view' captions. 

* Related  
   * Previous work on image captioning models covers a variety of approaches ranging from trying to improve the diversity of output captions, create dense caption including the full description etc 
   * One work closest to the approach of the paper leverages a CLIP model to extract key tags from the image and uses GPT-3 to generate captions. 
   * This work in comparison  generates a single caption integrating captions from multiple sampled viewpoints using temperature sampling from a base image captioning model.

* Methods 
   * Introduce IC3 - "Image  captioning by Committee Consensus". Use a standard captioning  model and then use a LLM to summarize into a single summary caption. 
   * Image captioning model – M, Image – I. Generates a set of tokens together called caption C.  
   * Traditional models used maximum likelihood estimation computed using beam search. However, beam search can generate bland, repetitive captions. 
   * Instead they use temperature sampling, where top k captions are chosen with highest likelihood. A temperature parameter is used to modulate the distance between the samples and the reference distribution. 
   * This caption set is summarized using a summarization model that does not see the image. A LLM is used with zero shot summarization.
   * Two  high quality image captioning image datasets used are OFA and BLIP which are fine tuned for captioning on the MS COCO dataset. 
   * Prompt selection: A  prompt encouraging the model to summarize as much information present in the input captions comprehensively and convey uncertainty in case scene is unclear.
      - Used "This is a hard problem" to improve performance by a little. 
      - Use phrases like "possibly incorrect" when uncertain. 

* Evaluation
   *Used two novel measures of caption quality as existing n gram matching scores do poorly (multiple references with respect to a caption will have lower overlap taken pairwise even though caption is a summary of the references) 
   * CLIP recall – compute the clip score (cosine similarity between image and caption embedding)  for the image and each generated caption and then rank the correct one of these. Then the mean reciprocal rank is computed – sum of inverse of rank of all queries (separate generated sets of caption in this case) 
   * Content coverage: measures total information provided by all the references in the summarized caption.  
      * One counts exact nouns/verbs in each caption from any reference caption and averages them over the set of verbs and nouns. 
      * Other one is fuzzy (uses threshold) 
   * Human evaluation -  
      * Helpfulness – how helpful is the image to someone who hasn't seen the image 
      * Correctness – how factual is the caption in describing the image 
   * Reference baseline – summarize human annotated references and evaluate these metrics on them. 

* Results: 
   * Two experiments were performed – head to head experiments and mean opinion score (https://en.wikipedia.org/wiki/Mean_opinion_score).  baselines are OFA,BLIP and reference. 
   * IC-3 augmented models outperform baselines on the MS-COCO  dataset in head to head human evaluation and mean opinion score in helpfulness. Performance improvements with regards to correctness is potentially insignificant. 
   * _MRR_- mean reciprocal recall, _Hard MRR split_ – 200 challenging images for CLIP recall that they chose by picking the 200 examples that had the worst MRR evaluated on the baseline. 
   * Also evaluated on a _Hard MRR split_ (COCO) which showed IC3 outperforms OFA /BLIP baselines 
   * On Hard MRR split (OFA and BLIP), IC3 outperform OFA and references on both helpfulness and correctness. However, still struggle with BLIP. IC3 manages noise better but still not completely. 
   * Automated evaluations on MS-COCO and Flickr-30. 
      * IC3 outperforms all baselines including human reference baseline on **CLIP recall** and **content coverage** (exact/fuzzy match). 
      * On content coverage, IC3 prioritizes noun recall over verb. 

* Limitations
   * Captions can produce hallucinations induced by the base model. Inconsistent information among captions, and uncertainty between one object interpreted as multiple objects. 
   * Captions depending on the context the image (like alt text)  seems to be hard to generate even though IC3 should be able to include the context and be controllable.  
   * Evaluations/ experiments incur large costs if closed source LLMs like GPT-3 are used.
* Conclusions
   * IC3 is a novel method to generate a single caption by integrating multiple candidate captions from a distribution. It summarizes a lot of information while also increasing detail of the descriptions.   It is also simple to implement and relatively cost effective. 
   
## Scribe
(Elliot Justice, discussion from Tuesday by Wednesday, discussion from Thursday by Friday)

### Minutes from Tuesday, 02/20/2024
Defined Co-reference and identified challenges with having languages models resolve correct targets

Grounding: identifying which part of an image region is referred to within a textual description

issues from prior work
- other teams were using only overly simplistic samples/data sets
- rule models from prior works fail on complex tasks
- use of pre-trained object detectors (which paper under discussion also used)

semi-supervised vs weakly-supervised - small amounts of labeled data and large amounts of unlabeled data used during training  


complaint: task specific loss not preferred over a generic loss
	"only real contribution here is the losses, everything else is boilerplate"

debate: answer questions about features and text or to solve coreference problems?
	unclear resolution, discussion trended towards preferring answering QA over just standalone co-reference resolution

using synonyms to cause perturbations to preserve annotation consistency

task overview: find image reasons for a text using fancy formula for co-reference scoring
Question: is the dimensions/input is the narrative or with the narrative with mentions already identified
(latter is easier since it avoids compounding errors) 

common for researchers to focus nouns/noun phrases/pronouns and nothing else due to difficulty of coreference annotation 


architecture setup
- object detector isolates different regions
- take encoding from image analysis and encodings from text/narrative then pass it all to a single model without modifications
- use of many different loss functions: cross entropy,  co-reference loss, grounding loss, bounding box regression, marginal loss, pseudo grounding loss, image-text contrastive loss 

experiments + results
- 1k labeled 50k pseudo labeled, focused on nouns/pronouns for accuracy metrics
- complaint about table one for including models that were never trained on co-reference modeling just to say "ours does better"
- 6% improvement over works not set up for this task
- pronoun co-reference harder than noun co-reference 
- model training performance not gated by lack of labeled samples, and does better with more unlabeled samples
- observation: is labeled data even necessary for this task?
- lack of learning curve graph annoying
- observation: ablation study results are inadequate, don't cover all combinations and don't analyze losses individually



discussion
- are the parameters of the text and visual encoders frozen (i.e pretrained) or learned for the task
    - suspect they are learned for the task due to architecture discussion on the use of losses mentioned in the architecture section 
- why is masked language modeling (MLM) even present in the paper under discussion since BERT is trained with MLM	
    - inconclusive 
- why not use co-reference loss for pseudo label ?
    - avoid overfitting since grounding score was above a certain threshold



### Minutes from Thursday, 01/18.2024

generate a single caption from multiple sources
offset previous work that only used a single source
caption NN + LLM take an image generate a caption, produce different summaries, combine into final summary
"summary of summaries"

why important? single source models may not capture all useful/important details of the image
dubious: authors claim their captions are semantically complete, but this is not realistic or provable

models and prompts
- GPT-3 for summarization with zero shot prompting
- "student trains the teacher" approach 
- temperature based sampling  used to diversify generated summaries

complaint: unable to verify how often the captions used were just re-hashings of each other and not really diverse

evaluation
- authors don't do a through evaluation of the caption quality prior to the consensus model
- evaluation done via human assessment and CLIP-recall
- don't use n-gram matching since generated text has no overlap with gold-standard
- overlap of nouns/verbs and word embedding distance to assess how well new caption captures details
- humans separately evaluated helpfulness of caption and the correctness of the generated caption to the gold standard

correctness vs helpfulness, off-and on debate about which is better, overall stance seems to lead towards correctfullness being preferred

discussion/questions
- can the sampling method in the Thursday paper benefit the results/methods of the Tuesday paper?
    - possibly, but needs to use pronouns over nouns for some reason?



Project comments
- "how do you tell the caption is good or not before you implement it" since simplistic metrics (precision, recall, accuracy) don't apply well to generative text problems
- suggested alternative approach , slice the image into blocks and summarize each block individually instead of generating multiple captions over the same image



## Discussion Lead
(Sarah Song, by Thursday before class)

(List of questions to be discussed about the paper. The Discussion Lead can also upload materials to be used (e.g., slides))
1. The paper uses mean reciprocal recall to measure how much actual information from the captions are recorded. Is this the right/appropriate measure? which other measures can we think of that reflect well on the goals of the task?
2. How is encouraging uncertainty helpful? Can we exclude those uncertain parts when generating the summary?
3. Is the use of capitalization something only effective in GPT-3?
4. Where do the human reference captions come from? Are there only one reference caption per image?
5. For head-to-head evaluation, how are the two captions of the same image selected? What is the benefit of this over context-free evaluation? 
6. Image captioning models BLIP and OFA are fine-tuned on the MS-COCO dataset. Is there a reason why they show lower performance on the MS-COCO test dataset than Flickr when evaluation with CLIP Recall?
7. Can the noisy caption sampling method benefit Tuesday's paper task on coreference resolution in image narrations? 
8. One of the limitations is the lack of controllability with respect to the summarized caption - generating different captions depending on the context of the image. They claim that when asked for details that differ significantly from the reference dataset, the model struggles (in Appendix I.2). Does the reasoning make sense with respect to the example?  What possible approaches can be applied to improve the performance?
9. For evaluating how the model performs on hard captions, they pick a set of 200 samples that the baseline performs the worst on in MRR(recall) with captions generated using beam search. Why did the author pick beam search? would something like top k sampling give more 'useful' splits? Would the IC3 perform well in that case?
10. The grounding component in the model of Tuesdays paper could possibly help the summarizer to select the appropriate entity in case of disagreement between captions. Are there any benefits or  drawbacks in the concept? What type of disagreement would this not help with?



### Additional papers on the topic

(List of any papers or resources that the Discussion Lead used to prepare or plans to discuss, including short summaries)

1. (Citation)

   Short summary: (Short summary of the paper / resource)

