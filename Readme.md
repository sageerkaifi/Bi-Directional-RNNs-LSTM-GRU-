# Named Entity Recognition (NER) Model

This notebook demonstrates a basic Named Entity Recognition (NER) model using a Bidirectional LSTM network with Keras.

## Dataset

The model is trained on the `ner_dataset.csv` file, which contains words, their part-of-speech tags, and their corresponding NER tags.

## Model Architecture

The model consists of the following layers:

1.  **Embedding Layer**: Maps words to dense vectors.
2.  **Bidirectional LSTM Layer**: Processes the sequence of word embeddings in both forward and backward directions to capture contextual information.
3.  **TimeDistributed Dense Layer**: Applies a dense layer to each time step of the LSTM output to predict the NER tag for each word.

## Usage

1.  Load the `ner_dataset.csv` file into a pandas DataFrame.
2.  Preprocess the data by filling missing sentence numbers, grouping words and tags by sentence, and encoding the words and tags.
3.  Pad the sequences to a fixed length.
4.  One-hot encode the target NER tags.
5.  Build and compile the Bidirectional LSTM model.
6.  Train the model on the preprocessed data.
7.  Use the trained model to predict NER tags for new sentences.

## Dependencies

-   pandas
-   numpy
-   tensorflow
-   scikit-learn