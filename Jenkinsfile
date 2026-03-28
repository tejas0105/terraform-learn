#!/bin/bash
set -euo pipefail

echo "====================================================="
echo "Terraform Job"
echo "  Action    : ${TF_ACTION}"
echo "  Environment: ${TF_ENV}"
echo "  Workspace  : ${TF_WORKSPACE}"
echo "====================================================="

# --- Optional: set working directory per env ---
TF_DIR="./environments/${TF_ENV}"

cd "${TF_DIR}"

# -----------------------------------------------
# INIT
# -----------------------------------------------
echo "[INIT] Running terraform init..."

INIT_ARGS=""
if [ -n "${TF_BACKEND_CONFIG:-}" ]; then
  INIT_ARGS="-backend-config=${TF_BACKEND_CONFIG}"
fi

terraform init -input=false -reconfigure ${INIT_ARGS}

# -----------------------------------------------
# WORKSPACE
# -----------------------------------------------
echo "[WORKSPACE] Selecting workspace: ${TF_WORKSPACE}"

terraform workspace select "${TF_WORKSPACE}" || \
  terraform workspace new "${TF_WORKSPACE}"

# -----------------------------------------------
# PLAN
# -----------------------------------------------
echo "[PLAN] Running terraform plan..."

PLAN_ARGS="-out=tfplan -input=false"
if [ -n "${TF_VAR_FILE:-}" ]; then
  PLAN_ARGS="${PLAN_ARGS} -var-file=${TF_VAR_FILE}"
fi

if [ "${TF_ACTION}" = "destroy" ]; then
  PLAN_ARGS="${PLAN_ARGS} -destroy"
fi

terraform plan ${PLAN_ARGS}

# -----------------------------------------------
# APPLY / DESTROY (conditional)
# -----------------------------------------------
if [ "${TF_ACTION}" = "apply" ] || [ "${TF_ACTION}" = "destroy" ]; then
  echo "[APPLY] Running terraform apply..."

  APPLY_ARGS="tfplan"
  if [ "${AUTO_APPROVE}" = "true" ]; then
    APPLY_ARGS="-auto-approve ${APPLY_ARGS}"
  fi

  terraform apply ${APPLY_ARGS}
else
  echo "[SKIP] TF_ACTION=${TF_ACTION} — skipping apply."
fi

echo "[DONE] Terraform job complete."