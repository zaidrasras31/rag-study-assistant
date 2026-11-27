# RAG Study Assistant

A Google Colab project that answers questions from text notes and retrieves relevant slides from PowerPoint presentations. I tested it with networking material on TCP, UDP, DNS, and proxies.

## What I Built

- **Text question answering (`.txt`)**: The notebook retrieves relevant passages with FAISS and uses FLAN-T5 to generate an answer. It also shows the retrieved text so I can check the evidence.
- **PowerPoint search (`.pptx`)**: The notebook finds relevant slides and shows their original slide numbers, extracted text, and similarity scores. The output for PowerPoint is a ranked list of slides.

## How It Works

1. **Load and split the text.** I created a small text file in Colab and split it at blank lines. For PowerPoint, I used `python-pptx` to extract text and kept one chunk per slide with readable text.
2. **Create embeddings.** I used Sentence Transformers with `all-MiniLM-L6-v2` to turn each chunk into a 384-dimensional vector.
3. **Retrieve relevant text.** I first used cosine similarity to see how the chunks ranked. Then I used FAISS to search the normalized vectors. The notebook retrieves two passages for text notes and up to three slides for PowerPoint.
4. **Generate an answer from the notes.** I put the question and retrieved notes into a prompt and passed it to `google/flan-t5-small` using Hugging Face Transformers.
5. **Handle weak matches in the text demo.** If the highest similarity score is below `0.40`, the notebook returns “I couldn't find the answer in the notes.” and skips generation. I chose this cutoff based on my small text demo.

## How to Run

1. Open `RAG_PDF_Assistant.ipynb` in Google Colab.
2. Run the cells in order. The notebook creates the sample text notes and downloads the models on the first run. It runs without an OpenAI API key.
3. To ask about the notes, change the question passed to `ask_question(...)` and run the test cell.
4. To search slides, upload your own `.pptx` file to Colab and copy its path into `pptx_path`. Run the extraction and indexing cells, then edit the `questions` list and run the search cell.

## Sample Results

> I tested PowerPoint retrieval using a networking lecture deck. The slide numbers below refer to that deck, which is not included in this repository. You can run the same search with your own `.pptx` file. Results will vary with the presentation and questions you use.

| Source | Question | Observed result |
|---|---|---|
| Text notes | What is the essential thing that DNS does? | The DNS section ranked first at `0.643`. The first answer left out “into IP addresses.” After I changed the prompt, the model included that detail but copied extra text. |
| Text notes | How can DNS work with a proxy? | The correct passage ranked first at `0.847`. The first answer described what a proxy does. The revised prompt produced the DNS lookup detail along with extra text. |
| Text notes | What port does HTTPS use? | The best score was `0.270`. The notebook returned the fallback message and skipped generation. |
| PowerPoint | What are some applications that use UDP? | Slide 31 contained the list and ranked third at `0.705`. Retrieving three slides surfaced the relevant evidence. |
| PowerPoint | How does a host direct a segment to the appropriate socket? | Slide 26 ranked first and explained the TCP-specific four-tuple. Slide 23 ranked second and gave the general explanation about IP addresses and port numbers. |
| PowerPoint | What is the main purpose of DNS? | The highest-ranked slide mentioned DNS as a use of UDP. The retrieved slides did not explain its purpose. |

The scores measure how closely each retrieved passage matches the question. These are results from individual test questions.

## What I Learned

- A relevant passage can still be missing the answer. The DNS PowerPoint search showed this clearly.
- The generator can miss an important detail even when retrieval finds the right text. Inspecting the retrieved passage helped me identify where the problem was.
- Showing slide numbers makes it easier to open the original presentation and check the context.

## Current Scope

The notebook generates answers from text notes and searches PowerPoint slides. It extracts text from slide text boxes. Reading text inside images would require OCR. Possible next steps include PDF upload and answer generation from retrieved slides.
