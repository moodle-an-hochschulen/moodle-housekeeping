moodle-housekeeping
===================

This repository holds the housekeeping configuration for the Moodle plugin repositories of the GitHub organization [moodle-an-hochschulen](https://github.com/moodle-an-hochschulen).

It describes how a plugin repository of this organization should look like: its GitHub settings as well as the content which every plugin repository has in common. The repositories are compared against this configuration regularly and deviations are reported.


Files
-----

| File | Purpose |
|---|---|
| `housekeeping.yml` | The target state of the plugin repositories: repository settings, topics, GitHub Actions settings, security settings, rulesets for branches and tags, access, webhooks, issue labels and content rules. |
| `templates/README.md` | The template which the README.md of every plugin follows. |
| `templates/UPGRADE.md` | The template which the UPGRADE.md of every plugin follows. |
| `templates/SECURITY.md` | The template which the SECURITY.md of every plugin follows. |
| `templates/CHANGES.md` | The template which the CHANGES.md of every plugin follows. |


How it is used
--------------

The checks themselves do not live in this repository. They are provided as reusable workflows in [moodle-an-hochschulen/moodle-workflows](https://github.com/moodle-an-hochschulen/moodle-workflows) and read their rules from this repository:

* Every plugin repository checks its own content by calling the moodle-housekeeper workflow. A repository is under housekeeping as soon as it contains the file `.github/workflows/moodle-housekeeper.yml`.
* The content is checked on the default branch and on the release branches of a repository. Which release branches these are is not defined here, but for all organizations in moodle-an-hochschulen/moodle-workflows.
* The settings of the public repositories are checked centrally from this repository by the moodle-janitor workflow. This central check also covers every public repository which carries the topic `moodle-plugin` but does not contain the workflow file yet, and reports the missing file.


Rules for the configuration
---------------------------

* The configuration only distinguishes between public and private repositories.
* It does not contain exceptions for single repositories.
* It does not contain names of private repositories, as this repository is public.


Other organizations
-------------------

Other organizations can use the same workflows with their own moodle-housekeeping repository. Such a repository is self-contained, it does not inherit anything from this one. A change which should apply to several organizations has to be made in each of their repositories.
