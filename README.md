# Google-Play-Store-Apps
# -*- coding: utf-8 -*-
import matplotlib
matplotlib.use("TkAgg")  # Për Mac
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# =========================
# Leximi i dataset-it
data = pd.read_csv("data/Google-Playstore.csv")

# Printo kolonat për verifikim
print("Kolonat ekzistuese në dataset janë:")
print(data.columns)

# Heq hapësirat e panevojshme në emrat e kolonave
data.rename(columns=lambda x: x.strip(), inplace=True)

# =========================
# Kolonat e kërkuara
required_columns = ["Rating", "Reviews", "Installs", "Category", "Price", "Size", "Type"]

# Kontrollo kolonat që mungojnë
for col in required_columns:
    if col not in data.columns:
        print(f"⚠️ Kolona '{col}' mungon në dataset! Ajo do të injorohet.")
        required_columns.remove(col)

# Fshij rreshtat me vlera NaN në kolonat e rëndësishme
data = data.dropna(subset=required_columns)

# =========================
# Pastrimi i kolonave numerike

# Installs
if "Installs" in data.columns:
    data["Installs"] = data["Installs"].astype(str).str.replace("+","", regex=False).str.replace(",","", regex=False)
    data = data[data["Installs"].str.isnumeric()]
    data["Installs"] = data["Installs"].astype(int)

# Reviews
if "Reviews" in data.columns:
    data["Reviews"] = data["Reviews"].astype(str)
    data = data[data["Reviews"].str.isnumeric()]
    data["Reviews"] = data["Reviews"].astype(int)

# Rating
if "Rating" in data.columns:
    data = data[pd.to_numeric(data["Rating"], errors="coerce").notnull()]
    data["Rating"] = data["Rating"].astype(float)

# Price
if "Price" in data.columns:
    data["Price"] = data["Price"].astype(str).str.replace("$","", regex=False)
    data["Price"] = pd.to_numeric(data["Price"], errors="coerce").fillna(0)

# Shto kolonën Device (vetëm Android)
data["Device"] = "Android"

# =========================
# 1️⃣ Rating mesatar sipas Category
if "Category" in data.columns and "Rating" in data.columns:
    plt.figure(figsize=(12,6))
    category_rating = data.groupby("Category")["Rating"].mean().sort_values()
    category_rating.plot(kind="bar", color='skyblue')
    plt.ylabel("Rating Mesatar")
    plt.title("Rating Mesatar sipas Kategorive")
    plt.xticks(rotation=75)
    plt.grid(axis='y', linestyle='--', alpha=0.7)
    plt.savefig("category_rating.png")

# 2️⃣ Free vs Paid Apps
if "Type" in data.columns:
    plt.figure(figsize=(6,4))
    sns.countplot(x="Type", data=data, palette="pastel")
    plt.title("Numri i Aplikacioneve Free dhe Paid")
    plt.savefig("free_paid_count.png")

# 3️⃣ Install Distribution
if "Installs" in data.columns:
    plt.figure(figsize=(10,6))
    sns.histplot(data["Installs"], bins=50, color="salmon", log_scale=True)
    plt.title("Distribucioni i Installs")
    plt.xlabel("Installs")
    plt.ylabel("Numri i Aplikacioneve")
    plt.savefig("install_distribution.png")

# 4️⃣ Rating vs Price (Vetëm Paid Apps)
if "Type" in data.columns and "Price" in data.columns and "Rating" in data.columns:
    paid_apps = data[data["Type"]=="Paid"]
    plt.figure(figsize=(10,6))
    sns.scatterplot(x="Price", y="Rating", data=paid_apps, alpha=0.6)
    plt.title("Rating vs Price (Paid Apps)")
    plt.savefig("rating_price.png")

# 5️⃣ Size vs Rating
if "Size" in data.columns and "Rating" in data.columns:
    plt.figure(figsize=(10,6))
    sns.scatterplot(x="Size", y="Rating", data=data, alpha=0.5)
    plt.title("Size vs Rating")
    plt.savefig("size_rating.png")

# 6️⃣ Reviews vs Rating
if "Reviews" in data.columns and "Rating" in data.columns:
    plt.figure(figsize=(10,6))
    sns.scatterplot(x="Reviews", y="Rating", data=data, alpha=0.5)
    plt.title("Reviews vs Rating")
    plt.savefig("reviews_rating.png")

# =========================
# Statistika në terminal
print("\n--- Rating mesatar dhe total installs sipas Category ---\n")
if "Category" in data.columns and "Rating" in data.columns and "Installs" in data.columns:
    print(data.groupby("Category")[["Rating","Installs"]].agg(["mean","sum"]).sort_values(by=("Rating","mean"), ascending=False).head(10))

print("\n--- Numri i Apps Free vs Paid ---\n")
if "Type" in data.columns:
    print(data["Type"].value_counts())

print("\n--- Rating mesatar sipas Device ---\n")
print(data.groupby("Device")["Rating"].mean())

print("\nGrafiket u ruajtën si PNG në folder-in e projektit.")
