:toc:

# Introduction

This write up is made is scope of [Try training a model on the dataset](https://github.com/dreamproit/BillML/issues/4) this issue. The goal is to train [salesforce/query-focused-sum](https://github.com/salesforce/query-focused-sum) model with data from [dreamproit/bill_summary_us](https://huggingface.co/datasets/dreamproit/bill_summary_us) dataset and after training make summarization for all bills text from [dreamproit/bill_summary_us](https://huggingface.co/datasets/dreamproit/bill_summary_us) dataset to compare human written summaries and model ones.

# Summary aka TL;DR
The results of training a summarization model with bill data very promising! When we compare our custom trained model results with results of [top 10 hugging face summarization models](https://github.com/dreamproit/BillML/wiki/How-good-is-bill-text-summary-for-top-10-most-downloaded-summarization-models%3F) it is very clear that custom model more accurate than models trained on news articles etc. The trained model shows same results in term of quality for bill text inside and outside of the original dataset.

Here is the [link](https://drive.google.com/file/d/1XNhPWbRiiBa6hPD3nFv0a1OgeaqGBAY8/view?usp=sharing) to `bill_summary_us` dataset with added `model_summary` field that contains trained model's summary of the original bill text.

# Training process setup
Training process is somewhat custom and depends on your PC specs(especially GPU) this is why there is no changes in our repository codebase.Here is training process steps in general:
- [salesforce/query-focused-sum](https://github.com/salesforce/query-focused-sum) repo was cloned and conda environment installed. (This step is very system dependent and results may vary, make sure you have Nvidia GPU for fast results.)
- [dreamproit/bill_summary_us](https://huggingface.co/datasets/dreamproit/bill_summary_us) dataset was adjusted by adding 2 new fields `{"source": <full source document>, "query": <optional query>, "target": <summary>}` which just a copies from dataset fields `text` and `summary`
- The adjusted [dreamproit/bill_summary_us](https://huggingface.co/datasets/dreamproit/bill_summary_us) dataset with `9830` json lines was split in 3 parts `train 80%` : `validation 10%` : `test 10%`

# Training parameters
Here is parameters used in model training:
```
python train.py \
  --do_train \
  --train_file PATH_TO_TRAIN_FILE \
  --do_eval \
  --validation_file PATH_TO_VALIDATION_FILE \
  --model_name_or_path facebook/bart-large \
  --multiencoder_type bart \
  --multiencoder_max_num_chunks 2 \
  --multiencoder_stride \
  --max_source_len 512 \
  --learning_rate 0.000005 \
  --save_strategy epoch \
  --num_train_epochs 4 \
  --gradient_checkpointing \
  --output_dir PATH_TO_SAVE_MODEL \
  --per_device_train_batch_size 4 \
  --generation_max_len 256 \
  --val_max_target_length 256 \
  --evaluation_strategy epoch \
  --per_device_eval_batch_size 4 \
  --metric_for_best_model eval_mean_rouge \
  --compute_rouge_for_train \
  --predict_with_generate \
  --logging_strategy epoch \
  --load_best_model_at_end \
  --seed 1
```

# Training output and metrics
```
***** train metrics *****
  epoch                    =        4.0
  train_loss               =     0.8864
  train_runtime            = 4:05:32.03
  train_samples            =       7864
  train_samples_per_second =      2.135
  train_steps_per_second   =      0.534
#
***** eval metrics *****
  epoch                   =        4.0
  eval_gen_len            =     86.942
  eval_loss               =     1.2866
  eval_mean_rouge         =    49.3183
  eval_rouge1             =    56.4638
  eval_rouge2             =    39.0705
  eval_rougeL             =    46.8429
  eval_rougeLsum          =    52.4207
  eval_runtime            = 0:19:43.11
  eval_samples            =        983
  eval_samples_per_second =      0.831
  eval_steps_per_second   =      0.208
```

# Trained model summarization results

After the training completed let's make some bill summaries.In this chapter we will make and compare:
- 3 summaries for bill's text that was in original dataset.
- 3 summaries for bill's text that was not in original dataset and have human written summary.
- 3 summaries for bill's text that was not in original dataset and doesn't have a humman written summary yet. (very recent bills)

## Bill summaries from original dataset

### 1. Bill `117_s142_is`

#### Human summary:

> Global Health, Empowerment and Rights Act\n\nThis bill establishes that a foreign nongovernmental organization shall not be disqualified from receiving certain U.S. international development assistance solely because the organization provides medical services using non-U.S. government funds if the medical services are legal in both the United States and the country in which they are being provided. Such foreign organizations shall not be subject to requirements relating to their use of non-U.S. funds for advocacy or lobbying activities, other than those that apply to U.S. nongovernmental organizations.\n\nCurrent U.S. policy prohibits various foreign assistance from going to a foreign nongovernmental organization unless it agrees to not perform or actively promote abortions.

`summary_len - 781`

#### Model summary:

> Global Health, Empowerment and Rights Act\n\nThis bill prohibits foreign nongovernmental organizations (NGOs) from being ineligible for foreign assistance solely on the basis of health or medical services provided by such organizations with non-U.S. government funds if such services do not violate the laws of the country in which they are being provided and would not violate federal law if provided in the United States.

`model_summary_len - 421`

### 2. Bill `117_hconres79_enr`

#### Human summary:

> This concurrent resolution directs the Clerk of the House of Representatives to make a correction in the enrollment of H.R. 2471 (Consolidated Appropriations Act, 2022) to amend the title of the bill.

`summary_len - 200`

#### Model summary:

> This resolution requires the Clerk of the House of Representatives to make a correction in the enrollment of the bill H.R. 2471 for making consolidated appropriations for the fiscal year ending September 30, 2022, and for providing emergency assistance for the situation in Ukraine.

`model_summary_len - 282`

### 3. Bill `117_hr1857_ih`

#### Human summary:

> Protecting Access to Safe and Effective Medicines Act of 2021\n\nThis bill provides statutory authority for the existing Food and Drug Administration (FDA) practice of defining active ingredient more narrowly as active moiety in certain situations, such as when determining whether a new drug is entitled to a market exclusivity period or providing priority review of drugs for treating rare pediatric diseases.\n\nGenerally, the FDA defines active moiety as the core molecule or ion in a drug responsible for the relevant physiological or pharmacological action. By contrast, the FDA defines an active ingredient as a component in a drug that is intended to furnish pharmacological activity or other direct effect. The FDA's existing practice of interpreting active ingredient as active moiety in certain situations, as statutorily authorized by this bill, tends to exclude some drugs from market exclusivity.\n\nThe bill replaces references to active ingredient with active moiety in various statutes authorizing FDA activities.

`summary_len - 1024`

#### Model summary:

> Protecting Access to Safe and Effective Medicines Act of 2021\n\nThis bill modifies the definition of new chemical entity under the Food and Drug Administration (FDA) to include an active moiety (i.e., a component of the active ingredient) as a chemical entity.

`model_summary_len - 259`

## Bill summaries outside original dataset with human summaries

### 1. Bill `117_s222_is`

#### Human summary:

> American Opportunity Accounts Act\n\nThis bill establishes tax-exempt American Opportunity Accounts to provide children at birth with a $1,000 savings account with annual contributions up to $2,000 depending on family income. The accounts are available to children at age 18 for specified purposes, including educational expenses, home ownership, and investment that provides long-term returns.

`summary_len - 392`

#### Model summary:

> American Opportunity Accounts Act\n\nThis bill establishes an American Opportunity Account (AO) program to provide tax-exempt retirement savings accounts for individuals with taxable income up to 175% of the federal poverty line.\n\nThe bill also establishes the American Opportunity Fund to provide for the distribution of distributions to AO accounts and programs for promoting financial capability.

`model_summary_len - 397`

### 2. Bill `117_s414_is`

#### Human summary:

> Amateur Athletes Protection and Compensation Act of 2021 \n\nThis bill provides standards relating to compensation for the use of the names, images, and likenesses of amateur intercollegiate athletes and protections for these athletes.\n\nSpecifically, compensation for such an athlete may only be provided by unaffiliated third parties. Currently the National Collegiate Athletic Association and colleges generally prohibit student athletes from receiving compensation.\n\nA national amateur athletic association or institution of higher education may not punish an athlete in an amateur intercollegiate athletic event or competition based on the athlete having entered into an agency contract with an amateur athlete representative certified by the Amateur Intercollegiate Athletics Corporation (AIAC) established by this bill. The AIAC shall serve as a clearinghouse for best practices with respect to the rights and protections of amateur intercollegiate athletes who enter into agency and endorsement contracts.\n\nThe bill requires institutions of higher education to provide a certain level of health care coverage for such athletes. Such institutions must make specified legally binding disclosures to each athlete before he or she commits to enroll in or attend the institution.\n\nThe institution must comply with requirements of this bill in order to participate in certain federal student financial aid programs.

`summary_len - 1414`

#### Model summary:

> Amateur Athletes Protection and Compensation Act of 2021\n\nThis bill provides federal Pell Grants and related payments for amateur intercollegiate student-athletes for health care expenses and related expenses.\n\nSpecifically, the bill provides grants to institutions of higher education (IHEs) and state athletic associations (AIACs) to cover the cost of health care and related costs of an IHE student who authorizes an amateur athlete representative to act on behalf of the student. Grant amounts shall be calculated by the financial aid office of IHEs applying the same costs of the same health care policies as the same remuneration or loss-of-kind of health insurance for the same student and shall be applied by the same institution of higher

`model_summary_len - 747`

### 3. Bill `117_s92_is`

#### Human summary:

> No Taxpayer Funding for Abortion and Abortion Insurance Full Disclosure Act of 2021\n\nThis bill modifies provisions relating to federal funding for, and health insurance coverage of, abortions.\n\nSpecifically, the bill prohibits the use of federal funds for abortions or for health coverage that includes abortions. Such restrictions extend to the use of funds in the budget of the District of Columbia. Additionally, abortions may not be provided in a federal health care facility or by a federal employee.\n\nHistorically, language has been included in annual appropriations bills for the Department of Health and Human Services (HHS) that prohibits the use of federal funds for abortions—such language is commonly referred to as the Hyde Amendment. Similar language is also frequently included in appropriations bills for other federal agencies and the District of Columbia. The bill makes these restrictions permanent and extends the restrictions to all federal funds (rather than specific agencies).\n\nThe bill's restrictions regarding the use of federal funds do not apply in cases of rape, incest, or where a physical disorder, injury, or illness endangers a woman's life unless an abortion is performed. The Hyde Amendment provides the same exceptions.\n\nThe bill also prohibits qualified health plans from including coverage for abortions. Currently, qualified health plans may cover abortion, but the portion of the premium attributable to abortion coverage is not eligible for subsidies.

`summary_len - 1492`

#### Model summary:

> No Taxpayer Funding for Abortion and Abortion Insurance Full Disclosure Act of 2021\n\nThis bill prohibits the use of federal funds for taxpayer-funded abortions.\n\nSpecifically, the bill prohibits federal funds from being used for any abortion that is caused by rape, incest, or preserving the life of the mother. The bill also requires the disclosure of the extent of health plan coverage of abortion and abortion premium surcharges.

`model_summary_len - 432`

## Bill summaries outside original dataset without human summaries

### 1. Bill `117_hr8610_rh`

#### Model summary:

> Health Security and Countering Weapons of Mass Destruction Act\n\nThis bill establishes the Office of Health Security within the Department of Homeland Security (DHS) to advise DHS employees regarding the recruitment and appointment of a component chief medical officer, or, as the case may be, the employee who functions in the capacity of such officer.\n\nThe office shall be headed by a Chief Medical Officer who shall be at the level of an Assistant Secretary within DHS.

`model_summary_len - 471`

### 2. Bill `117_hr8719_ih`

#### Model summary:

> Great Bend of the Gila Conservation Act\n\nThis bill establishes the Great Bend of Gila National Conservation Area and the Palo Verde National Conservation Areas in Arizona.\n\nSpecifically, the Department of the Interior (DOD) must establish a commission to restore historic, precontact, cultural, or religious connections to lands within the conservation areas that are identified by an Indian or Alaska Native tribe as sacred by virtue of the established religious significance of the site to historic or ceremonial significance. Interior must also develop land management plans for each of the conservation area and conservation area for the purpose of maintaining a road, trail, structure, or facility that is (1) in existence on the date of this bill's enactment, and identified in the management planning documents of the applicable land management agency as intended for continued use; or (2) necessary for the control of fire, insects, or diseases, subject to applicable law, including regulations, and such terms and conditions as the DOD determines appropriate. Interior may also withdraw and reserve certain federal lands withdrawn and reserved by Public Land Order 1015, dated October 1, 1954 (19 Fed. Reg. 6477), for use by the Arizona Game

`model_summary_len - 1250`

### 3. Bill `117_hr8770_rh`

#### Model summary:

> Expanding the Voluntary Opportunities for Translations in Elections Act or the Expanding the VOTE Act\n\nThis bill requires states and political subdivisions to provide voting materials in specified minority languages.\n\nSpecifically, the bill requires the Election Assistance Commission (EAC) to provide grants to states or political subdivision that are (1) below the threshold requirement under subclause (II) of Section 203 of the Voting Rights Act of 1965 by not more than 1,000, or (2) below that threshold by demonstrating a demonstrated ability to provide such materials in a specified minority language by 0.5%.\n\nThe EAC must also provide written translations of all voting materials, with the consent of any applicable tribal government, to ensure that the translations are complete, accurate, and uniform.

`model_summary_len - 813`
