# Mode-specific Conformal Envelopes for Interpretable Summarization of Postprandial Glucose Dynamics

**Authors:** Lin Liu, Bruna Jacobson, and Darko Stefanovic

This notebook compares mode-specific and pooled 90% pointwise conformal envelopes for glucose responses during the two hours after a meal.

## Run in Google Colab

1. Open the notebook in [Google Colab](https://colab.research.google.com/).
2. In the **Files** sidebar, upload all five files below to `/content/`. Keep `CGMacros.zip` zipped.
3. Once all uploads finish, select **Runtime → Run all**. The final cell downloads `mir_results.zip` with the results for Tables II–IV and Figures 3–7.

## Required files

| Filename | Contents |
|---|---|
| `postprandial_1000_one_patient_4_modes_clean_long.csv` | Simulated glucose trajectories for one virtual patient in four modes |
| `postprandial_20_patients_2_HbA1c_modes_clean_long.csv` | Simulated glucose trajectories for 20 virtual patients in two HbA1c groups |
| `Ohio_error_distribution.csv` | Paired OhioT1DM readings with columns `finger_stick`, `sensor_glucose`, and `error` (sensor minus finger-stick) |
| `CGMacros.zip` | One original time-series CSV for each of the 45 participants |
| `bio.csv` | Participant metadata with columns `subject` and `A1c PDL (Lab)` |

Inside `CGMacros.zip`, use filenames such as `CGMacros-013.csv` and keep the original `Timestamp`, `Dexcom GL`, and `Carbs` columns. The CSVs can be at the top level or in participant folders. Upload `bio.csv` separately. Its numeric subject IDs must match the filenames (for example, `13` matches `CGMacros-013.csv`).

## Data access and contact

- **Simulation files:** The authors can share both CSVs generated with [py-mgipsim](https://github.com/illinoistech-itm/py-mgipsim).
- **OhioT1DM:** The error CSV contains individual glucose readings and is available only as permitted by the data use agreement. [Request source data access](https://webpages.charlotte.edu/rbunescu/ohiot1dm.html).
- **CGMacros:** Download the participant data and metadata from [PhysioNet](https://physionet.org/content/cgmacros/1.0.0/) under the [CC BY-NC-SA 4.0 license](https://physionet.org/content/cgmacros/view-license/1.0.0/).

For simulation files or help obtaining and preparing the required data, contact Lin Liu at [liulin@me.com](mailto:liulin@me.com).
