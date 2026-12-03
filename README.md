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

For the vaccination demonstrations, follow the notebook from the top. For the Quotebank exercises, follow the starting points below. After a runtime restart, rerun the setup and the earlier cells needed for your route. Files saved in Drive remain there, but variables and loaded models need to be created again.

Allow time for downloads, model loading and training. These steps can take longer than the short recorded demonstrations.

## Work with the public data

### Lesson 2: download the news embedding

Download `articles-big_100p-300d-50m-0.emb`, the South African news embedding by Mafunda et al., from [Figshare](https://doi.org/10.6084/m9.figshare.18933728). Create a folder called `broader_news_data` in **My Drive** and put the file there. If the download is an archive, extract it first. Keep any companion files beside the embedding with their original names.

The notebook expects:

```text
/content/drive/MyDrive/broader_news_data/articles-big_100p-300d-50m-0.emb
```

Run the demonstration first, then **Section 4: Explore Black and White associations**. The exercise reuses the loaded model, occupation lists and permutation function.

### Lessons 3–5: follow the Quotebank exercises

Work through these in order. Each lesson saves files that the next one opens.

| Lesson | Where to start | Files saved in `My Drive/quotebank_practice` |
| --- | --- | --- |
| 3 | Run **Set up the tools and shared preparation functions**, then go to **Section 5: Exercise: Practice with Quotebank**. | `quotebank_prepared.jsonl`, `quotebank_training.txt`, `quotebank_speakers.csv` |
| 4 | Run **Prepare Python**, then go to **Exercise: Train on your Quotebank corpus**. | `quotebank_skipgram_w10.model`, `quotebank_skipgram_w10.emb`, `quotebank_skipgram_w10_speakers.csv` |
| 5 | Run **Set up the packages**, then go to **Exercise: Map your Quotebank speakers**. | `quotebank_landscape_name_based_gender.csv`, `quotebank_landscape_name_based_gender.png` |

The Lesson 3 download cell reads the first **20,000 records** from Quotebank’s `quotes-2020.json.bz2` file on [Zenodo](https://zenodo.org/records/4277311). It saves the extract as `quotebank_2020_first_20000.jsonl` and reuses it on later runs. You do not need to download the full archive yourself.

The records contain quotations, likely speaker names, candidate Wikidata IDs, dates and source links. They also record how often each quotation appeared in the source articles. The exercise uses each quotation record once; it does not repeat it according to its circulation count. This is a selection by file order, not a random sample.

Where a recorded speaker meets the exercise’s identity checks, Lesson 3 adds a name token such as `agent_joe_biden`. Quotations without an eligible speaker label can still contribute to learning word vectors. Lesson 5 keeps speakers with at least five quotation records and a saved vector. Keep the default `w10` files from Lesson 4 for that exercise, even if you also try the optional window-of-two experiment.

## Use the vaccination study files

These demonstrations use quotations and speaker information from Media Monitoring Africa, as used in [*Whose voice matters? Word embeddings reveal identity bias in news quotes*](https://doi.org/10.1140/epjds/s13688-025-00541-1). The study data and model files are not included in this repository.

If you have access to the study files, put the following in **My Drive → vaccine data**:

| File | Used for |
| --- | --- |
| `matched_utterances.csv` | Lesson 3 input. It must contain `person_name`, `utterance` and `published_date`. |
| `all_utterances.txt` | Lesson 4’s broader vaccination training collection. This stays in the main `vaccine data` folder. |
| `merged_landscape_data.csv` | Lesson 5’s speaker metadata. The current reader expects `author`, `race2` and `gender`, although the vaccination plots compare race and nationality groups. |

Lesson 3 writes `SA_vaccine-utterance-total_training-data.txt` into the `methods_tree_demo` subfolder. With its default settings, Lesson 4 reads that file and saves `pretrain_model.model` and `SA_vaccine-utterance-total_training-data.emb` in the same subfolder. Lesson 5 uses the matching quotation and vector files there when `source = "demo"`.

Two optional settings let you use archived study files:

- In Lesson 4, `USE_STUDY_CHECKPOINT = True` loads `pretrain_model.model` from the main `vaccine data` folder and skips the first training stage. Keep its companion files beside it.
- In Lesson 5, `source = "study"` loads the original `.txt` and `.emb` files from the main `vaccine data` folder. Use quotation and vector files from the same run.

The 11 topic keyword lists in Lesson 5 were prepared using structural topic modelling in R. This notebook uses those lists to calculate topic centres and speaker similarities; it does not fit a new topic model or require R.

## Read the results carefully

- **Axis scores and WEAT are different calculations.** The plots compare occupations with a direction between anchor centres. WEAT compares their average similarities to individual anchor words. All available occupations are plotted, while WEAT uses equally sized selections. Asterisks mark words plotted but left out of WEAT.
- **Speaker positions come from their learned vectors.** Group labels are added after UMAP calculates the coordinates. Nearby points suggest similar quoted language, which can include discussion of the same subject without agreement.
- **Check which distances a silhouette score uses.** The vaccination demonstration uses distances on the two-dimensional map. The optional Quotebank check uses cosine distances between the original speaker vectors.
- **The Quotebank gender categories describe names.** They are dictionary-based estimates, not verified gender identities. Ambiguous or unrecognised names remain unclassified and stay on the map.

Retraining can change vectors and map positions. Results also depend on the selected texts, preparation choices and model settings. Your run need not reproduce the exact speaker count or layout shown in the lesson figures.

## Sources

- [South African news embedding: model download](https://doi.org/10.6084/m9.figshare.18933728).
- Caliskan, Bryson and Narayanan (2017). [*Semantics derived automatically from language corpora contain human-like biases*](https://doi.org/10.1126/science.aal4230).
- Vaucher, Spitz, Catasta and West (2021). [*Quotebank: A Corpus of Quotations from a Decade of News*](https://doi.org/10.1145/3437963.3441760). [Dataset and field descriptions](https://zenodo.org/records/4277311).
- Ohamadike, Durrheim and Primus (2025). [*Whose voice matters? Word embeddings reveal identity bias in news quotes*](https://doi.org/10.1140/epjds/s13688-025-00541-1).

Please acknowledge the relevant papers and data sources when using these materials in your own work. Check each source’s terms before redistributing its data or model files.
