# Question Answering on the Squad Dataset

- SQuAD belongs to a subdivision of QnA known as extractive question answering, often also referred to as reading comprehension. Its data is formed from triples of question, passage and answer. When an extractive QA system is presented a question and a passage, it is tasked with returning the string span from the passage which answers the question.
The Squad creaters proposed this dataset as a means for networks to actually understand the text they were being interrogated about rather than simply being extractive papers.

- The BERT model, chosen as the baseline for this project, has 12 transformer encoder layers that terminate in an interchangeable final layer which can be finetuned to the specific task. I chose this network as our baseline because of its use of contextual embeddings and global attention and because of the speed advantage derived from an RNN free architecture.


## Data:

The Stanford Question Answering Dataset (**SQuAD**) is a reading comprehension dataset consisting of questions posed by crowdworkers on a set of Wikipedia articles. The answer to every question is a segment of text, or span, from the corresponding reading passage. There are 100,000+ question-answer pairs on 500+ articles.

The dataset contains the columns:

**Title**: The Title for each question and answer pair.

**Context**: The context of the news article. 

**Question**: The question regarding the context.

**Answers**: The answer to each question.


## Procedure:
#### **BERT:**

- A baseline was created using the BERT model. Training the model with an **Adam optimizer** with learning rate of **5e-5** for **6 epochs** yielded an **Exact Match(EM)** of **68%** and an **F1 Score** of **64.**

#### **DistilBERT**

- The DistilBERT model was fine tuned on the data. Training the model with an **Adam optimizer** with learning rate of **5e-5**, yielded an **Exact Match(EM)** of **70%** and an **F1 Score** of **62**.

#### **RoBERTa**

- The RoBERTa model was fine tuned on the data.Training the model with an **Adam optimizer** with learning rate of **5e-5**,  for **6 epochs** yielded an **Exact Match(EM)** of 72% and an **F1 Score** of **74**.

**Hyperparameter Tuning**

Below are the hyperparameters that have been used for the BERT base uncased model:

1. **Max Sequence length** - 512
2. **Batch Size** - 32
3. **Number of epochs** - 6

**Evaluation Method**
To evaluate our models we use the standard SQuAD performance metrics: Exact Match (EM) score and F1 score.

• **Exact Match**: A binary measure of whether the system output matches the ground truth answer exactly.

• **F1**: Harmonic mean of precision and recall, where precision = (true positives) / (true positives + false positives) and recall = true positives / (false negatives + true positives).

