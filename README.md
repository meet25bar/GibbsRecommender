# GibbsRecommender
🎬
A Movie Recommendation System built using **Restricted Boltzmann Machines (RBMs)** and **Gibbs Sampling** to learn latent user preferences and generate personalized movie recommendations.

## 🚀 Overview

GibbsRecommender leverages the power of Restricted Boltzmann Machines, a generative stochastic neural network, to model user-movie interactions. By learning hidden patterns in user ratings, the system can predict unseen preferences and recommend movies tailored to each user.

## ✨ Features

- Movie recommendation using Restricted Boltzmann Machines
- Collaborative filtering based on user ratings
- Gibbs Sampling for probabilistic inference
- Contrastive Divergence (CD-k) training
- Personalized recommendation generation
- Scalable architecture for large movie datasets

## 🧠 How It Works

1. User-movie rating data is fed into the RBM.
2. Hidden units learn latent features representing user preferences.
3. Gibbs Sampling is used to reconstruct missing ratings.
4. The trained model predicts unseen movie ratings.
5. Movies with the highest predicted ratings are recommended.

## 🛠️ Tech Stack

- Python
- NumPy
- PyTorch
- Pandas
- Matplotlib

## 📂 Project Structure

```text
GibbsRecommender/
│
├── data/               # Dataset files
├── notebooks/          # Experiments and analysis
├── src/                # Source code
├── models/             # Saved RBM models
├── results/            # Recommendation outputs
├── requirements.txt
├── train.py
├── recommend.py
└── README.md
```

## 📊 Dataset

This project can be trained on datasets such as:

- MovieLens 100K
- MovieLens 1M
- Custom user-movie rating datasets

## ⚙️ Training

```bash
python train.py
```

## 🎯 Generate Recommendations

```bash
python recommend.py
```

## 📈 Future Improvements

- Deep Belief Networks (DBNs)
- Hybrid content-based recommendations
- Hyperparameter optimization
- Web-based recommendation interface
- Support for implicit feedback datasets

## 📚 References

- Hinton, G. E. (2002). Training Products of Experts by Minimizing Contrastive Divergence.
- Fischer & Igel (2012). An Introduction to Restricted Boltzmann Machines. :contentReference[oaicite:0]{index=0}

## 👨‍💻 Author

Developed as a Machine Learning project exploring probabilistic graphical models and recommendation systems.

---

⭐ If you found this project useful, consider giving it a star!
