---
title: Migration Note
tags:
  - iac
  - terraform
created: 2026-09-04
updated: 2026-09-04
---

# Migration Note

Lessons learnt from consolidating multiple Terraform roots into one, without destroying live infrastructure.

**Reference migration:** PET-13686 — merged `Terraform/folder_governance` + `Terraform/folder_lending` into a single `Terraform/folders_gcp` root. 18 live GCP resources moved. Zero destroys.

---

## 1. First decide: same state, or different state?

This is the single most important question. It decides which tool you use.

| Situation | Tool | Why |
|---|---|---|
| Renaming/restructuring **inside one state file** | `moved` blocks in code | Terraform resolves it automatically at plan time |
| Moving between **different state files / backends** | `terraform state mv` CLI | `moved` blocks cannot see across state files |

> **Gotcha that cost time:** `moved { from = ... to = ... }` only works within the same state. If the old code and new code use different backend keys, `moved` blocks will silently do nothing and Terraform will plan a **destroy + create**.

Rule of thumb:
- Different `backend` key → CLI state migration.
- Same `backend` key, just reshuffling module names → `moved` blocks.

We ended up using **both**, in that order: CLI to move across backends, then `moved` blocks later when refactoring the module layout inside the new root.

---

## 2. The safe order of operations

Never delete old code first. Terraform reads "resource in state, not in code" as *destroy*.

```
1. Build the new root (code only, do not apply)
2. Back up every state file involved
3. Rehearse the migration on LOCAL COPIES
4. Plan against the rehearsed state — expect 0 create / 0 destroy
5. Push migrated state to the new backend
6. Apply the new root, confirm clean
7. Remove the moved resources from the OLD state
8. Only now delete the old code and old pipelines
9. Final plan on both sides
```

Steps 3–4 are the whole point. They prove the migration is safe before anything remote is touched.

---

## 3. Generic commands

### Back up first (always)

```bash
mkdir -p .terraform-migration/run
terraform -chdir=<OLD_ROOT> state pull > .terraform-migration/run/old.tfstate
terraform -chdir=<NEW_ROOT> state pull > .terraform-migration/run/new.tfstate
cp .terraform-migration/run/old.tfstate .terraform-migration/run/old.tfstate.bak
```

### Rehearse locally (does not touch remote)

```bash
terraform state mv \
  -state=.terraform-migration/run/old.tfstate \
  -state-out=.terraform-migration/run/new.tfstate \
  'module.old_name.resource_type.name[0]' \
  'module.new_name.resource_type.name[0]'
```

Repeat per resource address. Get the list with:

```bash
terraform -chdir=<OLD_ROOT> state list
```

### Verify the rehearsal

```bash
# Target should now hold the resources
terraform state list -state=.terraform-migration/run/new.tfstate

# Source should have only data sources left
terraform state list -state=.terraform-migration/run/old.tfstate | grep -v '^data\.'
```

Data sources do **not** need migrating — they refresh automatically.

### Plan against the rehearsed state

```bash
cd <NEW_ROOT>
mv backend.tf backend.tf.disabled          # required, see gotcha below

TF_DATA_DIR=/tmp/tfplan terraform init -input=false
TF_DATA_DIR=/tmp/tfplan terraform plan \
  -refresh=false \
  -state=../.terraform-migration/run/new.tfstate \
  -no-color

mv backend.tf.disabled backend.tf          # always restore
```

**Success looks like:** `Plan: 0 to add, 0 to change, 0 to destroy.`
Anything else means stop and fix the code first.

### Commit the migration (remote writes start here)

```bash
terraform -chdir=<NEW_ROOT> state push .terraform-migration/run/new.tfstate
```

### Strip the old state (after new root is verified)

```bash
terraform -chdir=<OLD_ROOT> state rm \
  -backup=/abs/path/to/backup.tfstate \
  'module.old_name.resource_type.name[0]' \
  'module.old_name.other_resource.name'
```

`state rm` removes **Terraform ownership only**. It does not touch the real cloud resource.

### Same-state refactor (later, easier case)

```hcl
moved {
  from = module.old_module_name.google_folder.folder[0]
  to   = module.new_module["key"].google_folder.folder[0]
}
```

Plan shows `has moved to` lines and `0 to add, 0 to change, 0 to destroy`. Keep the `moved` blocks until the pipeline has actually applied them, then they can be deleted.

---

## 4. Wrap it in a guarded script

Doing 18 `state mv` commands by hand is error-prone. Pattern that worked well:

- Default mode = **dry-run**, no remote writes
- `--apply` flag required for any `state push`
- Confirmation prompt before **each** remote mutation
- Timestamped run directory for backups
- Assertion that no managed resources remain in the source afterwards

```bash
confirm() {
  read -r -p "$1 [y/N] " reply
  [[ "$reply" =~ ^[Yy]$ ]]
}

confirm "Push migrated state to new backend?" || exit 1
terraform -chdir="$NEW_ROOT" state push "$RUN_DIR/target.tfstate"
```

Being able to answer "no" mid-run and stop safely is genuinely useful — we did exactly that to verify the new state before touching the old ones.

---

## 5. Gotchas worth remembering

**`-state` flag is ignored when a backend block is active**
Terraform errors with *"Backend initialization required"*. Temporarily move `backend.tf` aside, and always restore it (use a `trap` in scripts).

**Provider version drift breaks old roots mid-migration**
Old roots using `version = ">=4"` floated up to AzureRM v5, where `graceful_shutdown` was removed — plans failed before showing any resources. Pin explicitly:

```hcl
azurerm = {
  source  = "hashicorp/azurerm"
  version = ">= 4.0.0, < 5.0.0"
}
```

**Lock file fights the new constraint**
After pinning you may get *"locked provider ... does not match configured version constraint"*. Fix:

```bash
terraform init -upgrade -reconfigure
```

**Harmless provider normalisation shows as a change**
We saw `+ deletion_policy = "DELETE"` added in-place on an existing folder. That is the provider recording a newer default attribute, not a real change. Safe. Just confirm it is not a replace (`-/+`).

**`map(any)` requires every element to have the same shape**
Passing a map where some entries have extra keys fails with *"all map elements must have the same type"*. Use `type = any` for heterogeneous config maps.

**Self-reference cycle**
You cannot reference a module's own output inside the local that feeds it:

```hcl
# BREAKS — cycle
locals {
  folders = {
    child = { parent = module.folders["parent"].id }
  }
}
module "folders" { for_each = local.folders }
```

Use explicit IDs, or split into ordered levels.

**Terraform cannot build arbitrary-depth trees from a flat map**
A single `for_each` can't create parent-then-child dynamically, because child parents aren't known until parents apply. Options:
- explicit `parent = "folders/<id>"` per entry (simplest, we chose this)
- separate module calls per depth level (`level_0`, `level_1`, ...)

**Directory rename ≠ state move**
Renaming `Terraform/folders` → `Terraform/folders_gcp` needed no state work at all, because the backend `key` was unchanged. Only local `.terraform/` re-init and pipeline path updates were required.

**Locally-injected pipeline variables break `validate`**
If CI injects provider credentials, local validate fails with *"Reference to undeclared input variable"*. Temporarily copy the shared vars file in, then delete it:

```bash
cp ../shared/shared_vars/shared.var.providers.variables.auto.tf ./_tmp_vars.tf
terraform validate
rm -f ./_tmp_vars.tf
```

---

## 6. Verification checklist

Before calling a migration done:

- [ ] New root: `terraform plan` → `No changes. Your infrastructure matches the configuration.`
- [ ] New state holds the expected resource count
- [ ] Old state has **zero** managed resources (data sources are fine)
- [ ] Real resource IDs unchanged — compare before/after (e.g. folder IDs identical)
- [ ] Old pipelines removed so nobody can re-apply the retired root
- [ ] Backups retained until the change is signed off

**Critical window:** between pushing the new state and stripping the old state, *both* states track the same resources. Applying the old root during that window would be destructive. Communicate this, and keep the window short.

---

## 7. Reusable summary

```
Same state?        → moved blocks
Different state?   → state pull → state mv (local copies) → plan → state push → state rm

Always:  back up → rehearse → plan → apply → clean up old → delete old code last
Never:   delete old code before state has moved
```
