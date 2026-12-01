# Fixture project for `make lint-trust` — a compile WARNING and no lint defect.
#
# Uses the real shared Makefile so the self-check exercises the actual lint
# target rather than a copy of it.

PROJECT_SYSTEM := mcf-lint-warns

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
