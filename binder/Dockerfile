# What Binder builds for this practical.
#
# Same approach as the official CoLoMoTo Binder: pin a dated CoLoMoTo image
# instead of letting conda resolve the environment at build time. The image is
# already built, so Binder pulls it instead of solving 311 packages, and the
# versions cannot drift from one launch to the next.
#
# 2025-03-01 is the image verified to work with this notebook. Do not move to a
# newer image without running the notebook end to end first. What matters is
# Java: when GINsim is driven from Python through py4j on Java 17 or later, the
# bioLQM tools cannot be read and biolqm.fixpoints disappears, and the latest
# GINsim build needs Java 25. The 2025-03-01 image uses Java 11.
#
# Note: because this binder/ directory exists, repo2docker ignores the
# environment.yml at the root of the repository. That file stays for people
# installing locally with conda.

FROM colomoto/colomoto-docker:2025-03-01

USER root
COPY . /notebook/
RUN chown -R user:user /notebook
USER user
