## 1. Branch Naming Convention
**Pattern:** `type/scope/short-description`
| Types | Description|
|----------|----------|
| feature   |  New features  |
| fix  | Bug fixes   |
| refactor  | Code improvements   |
| docs  | Documentation updates   |
| test  | Improving automated test|

| Scopes | Description|
|----------|----------|
| auth   |  Authentication  |
| user  | User management  |
| coach  | Coach features  |
| gamification  | XP, levels|
| workout  | Workout programs & tracking |
| ui  | User interface  |
| api  | API endpoints|
| db  | Database models & migrations|

**Examples:**

`feat/auth/google-oauth`

`fix/user/role-selection`

`refactor/coach/members`

`docs/api/endpoints`

`test/workout/tracking`

**Rules:**

* Use lowercase and kebab-case

* Keep descriptions short (3-5 words)

* One issue → one branch

## 2. Commit Messages

**Format:** `type(scope): short description`

**Examples:**
`feat(auth): add Google OAuth integration`

`fix(user): validate role selection`

`refactor(coach): simplify member assignment`

`docs(api): add authentication endpoints`

`test(workout): add tracking tests`

**Guidelines:**

* Keep summary under 72 characters

* Use present tense ("add" not "added")

## 3. Pull Request Template

**Template:** `.github/PULL_REQUEST_TEMPLATE.md:`

    ## Description
    Briefly describe what this PR does

    ## Type
    - [ ] feat
    - [ ] fix
    - [ ] refactor
    - [ ] docs
    - [ ] test

    ## Testing
    - [ ] Tests added
    - [ ] Manual testing performed

    ## Screenshots
    <!-- Add if UI changes -->

    ## Checklist
    - [ ] Code follows guidelines
    - [ ] Tests passing
    - [ ] Documentation updated