# Resume screening and job matching

**NTCC research project - Amity University, Noida**  
**Notebook implementation by Shekhar Suman**

Term paper by Aayan Basharat and Shekhar Suman

[View the demonstration notebook](matching.ipynb)

How much does a resume's wording affect its match to a job description? This notebook compares three fictional resumes against one data scientist role. It shows how a keyword baseline, a semantic model and an explicit skill list can disagree.

## Run the demo

1. Open Google Colab and import the notebook using its GitHub URL.
2. Run the cells in order. The setup installs dependencies and downloads NLTK resources and the all-MiniLM-L6-v2 model.
3. Inspect the ranked table, explanations and charts. Change one requirement in JOB_DESCRIPTION and rerun the remaining cells to see which results move.

## How the score works

| Signal | Weight | What it measures |
| --- | ---: | --- |
| TF-IDF cosine similarity | 25% | Shared vocabulary after preprocessing |
| Sentence-BERT similarity | 40% | Similarity between the two document embeddings |
| Skill coverage | 35% | Share of detected job skills found in the resume |

Try replacing "machine learning" with "ML" in a sample. The alias list can preserve the skill match even when the vocabulary changes.

The weights are illustrative. An unmentioned skill may still be present, and the score is not a probability of job performance. The three examples demonstrate the method and cannot establish hiring accuracy or fairness.
