<p align="center">
  <img src="./profile-banner.png" alt="Medical AI portfolio banner" width="100%">
</p>

# Fabienne Mansour

**Medical doctor exploring what AI can really contribute to medicine and biomedical discovery.**

Medicine taught me to think about disease through patients, clinical reasoning and healthcare. Later, through my exposure to pharma, biotechnology and emerging uses of AI, I became curious about another side of healthcare: how data, images and molecules can also be used to understand disease, support discovery and ultimately contribute to better care. That curiosity led me from structured clinical data to molecular modelling, medical imaging and eventually generative molecular AI. More recently, I explored gene-expression changes in ageing mouse liver while developing practical skills in Linux, Git and reproducible research.

This profile brings together the projects that grew from that exploration.

## When the Result Changes the Question

A good metric is useful, but it is rarely the whole story.

I’m increasingly interested in what sits behind the result: what the model has learned, where it fails, whether the data are trustworthy, and whether the output has any real biological or clinical meaning.

Some of my most interesting project decisions came from results that did not behave the way I expected. Those moments changed the direction of my projects and became some of the parts I learned the most from.

## 01 · Clinical Machine Learning

### Breast Tumour Classification

This was my starting point in applied medical machine learning.

At first, I assumed the process would be fairly straightforward: train a model, evaluate the result, and if the performance was high enough, consider the problem solved. This project challenged that thinking.

I used structured cell-nuclei features to build a Logistic Regression model for classifying breast tumours as benign or malignant. What changed the way I looked at the model was not simply how often it was correct, but which cases it got wrong.

In this setting, a false negative could mean classifying a malignant tumour as benign. That made sensitivity and false negatives particularly important and led me to explore how changing the decision threshold affected that trade-off.

This was where I first encountered a question that matters much more in clinical machine learning: not all prediction errors have the same consequences.

[View Project →](https://github.com/fabienne-mansour/breast-tumor-classification-ml)

## 02 · Machine Learning for Drug Discovery

### QSAR Modelling for Solubility and BACE-1 Activity

Moving from clinical data to molecules felt like entering a different language. Instead of patient variables, I was working with chemical structure, molecular properties and descriptors.

I explored two different QSAR problems: predicting aqueous solubility using the ESOL dataset, and classifying BACE-1 inhibitor activity using molecular descriptors.

The BACE-1 models initially produced extremely strong results. Rather than taking that at face value, I went back to the feature set and found that pIC50, which contains experimental activity information, could introduce data leakage. I removed it and rebuilt the workflow using a cleaner feature set.

That experience made the project about more than model performance. It showed me how strongly the quality and meaning of the input data shape what a model appears to know, and it also opened a broader question in drug discovery: even a strong prediction of molecular activity is still a long way from a safe and effective treatment.

[View Project →](https://github.com/fabienne-mansour/drug-discovery-qsar-ml)

## 03 · Deep Learning for Brain MRI

### Brain Tumour Classification with Transfer Learning and Grad-CAM

This was my introduction to deep learning, and the first project where getting the model to work became part of the learning itself.

Working with MRI images felt much closer to medicine, but technically the project pushed me much further than the ones before it. I had to learn how to stabilise training, adapt pretrained models, work more deeply with model architecture, and then use Grad-CAM to explore which regions of the image were influencing its predictions.

As the model improved, glioma remained the most difficult class. That made class-specific behaviour especially important and led me to look more closely at where the model was still struggling rather than treating all tumour classes as equally well learned.

Grad-CAM added another layer to that investigation by making it possible to examine which image regions were contributing to specific predictions.

This project became my first real exploration of the relationship between model performance, class-specific failure and interpretability in medical AI.

[View Project →](https://github.com/fabienne-mansour/deep-learning-brain-tumour-classification)

## 04 · Generative AI for Molecular Discovery

### Comparing Pretrained Molecular Language Models for BACE-1 Inhibitor-Like Generation

This capstone began with a much simpler idea: use generative AI to create new molecules and show how far I had come since my first machine learning project. That plan did not last very long.

As I explored current approaches to molecular generation, I moved toward Transformer-based models and returned to BACE-1, creating a natural connection with Project 2. There, I had explored prediction. Here, I wanted to explore generation.

From that point, almost every stage of the project forced another decision. I worked across different molecular representations, from SMILES to SELFIES, adapted different pretrained models, and had to account for model compatibility and the computational limits of the environment I was working in. Those constraints became part of the experimental design rather than something separate from it.

The models behaved very differently, and some of the most informative results came from experiments that did not perform as expected. Rather than replacing those outcomes, I kept them as part of the comparison.

The project ultimately became less about simply generating molecules and more about asking: what does successful molecular generation actually mean?

[View Capstone →](https://github.com/fabienne-mansour/bace1-molecular-generation)

---

## 05 · Computational Genomics & Reproducible Research

### Age-Associated Transcriptional Changes in Mouse Liver

After working on several machine learning and deep learning projects, I wanted to strengthen another part of my technical foundation: understanding how biological data are prepared, analysed and interpreted, while becoming more comfortable with Linux, Git and reproducible workflows.

Using publicly available bulk RNA-seq data from Tabula Muris Senis, I investigated gene-expression differences between younger and older mouse liver samples. I worked with Linux, Python and Git to build a reproducible analysis pipeline, covering sample quality control, statistical modelling with PyDESeq2 and Gene Ontology enrichment.

One of the most useful lessons came from sample quality control. An unusually low-count sample required investigation and a documented exclusion decision, while another lower-depth sample was retained and examined through sensitivity analysis. It reminded me that an analysis is only as reliable as the data and decisions behind it.

The results highlighted changes in immunoglobulin-related gene expression and enrichment of fatty-acid metabolism processes. They also reinforced the importance of distinguishing statistical associations from biological mechanisms.

Although my main interest remains machine learning and deep learning in medicine, this project gave me valuable practical experience with Linux, Git and reproducible scientific computing, which I want to continue using in future Medical AI projects.

[View Project](https://github.com/fabienne-mansour/mouse-liver-ageing-rnaseq)

## What Keeps Me Curious

I’m most interested in the places where medicine, biology and AI meet.

The projects may move between clinical data, medical images and molecules, but the questions behind them are closely connected. What is the model actually learning? Where does it struggle, and can we understand why? And how far is a computational result from something that could genuinely matter in medicine or biomedical research?

I like problems where the answer is not obvious and where the model is only one part of the scientific question.

The more I explore this space, the more questions I seem to find, and I actually like that. There is still so much I want to understand.

## Tools I’ve Been Working With

Across these projects, I’ve worked with:

**Machine Learning & Data**  
Python, pandas, NumPy, scikit-learn, XGBoost

**Deep Learning**  
TensorFlow, Keras, PyTorch

**Generative AI**  
Hugging Face Transformers, PEFT, LoRA

**Molecular & Biomedical Workflows**  
RDKit, SELFIES, QSAR, medical imaging, Grad-CAM

**Computational Genomics & Statistical Analysis**  
Bulk RNA-seq, PyDESeq2, GSEApy, Gene Ontology enrichment, statistical modelling

**Programming & Research Workflow**  
Linux (Ubuntu/WSL), Bash, Git, GitHub, Jupyter, Python virtual environments, reproducible workflows, model evaluation and scientific visualisation

## Where I’m Heading

Medicine is still at the centre of how I think about healthcare. What has changed is the way I imagine contributing to it.

AI has given me another way to approach problems that ultimately come back to patients, whether through medical imaging, better use of clinical and biological data, or new approaches to drug discovery.

I want to keep building at the intersection of medicine, biology and AI, working with people who are curious, rigorous and interested in difficult scientific problems rather than technology for its own sake. I’m especially drawn to teams where clinical or biological knowledge is part of the conversation and where computational work stays connected to the real problem being studied.

The exact application may evolve, but the direction is clear: I want to bring my medical background together with deeper technical and research experience in AI and contribute to work that is ambitious, scientifically thoughtful and capable of making a meaningful difference to patient care. 

## Let’s Connect

If you’re working in Medical AI, computational biology, drug discovery or related research, I’m always interested in thoughtful conversations and learning from people in the field.

- LinkedIn: [Fabienne Mansour](https://www.linkedin.com/in/fabienne-mansour/)
- ORCID: [0009-0002-1861-6631](https://orcid.org/0009-0002-1861-6631)
- Email: [fm.research@outlook.com](mailto:fm.research@outlook.com)
