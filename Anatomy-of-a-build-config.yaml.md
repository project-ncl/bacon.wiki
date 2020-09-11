# !!! THIS IS A DRAFT !!!

**_Unless specified otherwise, all the keys specified in the yaml are required._**

The build-config.yaml is broken down into 2 big categories: the PNC part and the generation part. The PNC part consists of the configuration on how your builds are performed. Once the builds are done, that information is then fed into the generation part to produce maven repository, javadoc, sources, license zips.

The basic structure of a build-config.yaml looks as follows:

```yaml
# PNC part
# PNC product part
product:
  name: test-product
  abbreviation: tp
version: 1.0.0
milestone: DR1
brewTagPrefix: fb-1.0-pnc # Optional
group: Test Product 1.0-all

# PNC builds part
defaultBuildParameters: # Optional: shared between all builds
  project: test-project
  environmentId: 1
  buildScript: mvn clean deploy -DskipTests
builds:
  - name: empty
    externalScmUrl: https://github.com/michalszynkiewicz/empty.git
    scmRevision: 1.1

# Generation part
outputPrefixes:
  releaseFile: rhempty
  releaseDir: rhempty
flow:
  licensesGeneration:
    strategy: IGNORE
  repositoryGeneration:
    strategy: IGNORE
  javadocGeneration:
    strategy: IGNORE
  sourcesGeneration: # Optional
    strategy: GENERATE
```

## PNC part
### Product, version, milestone, brewTagPrefix, group
The product section describes the product that the builds belong. One example of a product is EAP.

```
product:
  name: my-beautiful-product
  abbreviation: mbp
```
The `version` specifies the product version we are building for, and the `milestone` represents the 'step' at which we are in the version. A typical milestone value is DR1, DR2, etc or ER1, ER2 etc. The combination of the version and milestone forms the full release name of the product: e.g 1.0.0.CR1.

**TODO**: talk about automatic generation of milestone versions with `--releaseStorageUrl`

The `brewTagPrefix` is an **optional** key that you can use to override the default generated brew tag prefix associated with a product version. The key is used to specify to which Brew tag all the builds should go when the milestone is closed.

Finally the `group` is the group config where all the builds defined are grouped together. It is highly recommended to make the group name unique to the version being built. For example, if the `version` is 1.0.0, then the group name is: `my-beautiful-product-1.0.0`. To make this easier, consider using [YAML variables](#usage-of-yaml-variables). The group config is automatically linked to the product version.

```yaml
...
version: 1.0.0
milestone: DR1
group: my-beautiful-product-1.0.0
...
```

### defaultBuildParameters and builds
TODO

## Generation part
### Output prefixes
TODO
### Flow
TODO

## Usage of YAML variables
TODO