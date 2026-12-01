# Fixture project for `make test-trust` — a suite that does not COMPILE (bd-829).
#
# The test file uses a symbol its package does not export, so ASDF signals a READ
# error, SBCL aborts, and test-verdict.sh never runs: the captured log ends in a
# backtrace and holds NO verdict line.  Before bd-829 was fixed, that run left
# `make test` exiting 0 and wrote a GREEN gate receipt — the next identical run
# answered "cached … PASS" for a build that compiled nothing.
#
# The backtrace echoes the `--eval` source SBCL was given, which is how the
# marker string of the no-test-system guard used to end up in this log and why
# the recipe took its "nothing was judged, exit 0" branch.  The guard now
# assembles that marker at run time, so `test: NO TEST SYSTEM` appears NOWHERE
# here; test-trust.sh asserts that, and asserts this fixture goes red.

PROJECT_SYSTEM := mcf-verdict-broken-build

# This fixture's definition is <name>.asd.txt, NOT <name>.asd: a *.asd file under
# .cl-make is picked up by quicklisp's recursive local-projects scan once per
# checkout (see LOAD_ASD_EXTRA in cl-project.mk for the measurement), and one
# fixture system name then resolves to whichever checkout has the shortest path.
# cl-project.mk loads the definition explicitly, so the real targets run here
# exactly as they run in a project.

# ASDF_SOURCE_REGISTRY stays yes so every target here uses SBCL_RUN, exactly as the
# real projects' targets do.
ASDF_SOURCE_REGISTRY := yes

include ../../cl-project.mk
