# GroupDNA | WhatsApp Group Chat Analyzer

A Python fundamentals + NumPy tool that turns an Android WhatsApp export into an eight-section console report.

**Student:** Zahira Iqbal  
**Batch:** Confirm with the academy  
**Date:** 28 December 2026

## Executed report

![Rendered capture of executed console output](GroupDNA_Output.png)

The PNG is rendered directly from the program's actual printed output. Replace it with a screenshot from your own Colab run if your mentor requires a literal notebook screenshot.

## Run it

1. Download `GroupDNA_Zahira.ipynb` and `hostel_bois.txt`.
2. Open [Google Colab](https://colab.research.google.com/), choose File > Upload notebook, and upload the notebook.
3. Open the Files sidebar and upload `hostel_bois.txt` to the same session.
4. Click Runtime > Run all. The final code cell prints the report.
5. Confirm the batch in the first Markdown cell, review/modify the code and complete the last reflection cell in your own words.
6. Share the notebook as anyone with the link can view when ready. Do not publish real private chat exports.

## Constraints

Allowed: Python strings, lists, tuples, sets, dictionaries, loops, functions, file I/O, datetime parsing and arithmetic, and NumPy.
Excluded: pandas, matplotlib, seaborn, plotly, regex, Counter, defaultdict, AI/ML or pre-built chat analysis libraries.
AI assistance is explicitly disclosed in each assisted cell, as requested by the brief.

## Results and validation

- 3,174 participant events, including 32 media and 15 deleted entries; 3,127 usable text messages.
- Four system entries excluded. Six participants. Sixty calendar days.
- The NumPy matrix totals match the participant counts.
- Parser tests cover system messages, colon-containing text, multiline continuation, media, deletion, and empty lines.
- All six archetypes match the academy reference. Relative scores prioritize primary qualified archetypes over the two fallback archetypes.
- Certain reference numbers differ from actual calculations (busiest day/hour, keywords, response gaps and silence dates). Values are reported from the supplied dataset; sender-change gaps are a proxy rather than confirmed replies. The dataset statistics in the brief also ambiguously describe excluded media/deleted entries; the report separately counts those categories.

## Files

- `GroupDNA_Zahira.ipynb`: single self-contained notebook with saved executed output
- `hostel_bois.txt`: unmodified synthetic academy dataset
- `GroupDNA_Output.png`: rendered capture of the printed result
- `GroupDNA_Output.txt`: verbatim report text
- `GroupDNA_Report.pdf`: readable PDF report for the LMS

## Submission checklist

- Confirm your batch and enter an honest personal reflection.
- Review and adapt the AI-assisted implementation. Be able to explain every feature.
- Run the notebook in Colab and make sure the shared link opens.
- Create a GitHub repository and upload the files (only the provided synthetic dataset).
- Include your Colab link, GitHub repository link, and LinkedIn post link in the academy's submission form, as instructed. The LMS also asks for PDF format; include the supplied PDF in the repository and submit the link as the LMS allows.
- Optional: run on your own Android export only with everyone's agreement, set the input filename and group name, and do not share the raw chat. Use real results if creating a personal LinkedIn post.
