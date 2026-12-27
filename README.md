# EEG-Based Sleep Stage Classification

## Overview

Can machine learning recognize sleep stages from EEG signals? This introductory project explores that question using the public Sleep-EDF dataset, MNE-Python and a Random Forest classifier.

The experiment uses four participants. Three are used for training and one is held out for testing.

## Dataset

The [Sleep-EDF Database Expanded](https://physionet.org/content/sleep-edfx/1.0.0/) provides physiological recordings and expert sleep-stage annotations. This experiment uses two EEG channels, Fpz-Cz and Pz-Oz.

The five target classes are Wake, N1, N2, N3 and REM. The original stages 3 and 4 are grouped into N3.

## Workflow

1. Load EEG recordings and expert annotations with MNE.
2. Segment the signals into 30-second epochs.
3. Extract relative power in the delta, theta, alpha, sigma and beta frequency bands.
4. Train a Random Forest classifier on three participants.
5. Evaluate on the fourth participant using accuracy, Cohen's kappa and a normalized confusion matrix.

## EEG Signal Visualization

### Wake

![Wake EEG segment](images/eeg_wake.png)

### Deep sleep (N3)

![N3 EEG segment](images/eeg_n3.png)

These plots illustrate individual EEG segments. Stage labels come from the dataset annotations.

## Results

![Row-normalized confusion matrix](images/confusion_matrix.png)

The matrix reports the fraction of each true stage assigned to each predicted stage. Recall is the diagonal value for each stage.

| Stage | Recall |
| --- | ---: |
| Wake | 86% |
| N1 | 61% |
| N2 | 94% |
| N3 | 5.3% |
| REM | 67% |

N2 had the highest recall on the held-out participant. N3 had the lowest, with approximately 95% of true N3 epochs classified as N2. Values are rounded from the displayed matrix.

## Discussion

The model struggled to distinguish N3 from N2 in this test. Possible contributing factors include class imbalance and the use of aggregated frequency-band features. These explanations require further investigation.

With eight participants, training data would be more diverse, but performance would not necessarily improve. A fair comparison should use the same evaluation procedure and keep test participants separate from training participants.

## Limitations

- Four participants provide limited evidence of generalization.
- Two EEG channels capture only part of the available physiological information.
- A single held-out participant may not represent performance across people.
- Frequency-band summaries can omit temporal information.
- Stage frequencies may be imbalanced.

## Conclusion

This initial workflow demonstrates EEG preprocessing, feature extraction and sleep-stage classification. The results show strong N2 recall and weak N3 recall for the held-out participant. More participants and subject-level validation are needed to assess reliability.

## Next Steps

- Expand the dataset to eight participants.
- Use subject-level cross-validation.
- Inspect class counts and N3-to-N2 errors.
- Compare additional features and classifiers.

## Tools

Python, MNE-Python, NumPy, Matplotlib and scikit-learn.

## Notebook

[Open the project in Google Colab](https://colab.research.google.com/drive/1KCxWQwRZibOL1L5KRvZ8leY4TVkEkg0C)

## Data source

[PhysioNet — Sleep-EDF Database Expanded](https://physionet.org/content/sleep-edfx/1.0.0/)

This is an educational research project and is not intended for clinical use.