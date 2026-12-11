---
layout: page
title: CODECHECK community workflow for codecheckers
---

See also the [CODECHECK community workflow overview](/guide/community-workflow-overview) and [discuss your issues](https://github.com/orgs/codecheckers/discussions).
This guide has two main parts - a _short community workflow list of steps_, and an _extended version_ which may be used as a reference.
_Are you checking a paper with CHECK-NL?_ See their [workflow for in-person events](/nl/workflow).

## Codechecker tasks - short version

Before you start, an author created a pre-producible workflow: all data and code, plus a README file detailing the content, a manifest file detailing the output [in the CODECHECK configuration file specification](https://codecheck.org.uk/spec/config/2.0/), and a license file; this is ideally bundled in a single repository or archive file and accompanied by a (pre-published) paper.
The author or editor then created a new issue in the [CODECHECK register](https://github.com/codecheckers/register/issues/) to start a new community CODECHECK.
Now it's your turn.

1. Accept codechecking invitation
1. Create a project in an online repository, either by forking existing code repository or creating new project
1. [In case you forked] Create a directory `codecheck` where your files will go
1. Create a new document to write the CODECHECK certificate and _start documenting the ongoing codecheck now with everything relevant that you do_;
   the exact form of  a codechecking procedure and form of documentation vary greatly, but there are some tools, such as [an R package including R Markdown and Quarto templates](https://github.com/codecheckers/codecheck) and [a Python project including a Jupyter Notebook template](https://github.com/codecheckers/codecheck-py) to automate some steps; you may also use the word processor templates in [.odt](/guide/templates/CODECHECK_report_template.odt) and [.docx](/guide/templates/CODECHECK_report_template.docx) formats; all of that is optional, as long as the final certificate contains the mandatory information
1. Open the manuscript and follow the instructions to reproduce the workflow
1. During the CODECHECK, contact the authors in case of problems (see the [email templates](/guide/templates/emails-to-authors)); keep in mind the general [CODECHECK principles](/project/#the-codecheck-principles), especially "the codechecker records but does not fix" – unless it is trivial change; the authors can provide updated versions of code and documentation; however, the entire procedure should not be much more time-intensive than a normal peer review of a paper and not involve more than a few code revisions; the codechecker can always stop the process after a reasonable effort and document on the issue as not successfully reproduced.
1. Summarize the process and outcomes in your certificate and upload it as PDF to your project; add edited files and intermediary as well as output files as you see fit; the certificate must at least contain the information on who checked what and how; the ambition should be to document for future self and other researchers; have a look at the available certificates.
1. Deposit the certificate on Zenodo and **[submit it for review](https://help.zenodo.org/docs/share/submit-for-review/)** to the [CODECHECK community](https://zenodo.org/communities/codecheck/) - do not publish it yourself; a CODECHECK editor reviews the record and publishes it
1. Notify the editor about the completion

------

## Codechecker tasks - extended version

### Prerequisites

The codechecker in general is not there to fix things, but to document how far they got.
The result is either is a completed CODECHECK, or a documentation why the check was found impossible to complete (see _[principle 1](/)_).
Codecheckers should give feedback to the author and definitely allow workflows to be fixed.
It is very hard to put a precise number on the amount of work you should put into a CODECHECK.
You're not expected to spend more time on a CODECHECK than you would on peer-reviewing a manuscript.
You should take advantage of the fact that you can _talk to the author_ and feel free to reach out early and often, when you think that issues can be resolved quickly.
Depending on your familiarity with the used programming language and specific tools at hand, a very rough experience value could be 30 minutes of reading documentation, downloading and installing software, and another 30 minutes to write up the CODECHECK certificate.
The time in between for running the actual workflow will vary greatly, from minutes to hours, and hopefully can be run in the background.
In case the computations run longer than your regular working day, consider asking the author to prepare a subset of the workflow.

However, a codechecker may, for example out of personal interest in the research at hand, invest additional efforts.
In any case, the overall goal is to _leave the workflow repository in the same or better condition_.

Some further tips:

- Every CODECHECK is unique, just as the associated research article. If this guide feels like it doesn't work for your case, you are likely still on the right track.
- Reach out to fellow codecheckers in the [public discussion forum](https://github.com/orgs/codecheckers/discussions) if you face any problems.
- A familiarity with `make` is helpful to provide an easy entrypoint and build up useful code snippets for your CODECHECKs, see <https://book.the-turing-way.org/reproducible-research/make> and <https://swcarpentry.github.io/make-novice/reference>

### CODECHECK steps

1. Comment on the issue in the CODECHECK register repository to notify author and editor that you are accepting, and actually starting, the CODECHECK.
   Introduce yourself to the authors by email, see the [email templates](/guide/templates/emails-to-authors#first-contact).
1. Depending on where the code and data are, create a new project or fork the author's code repository, e.g., to the codecheckers organisation on [GitHub.com](https://github.com/codecheckers/) or [GitLab.com](https://gitlab.com/cdchck); supported repositories for a citable certificate: [Zenodo](https://zenodo.org/), [ResearchEquals](https://www.researchequals.com/).
   OSF is no longer an option: it maintains the existing records, including earlier CODECHECK certificates, but no new ones can be created.
   If there is no code repository, it is strongly recommended to create a new  code repository for the source code of your check which is the basis for publishing the certificate in a repository; use the naming scheme `Lastname-YYYY` using the family name of the corresponding author.
   Please take care to follow the terms and conditions of the workspace's licenses; if the licensing is unclear or a license is missing, point it out in your feedback to the authors, but you can proceed with the check.
1. [In case your forked] Create a directory `codecheck` to not interfere with original files.
   This is the _check directory_.
   If you start a project from scratch, the _project root_ is likely to be your _check directory_.
   You can use `.codecheck` if `codecheck` exists in submission for some reason.
   _All files created by you and strictly related to the check should go into this directory._
   The exception are files that could be useful for the author and which you suggest the author may transfer into their own repository after the check (see "leave in a better condition" above).
    1. [Optional] **Start a `Makefile` or a script** to re-run the workflow based on provided documentation, i.e., recreate all files listed in the manifest by running the command `make codecheck`.
      This Makefile target or script should run the whole or most suitable subset of the workflow and create the certificate.
      This may also be realised by putting in code chunks in a computational notebook, either independent of or as the basis for the CODECHECK certificate, e.g., R Markdown, Quarto, or Jupyter.
    1. [Optional] **More contents** of the check directory.
        - Document the used computing environment, see [CODECHECK bundle guide](/guide/bundle).
        - Create a notebook as the basis for the certificate (see below), e.g. `codecheck.Rmd`.
        - Make the repository [Binder-ready](https://mybinder.readthedocs.io/); put all Binder-related files into `.binder/` directory to separate them from the author's content.
    1. **Treat the repository as the workspace of the check**, not as an active git repository for software development.
      Its purpose is to preserve the context of the check and to communicate and share it with the authors.
      The repository should reflect the _current status of the check_:
        - Commit output files, including intermediate files, generated `.tex` files, the rendered certificate (`codecheck.pdf`) and its source.
          Commit them again whenever you re-run the workflow or re-render the certificate; there is no need to commit only once.
        - A clean commit history is not a concern: commit often, with short messages, and do not squash or rewrite history.
        - Avoiding non-text (binary) files is not a concern either; PDFs, images and data files may go in as they are.
        - Changes the authors make in their own repository after you forked it are not pulled in continuously.
          Pull them in only when you re-run the respective part of the workflow that they affect, so that the repository keeps matching the state that you checked and documented.
    1. **Write the CODECHECK certificate** and save it as a PDF file named **`codecheck.pdf`** in the check directory.
      The certificate should cover at least _WHO_ (you, but maybe with support from others?) checked _WHAT_, and _HOW_.
      There are not strict requirements on the form, but you're welcome to use one of our **templates**:
        - Word processor templates in [.odt](/guide/templates/CODECHECK_report_template.odt) and [.docx](/guide/templates/CODECHECK_report_template.docx) formats,
        - [R Markdown (`.Rmd`) and Quarto (`.qmd`) templates from our R package](https://github.com/codecheckers/codecheck/blob/master/inst/extdata/templates/codecheck/) including some automation for validation and uploading, and
        - [a Python project including a Jupyter Notebook template](https://github.com/codecheckers/codecheck-py) including some automation for validation and uploading.
      Imagine the certificate as a _reminder for future you_ so you will be to re-check the workflow in two years time - what help would you need to do that?
      There is no need to document every step in detail if it is trivial to you today, but do put down the things that required you to think/tinker/research.
      This level of detail makes it likely enough that others can follow your steps, and ensures that you could provide more details if need be in the future.
      Include a _full citation of the certificate_, because your CODECHECK is a valuable contribution to science (see below for reserving the DOI).
      Take a look at the [example CODECHECKs](/guide/community-workflow-overview#examples) for existing certificates to serve as context, and at the [common pitfalls](/guide/community-workflow-author#common-pitfalls) that are worth recording in a certificate.
    1. [Optional] **Add more certificate sections** depending on interest, time, and skills:
        - Do the generated outputs match the ones in the original manuscript? Are the differences relevant or not?
        - Are there any parts of the workflow where the author could improve the code?
        - How long did it take you to conduct the CHECK, and where did you struggle?
        - Are used pieces of software and data properly CITED and publicly DEPOSITED und suitable LICENSES?
        - Are open formats (text-based etc.) used for input and output data?
        - Is the data and [software](https://content.iospress.com/articles/data-science/ds190026) FAIR?
    1. Add **mandatory codechecker-contributed information** to the **`codecheck.yml`** file, see [spec](/spec/config/latest), and validate the file with the `codecheck` R package: `codecheck::validate_codecheck_yml_rules("codecheck.yml")` reports every rule of the specification, including whether the ORCIDs and the paper's metadata match their ORCID and Crossref records
    1. [If applicable] Wait for the article DOI.
1. **Deposit the CODECHECK certificate on _Zenodo_ and submit it for review** using your own Zenodo account and following the [community curation policy](https://zenodo.org/communities/codecheck/curation-policy) (which is replicated here for convenience):
    - _Reserve a DOI_
        - Add the DOI to the `codecheck.yml` file as the `report` field, written as a resolvable URL, e.g., `report: https://doi.org/10.5281/zenodo.NNNNNNN`.
          Do not use the shorthand the register uses for repositories, such as `zenodo::NNNNNNN` - it only works in the register's own table and does not resolve anywhere else.
        - **Use the version-specific DOI, not the "concept DOI", and make sure it is the latest version**:
            - Zenodo assigns every deposit two kinds of identifier: a DOI for that exact, immutable version, and a "concept DOI" shared by all versions of the deposit that always resolves to whichever version is currently *latest* (see [Zenodo versioning](https://zenodo.org/help/versioning)). A certificate should point at a specific, unchanging record, so it must always use the version-specific DOI, never the concept DOI.
            - This matters because a concept DOI is a moving target: if you ever publish a new version of the deposit (to fix a typo, add a file, correct metadata), the concept DOI will start resolving to that new version instead, silently changing what a reader sees when they follow the certificate's report DOI - even though the certificate itself was never updated to say so.
            - The version-specific DOI does not have that problem by itself, but it can still go stale in a different way: if you later publish a *new version* of the record (under the same concept DOI), the old version-specific DOI keeps resolving to the version you originally checked, while Zenodo, the CODECHECK register, and anyone landing on the concept DOI will now show the newer version instead. The certificate's own metadata (title, description, files) then no longer matches what people encounter first, which undermines the transparency a permanent identifier is supposed to guarantee. If the underlying report record has to change after your certificate was issued, prefer performing a fresh CODECHECK check against the new version's metadata over leaving the certificate pointing at a superseded one.
            - The `codecheck` R package checks both of these automatically: `validate_codecheck_yml()` and `validate_certificate_for_rendering()` flag a concept DOI used by mistake (`is_zenodo_concept_doi()`), and separately flag a version-specific DOI that is no longer the latest version of its record (`is_zenodo_latest_version()`). The register's Zenodo curation audit (`zenodo_policy_check()`) reports the same "latest version" condition for already-published certificates.
        - Add the DOI to the `codecheck.pdf` CODECHECK certificate, which should include a full citation of itself.
    - _Files_
        - `codecheck.pdf` (mandatory)
        - Recommended: The source file of the certificate PDF, e.g., the `.Rmd` or `.docx` or `.odt` file, because it can help machine-readability and long-term accessibility
        - Optional: You can add any material to this record that you see fit, especially things such as code or data that helped you with your reproduction, i.e., the [CODECHECK bundle](/guide/bundle).
    - _Communities_: Select the [CODECHECK community on Zenodo](https://zenodo.org/communities/codecheck) for the record, either in the deposit form or by starting the upload with **New upload** on the community page.
    - _Authors_: Add all codecheckers as authors, and only them: the codechecker(s) are the sole authors of the certificate.
      Do not add the authors of the original work as authors or contributors; they get their credit through the citation of their work in the certificate and through the _Relationship_ to it (see below).
    - _Title_: `"CODECHECK Certificate YYYY-NNN"` (certificate number issued via the register ticket above, optionally you may add the submission's title).
    - _License_: Use `Creative Commons Attribution 4.0 International` if you only upload the CODECHECK certificate, otherwise use `Other (Open)` or `Other (Attribution)` and document the licensing of the different parts in an _Additional notes_ field.
    - _Description_: Copy the summary of the check here.
    - Add a _Relationship_ in metadata between the certificate and the original paper/submission.
        - Relation: `Reviews` (= the certificate reviews the article)
        - Identifier & Scheme: `the identifier` (ideally the article's DOI)
        - Resource type: `Publication` (with clarification as fitting, e.g., `Publication / Journal article`)
    - Add the certificate identifier as an _Alternative identifier_, e.g., <https://zenodo.org/records/14576035>
        - With schema URL using `http://cdchck.science/register/certs/<CERT ID>`
        - With schema Other using `cdchck.science/register/certs/<CERT ID>`
    - _Optionally_, add extra metadata as you see fit (fields such as _Version_, _Language_, _Keywords_).
        - Connect the Zenodo record to the GitHub repository with a _Relate/alternate identifier_.
        - Connect the Zenodo record to the article/preprint with a _Related/alternate identifier_.
    - _Submit for review, do not publish_: finish the deposit with **Submit for review** instead of **Publish** (see [Zenodo's guide to submitting a record for review](https://help.zenodo.org/docs/share/submit-for-review/)).
      In the dialog, confirm that the community curators may view and edit the record and that it is published as soon as they accept it, and optionally leave a message for the editor.
        - A [CODECHECK editor](/guide/community-workflow-editor), as curator of the Zenodo community, reviews the draft, may give feedback in the comments of the review request or curate the metadata directly, and eventually accepts the request, which publishes the record.
        - This way, mistakes are fixed while the record is still a draft, before its DOI is final - fixing a published record means a new version or editing metadata after the fact.
        - You can still edit the draft while it is under review; reply to the editor's comments on the review request page.
1. **If you deposit on _ResearchEquals_ instead of Zenodo**, the same curation policy applies, but **ResearchEquals modules cannot be edited after publication** - not the metadata either.
    Everything below must therefore be right _before_ you publish the module; afterwards the only remedy is publishing a new version with a new DOI.
    - _References_: add the DOI of the checked article/preprint as a **reference of the module**.
      This is the ResearchEquals counterpart of Zenodo's `Reviews` relation, and it is the field most easily forgotten, because unlike on Zenodo it **cannot be added later**.
    - _Module type_: `Reproducibility Report`.
    - _`report` in `codecheck.yml`_: the module's DOI as a resolvable URL, `https://doi.org/10.53962/...`, as for Zenodo.
    - _Authors_: only the codechecker(s), as for Zenodo; the original work is credited through the reference to it (see above).
    - _License_: `Creative Commons Attribution 4.0 International`.
    - _Title_: `"CODECHECK Certificate YYYY-NNN"`, as for Zenodo.
    - _Main file_: upload `codecheck.pdf` as the module's main file.
      If you write the module in the ResearchEquals editor instead, embed the certificate PDF in it, so that the PDF stays retrievable.
    - _Collection_: submit the module to the [CODECHECK collection](https://researchequals.com/collections/720ac28c-07a1-40c3-a098-c77443e5de96), the counterpart of the CODECHECK community on Zenodo.
      Certificates for papers of the AGILE conference additionally belong in the [Reproducible AGILE collection](https://researchequals.com/collections/aad8e6af-bd94-47f3-b215-c68d31687c74).
    - The `codecheck` R package audits published ResearchEquals certificates against these points with `check_researchequals_record()`, and the register render reports them for all entries.
1. If possible, coordinate with the original author(s) to add a [CODE WORKS badge](https://github.com/codecheckers/website/tree/master/badges) <img src="/img/codeworks-badge.svg" alt="CODECHECK badge" height="16" style="margin-top: -4px;" /> to their repository, e.g., by sending a pull request on GitHub, a merge request on GitLab, or sending them an HTML snippet for their personal website.
    The badge should link directly to the Zenodo record _via the DOI_; the [email announcing the certificate](/guide/templates/emails-to-authors#certificate-published) includes it.
    The following snippet should work in Markdown:

    ```md
    [![CODECHECK](https://codecheck.org.uk/img/codeworks-badge.svg)](https://doi.org/10.5281/zenodo.NNNNNNN)
    ```
