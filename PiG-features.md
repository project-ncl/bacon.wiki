# Introduction

TODO

# build-config format

## Use a specific brew tag suffix
This is done by specifying in your `build-config.yaml`:
```yaml
...
version: 1.0.0
group: test boo
brewTagSuffix: fb-1.0-pnc
builds:
  - ...
```

if the brewTagSuffix is null, the product version is not updated with
the brew tag suffix. Note that the product version has a brew tag suffix
generated automatically by default. This provides a way to override that
value.

# Portability of build-config.yaml between different PNC environments
To be able to re-use the same build-config.yaml between different PNC environments:
- Use 'systemimageid' instead of 'environmentId' to specify your build environment. The systemimageid of the environment will be the same across different PNC environments, however the ids will be different.