## Word embeddings
Word embeddings are a type of word representation that allows words with similar meaning to
have a similar representation. They are a distributed representation for the text that is perhaps one
of the key breakthroughs for the impressive performance of deep learning methods on challenging
natural language processing problems.

### What Are Word Embeddings?
A word embedding is a learned representation for text where words that have the same meaning
have a similar representation. It is this approach to representing words and documents that may
be considered one of the key breakthroughs of deep learning on challenging natural language
processing problems.

Word embeddings are in fact a class of techniques where individual words are represented as
real-valued vectors in a predefined vector space. Each word is mapped to one vector and the
vector values are learned in a way that resembles a neural network, and hence the technique is
often lumped into the field of deep learning.

The key to the approach is the idea of using a densely distributed representation for each word.
Each word is represented by a real-valued vector, often tens or hundreds of dimensions. This is
contrasted to the thousands or millions of dimensions required for sparse word representations,
such as a one-hot encoding.

### Word Embedding Algorithms

Word embedding methods learn a real-valued vector representation for a predefined fixed-sized
vocabulary from a corpus of text. The learning process is either joint with the neural network
model on some task, such as document classification, or is an unsupervised process, using
document statistics.

### Embedding Layer

An embedding layer, for lack of a better name, is a word embedding that is learned jointly
with a neural network model on a specific natural language processing task, such as language
modeling or document classification. It requires that document text be cleaned and prepared
such that each word is one-hot encoded. The size of the vector space is specified as part of
the model, such as 50, 100, or 300 dimensions. The vectors are initialized with small random
numbers. The embedding layer is used on the front end of a neural network and is fit in a
supervised way using the Backpropagation algorithm.

### Word2Vec

Word2Vec is a statistical method for efficiently learning a standalone word embedding from a
text corpus. It was developed by Tomas Mikolov, et al. at Google in 2013 as a response to make
the neural-network-based training of the embedding more efficient and since then has become
the de facto standard for developing pre-trained word embedding.

Two different learning models were introduced that can be used as part of the Word2Vec
approach to learn the word embedding; they are:

- Continuous Bag-of-Words, or CBOW model.
- Continuous Skip-Gram Model.

The CBOW model learns the embedding by predicting the current word based on its context. The continuous skip-gram model learns by predicting the surrounding words given a current word.

![CBOW](images/cbow.png)

### GloVe

The Global Vectors for Word Representation, or GloVe, the algorithm is an extension to the
Word2Vec method for efficiently learning word vectors, developed by Pennington, et al. at
Stanford. Classical vector space model representations of words were developed using matrix factorization techniques such as Latent Semantic Analysis (LSA) that do a good job of using global text statistics but are not as good as the learned methods like Word2Vec at capturing meaning and demonstrating it on tasks like calculating analogies.

GloVe is an approach to marry both the global statistics of matrix factorization techniques
like LSA with the local context-based learning in Word2Vec. Rather than using a window to
define local context, GloVe constructs an explicit word-context or word co-occurrence matrix
using statistics across the whole text corpus. The result is a learning model that may result in
generally better word embeddings.

> GloVe, is a new global log-bilinear regression model for the unsupervised learning of
word representations that outperforms other models on word analogy, word similarity,
and named entity recognition tasks.
    — GloVe: Global Vectors for Word Representation, 2014.