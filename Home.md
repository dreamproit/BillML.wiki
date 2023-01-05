# Introduction

The aims of this project are to:

* Generate a dataset consisting of U.S. Congressional bills and the summaries prepared by subject matter experts at the Congressional Research Service. Allow the size of bill to be configurable, initially set to 10 sections or fewer.
* Prepare the dataset to be hosted on HuggingFace (see https://huggingface.co/datasets/billsum)
* Test existing summarization models with this dataset to produce auto-generated summaries
* Train a new model on the dataset to improve results
* Propose future avenues to improve automated summarization as a starting point for CRS summaries

# Results


We created the dataset and posted it on HuggingFace. The code in this repository will allow processing of bills with a configurable size of bills (initially set to <10 sections). We then tested ten existing summarization models against the dataset and found that the results were poor: they were very generic, and often incorrect. In some cases, the summary describes the opposite of the bill's effect. See  [Existing summarization models: poor initial results](https://github.com/dreamproit/BillML/wiki/Existing-summarization-models:-initial-tests-and-results)

After speaking with Alex Fabbri ([@Alex-Fabbri](https://github.com/Alex-Fabbri)) at SalesForce, we used the Salesforce query-focused model to build a custom model trained on bills < 10 sections. The initial results here are promising: https://github.com/dreamproit/BillML/wiki/Customized-model:-trained-with-the-%22Salesforce-query-focused-sum%22-model
