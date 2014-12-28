This page describes the proces to configure and review the link:https://coveralls.io/[Coveralls.io] configuration for _asciidoctor-maven-plugin_, however, this information can be applied to other maven projects using _coveralls.io_.

Coverall's data is updated on completion of link:https://travis-ci.org/[TravisCI]'s builds using the maven tool link:coveralls-maven-plugin[coveralls-maven-plugin] footnote:[For Gradle projects, see link:https://github.com/kt3k/coveralls-gradle-plugin[coveralls-gradle-plugin], apart from the project configuration section, the same steps apply.]. To get that it is required to configure Coveralls.io services as well as TravisCI's, and adapt the source's project.


== Coveralls/Travis configurations
In order to enable coverage data to be collected follow this steps:

. *Enable access to organization repositories*: after login with GitHub credentials, Coveralls.io only offers access to personal repositories. To enable access to organization one must enable it in the "Pro sign up" section.
Once it has been done, the organization will appear in the same "Pro sign up" section.
+
Don't worry about the _pro_ word, it's still free for public open source repos ;)

. *Activate repository coverage*: from the main panel go to "Repos" and press the "Add Repos" button. There, one should see the whole list of available repositories (owned and organization). Set the On/Off slider to the On position to activate it and then go to "Details". Once in Details, copy the repo key id, it will be later required for TravisCI.
+
Note: *enable admin access to organization repositories in GitHub*: to be able to configure the repo key in Travis one must have admin permissions. For the maven case, it means being included in the asciidoctor's _maven-plugin_ group.
+
. *Configure Coveralls' repo key in TravisCI*: access to TravisCI and go to the "Add New Repository" section (currently, a cross on the left panel). If you don't see the organization here, review the previous step, if you see it:
.. Select the organization and then activate the project using the On/Off slider.

.. Go to "Repository settings" (wrench icon) and press the "Environment Variables" option. Then, create a new variable named _repoToken_ using the repo key obtained from Coveralls as value.


This completes the first (and complicated) part of the configuration. :+1: 


== Project configurations
To send the actual coverage data from Travis builds just follow the steps described on link:coveralls-maven-plugin[https://github.com/trautonen/coveralls-maven-plugin]. In the case of link:https://github.com/asciidoctor/asciidoctor-maven-plugin[asciidoctor-maven-plugin], the Jacoco option has been configured.
The summary of the changes are:

* Add Jacoco's maven plugin to the project's _pom.xml_ file.

* Add coveralls' maven plugin to the project's _pom.xml_ file.

* Add TravisCi's configuration to _.travis.yml_:
[suorce]
----
after_success:
  - mvn clean test jacoco:report coveralls:report
----


== Coverage revision
If everything is OK, Coveralls reports should be updated on every PR and merge done on the repo, and be available link:https://coveralls.io/r/asciidoctor/asciidoctor-maven-plugin[here].