# Fabienne Mansour

### Medical doctor exploring what AI can really contribute to medicine and biomedical discovery.

Medicine taught me to think about disease through patients, clinical reasoning and healthcare. Later, through my exposure to pharma, biotechnology and emerging uses of AI, I became curious about another side of healthcare: how data, images and molecules can also be used to understand disease, support discovery and ultimately contribute to better care.

Medicine taught me to think about disease through patients, clinical reasoning and healthcare. Later, through my exposure to pharma, biotechnology and emerging uses of AI, I became curious about another side of healthcare: how data, images and molecules can also be used to understand disease, support discovery and ultimately contribute to better care. That curiosity led me from structured clinical data to molecular modelling, medical imaging and eventually generative molecular AI.

This profile brings together the projects that grew from that exploration.

## When the Result Changes the Question

A good metric is useful, but it is rarely the whole story.

I’m increasingly interested in what sits behind the result: what the model has learned, where it fails, whether the data are trustworthy, and whether the output has any real biological or clinical meaning.

Some of my most interesting project decisions came from results that did not behave the way I expected. Those moments changed the direction of my projects and became some of the parts I learned the most from.

## 01 · Clinical Machine Learning

### Breast Tumour Classification

This was my starting point in applied medical machine learning.

At first, I assumed the process would be fairly straightforward: train a model, evaluate the result, and if the performance was high enough, consider the problem solved. This project challenged that thinking.

I used structured cell-nuclei features to build a Logistic Regression model for classifying breast tumours as benign or malignant. As I evaluated the model, I became less interested in accuracy alone and more interested in what the errors actually meant.

In this setting, a false negative could mean missing a malignant tumour. That pushed me to look more closely at sensitivity, false negatives and decision thresholds, and to understand that a strong overall metric does not automatically make a model clinically useful.

[View Project →](https://github.com/fabienne-mansour/breast-tumor-classification-ml)

## 02 · Machine Learning for Drug Discovery

### QSAR Modelling for Solubility and BACE-1 Activity

Moving from clinical data to molecules felt like entering a different language. Instead of patient variables, I was working with chemical structure, molecular properties and descriptors.

I explored two different QSAR problems: predicting aqueous solubility using the ESOL dataset, and classifying BACE-1 inhibitor activity using molecular descriptors.

The modelling became more interesting when the BACE-1 results were extremely strong. Rather than treating that as an automatic success, I looked more closely at the features and found that pIC50, which contains experimental activity information, could introduce data leakage.

That made me go back and revisit the workflow. I removed pIC50, rebuilt the feature set and also returned to the Logistic Regression baseline with a better understanding of feature scaling. The results changed in different ways across the models, which made the project much more about understanding why a result looked the way it did rather than simply choosing the highest score.

It also introduced me to a broader question in drug discovery: even when a model captures molecular activity well, that does not mean the same molecule will become a safe or effective treatment.

[View Project →](https://github.com/fabienne-mansour/drug-discovery-qsar-ml)

## 03 · Deep Learning for Brain MRI

### Brain Tumour Classification with Transfer Learning and Grad-CAM

This was my introduction to deep learning, and the first project where getting the model to work became part of the learning itself.

Working with MRI images felt much closer to medicine, but technically the project pushed me much further than the ones before it. I had to learn how to stabilise training, adapt pretrained models, work more deeply with model architecture, and eventually make Grad-CAM work well enough to explore which regions of the image were influencing its predictions. 

As performance improved, a more interesting problem appeared. Overall accuracy was getting better, but glioma remained a difficult class. That pushed me to look beyond the headline result and pay more attention to class-specific recall, trade-offs between modelling strategies, and the reasons behind individual predictions.

Once Grad-CAM was working, I could finally look beyond the final prediction and ask a different question: which areas of the MRI were influencing the model’s decision?

By the end, the question was no longer simply whether a deep learning model could classify brain MRI scans. It was also whether I could understand where it succeeded, where it still failed, and what a system like this could realistically contribute in a clinical diagnostic setting.

[View Project →](https://github.com/fabienne-mansour/deep-learning-brain-tumour-classification)

## 04 · Generative AI for Molecular Discovery

### Comparing Pretrained Molecular Language Models for BACE-1 Inhibitor-Like Generation

This capstone began with a much simpler idea: use generative AI to create new molecules and show how far I had come since my first machine learning project. That plan did not last very long.

As I researched current approaches in molecular generation, I moved away from LSTMs and into Transformer-based models. I had also originally planned to use a different dataset, but returning to BACE-1 gave the capstone a natural connection to Project 2. There, I had explored prediction. Here, I wanted to explore generation.

From that point, almost every stage of the project forced another decision. Model choices changed because of computational limits. I found myself working across different molecular representations, from SMILES to SELFIES. Package compatibility became part of the work. One model trained successfully but its generation degraded, while another required LoRA simply to make fine-tuning possible on my hardware.

For a while, I was unsure whether these limitations meant the capstone was failing. Eventually, I realised they were becoming the most interesting part of it. Instead of replacing every experiment that did not behave as expected, I kept the failures, compared the models under the conditions I could realistically work with, and let those limitations shape the final research question.

The project became less about simply generating molecules and more about understanding what successful molecular generation actually means. A model can optimise well and still generate poorly. A molecule can be valid and novel while lacking useful diversity. And a technically successful experiment can still leave important biological questions unanswered.

The lesson I came away with was simple: *Successful optimisation does not necessarily translate into successful molecular generation.*

[View Capstone →](https://github.com/fabienne-mansour/bace1-molecular-generation)

## What I’m Exploring

I’m most curious about the places where medicine, biology and AI start to overlap.

Sometimes that means medical images. Sometimes molecules. Sometimes prediction, explainability or generative models. What keeps pulling me in is the same question: what can these tools really help us understand, and where are their limits?

The more I explore this space, the more questions I seem to find, and I actually like that. There is still so much I want to learn.

## Tools I’ve Been Working With

Across these projects, I’ve gradually built experience with:

**Machine Learning & Data**  
Python, pandas, NumPy, scikit-learn, XGBoost

**Deep Learning**  
TensorFlow, Keras, PyTorch

**Generative AI**  
Hugging Face Transformers, PEFT, LoRA

**Molecular & Biomedical Workflows**  
RDKit, SELFIES, QSAR, medical imaging, Grad-CAM

**Research Workflow**  
Jupyter, Git, GitHub, model evaluation and scientific visualisation


## Where I’m Heading

Medicine is still at the centre of how I think about healthcare. What has changed is the way I imagine contributing to it.

AI has given me another way to approach problems that ultimately come back to patients, whether through better clinical prediction, medical imaging, drug discovery or new ways of understanding biological data.

I want to keep developing at that intersection, bringing my medical background together with deeper technical and research experience in AI.

I’m still exploring exactly where within this space I want to go deepest, but I know I want to contribute to work that is ambitious, scientifically thoughtful and capable of making a meaningful difference to patient care. 

## Let’s Connect

If you’re working in Medical AI, computational biology, drug discovery or related research, I’m always interested in thoughtful conversations and learning from people in the field.

- LinkedIn: [Fabienne Mansour](YOUR_LINKEDIN_URL)
- ORCID: [0009-0002-1861-6631](https://orcid.org/0009-0002-1861-6631)
- Email: [fm.research@outlook.com](mailto:fm.research@outlook.com)
