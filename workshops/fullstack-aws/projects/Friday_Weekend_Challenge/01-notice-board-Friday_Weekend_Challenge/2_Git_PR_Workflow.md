Git and PR Workflow
===================

Goal
----

Define a clean team workflow for forks, collaboration, commits, and pull requests.

Team Setup
----------

1. Group composition

    Example group: Member1, Member2, Member3, Member4, Member5.

2. Fork ownership

    - Member1 forks the repository from:
      - <https://github.com/rohity294/chandan-workshops>
    - Member1 adds Member2, Member3, and Member4 as collaborators on the fork.

3. Collaboration access

    - Invited members accept collaborator access.
    - All contributors work in the same fork.

Working Process
---------------

1. Clone the fork locally.

2. Create one shared submission folder:

    `workshops/fullstack-aws/projects/StudentSubmissions/Group1_Member1_Member2_Member3_Member4/`

3. Keep all team deliverables inside that folder.

Recommended folder layout
-------------------------

```text
frontend/
backend/
ReadMe.md
Architecture.md
postmanscript/
```

Git Flow
--------

1. Each member works on assigned features.
2. Commit changes with meaningful messages.
3. Push changes to the fork repository.
4. Open pull requests from fork to upstream repository.
5. Assign teammates as reviewers and complete PR review before merge.

Example commands:

```bash
git add .
git commit -m "Add feature: notice create endpoint"
git push origin main
```

Reference Structure
-------------------

```text
workshops/
└── fullstack-aws/
    └── projects/
        └── StudentSubmissions/
            ├── Group1_Member1_Member2_Member3_Member4/
            │   ├── backend/
            │   ├── frontend/
            │   ├── postmanscript/
            │   ├── Architecture.md
            │   └── ReadMe.md
            ├── Group2_Member1_Member2_Member3_Member4/
            │   ├── backend/
            │   ├── frontend/
            │   ├── postmanscript/
            │   ├── Architecture.md
            │   └── ReadMe.md
            ├── Group3_Member1_Member2_Member3_Member4/
            │   ├── backend/
            │   ├── frontend/
            │   ├── postmanscript/
            │   ├── Architecture.md
            │   └── ReadMe.md
            └── Group4_Member1_Member2_Member3_Member4/
                ├── backend/
                ├── frontend/
                ├── postmanscript/
                ├── Architecture.md
                └── ReadMe.md
```
