# Lab 6 - Open-source SORT demo

Student: Bohdan Kristin, FB-35.
Student repository: https://github.com/DarknessDevourer/Lab6_SORT
Paper: https://arxiv.org/abs/1602.00763
Authors' code: https://github.com/abewley/sort/tree/2236dff5019565958b84df7d871d41cc1db58ac7

## Run
Open Bohdan_Kristin_FB-35_Lab6_SORT.ipynb and select Restart Kernel and Run All.
CPU is enough. Python 3.10+ is required; Python 3.12 was tested.
The first cell installs missing dependencies with the selected kernel's Python.
If packages are already available, installation is skipped.
The notebook includes the data as a compressed archive, so it can also run alone
in Colab. lab6_assets.zip is an identical local copy.

The script can also be run with: python Bohdan_Kristin_FB-35_Lab6_SORT.py
Use the notebook to view Markdown and the animation conveniently.

## Included
- Executed notebook and PDF protocol with code, outputs, and static figures.
- Python export, original source/detections in lab6_assets.zip, and source licence.
- lab6_results: actual CLI log, MOT output, GIF, figures, tests and measured scores.
- Pinned source provenance and the single backend change are recorded by the notebook.

Only TkAgg -> Agg is changed in the original tracker. No tracking equations,
matching logic, or default hyperparameters are changed.
The data is TUD-Campus/MOT15, not Kaggle: this assignment asks to run research code.
The optional extra-credit improvement task is not included.

## Required before submission
Student repository: https://github.com/DarknessDevourer/Lab6_SORT
Its URL is already included in the notebook, Python export, and PDF.
Upload the unpacked project files to this repository before submission.
The PDF is optional on GitHub, but should accompany a local Jupyter submission.
For a shared Colab submission, keep the executed outputs and grant viewer access.

Create a repository in GitHub, select Add file -> Upload files, and upload the
unpacked project. Keep source and data attribution. Do not upload a .git folder
or claim to be the author of SORT. The source is GPL-3.0-or-later.

For Colab: File -> Upload notebook -> Runtime -> Run all -> save in Drive ->
Share -> give the teacher viewer access. Submit that link in Classroom, or attach
the executed notebook and PDF plus your repository URL, then click Turn in.

## Export PDF after adding your GitHub URL
Jupyter: Save and Export Notebook As -> HTML; open HTML in a browser -> Print ->
Save as PDF. Enable background graphics if available and inspect the result.
GIF animation is not playable in PDF; use the included static frames there.
