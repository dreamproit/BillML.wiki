# Introduction

The question that I want to investigate today:

How good is bill text summary for top 10 most downloaded summarization models?

# Summary aka TL;DR

The quality of the model generated summary vary...so say the least and the results will be even more different when bill text will be very short (few sentences) or very long > 5000 ch.
The next steps would be find the model that works the best with [dreamproit/bill_summary_us](https://huggingface.co/datasets/dreamproit/bill_summary_us) dataset and possibly fine tune it to get better results.

# Summary with additional thoughts

The main difficulty with bill summarization is the bill text itself. There is articles discussing the issue legal documents and [why it is so hard to understand them?](https://scitechdaily.com/objection-no-one-can-understand-what-youre-saying-why-legal-documents-are-often-so-impenetrable/#:~:text=%E2%80%9CUsing%20center%2Dembedded%20clauses%20is,the%20transmission%20of%20the%20meaning.%E2%80%9D) This information leads us to the term of the [Center embedding](https://en.wikipedia.org/wiki/Center_embedding) that commonly used in legal documents. As a result even for humans it is very hard to understand and make summary for typical legal document. Let's get back to the models and datasets that they are trained with. Here is few examples:

## 1. [facebook/bart-large-cnn](https://huggingface.co/facebook/bart-large-cnn)
This model trained with [cnn_dailymail](https://huggingface.co/datasets/cnn_dailymail) dataset.
> The CNN / DailyMail Dataset is an English-language dataset containing just over 300k unique news articles as written by journalists at CNN and the Daily Mail. The current version supports both extractive and abstractive summarization, though the original version was created for machine reading and comprehension and abstractive question answering.

The main content of this dataset is the news articles and their "language" pretty far from center embedded "language" of the legal documents.

## 2. [sshleifer/distilbart-xsum-12-3](https://huggingface.co/sshleifer/distilbart-xsum-12-3)
This model trained with [xsum](https://huggingface.co/datasets/xsum) and [cnn_dailymail](https://huggingface.co/datasets/cnn_dailymail) datasets.

The main content of [xsum](https://huggingface.co/datasets/xsum) also news articles and there is significant difference with the way how legal documents written.

It could be the reason why models above generating "average" result when working with legal documents such bills.

### What can be done?

We could train and fine tune our own model that will be using legal documents as train dataset. Something like this already done by [stevhliu/t5-small-finetuned-billsum-ca_test](https://huggingface.co/stevhliu/t5-small-finetuned-billsum-ca_test) model. This model trained on [billsum](https://huggingface.co/datasets/billsum) dataset which based on bills text. As a result this model provides slightly better result.

We could make our [bill_summary_us](https://huggingface.co/datasets/dreamproit/bill_summary_us) better by filtering out and removing common "legal" words in order to make it more "human friendly". The ways of how to do it currently unknown.

Legislators could change the way they are writing legal documents to make it "news article" alike so most popular summarization models would create higher quality summaries.(Highly unlikely)

### Closing thoughts

Making bills summaries with quality on pair with human written ones is a very thought challenge that will require a lot of time and effort to figure out. Current publicly available summarization models producing "avarage" results at best no where near a human written ones when it comes to summarization of the legal documents.

# Bill information

To find out the answer to our question let's use random bill from [dreamproit/bill_summary_us](https://huggingface.co/datasets/dreamproit/bill_summary_us) dataset.

Test bill `117_s142_is` 

### Text:

> 1. Short title \nThis Act may be cited as the Global Health, Empowerment and Rights Act. 2. Assistance for\t\t\t foreign nongovernmental organizations under part I of the Foreign Assistance Act of 1961 \nNotwithstanding any other provision of law, regulation, or policy, in determining eligibility for assistance authorized under part I of the Foreign Assistance Act of 1961 ( 22 U.S.C. 2151 et seq.), foreign nongovernmental organizations— (1) shall not be ineligible for such assistance solely on the basis of health or medical services, including counseling and referral services, provided by such organizations with non-United States Government funds if such services do not violate the laws of the country in which they are being provided and would not violate United States Federal law if provided in the United States; and (2) shall not be subject to requirements relating to the use of non-United States Government funds for advocacy and lobbying activities other than those that apply to United States nongovernmental organizations receiving assistance under part I of such Act.

`text_len - 1082`

### Human summary:

> Global Health, Empowerment and Rights Act\n\nThis bill establishes that a foreign nongovernmental organization shall not be disqualified from receiving certain U.S. international development assistance solely because the organization provides medical services using non-U.S. government funds if the medical services are legal in both the United States and the country in which they are being provided. Such foreign organizations shall not be subject to requirements relating to their use of non-U.S. funds for advocacy or lobbying activities, other than those that apply to U.S. nongovernmental organizations.\n\nCurrent U.S. policy prohibits various foreign assistance from going to a foreign nongovernmental organization unless it agrees to not perform or actively promote abortions.

`summary_len - 781`

And make summaries for this bill text with top 10 most downloaded summarization models.

# Models summaries

## 1. [facebook/bart-large-cnn](https://huggingface.co/facebook/bart-large-cnn)

Generated summary:

> This Act may be cited as the Global Health, Empowerment and Rights Act. It applies to foreign nongovernmental organizations under part I of the Foreign Assistance Act of 1961 ( 22 U.S.C. 2151 et seq.) It does not apply to non-United States Government funds used for advocacy and lobbying activities.

## 2. [sshleifer/distilbart-xsum-12-3](https://huggingface.co/sshleifer/distilbart-xsum-12-3)

Generated summary:

> The US Congress has passed a bill to allow foreign nongovernmental organizations to receive assistance under part I of the Foreign Assistance Act of 1961.

## 3. [sshleifer/distilbart-cnn-12-6](https://huggingface.co/sshleifer/distilbart-cnn-12-6)

Generated summary:

> The Act may be cited as the Global Health, Empowerment and Rights Act . It applies to foreign nongovernmental organizations receiving assistance under part I of the Foreign Assistance Act of 1961 . The Act does not apply to the use of non-United States Government funds for advocacy and lobbying activities .

## 4. [philschmid/bart-large-cnn-samsum](https://huggingface.co/philschmid/bart-large-cnn-samsum)

Generated summary:

> This Act may be cited as the Global Health, Empowerment and Rights Act. It provides assistance for foreign nongovernmental organizations under part I of the Foreign Assistance Act of 1961 (22 U.S.C. 2151 et. seq.) They are not ineligible for such assistance solely on the basis of health or medical services provided by them with non-United States Government funds.

## 5. [google/pegasus-xsum](https://huggingface.co/google/pegasus-xsum)

Generated summary:

> Title: Global Health, Empowerment and Rights Act

## 6. [csebuetnlp/mT5_multilingual_XLSum](https://huggingface.co/csebuetnlp/mT5_multilingual_XLSum)

Generated summary:

> The Foreign Assistance Act has been published by the US Department of Justice. Here is a summary of the rules and regulations surrounding the Act.

## 7. [pszemraj/long-t5-tglobal-base-16384-book-summary](https://huggingface.co/pszemraj/long-t5-tglobal-base-16384-book-summary)

Generated summary:

> This Act amends the Foreign Aid Act of 1961 to provide for the use of funds from foreign governments to provide assistance to "united states government" nongovernmental organizations in determining whether or not they are eligible for assistance.

## 8. [google/pegasus-cnn_dailymail](https://huggingface.co/google/pegasus-cnn_dailymail)

Generated summary:

> This Act may be cited as the Global Health, Empowerment and Rights Act.<n>Foreign nongovernmental organizations (non-U.S. NGOs) may receive assistance under part I of the Foreign Assistance Act of 1961 ( 22 U.S.C. 2151 et seq.)

## 9. [knkarthick/MEETING_SUMMARY](https://huggingface.co/knkarthick/MEETING_SUMMARY)

Generated summary:

> The Global Health, Empowerment and Rights Act provides that foreign nongovernmental organizations eligible for assistance under part I of the Foreign Assistance Act of 1961 (22 U.S.C. 2151 et seq.) shall not be excluded from such assistance solely on the basis of health or medical

## 10. [google/pegasus-large](https://huggingface.co/google/pegasus-large)

Generated summary:

> 2151 et seq.), foreign nongovernmental organizations— (1) shall not be ineligible for such assistance solely on the basis of health or medical services, including counseling and referral services, provided by such organizations with non-United States Government funds if such services do not violate the laws of the country in which they are being provided and would not violate United States Federal law if provided in the United States; and (2) shall not be subject to requirements relating to the use of non-United States Government funds for advocacy and lobbying activities other than those that apply to United States nongovernmental organizations receiving assistance under part I of such Act.

# Worth mention: summaries with "bill" models

We can find summarization models with keyword "bill", let's see how they perform.

## 1. [google/pegasus-billsum](https://huggingface.co/google/pegasus-billsum)

Generated summary:

> Global Health, Empowerment and Rights Act - Amends the Foreign Assistance Act of 1961 to provide that foreign nongovernmental organizations, in determining their eligibility for assistance under the Act, shall not be ineligible solely on the basis of health or medical services (including counseling and referral services) provided with non-U.S. Government funds if such services do not violate the laws of the country in which they are being provided and would not violate U.S. Federal law if provided in the United States.

## 2. [stevhliu/t5-small-finetuned-billsum-ca_test](https://huggingface.co/stevhliu/t5-small-finetuned-billsum-ca_test)

Generated summary:

> nThis Act may be cited as the Global Health, Empowerment and Rights Act. Foreign nongovernmental organizations (1) shall not be ineligible for such assistance solely on the basis of health or medical services, including counseling and referral services, provided by such organizations with non-United States Government funds if such services do not violate the laws of the country in which they are being provided and would not violate United States Federal law if provided in the United States.