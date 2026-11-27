# RAG Study Assistant

A Google Colab study assistant that answers questions from text notes and finds relevant slides in PowerPoint presentations. I tested it on networking material about TCP, UDP, DNS, and proxies.

## What I Built

- **Text notes (`.txt`)** — Ask a question, retrieve relevant passages with FAISS, and use FLAN-T5 to generate an answer from those passages. The notebook also shows the retrieved text so you can check the evidence.
- **PowerPoint (`.pptx`)** — Upload a presentation, ask a question, and see the closest matching slides with their original slide numbers, extracted text, and similarity scores. This part currently stops at retrieval.

I used networking material for my tests. You can try the PowerPoint search with other subjects that have selectable slide text.

## How It Works

1. **Load the source.** I created a small text file in Colab for the first demo. For PowerPoint, I used `python-pptx` to extract text and keep the original slide numbers.
2. **Split the text.** I split the notes at blank lines. For PowerPoint, I used one chunk per slide with extracted text.
3. **Create embeddings.** I used Sentence Transformers with `all-MiniLM-L6-v2` to turn each chunk into a 384-dimensional vector.
4. **Retrieve relevant chunks.** I first compared the vectors with cosine similarity to understand the ranking. Then I used FAISS to store and search the normalized vectors. The text demo retrieves two passages, and the PowerPoint demo retrieves up to three slides.
5. **Generate an answer from the notes.** I put the question and retrieved passages into a prompt and passed it to `google/flan-t5-small`. I used Hugging Face's tokenizer and sequence-to-sequence model directly in Colab.
6. **Handle weak matches.** In the text demo, when the best similarity score is below `0.40`, the function returns `"I couldn't find the answer in the notes."` before calling the model. I chose that cutoff using my small text demo.

## How to Run It

1. Open `RAG_PDF_Assistant.ipynb` in Google Colab.
2. Run the cells in order. The first section creates the sample notes and loads the models. The first run downloads the model weights.
3. For text question answering, edit the question passed to `ask_question(...)`. Check the answer and the retrieved passages.
4. For PowerPoint search, upload a `.pptx` file to Colab, copy its path, and set `pptx_path` in the notebook. Run the extraction and indexing cells, then edit the `questions` list to test your presentation.

The notebook runs the models in Colab without an OpenAI API key.

## Sample Results

| Source | Question | Observed result |
|---|---|---|
| Text notes | What is the essential thing that DNS does? | The DNS section ranked first with a similarity score of `0.643`. The initial answer left out “into IP addresses.” A later prompt included that detail but also copied extra text. |
| Text notes | How can DNS work with a proxy? | The correct passage ranked first at `0.847`. The first answer described what a proxy does. After I changed the prompt, the answer included the DNS lookup detail along with extra text. |
| Text notes | What port does HTTPS use? | The best score was `0.270`. It fell below the cutoff, so the notebook returned the fallback message and skipped generation. |
| PowerPoint | What are some applications that use UDP? | Slide 31 contained the list. It ranked third with a score of `0.705`, so retrieving several slides helped surface the evidence. |
| PowerPoint | How does a host direct a segment to the appropriate socket? | Slide 26 ranked first and explained the TCP-specific four-tuple. Slide 23 ranked second and gave the general explanation about IP addresses and port numbers. |
| PowerPoint | What is the main purpose of DNS? | The highest-ranked slide mentioned DNS as a use of UDP. The retrieved slides did not explain its main purpose. |

The scores in this table measure how closely a passage matches a question. They are similarity scores, and the examples are individual tests.

## What I Learned

- A passage can be related to a question and still lack the answer. The PowerPoint DNS test showed this clearly.
- Good retrieval still leaves work for the generator. FLAN-T5 sometimes picked the wrong detail or copied more text than I asked for.
- Showing the retrieved passages and slide numbers made it easier to tell whether the issue came from search or answer generation.

## Current Scope

The notebook generates answers from TXT notes and retrieves matching PPTX slides. PDF loading and answer generation from PowerPoint slides are possible extensions. The current PowerPoint extraction reads selectable text from slide text boxes. Text inside images and screenshots would need OCR.
