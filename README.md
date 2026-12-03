# Speaker Landscape Course: Python notebooks

These notebooks accompany Lessons 2–5 of the Methods Tree Speaker Landscape Course. They show how to examine social associations in word embeddings, prepare news quotations for training, train a Word2Vec model and map speakers through the language attributed to them.

The notebooks were prepared by Nnaemeka Ohamadike. Each includes short explanations, commented code and an exercise. You can work through them in Google Colab without installing Python on your computer.

## The notebooks

| Lesson | What you will do | Exercise |
| --- | --- | --- |
| [2. Bias and WEAT](<Lesson_2_Bias_and_WEAT(3).ipynb>) | Explore real word vectors, construct a gender axis, plot occupation scores and compare two word lists with the Word Embedding Association Test (WEAT). | Use the same embedding and occupations to examine Black and White associations. |
| [3. Preparing data for training](<Lesson_3_Preparing_data_for_training(1).ipynb>) | Inspect a collection of quotations, clean the text, join recurring phrases and add speaker labels. | Prepare a small extract from Quotebank and save it for the next lesson. |
| [4. Training an embedding model](<Lesson_4_Training_an_embedding_model(1).ipynb>) | Train Word2Vec on vaccination quotations, continue training on the COVID-19 collection and save the vectors. | Train a model on your prepared Quotebank data and explore word neighbours. |
| [5. Mapping speakers](<Lesson_5_Mapping_the_vaccination_speakers(2).ipynb>) | Create a speaker landscape, add recorded race and nationality labels, and compare groups and topics. | Map your Quotebank speakers using name-based gender estimates. |

Lesson 2 uses a pretrained South African news embedding. Lessons 3–5 offer two routes: demonstrations using the vaccination study files, and exercises using public Quotebank data. **You do not need the vaccination files to complete the exercises.**

## Start in Google Colab

1. Download the notebook you want to use from this repository. Keep its `.ipynb` extension.
2. Open [Google Colab](https://colab.research.google.com/), sign in with your Google account and choose **Upload notebook**.
3. Run the setup cell near the top. It prepares the Python packages used in that lesson.
4. When asked to connect Google Drive, choose the account where you will keep the data and saved results.
5. Run the relevant cells in order by clicking the triangle beside each code cell or pressing **Shift + Enter**. Wait for each cell to finish before moving on.

## Sources

- [South African news embedding: model download](https://doi.org/10.6084/m9.figshare.18933728).
- Caliskan, Bryson and Narayanan (2017). [*Semantics derived automatically from language corpora contain human-like biases*](https://doi.org/10.1126/science.aal4230).
- Vaucher, Spitz, Catasta and West (2021). [*Quotebank: A Corpus of Quotations from a Decade of News*](https://doi.org/10.1145/3437963.3441760). [Dataset and field descriptions](https://zenodo.org/records/4277311).
- Ohamadike, Durrheim and Primus (2025). [*Whose voice matters? Word embeddings reveal identity bias in news quotes*](https://doi.org/10.1140/epjds/s13688-025-00541-1).

Please acknowledge the relevant papers and data sources when using these materials in your own work.
