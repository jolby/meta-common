# Fixture project for `make test-trust` — a genuinely green suite.
#
# Uses the real shared Makefile so the self-check exercises the actual test
# target, not a copy of it.

PROJECT_SYSTEM := mcf-verdict-pass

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

# bd-8dn: two fixture-local digest inputs, so `make test-receipts` proves the
# SELECTOR STAMPING mechanism where it is implemented.  LITERAL exercises
# GATE_STAMPS_<gate> (a literal name=value, the hook a project uses for
# something like "which flutter version does this gate measure"); FROM_ENV
# exercises --stamp-env (a value read out of the environment, which is how PKG,
# REPORT and EVAL are keyed).
#
# They are DELIBERATELY different variables: on one variable a broken --stamp
# would be masked by a working --stamp-env and the checks would prove neither.
# Both come AFTER the include, because cl-project.mk sets GATE_STAMP_ENVS with
# ?= -- appending before it would define the variable early and silently drop
# the PKG/REPORT/EVAL stamps the rest of test-receipts.sh relies on.
GATE_STAMPS_test += literal=$(LITERAL)
GATE_STAMP_ENVS += FROM_ENV
export FROM_ENV
