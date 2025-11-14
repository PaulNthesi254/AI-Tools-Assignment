# AI-Tools-Assignment

Q1: Differences between TensorFlow and PyTorch; when to choose each
| Aspect                 | TensorFlow                                            | PyTorch                          |
| ---------------------- | ----------------------------------------------------- | -------------------------------- |
| **Computation graph**  | Static (TF1), eager execution by default in TF2       | Dynamic & Pythonic               |
| **Ease of debugging**  | Harder (graph-based)                                  | Easier (runs like normal Python) |
| **Deployment**         | Stronger (TensorFlow Lite, TF Serving, TensorFlow.js) | Improving, but still behind TF   |
| **Community adoption** | Industry & production-heavy                           | Research & academia-heavy        |
| **API style**          | More structured                                       | More flexible                    |

Choose TensorFlow when:

You need production-ready deployment.

You want cross-platform support (mobile, web).

Your project requires TensorFlow Lite or TF Serving.

Choose PyTorch when:

You work in research, experimentation, or prototyping.

You need easier debugging and more flexible model design.

You prefer Pythonic syntax.

Q2: Two use cases for Jupyter Notebooks in AI development

Interactive model experimentation

Build, test, visualize models step-by-step.

Perfect for incremental debugging.

Data exploration and visualization

Easy to preview datasets, generate charts, and manipulate data.

Widely used in EDA (Exploratory Data Analysis).

Q3: How spaCy enhances NLP tasks compared to basic Python string operations

Basic Python string operations can only:

Split text

Search characters

Replace substrings

spaCy provides advanced linguistic processing, including:

Tokenization with language rules

Lemmatization

Part-of-speech tagging

Named Entity Recognition (NER)

Dependency parsing

These make spaCy far more powerful and suitable for real NLP tasks such as chatbots, sentiment analysis, or entity extraction.
| Feature                 | Scikit-learn                                              | TensorFlow                                  |
| ----------------------- | --------------------------------------------------------- | ------------------------------------------- |
| **Target applications** | Classical ML: SVM, Decision Trees, Regression, Clustering | Deep learning: CNNs, RNNs, Transformers     |
| **Best suited for**     | Small to medium datasets                                  | Large datasets, heavy computation           |
| **Ease of use**         | Very easy – simple API                                    | Harder – neural networks require more setup |
| **Learning curve**      | Beginner-friendly                                         | Moderate to advanced                        |
| **Community support**   | Strong for ML beginners                                   | Very strong in production ML                |
| **Built-in utilities**  | Preprocessing, pipelines                                  | Distributed training, deployment tools      |

1. Ethical Considerations
Potential Biases

In MNIST:

Handwritten digits differ across age groups, cultures, and writing styles.

Model might perform poorly on digits written by children or elderly persons.

In Amazon Reviews NER:

Biased detection of entities if reviews mention more Western product names.

Sentiment may misclassify slang or dialects.

Mitigation Tools

TensorFlow Fairness Indicators:
Helps evaluate metrics across subgroups to detect bias.

spaCy rule-based systems:
Allow adding custom rules for slang, non-English names, or dialect variations.

2. Troubleshooting Challenge

Typical TensorFlow bugs:

| Bug                                                      | Fix                                       |
| -------------------------------------------------------- | ----------------------------------------- |
| Dimension mismatch                                       | Reshape inputs, ensure correct batch size |
| Wrong loss function (e.g., using MSE for classification) | Use `sparse_categorical_crossentropy`     |
| Incorrect activation                                     | Remove softmax in hidden layers           |
| Missing normalization                                    | Divide images by 255                      |


