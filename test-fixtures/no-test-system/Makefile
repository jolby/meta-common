# Fixture project for `make test-trust` — a repo with NO test system (bd-wf7).
#
# PROJECT_SYSTEM is a plain library and there is no "<system>/tests": the
# inherited `test` target used to force-load that system, die with
# SYSTEM-NOT-FOUND, and report VERDICT: FAIL without running a single assertion.
#
# test-trust.sh asserts that `make test` now exits 0, says NO TEST SYSTEM, points
# at TEST_ALTERNATIVE and leaves no VERDICT line — and that a repo WITH a suite
# (verdict-pass, case 1) is unaffected.
#
# Uses the real shared Makefile so the self-check exercises the actual test
# target rather than a copy of it.

PROJECT_SYSTEM := mcf-no-test-system

# This fixture's definition is <name>.asd.txt, NOT <name>.asd: a *.asd file under
# .cl-make is picked up by quicklisp's recursive local-projects scan once per
# checkout (see LOAD_ASD_EXTRA in cl-project.mk for the measurement), and one
# fixture system name then resolves to whichever checkout has the shortest path.
# cl-project.mk loads the definition explicitly, so the real targets run here
# exactly as they run in a project.

# ASDF_SOURCE_REGISTRY stays yes so every target here uses SBCL_RUN, exactly as the
# real projects' targets do.
ASDF_SOURCE_REGISTRY := yes

# The suite this fixture's project actually runs lives in a target of its own,
# which is the shape flutter-groveller has (its gate is `make codegen-test`).
TEST_ALTERNATIVE := codegen-test

include ../../cl-project.mk
