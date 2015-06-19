#Research Questions

1. Where patterns in software engineering have been used related to bugs?
2. How these bug patterns were established?
3. What is known about the impact of these bug patterns?

# Search Terms
* "Software Bug Patterns"
* "Software Defect Patterns"

#Results Found

| Source | Fields Searched | Total Matched | Total Selected | Link to Search Results |
|--------| --------------- | ------- | ---- |----|
| IEEEExplore | Title, Abstract, Keywords | 280 | 31 | [Link](http://ieeexplore.ieee.org.ezproxy.lib.ucalgary.ca/search/searchresult.jsp?newsearch=true&queryText=software%20bug%20pattern) |
| ACM Digital Library | Abstract only | 210 | 13 | [Link](http://dl.acm.org.ezproxy.lib.ucalgary.ca/results.cfm?within=Software+Bug+Pattern&CFID=683661398&CFTOKEN=10128266&adv=1&COLL=DL&qrycnt=13037&DL=ACM&termzone=Abstract&allofem=software+bug+patterns&anyofem=&noneofem=&peoplezone=Name&people=&peoplehow=and&keyword=&keywordhow=AND&affil=&affilhow=AND&pubin=&pubinhow=and&pubby=&pubbyhow=OR&since_year=&before_year=&pubashow=OR&sponsor=&sponsorhow=AND&confdate=&confdatehow=OR&confloc=&conflochow=OR&isbnhow=OR&isbn=&doi=&ccs=&subj=&Go.x=28&Go.y=3) |
| Google Scholar | Not used | 51,300 | | |
# Inclusion Criteria

Papers that appeared in the search results and mentioned the use of pattern in the context of software bugs. When multiple papers were found by the same author discussing the similar topic, most recent one was included.

# Exclusion Criteria

Poster presentations, abstract only workshop proposals, or papers that matched the terms but used the term pattern outside of the context of software bugs.

# Primarily Selected Papers

The papers and their abstracts are [here](https://github.com/smsohan/patterns_slr/wiki)
# Classification Based on Keywording of Abstracts

1. Understanding: Papers that discuss the different bug patterns based on case studies.
2. Detection: Papers that discuss how to detect the bug patterns. Techniques include: static code analysis, machine learning based techniques, analysis of code commit histories
3. Classification: Papers that discuss how to classify bug reports. Techniques include: clustering algorithms, text based classifiers.
4. Assignment: Papers that discuss how to select an assignee for a bug. Techniques include: machine learning techniques based on historical data on code commits
5. Remediation: Papers that discuss how to fix a bug. Techniques include: known solutions for fixes based on known bug patterns, machine learning techniques based on historical fixes.

## Where patterns in software engineering have been used related to bugs?

1. Detection: bugs from source code
2. Detection: bugs from commit histories
3. Detection: bugs based on programming language features
4. Classification: type of bugs 
5. Classification: severity of bugs
6. Classification: potentially duplicate bugs
3. Remediation: suggesting assignees
4. Remediation: generating patch fixes

## How these bug patterns were established?

The patterns are established by analyzing historical data from bug and source code repositories. The analyzed data include both open source and commercial closed-source projects. The case studies also compare different pattern based bug detection tools and techniques.

## What is known about the impact of these bug patterns?

These patterns have impact on the following:

1. Automated Tools: to detect bugs faster, cheaper
2. Automated Tools: to suggest bug assignees efficiently
3. Automated Tools: to generate patches for bug fixes
4. Programming environment selection: impact of a programming environment such as language, concurrency on potential bugs