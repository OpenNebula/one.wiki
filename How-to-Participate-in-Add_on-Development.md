<a name="top"></a>
* [How to Make a New OpenNebula Add-on](#how-to-make)
* [How to Run an OpenNebula Add-on](#how-to-run)
* [How to Contribute to Add-on Development](#how-to-contribute)
* [Are the Add-ons part of the OpenNebula distribution?](#part-of-distribution)

<a name="how-to-make"></a>
### How to Make an OpenNebula Add-on
1. **Check the Existing List of Add-ons** - Before starting the development of a new Add-on, [consult the list of Add-ons](https://github.com/OpenNebula/one/wiki/Add_ons-Catalog) or at the [OpenNebula project GitHub](https://github.com/OpenNebula). You could instead focus your time in co-leading or contributing to an existing Add-on.

2. **Requirements for New Add-ons** - The basic requirements are:
* A codebase tested in the OpenNebula version you claim to support
* Documentation to install and use the add-on with OpenNebula
* An active development and support
* A potential user community
* Apache v2.0 license

Moreover we applaud the following design and development principles in the components:

* Collaborative open-source software development
* High quality software
* Implementation of standards
* Security as a mandatory feature

3. **Share your Plans with the Community** - If you want to start a new Add-on, you should bring it up for discussion on the [Developers' Forum](https://forum.opennebula.org/). Other developers may have suggestions, and this ensures that the new Add-on is aligned with the roadmap and other features being developed. It is important you’re not doing redundant work. You can also ask in the Developers' Forum if there are other people also planning to start the same Add-on.

4. **Identify a Add-on Leader** - Add-ons leaders are responsible for coordinating the development of the add-ons and committing contributions from other developers.

5. **Group Infrastructure Set-up** - A new repository Addon-Name will be created at the [OpenNebula project GitHub](https://github.com/OpenNebula). Leaders will be granted with commit access to the new repository. This new repository will have an Apache LICENSE file and a README file with the following sections:

* Description: What is the add-on about
* Development: Identify how to contribute and how support and issues are supported
* Authors: Identify leaders and rest of contributors with emails
* Compatibility: Tested OpenNebula versions
* Features: Summary of main functionalities
* Limitations: Known limitations if any
* Requirements: Hardware/software requirements for usage
* Installation: How to install the Add-on
* Configuration: How to confite and tune the Add-on
* Usage: How to use the Add-on
* References: External references to project site, etc
* License: Apache v2.0
* Other: You are free to add more sections
You can have a look to one of the existing [README](https://github.com/OpenNebula/addon-iscsi/blob/master/README.md) files.

Regarding Development, you can use GitHub issue tracking system and wiki to manage the project.

6. **Make the Add-on Public** - Once the leadership is identified and the Add-on infrastructure is ready, we will add the new Add-on to the Add-on Catalog.

7. **Announce the New Add-on** - To help you attract new developers and users, we will help you announce the creation of the new Add-on in our forum, social instruments, and blog. You can also use the OpenNebula logo in the promotion of the Add-on.

8. **Licensing** - OpenNebula requires contributions to be released under the Apache 2.0 license, and have licensing information in the header when uploaded to the github repository. This submission method makes all contributions immediately available to all community members under the Apache 2.0 license.

9. **Add-on Catalog** - Once the previous requirements are completed, OpenNebula Systems will update the [Add-On Catalog]((./Add_ons-Catalog) with the new entry.

[Top](#Top)

<a name="how-to-run"></a>
### How to Run an OpenNebula Add-on
1. **Support the Add-on** - Add-ons are supported through the [Developers' Forum](https://forum.opennebula.org/).

2. **Maintain the Add-on** - Add-ons are maintained by their leaders. Typically they are also the main developers of the Add-on. Only leaders have commit access (Push & Pull) to the Add-on repository. Contributions from other developers are submitted by pull request on GitHub.

3. **Build Community** - Attract users and developers.

4. **Keep Compatibility** - Add-ons do not necessarily have to follow the OpenNebula release cycle, but it is very important to test their compatibility with upcoming versions of OpenNebula. Once a new OpenNebula Beta version of OpenNebula is announced, leaders will have 10 days to test compatibility and release a new version of the Add-on.

5. **Promote your Work** - You can use the forum and the OpenNebula blog to announce new versions and enhancements, and the Developers' Forum to discuss development.

[Top](#Top)

<a name="how-to-contribute"></a>
### How to Contribute to Add-on Development
The Development section in the README file of the Add-on specifies how development is being managed. Typically, the GitHub issues system is used for issue tracking.

The leaders of the project are the only members with commit privileges. To contribute bug patches or new features, you can use the GitHub Pull Request model to the [Add-on public Git repository](https://github.com/OpenNebula):

* Fork it
* Create a branch (git checkout -b my_markup)
* Commit your changes (git commit -am “My changes”)
* Push to the branch (git push origin my_markup)
* Create a Pull Request to this repository from your new branch
Coordination is performed through the [Developers' Forum](https://forum.opennebula.org/). It is assumed that code and documentation are contributed under the Apache License 2.0.

You can contact the leader if you are interested in co-leading the Add-on.

[Top](#Top)

<a name="part-of-distribution"></a>
### Are the Add-ons part of the OpenNebula distribution?
Add-ons do not necessarily have to end as part of the OpenNebula distribution. New add-ons should go through an incubation phase and the quality assurance processes of the project before they can be part of the OpenNebula distribution. Prior to escalation to the OpenNebula distribution, the Add-ont needs to show that:

* It perfectly fits within the OpenNebula project
* Its features are highly demanded by the community
* It has been developed to be thoroughly tested with the [quality assurance](./Quality-Assurance) processes of the project
* The developers allocate resources for the maintenance and support of the new component to ensure long term stability to its development
* The developers must "[sign off](./Sign-Your-Work)" their work.

[Top](#Top)