# 🎬 Non-Personalised Recommender System (COMP31010)

This repository contains my **COMP31010 – Recommender Systems** coursework submission implemented in **Java using Eclipse**.  
The project explores and evaluates multiple **non-personalised movie ranking approaches** using a provided MovieLens-style dataset.

---

## 📁 Project Structure

RECOMMENDER-SYSTEM/
├── src/
│   ├── expts/
│   │   ├── RunNP.java
│   │   └── RunNP_Expt.java
│   │
│   ├── rec/np/ranker/
│   │   ├── WilsonConfidenceRanker.java
│   │   ├── GenreOverlapRanker.java
│   │   ├── RatingCosineRanker.java
│   │   └── ConditionalProbabilityRanker.java
│
├── graphs/
│   ├── relevance_vs_ranking_approach.png
│   └── metrics_vs_ranking_approach.png
│
├── ml-2025-2026/
│   ├── movie_data.txt
│   ├── movie_genome_scores.txt
│   ├── train.txt
│   ├── validation.txt
│   └── test.txt
│
└── NP_25232807_Code.zip

---

## 🚀 Implemented Ranking Approaches

The following ranking strategies were implemented and evaluated:

1. **WilsonConfidenceRanker**  
   - Uses Wilson lower bound (95% confidence interval) on positive ratings

2. **GenreOverlapRanker**  
   - Computes overlap coefficient between movie genre sets

3. **GenomeCosineRanker**  
   - Uses cosine similarity between genome tag score vectors (provided in framework)

4. **RatingCosineRanker**  
   - Uses cosine similarity between user rating vectors

5. **ConditionalProbabilityRanker**  
   - Computes conditional probability of liking movie Y given movie X
   - Evaluated with α ∈ {0, 0.2, 0.4}

---

## 🧪 Experiments

### Experiment 1 – Recommendation Examples
- Run `RunNP.java`
- Outputs **Top-3 recommendations** for a sample of 5 target movies
- Used to qualitatively compare different ranking approaches

### Experiment 2 – Evaluation Metrics
- Run `RunNP_Expt.java`
- Evaluates all ranking approaches using the following metrics:

1. Recommendation Relevance  
2. Coverage  
3. Recommendation Coverage  
4. Category Coverage  
5. Recommendation Similarity  
6. Recommendation Popularity  

The console output from `RunNP_Expt` was recorded and used to generate graphs.

---

## 📊 Graphs

Graphs were created using **MS Excel** and saved in the `graphs/` folder:

1. **Recommendation Relevance vs Ranking Approach**
2. **Coverage, Recommendation Coverage, Category Coverage, Similarity & Popularity vs Ranking Approach**

These graphs visually compare the behaviour and trade-offs of each ranking method.

---

## 🛠 How to Run the Project

1. Import the project into **Eclipse**
2. Ensure **JavaSE-17** is selected as the JRE
3. Run:
   - `RunNP.java` for recommendation examples
   - `RunNP_Expt.java` for evaluation results

---

## 📦 Submission Details

- `NP_25232807_Code.zip` contains the full exported Eclipse project
- Only the required classes were modified, as per assignment instructions:
  - RunNP
  - WilsonConfidenceRanker
  - GenreOverlapRanker
  - RatingCosineRanker
  - ConditionalProbabilityRanker
- Graphs are included in the `graphs` directory

---

## 👤 Author

**Humera Khan**  

