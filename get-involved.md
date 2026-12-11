---
layout: page
title: Get Involved
permalink: /get-involved/
---

## As a codechecker

You are a researcher, developer, research software engineer, student, or data/software steward and want to help codechecking submissions?

**Awesome!**
Please open an issue on the [codecheckers](https://github.com/codecheckers/codecheckers) repository to be added to the [codecheckers team](https://github.com/codecheckers/codecheckers) **[using this link](https://github.com/codecheckers/codecheckers/issues/new?assignees=nuest&labels=registration&template=codechecker-registration.md&title=Register+as+codechecker)**.

Note that our bot [`@chekhovbot`](https://github.com/codecheckers/chekhov) may join your issue to help with the process steps such as verification or inviting you to the right team. Try the first post and comment `@chekhovbot include check` for it to look again.
A CODECHECK editor then adds you: you get an invitation to the CODECHECK organisation on GitHub, which you can accept from the email or at <https://github.com/orgs/codecheckers/invitation>, and a welcome on your issue once you are on the list.

## As an author

You want to share the code underlying your research paper? **Congratulations** for the decision to practice Open Science and reproducible research!

There are different ways for you to get involved, for example (a) submit a manuscript to a journal conducting CODECHECKs, (b) suggest a CODECHECK as part of your cover letter (see [this template for a **letter to the editor**](/guide/templates/letter-editor)), or (c) submit your workflow to the [community review process](/guide/community-workflow) right away if your work is published, including as a preprint on a curated server (see [what we accept](#what-we-accept-for-community-codechecks)).
You can also combine (b) and (c) by sharing the link to your published work with a CODECHECK editor.
For (c), your first step is to [**propose a new CODECHECK**](#propose-a-new-codecheck) by opening an issue on the CODECHECK register - see the [author guide](/guide/community-workflow-author) for how to prepare your workflow.
In the eventual publication, please be so kind to reference the CODECHECK certificate and possibly also the project in your manuscript using the citation provided at the end of this page.

Your work was codechecked? Good job!
Please consider adding a [CODE WORKS badge](https://github.com/codecheckers/website/tree/master/badges) <img src="/img/codeworks-badge.svg" alt="CODECHECK badge" height="16" style="margin-top: -4px;" /> to your repository or your personal website when you list your works.
The badge should link directly to the Zenodo record using the DOI.
The following snippet should work in Markdown:

```md
[![CODECHECK](https://codecheck.org.uk/img/codeworks-badge.svg)](https://doi.org/10.5281/zenodo.NNNNNNN)
```

## Propose a new CODECHECK

You know of a paper whose code and data should be codechecked - your own, one you are reviewing or editing, or one your institution supports?
New CODECHECKs start with an issue on the [CODECHECK register](https://github.com/codecheckers/register/issues).
From the issue templates, your situation likely best matches a [**new community CODECHECK**](https://github.com/codecheckers/register/issues/new?template=new-community-codecheck.md), i.e., for papers or preprints to be checked by a volunteer codechecker in the [community workflow](/guide/community-workflow).

### What we accept for community CODECHECKs

Community CODECHECKs are for **published works with public code and data**:

- The work is **published**: a journal article, a conference paper, or a preprint.
- A preprint must be on a **discipline-specific or curated preprint server**, or in a **Zenodo community with independent curation**.
  A file that anybody can upload without independent curation does not qualify.
  The independent CODECHECK initiative does not have the resources or the topic-specific expertise to screen submissions for even the basic soundness of the research, so we rely on the curation of a preprint server or community to do that.
- Code and data are **public**.
  Synthetic data, a subset, or data from a public repository are fine if they let a codechecker run the workflow.
- The authors know about the request (see below).

Requests outside these criteria may be closed by a CODECHECK editor.
A journal or conference that runs its own CODECHECK process can agree on less strict requirements, for example private or protected access to sensitive data for the codechecker; see [As a journal, publisher, or conference](#as-a-journal-publisher-or-conference).

<!--Because we use the issue and the connected metadata (title, labels) to manage our process, you are invited to use the [CODDECHECK Launch Pad](https://codecheck.org.uk/launch-pad/), a form that helps to fill in the required information.
Note that for an unsolicited check you should leave the "Assign codecheckers" field empty and let the editors handle that - thanks!-->

**Note**: The CODECHECK initiative is independent and driven by volunteers.
This means that we have limited resources and it can take a while for us to respond to your proposal.
Please understand that we may prioritise works based on our own experiences, the state of the work, existing collaborations, and available resources.
Please do not send an email to the team about specific checks: use the register issue, so that the process stays public and traceable, and wait for the editors to respond there.
We do welcome conversations about project-level collaborations, e.g., with your journal, conference, or institution, see [get in touch](#as-a-curious-person-or-someone-with-a-question---get-in-touch).

If you are proposing somebody else's paper, please talk to the authors first - a CODECHECK works best when the authors are on board and can answer the codechecker's questions.
If none of the templates fits your situation, open a [discussion](https://github.com/orgs/codecheckers/discussions) instead.

## As a reviewer or editor

Take a look at the [**benefits** of a CODECHECK in a review process](/benefits).

If you are contributing to science as a reviewer of academic manuscripts or as a journal editor, you can initiate a CODECHECK for submitted articles if the author provides suitable information.
The [CODECHECK team](/partners) would be excited to help you start a conversation with your (fellow) journal editors on how you to best achieve that, i.e., if you conduct a [community CODECHECK](/guide/community-workflow) (which you can [propose on the register](#propose-a-new-codecheck)), or if you want to set up a proper process at the journal (see below).

Would you like to support community CODECHECKs as a volunteer CODECHECK editor, i.e., to assign and mentor codecheckers and to publish certificates?
Take a look at the [workflow for CODECHECK editors](/guide/community-workflow-editor) and [get in touch](#as-a-curious-person-or-someone-with-a-question---get-in-touch).

## As a journal, publisher, or conference

You are an editor or reviewer at a journal or conference and are interested to introduce a CODECHECK?

Take a look at the [**benefits** of a CODECHECK in a review process](/benefits).

Still interested? **Great!**
There is no formal process or certification.
However, we are very interested in helping you to get started.
Every venue implements the [CODECHECK principles](/) a little differently.
The section on [implementing CODECHECK](/benefits/#implementing-codecheck) describes the dimensions along which implementations differ, and the existing [workflows](/workflows) show how other journals, conferences, and institutions have answered them.
Before you start, it helps to think about the following questions:

- _Who_ conducts the checks - reviewers, editorial staff, a dedicated reproducibility committee, or volunteer codecheckers from the community?
- _When_ in the editorial process does the check happen - before peer review, in parallel to it, or after acceptance?
- _Which_ submissions are checked - all of them, those whose authors opt in, or a selection?
- How _open_ is the check - are the certificate and the codechecker's name published, and can codecheckers and authors talk directly?
- How _important_ is the outcome - is a successful CODECHECK a requirement for publication, or an additional signal for editors and readers?

You don't need to have all the answers yet!
If you are interested in CODECHECKs at your venue, please [**get in touch with the CODECHECK team**](#as-a-curious-person-or-someone-with-a-question---get-in-touch).
We are happy to talk through these questions with you, share our experiences, and help you plan your first checks.
The [example process figure](/benefits/#figure-2-the-codecheck-example-process-implementation) on the benefits page shows one way a CODECHECK process can fit into peer review, and the [community workflow](/guide/community-workflow-overview) describes the tasks of [authors](/guide/community-workflow-author), [codecheckers](/guide/community-workflow-codechecker), and [CODECHECK editors](/guide/community-workflow-editor) in one concrete implementation.

Once your process is in place, let your authors and reviewers know about it.
For example, you can announce publicly that you conduct workflow reviews adhering to the CODECHECK principles, e.g., in a blog post or editorial, and link to the principles and your process in your submission guidelines.
For every completed check, please consider adding a <img src="/img/codeworks-badge.svg" alt="CODECHECK badge" height="16" style="margin-top: -4px;" /> badge to the publication to highlight the fact that a CODECHECK was conducted; the badge should link directly to the CODECHECK certificate.
After your first CODECHECK, we would be happy to list your journal or conference on our [partners page](/partners).

The badge graphic, the CODECHECK logo, and all documentation on this website are available under open licenses, see [this README](https://github.com/codecheckers/website/blob/master/README.md).

## As a steward or service provider

You are a data steward, a research software steward, or any other non-research staff that helps researchers to create more FAIR and reproducible research contributions?
_Thank you for your service!_
We have several organisations (see [this page with institutional CODECHECK workflows](/institutions/)) that have implemented CODECHECK workflows as a service offering for their researchers and would be happy to share their experiences with you, and learn how we can help to get you started, or how we can help you to improve your existing code checking workflows.
Once your service is running, each check is registered with the [institutional CODECHECK issue template](https://github.com/codecheckers/register/issues/new?template=new-institutional-codecheck.md).

## As a developer or science communicator

CODECHECK is a community effort, and your help is welcome across all tasks that the team faces.
If you want to write code to assist codecheckers to conduct more effective reviews or to streamline the CODECHECK review processes, or if you want to help presenting and sharing CODECHECK's vision and educate others on code executability checks - then _please get in touch with the [CODECHECK team](/partners/) (see contact details below)_.

## As an event organiser

You would like to (co-)organise a CODECHECK event, such as a workshop or a codechecking exercise, to bring together codecheckers, authors, and editors?
You want to introduce reproducibility checking into your community, maybe expand an existing event or series, such as a conference?
_We got you covered!_
Please check out our [event recipe](/guide/event-recipe) for a detailed guide on how to run a CODECHECK event.

## As a curious person or someone with a question - get in touch!

Contact the PIs and senior codecheckers at [team@cdchck.science](mailto:team@cdchck.science).
Personal emails for the PIs are in the page footer.

Contact us via social media:

- <https://fediscience.org/@codecheck>
- <https://www.linkedin.com/company/codecheck/>

------

## Citation and sharing

To cite CODECHECK in scientific publications, please use the following citation/reference:

> _Eglen, S., & Nüst, D. (2019). CODECHECK: An open-science initiative to facilitate the sharing of computer programs and results presented in scientific publications. Septentrio Conference Series, (1). [https://doi.org/10.7557/5.4910](https://doi.org/10.7557/5.4910)_

To get or give a quick overview of the project, feel free to use or extend the [existing slide decks](https://github.com/codecheckers/slides).
