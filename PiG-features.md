# Introduction

TODO

# build-config format

TODO

# Portability of build-config.yaml between different PNC environments
To be able to re-use the same build-config.yaml between different PNC environments:
- Use 'systemimageid' instead of 'environmentId' to specify your build environment. The systemimageid of the environment will be the same across different PNC environments, however the ids will be different.