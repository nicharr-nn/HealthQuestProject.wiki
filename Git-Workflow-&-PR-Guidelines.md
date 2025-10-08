## 1. Branch Naming Convention
**Pattern:** `type/scope/short-description`
| Types | Description|
|----------|----------|
| feature   |  New features  |
| fix  | Bug fixes   |
| refactor  | Code improvements   |
| docs  | Documentation updates   |
| test  | Improve automated test|
| merge  | Merge code from other brunch|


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

`feature/auth/google-oauth`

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


`feature(auth): add Google OAuth integration`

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

    ## Type of Change
    - [ ] feat (new functionality)
    - [ ] fix (non-breaking change that fixes an issue)
    - [ ] refactor (code restructuring without changing functionality)
    - [ ] docs (updates to documentation or comments)
    - [ ] test (adding or updating tests)
    - [ ] style (code style improvements, formatting)
    - [ ] chore (build process, dependency updates)

    ## Testing Checklist
    Briefly describe what we need to check from your code

    ## Technical Checklist
    - [ ] Code follows project style guidelines
    - [ ] No console errors in browser developer tools
    - [ ] API endpoints return expected status codes
    - [ ] Database migrations (if any) work correctly
    - [ ] No security vulnerabilities introduced
    - [ ] Error handling implemented where needed

    ## Database Changes
    - [ ] No changes to database schema
    - [ ] New migrations added
    - [ ] Existing migrations modified
    - [ ] Data migrations needed