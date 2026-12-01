# Fixture project for `make load-trust` — see the .asd.txt and load-trust.sh.
#
# Uses the real shared Makefile so the self-check exercises the actual load
# targets (and their one verdict), not a copy of it.

PROJECT_SYSTEM := mcf-load-tolerated-warning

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

# The compile WARNING (a duplicate definition) sets COMPILE-FILE's failure-p, so
# ASDF aborts the load unless the project says the warning is tolerable. This is
# the documented escape hatch, and the load verdict must honour it: the point of
# the fixture is that a project which says "this warning is fine" gets a GREEN
# load instead of the old predicate's re-fail on "caught WARNING".
LOAD_FORCE_EXTRA := --eval '(setf asdf:*compile-file-failure-behaviour* :warn)'
