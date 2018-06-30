This is just a first quick shot to document the changes needed to translate an (old) SONATA SDK service project into a new 5GTANGO SDK project.

## Project manifest (`project.yml`)

### Project files

Old SONATA project.yml files are missing a `files` section which contains a list of files which are involved in the project, e.g., the descriptors. So you have to add something like this:

```yaml
files:
 - path: sources/nsd/tango-tng-vrouter.yml
   tags:
   - eu.5gtango
   type: application/vnd.5gtango.nsd
 - path: sources/vnf/vrouter/vrouter-vnfd.yml
   tags:
   - eu.5gtango
   type: application/vnd.5gtango.vnfd
```

to the old project.yml. Which will finally look like:

```yaml
descriptor_extension: yml
files:
- path: sources/nsd/tango-tng-vrouter.yml
  tags:
  - eu.5gtango
  type: application/vnd.5gtango.nsd
- path: sources/vnf/vrouter/vrouter-vnfd.yml
  tags:
  - eu.5gtango
  type: application/vnd.5gtango.vnfd
package:
  description: Project for the development of vrouter + fsm service
  maintainer: Miguel Mesquita, Alticelabs
  name: tango-vrouter-fsm
  vendor: eu.sonata-nfv
  version: '0.1'
version: '0.5'
```

### Version number

The version number of the `project.yml` must be (at least) 0.5. Older versions are no longer supported and will lead to an error message. So make sure to also update the version number to 0.5. This only refers to the `project.yml` version number at the bottom, not version number of the `package` block (0.1 in the example above).


### Folder structure 

In old SONATA projects, there had to be a specific folder structure and all artifacts had to be at specific folders. In new 5GTANGO projects, there is no mandatory folder structure and files can be located anywhere, but they have to be listed in the `files` section of the `project.yml`.

## Descriptor Files

The old SONATA descriptors (NSDs and VNFDs) contained `descriptor_version` fields. Those need to be replaces by a new `descriptor_schema` field pointing to the schema file that defines the structure of the given descriptor.

Remove:
```yaml
descriptor_version: "1.0"
```

Insert:
```yaml

# NSDs
descriptor_schema: "https://raw.githubusercontent.com/sonata-nfv/tng-schema/master/service-descriptor/nsd-schema.yml"

# VNFDs
descriptor_schema: "https://raw.githubusercontent.com/sonata-nfv/tng-schema/master/function-descriptor/vnfd-schema.yml"
```

## Automation

We (Stefan/Manuel from UPB) are planning to have an automated translation feature as part of the `tng-sdk-project` tool. We will work on this in the next weeks. See: https://github.com/sonata-nfv/tng-sdk-project/issues/24
