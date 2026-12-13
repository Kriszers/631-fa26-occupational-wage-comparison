# Obtaining the state wage data

1. Create a folder named `data` beside the notebooks if it is missing. Keep the workbooks and ZIP files local.
2. Download the [May 2022 State ZIP](https://www.bls.gov/oes/special-requests/oesm22st.zip) and [May 2025 State ZIP](https://www.bls.gov/oes/special-requests/oesm25st.zip). If a direct link fails, open [BLS OEWS tables](https://www.bls.gov/oes/tables.htm), find each May release and select **State → XLSX**.
3. Use **Extract All** on each ZIP. Copy the state Excel workbook from each extracted folder directly into `data`. Use the exact names below, keeping the original workbook contents. Avoid extra subfolders or a second `.xlsx` extension.

| Archive | Required project-relative path | Raw data rows | Columns |
|---|---|---:|---:|
| `oesm22st.zip` | `data/state_M2022_dl.xlsx` | 37,569 | 32 |
| `oesm25st.zip` | `data/state_M2025_dl.xlsx` | 37,408 | 32 |

Run either notebook from the repository root. Check the first sheet's dimensions against the table before interpreting the results.
