# 🎵 InterText

## 📘 Program Description

The **InterText** program, developed for the Cohere Hackathon, aims to explore the concept of **intertextuality** combined with the theme of **music**.
It receives as input a song lyric or its context (understood as excerpts from the song).
After processing, it returns other related media, such as:

🎶 songs
🎬 films
🌐 Wikipedia articles
📚 books

---

## ⚠️ Repository Limitations

There is a file size limitation on GitHub, so it was not possible to upload the `.csv` files because they were too large.
For this reason, a file called **`sample_embeddings.csv`** with an identical structure to the one used in the application has been included.
The embeddings (extracted vectors) were generated using the **embed-english-2.0** model.

---

## ▶️ Usage

To test the website, run the following command:

```bash
python3 server.py
```

---

## ⚙️ How It Works

### 📝 Song Lyric Summarization

First, a summarization of the song lyric is performed using Cohere’s **Summarize API**.
This summary is immediately shown to the user and is used in subsequent requests to the server.

---

### 🌐 Wikipedia Articles

For listing related articles:

1. A pair of **Chat API** requests is used to list possible Wikipedia pages related to the theme of the song summary, in a strict list format.
2. A parsing step extracts the page names.
3. These pages are downloaded through the **Wikipedia API**.
4. Each suggested page is summarized.
5. The best pages (those most similar in embedding space to the summary) are displayed.

---

### 🎬 Books and Films

To list books and films:

1. A **Chat API** request is used to list possible books and films related to the theme of the song summary, along with their descriptions.
2. Both are returned in a single request.
3. A parsing step extracts the titles of the books and films.
4. The **Embeddings API** determines the most relevant options.

---

### 🎶 Songs

To list related songs:

* The embedding of the summary is compared with a pre-computed database of lyric embeddings, and the best match is selected.
* The lyrics in the database are very poor, so the **Chat API** is used to reconstruct the original lyric using **Retrieval-Augmented Generation (RAG)**.



---

## 👥 Team Tokenizers

* Carlos Filipe de Castro Lemos
* João Marcos Cardoso da Silva
* Jorge Luiz Franco
* Lucas Vizzotto de Castro

---

## 🔗 Original Repository

[https://github.com/joaomarcoscsilva/hackaton-cohere](https://github.com/joaomarcoscsilva/hackaton-cohere)

---
*Repository created in the competition environment of the Semcomp / Cohere Hackathon*