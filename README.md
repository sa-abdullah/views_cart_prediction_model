# RetailRocket Cart Category Prediction

**AI Weekly — Turning Implicit Browsing Signals into Cart Predictions 🛒**

This project tackles the RetailRocket clickstream challenge:

> Predict the **category of items a customer will add to their cart**, using only the items they viewed beforehand.

The challenge is that all customer preferences are **implicit** — no ratings, no wishlists, no explicit feedback, just browsing behavior.

---

## Project Overview

The goal is to transform **implicit browsing data** into actionable features for predicting cart behavior. This project demonstrates how careful feature engineering combined with LightGBM can capture meaningful patterns from clickstream data.

**Key Steps:**

1. **Data Preprocessing**
   - Load and clean the raw clickstream logs.
   - Handle missing values and ensure correct datatypes (`timestamp`, numeric fields).
   - Filter events into `views` and `addtocart`.

2. **Feature Engineering**
   - Build **cumulative features per visitor**:
     - `views_count` – total number of items viewed so far
     - `item_unique` – number of unique items viewed
     - `category_unique` – number of unique categories viewed
     - `category_dominant` – most frequently viewed category
     - `category_dominant_freq` – frequency of dominant category
     - `available_ratio` – ratio of available items viewed
   - Efficiently compute cumulative aggregates **without Python loops**, ensuring scalability to hundreds of thousands of events.

3. **Modeling**
   - Train a **LightGBM classifier** to predict the cart category using engineered features.
   - Use `merge_asof` to align cumulative features from past views with each add-to-cart event.

4. **Evaluation**
   - Evaluate model performance using standard metrics (accuracy, F1-score).
   - Inspect feature importance to understand which browsing behaviors drive predictions.
