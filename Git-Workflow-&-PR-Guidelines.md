## 1. Branch Naming Convention
**Pattern:** `type/scope/short-description`
| Types | Description|
|----------|----------|
| feature   |  New features  |
| fix  | Bug fixes   |
| refactor  | Code improvements   |
| docs  | Documentation updates   |
| test  | Improving automated >   |

| Scopes | Description|
|----------|----------|
| auth   |  Authentication  |
| user  | User management  |
| coach  | Coach features  |
| gamification  | XP, achievements, levels|
| workout  | Workout programs & tracking   |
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

Use lowercase and kebab-case

Keep descriptions short (3-5 words)

One issue → one branch