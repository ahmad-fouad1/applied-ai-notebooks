# Applied AI Notebooks

A curated collection of applied machine learning, deep learning, computer vision, NLP, and intelligent systems notebooks. Each notebook begins with an overview of its purpose and workflow. Related notebook variants are grouped together so they can be compared and explored independently.

## Repository structure

```text
applied-ai-notebooks/
├── README.md
├── nlp/
│   ├── sentiment/
│   ├── text-generation/
│   └── helpdesk/
├── computer-vision/
│   └── waste-classification/
├── machine-learning/
│   ├── dna-classification/
│   ├── retail-segmentation/
│   └── mobile-price-prediction/
└── intelligent-systems/
```

## Notebook catalog

### NLP

#### Sentiment analysis

- [Sentiment Under Siege](nlp/sentiment/Sentiment_Under_Siege_Adversarial_NLP.ipynb) — IMDb review classification, text attacks, data poisoning, defenses, and robustness evaluation.
- [IMDb Sentiment: Adversarial Experiments](nlp/sentiment/IMDb_Sentiment_Adversarial_Experiments.ipynb) — Related experiments on attacks and defenses, including differential privacy and adversarial training.

#### Text generation

- [StoryForge](nlp/text-generation/StoryForge_Neural_Text_Generation.ipynb) — Prepares book text and compares RNN, attention, LSTM, and GRU next-token models.
- [Book Text Generation Experiments](nlp/text-generation/Book_Text_Generation_Model_Experiments.ipynb) — A related recurrent language-model exploration with saved model artifacts.

#### Helpdesk

- [Helpdesk Assistant](nlp/helpdesk/Helpdesk_Assistant_RNN_and_Case_Reasoning.ipynb) — Ticket preprocessing, RNN-based routing, case-based retrieval, evaluation, and a Streamlit workflow.

### Computer vision

- [Waste Watch](computer-vision/waste-classification/Waste_Watch_Image_Classification_and_CV.ipynb) — Waste image classification with CNNs and extensions including transfer learning, object detection, GANs, autoencoders, and multimodal input.

### Machine learning

- [DNA Sequence Detective](machine-learning/dna-classification/DNA_Sequence_Detective_Classification.ipynb) — DNA sequence cleaning, feature selection, dimensionality reduction, and Random Forest/SVM comparisons.
- [DNA Sequence Lab](machine-learning/dna-classification/DNA_Sequence_Feature_Engineering_Lab.ipynb) — A related DNA classification workflow focused on sequence handling and model tuning.
- [Retail Radar](machine-learning/retail-segmentation/Retail_Radar_Store_Segmentation.ipynb) — Retail data preparation, clustering, and store-segment visualizations.
- [Mobile Price Range](machine-learning/mobile-price-prediction/Mobile_Price_Range_Neural_Classifier.ipynb) — Neural-network classification of mobile price ranges.

### Intelligent systems

- [Expert Reasoning and Recommendations](intelligent-systems/Intelligent_Systems_Expert_Reasoning_and_Recommendations.ipynb) — Rule-based reasoning, case-based reasoning, movie recommendations, cross-validation, and NLP examples.

## Explore the collection

```mermaid
flowchart TD
    Root[Applied AI notebooks]
    Root --> NLP[NLP]
    Root --> CV[Computer vision]
    Root --> ML[Machine learning]
    Root --> IS[Intelligent systems]
    NLP --> Sentiment[Sentiment analysis]
    NLP --> Generation[Text generation]
    NLP --> Helpdesk[Helpdesk assistant]
    CV --> Waste[Waste classification]
    ML --> DNA[DNA sequence classification]
    ML --> Retail[Retail segmentation]
    ML --> Mobile[Mobile price prediction]
    IS --> Reasoning[Expert and case-based reasoning]
```

## Running the notebooks

Open a notebook in JupyterLab, Jupyter Notebook, or Google Colab, then run its cells in order. Each notebook may have its own dataset and package requirements. Some workflows expect datasets or credentials provided through Colab or Kaggle; review the cells before running and supply data through your own environment. Model outputs can vary with data versions, random seeds, package versions, and available hardware.
