# E[🦜] Expected Parrot

[Expected Parrot](https://www.expectedparrot.com/) builds tools for research with people and AI. You can write a survey once, try it with simulated respondents, then send the same questions to people and compare their answers. The questions, personas, experimental conditions, and analysis live in code, so someone else can inspect and rerun the study.

## Start with EDSL and your coding agent

[EDSL](https://github.com/expectedparrot/edsl) is our MIT-licensed Python library for surveys and simulations. Describe a study in natural language and your coding agent can build it with EDSL. Paste this into your agent to try it.

```text
Use https://github.com/expectedparrot/edsl to set up EDSL. Make a short survey to test two descriptions of the same product. Show me the questions and explain how you would compare the answers.
```

<details>
<summary>Watch Pi build a coffee survey and add a skip rule</summary>

![Pi previews the survey, then skips the brewing question for people who do not drink coffee.](https://raw.githubusercontent.com/expectedparrot/edsl/b456c1bed701ae16b0103ceaa54072aa2693fb01/videos/gifs/build-and-edit.gif)

</details>

You can use the same questionnaire throughout a study.

- **Simulate responses.** Give the survey to several personas across hundreds of available models with one Expected Parrot key, or use your own provider keys. Matching calls can reuse cached answers.
- **Ask people.** Share a URL or send email invitations. Add an AI interviewer that follows up on a participant’s answer and saves the transcript alongside their ratings.
- **Compare the evidence.** Look at which description each group preferred. Trace surprising responses back to the wording, persona, and model, or export the answers for analysis.

[Read the EDSL docs](https://docs.expectedparrot.com/en/latest/index) · [Explore academic research using EDSL](https://docs.expectedparrot.com/en/latest/papers)

## Find a tool for your research method

The [Expected Parrot package directory](https://github.com/expectedparrot/directory) is a starting point for you and your coding agent. Describe the research task, ask the agent to find the relevant package in the directory, and have it follow that package’s own guide.

| If you want to… | Start here |
| --- | --- |
| Screen papers for a literature review and record why each was included | [Dewey](https://github.com/expectedparrot/dewey) |
| Code interview transcripts and trace each theme back to a passage | [Bewley](https://github.com/expectedparrot/bewley) |
| Build a dataset where each claim links to its source excerpt | [Epiq](https://github.com/expectedparrot/epiq) |
| Specify treatments and an analysis plan for a factorial experiment | [AISS tutorial](https://expectedparrot.github.io/directory/tutorials/aiss/) |
| Simulate a discussion and vary who speaks when | [Conversation](https://github.com/expectedparrot/conversation) |

[Browse the visual directory](https://expectedparrot.github.io/directory/) · [Explore student research projects](https://expectedparrot.github.io/directory/research-projects.html)

## Our team

Our founders, **Robin Horton** and **John Horton**, lead a team of researchers and engineers. Robin, our CEO, helped build Uber’s Legal Data team, where she led reporting for litigation and regulatory matters. John, our CTO, is an economist at MIT Sloan whose work on using language models as simulated participants helped motivate EDSL. Expected Parrot was part of Y Combinator’s Fall 2025 batch.

[About the team](https://www.expectedparrot.com/company) · [Meet the founders at YC](https://www.ycombinator.com/companies/expected-parrot) · [EDSL contributors](https://github.com/expectedparrot/edsl/graphs/contributors)
