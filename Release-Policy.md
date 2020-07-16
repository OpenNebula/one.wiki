## Release Cycle Policy
16 July 2020

The OpenNebula project publishes this Release Cycle Policy in an effort to provide as much transparency as possible, but please be aware that we might have to make exceptions to these plans should circumstances so require.

OpenNebula follows a rapid release cycle to improve user satisfaction by rapidly delivering new features and innovations based on their requirements and feedback. In other words, giving our users and customers what they need more quickly, in smaller increments, while regularly increasing the product’s overall technical quality.

### OpenNebula Releases

OpenNebula publishes major, minor and maintenance releases:

* Each **major release** of OpenNebula is denoted by a single major number (i.e. OpenNebula 5). A new major release typically comes with significant additions that may involve changes in the interfaces, core or database, and so may require a complex upgrade process for production environments.
* Each **minor release** of OpenNebula is denoted by a major and a minor number (i.e. OpenNebula 5.12). A new minor release typically involves enhancements, optimizations and bug fixes that may bring along small changes to the core and database, and so allow a seamless update process for production environments following a pre-defined migration path.
* **Maintenance releases** of OpenNebula are denoted by a major, a minor and an incremental number (i.e. OpenNebula 5.12.1). A maintenance release typically includes only bug fixes and minor enhancements, and its upgrade is straightforward.
Major and minor releases are defined as “main releases”. Exceptionally, the project may deliver patch releases (i.e. OpenNebula 5.12.0.1) with critical bug fixes.

Four weeks before an official major or minor release date, there is a **Beta release** series. This beta series marks the feature-freeze for the release. Development efforts are then mainly devoted to bug fixing and polishing. A **Release Candidate** version is usually published one week before an official major or minor release date.

We aim to produce:
* A new major release of OpenNebula approximately every 3-5 years.
* 6-10 minor releases for each major version, approximately one every 6 months.





OpenNebula releases two software versions:

* **Community Edition (CE)**: a fully-featured version of OpenNebula that is publicly released.
* **Enterprise Edition (EE)**: a more tested, hardened, and production-ready version of OpenNebula for enterprise use that incorporates additional bug fixes developed by OpenNebula Systems and software patches with minor enhancements. The Enterprise Edition is a private version only available via our [Customer Portal](https://support.opennebula.pro/) for Corporate Users with an active [OpenNebula Subscription](https://opennebula.io/enterprise/). Customers also have access to exclusive Enterprise Tools to simplify upgrades and the maintenance of OpenNebula clouds in production environments.

OpenNebula publishes major, minor and maintenance releases:

* Each **major release** of OpenNebula is denoted by a single major number (i.e. OpenNebula 5). A new major release typically comes with significant additions that may involve changes in the interfaces, core or database, and so may require a complex upgrade process for production environments.
* Each **minor release** of OpenNebula is denoted by a major and a minor number (i.e. OpenNebula 5.12). A new minor release typically involves enhancements, optimizations and bug fixes that may bring along small changes in the core and database, and so allow a seamless update process for production environments following a pre-defined migration path.
* **Maintenance releases** of OpenNebula are denoted depending on whether they apply to the Community Edition (i.e. OpenNebula 5.12.0.x) or to the Enterprise Edition (i.e. OpenNebula 5.12.x). A maintenance release typically includes only bug fixes and minor enhancements, and its upgrade is straightforward.

<p align="center">
<img src="https://github.com/OpenNebula/one/wiki/ONE_Release_Cycle.png" width="550">
</p>

In major and minor releases, both editions share the same numbering—so, for example, OpenNebula 5.12 is distributed in both editions. However, maintenance releases follow a different versioning:

* **Enterprise maintenance** releases are denoted by _major_._minor_._maintenance_ (i.e. 5.12.1)
* **Community maintenance** releases are denoted by _major_._minor_.0._maintenance_ (i.e. 5.12.0.1)

For each new major or minor release, OpenNebula Systems contributes to the Community Edition all bug fixes and software patches with minor enhancements that have been developed and incorporated into an Enterprise Edition version during the previous maintenance cycle.

We plan to produce approximately:

* A new **major release** of OpenNebula approximately every 3-5 years.
* 6-10 **minor releases** for each major version. There is an OpenNebula major or minor release approximately every 6 months.
* At least one **public maintenance release** for each minor Community Edition release.
* Several **private maintenance releases** for each Enterprise Edition release, with a frequency of weeks.

<p align="center">
<img align="center" src="https://github.com/OpenNebula/one/wiki/ONE_Dev_Cycle.png" width="400" >
</p>

After producing a new minor release, and for a period of three months, we asynchronously publish **Enterprise maintenance releases** with critical bug fixes for the previous minor version to allow time to upgrade to the latest version. This period is extended to six months when the new version is a major release.

Four weeks before an official major or minor release date, there is a **Beta release** series. This beta series marks the feature-freeze for the release. Development efforts are then mainly devoted to bug fixing and polishing. A **Release Candidate** version is usually published one week before an official major or minor release date.

Our software is thoroughly tested through an internal [Quality Assurance](https://github.com/OpenNebula/one/wiki/Quality-Assurance) process before its release. Although our Community Edition is a full-featured version of OpenNebula, the Enterprise Edition provides a **more tested, hardened, and production-ready version** of OpenNebula that incorporates additional bug fixes developed by OpenNebula Systems and software patches with minor enhancements, along with a series of **Enterprise Tools** to simplify upgrades and the maintenance of OpenNebula clouds in production environments.

Once the QA process is completed, we prepare [packages of all releases](http://downloads.opennebula.io/packages/) for the most common Linux distributions. Only those created for the Community Edition are made public. Packages for the Enterprise Edition are private and only available through the **Customer Portal**. During the entire life cycle, we make reasonable efforts to maintain compatibility for the core and database across all minor and maintenance releases, but sometimes we have to make exceptions to this general compatibility goal due to critical impact or other significant issues.

Users of OpenNebula Community Edition can obtain support from fellow users through our [Community Forum](https://forum.opennebula.io/). **Corporate Users** with an active [OpenNebula Subscription](https://opennebula.io/enterprise/) have access not only to the Enterprise Edition and its private maintenance releases, but also to exclusive Enterprise Tools and technical contents, **SLA-based support** and **Professional Services** via the [Customer Portal](https://support.opennebula.pro/).