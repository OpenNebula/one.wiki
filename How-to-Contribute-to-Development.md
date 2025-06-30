<a name="top"></a>
* [How Can I Contribute Bug and Feature Patches?](#FeaturePatches)
* [How Can I Contribute New Functional Components?](#Components)
* [What Are Our Design Principles?](#Design)
* [Important Notice about Licensing](#Legal)
* [Code formatting](#Formatting)

<a name="FeaturePatches"></a>
### How Can I Contribute Bug and Feature Patches?
You can use the [GitHub Pull Request model](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests) to submit a [bug patch or feature patch](https://github.com/OpenNebula/one/wiki/How-to-Report-Bugs-and-Make-Feature-Requests#ReportBug).

* Fork it
* Create a branch (`git checkout -b my_markup`)
* Commit your changes (`git commit -asm “My changes”`)
* Push to the branch (`git push origin my_markup`)
* Create a Pull Request to this repository from your new branch

It is understood that your patch addresses an [open issue in GitHub](https://github.com/OpenNebula/one/pulls). Update the issue with a full description of what you have done, describe your tests, and include a link to the Pull Request. When your patch is reviewed, it may be accepted “as-is” or you may be asked to make changes. Code commits (after review) will be implemented as named commits.

[Top](#top)

<a name="Components"></a>
### How Can I Contribute New Functional Components?
Before entering a new issue following the [Feature Request](https://github.com/OpenNebula/one/wiki/How-to-Report-Bugs-and-Make-Feature-Requests#FeatureRequest) process, first check if there is already an open issue addressing a similar feature. Describe your work plan and the resources you are planning to allocate in the issue. Then you should bring it up for discussion on the [Community Forum](https://forum.opennebula.io/). Other developers may have suggestions, and this ensures that the new feature is aligned with the roadmap and other features being developed. It is important to be sure that you’re not doing redundant work.

New features can be:

* Enhancements in the OpenNebula core distribution. These should be contributed by following the process to contribute feature patches.
* New interfaces and drivers that extend platform support. New tools, interfaces and drivers that broaden the platform technologies and services with which OpenNebula can interface are published on the [Add-ons catalog](./Add_ons-Catalog). These may be incorporated into the main OpenNebula distribution after an incubation process. Visit our [Add-on section](./How-to-participate-in-Add_on-Development) for more information about how to contribute new Add-ons or contribute to an existing Add-on

[Top](#top)

<a name="Design"></a>
### What Are Our Design Principles?
The OpenNebula technology is the result of many years of research and development in efficient and scalable management of virtual machines on large-scale distributed infrastructures. OpenNebula was designed to address the requirements of business use cases from leading companies and across multiple industries, such as Hosting, Telecom, eGovernment, Utility Computing… The main principles of OpenNebula’s design are:

* **Openness** of the architecture, interfaces, and code
* **Flexibility** to fit into any data center
* **Interoperability** and portability to prevent vendor lock-in
* **Stability** for use in production enterprise-class environments
* **Scalability** for large scale infrastructures
* **SysAdmin-focus** with complete control over the cloud
* **Simplicity**, easy to deploy, operate and use
* **Lightness** for high efficiency

[Top](#top)

<a name="Legal"></a>
### Important Notice about Licensing
OpenNebula is an **open source** product, distributed and licensed under the terms of the [Apache License version 2.0](http://www.apache.org/licenses/LICENSE-2.0). For that reason, you need to [sign your work](https://github.com/OpenNebula/one/wiki/Sign-your-Work) before you can contribute it to OpenNebula.

**Pull Requests with commits that are not properly signed by the author won't be accepted**

[Top](#top)

<a name="Formatting"></a>
### Code formatting

In order to homogeneize style and make it easier for everyone to understand each other's code, OpenNebula defines some code formatting directives which are checked and enforced with every PR. It is recommended that you configure your editor with a linter loading the [rule file](https://github.com/OpenNebula/one/tree/master/share/linters) for the corresponding programming language, if there's one present.

[Top](#top)