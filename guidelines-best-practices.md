# Best practices for domain ontology development and maintenance
This section describes a set of best practices for development and maintenance of EMMO-based domain ontologies.
They have mainly been developed by MatCHMaker, building on the combined experience from several earlier projects (like MarketPlace, OntoTrans, MaterialsCommons, OpenModel, BIG-MAP, NanoMECommons) collaboration with the sister project CoBRAIN and the development of the MatCHMaker domain ontologies.
As seen from [Figure 2], the MatCHMaker ontologies not only depend on EMMO, but also on other domain ontologies over which they have no control.
This has introduced new challenges on dependency management that have been addressed earlier.
A new solution to dependency management has been developed by MatCHMaker and incorporated into these best practices.

To serve as an example, these best practices will guide you through the needed steps for creating and maintaining a new hypothetical domain ontology about black holes.


## Creating a GitHub repository
It is recommended to create a GitHub repository for the domain ontology under the https://github.com/emmo-repo/ GitHub organisation.
This will make the domain ontology easier for users to find and also provides additional advantages like making the ontology resolvable via pre-defined redirections from https://w3id.org/.

To create a new repository for an EMMO-based domain ontology you should start by contacting emmo@emmc.eu and ask them to create the repository.
As a minimum, you need to provide the following information:

* A short name of the new domain ontology, e.g. "blackholes"
* A title (long name) of the domain ontology, e.g. "Domain Ontology for Black Holes"
* A short description of the domain ontology
* The email address(es) and GitHub user name(s) of the main developer(s)
* The project or organisation behind the domain ontology

When creating a domain ontology on https://github.com/emmo-repo/, it is expected that you will follow these guidelines.

To ensure better community support and help with integration into the framework of EMMO-based domain ontologies, it is recommended to create a EMMC task group for the development of the domain ontology.
This require that the leader is an organisatory or individual member of EMMC.

For redirections to work, the name of all domain ontologies is prefixed with "domain-".
Hence the new repository will be domain-blackholes and the full path to this repository will be https://github.com/emmo-repo/domain-blackholes.
You will get full administrative rights for the repository.


## Repository layout
The listing below shows the recommended basic layout of a repository for an EMMO-based domain ontology:

```
domain-blackholes/
├── .github/
├── docs/
│   └── blackholes.md
├── blackholes-dependencies.ttl
├── blackholes.ttl
├── catalog-v001.xml
├── contributors.ttl
├── LICENSE
└── README.md
```

*Figure 8. Suggested basic layout of a repository for an EMMO-based domain ontology on black holes.*

Below follows a short description of each of the sub-folders or files:

* `.github/`: Optional directory for continuous testing. See Section [Continuous testing and continuous deployment (CI/CD)] for more details.
* `docs/`: Optional directory with additional documentation of the domain ontology.
* `LICENSE`: License file. Recommended license is [CC-BY-4.0].
  If you copy the [license text] literally from the EMMO repository , GitHub will be able to automatically detect the license.
* `README.md`: Markdown-formatted file describing the domain ontology.
  See README.md file in the [domain-concrete] repository for an example.
  A minimal README.md file should contain the following points:

  - A title with the name of the domain ontology.
  - A description of the domain ontology. This should include the purpose of the domain ontology, its scope and intended use case.
  - A table listing the version of all imported ontologies. There should be one row for each version of the domain ontology.
  - The license of the domain ontology.
  - Acknowledgments to funding projects.
* `blackholes-dependencies.ttl`: Turtle file defining external dependencies by importing them using `owl:imports`.
  Dependencies should be defined using owl:versionIRI.
  Figure 9 shows an example for domain-blackholes.

  ```turtle
  @prefix owl: <http://www.w3.org/2002/07/owl#> .
  @prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .

  <https://w3id.org/emmo/domain/blackholes/depencencies> rdf:type owl:Ontology ;
      owl:versionIRI <https://w3id.org/emmo/domain/blackholes/0.0.1/depencencies> ;
      owl:imports <https://w3id.org/emmo/1.0.1> .
  ```

  *Figure 9. Example of a dependency files. The only dependency in this example is https://w3id.org/emmo/1.0.1. *

  By defining the dependencies in a separate file, an automated workflow that squashes all the dependencies into a single turtle file stored on GitHub Pages is easily created.
  The redirections rules will ensure that the generated file on GitHub Pages will be resolvable via the versionIRI (https://w3id.org/emmo/domain/blackholes/0.0.1/depencencies).
  This way, all dependencies can be loaded with only a single http request.
  This solves issues with recursively importing all depending domain ontologies and EMMO modules, which firstly is very slow and secondly may fail with a "too many requests" error from GitHub.
  The latter is already a common reason for failure in the continuous testing of the domain ontologies.

  Furthermore, having all the dependencies defined in a single file, also makes simplifies the dependency management.

* `blackholes.ttl`: This is the main file defining the domain ontology. It should import the contributors file.

* `catalog-v001.xml`: Catalogue file that maps the owl:versionIRI of the domain ontology modules to their file location.
  This allows tools like [Protégé] or [EMMOntoPy] to find and load the domain ontology modules from the checked out repository on the local file system instead of loading them from the web.
  This makes opening the domain ontology much faster and more robust.
  Figure 10 shows a catalogue file for the domain-blackholes example.

  ```xml
  <?xml version="1.0" encoding="UTF-8" standalone="no"?>
  <catalog prefer="public"
           xmlns="urn:oasis:names:tc:entity:xmlns:xml:catalog">
    <group id="Folder Repository, directory=, recursive=true,
           Auto-Update=false, version=2" prefer="public" xml:base="">
      <uri name=https://w3id.org/emmo/domain/blackholes/0.0.1
           uri="./blackholes.ttl"/>
      <uri name=https://w3id.org/emmo/domain/blackholes/0.0.1/contributors
           uri="./contributors.ttl"/>
    </group>
  </catalog>

  ```

  *Figure 10. Example of a catalogue file for the domain-blackholes example.*

* `contributors.ttl`: Turtle file listing contributors that haven't already been defined in any of the dependencies.
  This file should import the generated dependency file stored on GitHub Pages using its version IRI (https://w3id.org/emmo/domain/blackholes/0.0.1/depencencies).
  This file does not specify the creators or contributors of the ontology, but it expands the pool of possible contributors or creators.
  Creators and contributors are then specified in the ontology with `dcterms:creator` and `dcterms:contributor`, respectively.

  See e.g. the `contributors.ttl` file in the in the [domain-concrete] repository for an example.


## What to put under version control
The general rule is that all source files used to develop the ontology should be under version control.
This includes documentation and figures.

Generated artefacts, like release versions or inferred ontologies should **not** be included.
GitHub Pages can be used for such files[^1].
It is recommended to create a separate branch called gh-pages for deployment to GitHub Pages (the CI/CD workflows assume this branch name).
Figure 11 shows how to set up GitHub Pages.




[^1]: Deploying to GitHub Pages using a branch, is in principle in contradiction to the statement above that generated artefacts should not be under version control. However, the CI/CD workflow described in Section 2.5.9 will clear the git history for each release.

[Figure 2]: https://github.com/emmo-repo/EMMO/wiki/images/application-oriented-ontologies.png
[CC-BY-4.0]: https://creativecommons.org/licenses/by/4.0/
[license text]: https://raw.githubusercontent.com/emmo-repo/EMMO/refs/heads/master/LICENSE
[domain-concrete]: https://github.com/emmo-repo/domain-concrete
[Continuous testing and continuous deployment (CI/CD)]: #continuous-testing-and-continuous-deployment-ci-cd
[Protégé]: https://protege.stanford.edu/
[EMMOntoPy]: https://github.com/emmo-repo/EMMOntoPy
