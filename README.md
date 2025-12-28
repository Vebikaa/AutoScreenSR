# AI-Assisted Literature Screening for Systematic Reviews

Final project for the Building AI course

## Summary

An AI- assisted tool that helps researchers conducting systematic behavior reviews by automatically filtering out clearly irrelevant academic articles and extracting key information from potentially relevant ones for human reviews.

## Background
Systematic reviews are a cornerstone of evidence- based research, but they are extremely time-consuming . A single review can involve screening thousands of titles and abstracts manually , often using spreadsheets . This early-stage screening is repetitive, cognitively simple, and yet requires highly trained academic professionals. 

## Data sources and AI methods
The data consists of bibliographic records exported from academic databases such as : PubMed , Embase. Available information typically includes, abstracts , authors , publication year , journal, keywords and identifiers.

The system uses text-based machine learning for document classification. A baseline approach such as TF-IDF vectorization combined with linear classifier ( e.g.,logistic regression) is used , as these methods are simple, transparent , and suitable for small labeled datasets . Rule based extraction compliments this by using structured metadata fields when available and regular expressions as a fallback for extracting years or identifiers from unstructured text

The system labels articles as Include, Exclude , or Uncertain , and outputs key metadata in a structured format (e.g., CSV) for human review .

## How is it used?
The tool is intended for use by Academic researchers, Graduate students and Research assistants conducting systematic reviews. 
Researcher exports search results from a literature database, after which the AI tool analyzes titles and abstracts to exclude clearly irrelevant articles are excluded automatically. The remaining articles are presented in a clean table for final human review. 
The solution supports, rather than replaces, human judgment.


## Challenges
The tool does not automate the entire systematic review process and must be used with human oversight. Incorrect exclusions ( false negatives) are a key risk , and review criteria differ between projects, limiting generalization . The system also depends on the quality and availability of abstracts. 

## What next?
Future development could include active learning, where the system improves based on user feedback, as well as more advanced text representations, automatic duplicate detection . With further development, the system could assist with later stages of systematic reviews with keeping researchers in control.

## Acknowledgments
This project idea is inspired by common practices in academic systematic reviews and by open discussions in the research community about AI-assisted screening tools. No external code or datasets are used at this stage.
