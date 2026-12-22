# Proof-of-Impact Badges — GenLayer Intelligent Contract (GenVM v0.4)

Contract: `contracts/proof_of_impact_badges.py` (zero-argument constructor). Docs: `docs/`. Start with `docs/RELEASE_MANIFEST.md` and `docs/DEPLOYMENT.md`.

```
pip install -r requirements.txt && pip install --pre genvm-linter
export GENVM_VERSION=v0.6.0-rc14
genvm-lint check contracts/proof_of_impact_badges.py --json
python -m pytest tests/direct -q -p no:cacheprovider                      # 384 tests
python tools/mutation_runner.py contracts/proof_of_impact_badges.py tools/mutants_poi.py
bash tools/real_engine/setup_real_engine.sh v0.6.0-rc14                   # ~0.5 GB, needs git, curl, root
source .real-engine/env.sh && python tools/real_engine/services.py up --llm
python tools/real_engine/dump_schema.py contracts/proof_of_impact_badges.py
python tools/real_engine/poi_check.py contracts/proof_of_impact_badges.py
```
Status: NOT deployed. See `docs/SECURITY_REVIEW.md` and `docs/INTELLIGENT_CONTRACT_AUDIT_REPORT.md` before relying on it.

Frontend designer: start with `docs/FRONTEND_INTEGRATION_SPEC.md` and `docs/contract_schema.json`.
