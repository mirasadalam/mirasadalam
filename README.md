# Mir Asad Alam

**Applied machine learning · Natural language processing · Information retrieval**

Hyderabad, India · [LinkedIn](https://in.linkedin.com/in/mir-asad-alam-6957801b0) · [asadalam232@gmail.com](mailto:asadalam232@gmail.com)

I build Python tools that help people sort requests and find answers in documents. I’m interested in how systems handle uncertainty, from deciding when a support ticket needs a human to showing the source behind a search result.

## Featured projects

### [TriageKit](https://github.com/mirasadalam/TriageKit)

A support ticket classifier that routes messages to Billing, Access or Technical support. The demo implements multinomial naive Bayes in Python and compares three decision thresholds on a small synthetic dataset.

At a threshold of 0.70, the model routed 7 of 12 examples correctly and deferred 5. Lowering the threshold to 0.50 routed 11 tickets with one mistake. The demo lets you explore that tradeoff with your own examples.

### [SourceLens](https://github.com/mirasadalam/SourceLens)

A search engine for Markdown help articles. It ranks paragraphs with BM25 and returns the original passage, filename and paragraph number so readers can verify each result.

This project explores retrieval for retrieval-augmented generation (RAG). The demo focuses on search quality before adding a language model.

## How I work

I keep these demos easy to run locally with Python’s standard library. Both include browser interfaces, automated tests and GitHub Actions workflows.

## Learning

I completed the *Career Essentials in Generative AI by Microsoft and LinkedIn* learning path. My current interests include evaluating retrieval quality and understanding when an ML system should defer to a person.
