# Pega Build Launcher Prompt

Use the Pega authoring tools to find the application and list the applications available , let the user to select the application , Wait for the answer before proceeding.



if nothing is entered for Application Name do not continue. exit from this prompt.

## Application context setup

1. Use the Pega authoring tools to find the application matching the name the user provided. Confirm its version, label, organization, application/data classes, case types, and available branches from Pega; do not infer these values from existing local files.
2. If the application name matches more than one application or access group, show the matches and ask the user which one to use.
3. Create or replace `AppContext.md` in this folder with the verified context for the selected application. **Do not ask for confirmation to create, replace, or delete the existing `AppContext.md`.** Preserve only information verified for the selected application; do not carry over another application's context.
4. Save `AppContext.md` 
   
   

# 

### Branching Options Logic

Ask the user to select one of the following branching options:

1. **Auto-derive a new branch name**

2. **Select an existing branch**

3. **Enter a new branch name**

Execute the following logic based on the user's selection:

**Option 1 — Auto-derive**

* Update the `Branch Context` section in `AppContext.md` to set `Branching: auto-derived`.

* The actual branch name will be derived automatically during execution, based on the rule type, user-provided values, and relevant build context.

**Option 2 — Select an existing branch**

* Read `AppContext.md` and retrieve the available branch names listed in its `Branches` section.

* Present the available branches to the user and ask them to select one.

* Once the user selects a branch, update the `Branch Context` section in `AppContext.md` to set `Branching: [SELECTED_BRANCH_NAME]`, replacing the placeholder with the exact selected branch name.

* set `Active branch preference: [SELECTED_BRANCH_NAME]`

* Do not proceed until the user has selected a valid branch.

**Option 3 — Enter a new branch name**

* Ask the user to provide a new branch name.

* Use the exact branch name provided by the user.

* Update the `Branch Context` section in `AppContext.md` to set `Branching: [NEW_BRANCH_NAME]`, replacing the placeholder with the exact user-provided branch name.

* set `Active branch preference: [SELECTED_BRANCH_NAME]`

### General Rules

* Preserve all unrelated content in `AppContext.md` when updating the `Branch Context` section.

* Ensure the `Branch Context` section reflects the user's latest selection.

* Do not reuse a previously stored branching preference unless the user selects Option 2 and explicitly chooses that branch.

* Do not create or switch branches as part of this configuration step. Only update `AppContext.md`; execute the selected branching strategy during the subsequent build process.

* Confirm the selected branching option and the updated `Branch Context` value before proceeding.
