In this page you will find a description of how to extend GWT Boot with a new Starter Module. Here are the steps:

* Git clone the whole project **gwt-boot-modules**.
* Edit the **gwt-boot-dependencies** [pom.xml](https://github.com/gwtboot/gwt-boot-modules/blob/master/gwt-boot-dependencies/pom.xml). In this file you have to be carefully add your dependencies. Please be careful because all the Maven libraries in this file should be compatible. The main idea of GWT Boot is that it takes care the compatibility of your libraries and modules (all the versions will work together in your project).
* Add a GWT Boot Starter Module with your [Starter Module](https://github.com/gwtboot/gwt-boot-modules/tree/master/gwt-boot-starters). You can take a look at the examples [GWT Boot Starter DominoUI](https://github.com/gwtboot/gwt-boot-modules/blob/master/gwt-boot-starters/gwt-boot-starter-ui-domino):
   * Create a pom.xml for your Starter Module, example: [pom.xml](https://github.com/gwtboot/gwt-boot-modules/blob/master/gwt-boot-starters/gwt-boot-starter-ui-domino/pom.xml).
   * Create a GWT Module file for your Starter Module, example: [gwt.xml](https://github.com/gwtboot/gwt-boot-modules/blob/master/gwt-boot-starters/gwt-boot-starter-ui-domino/src/main/resources/com/github/gwtboot/starter/DominoStarter.gwt.xml).
* Now you are done for your Starter Module.
* Don't forget to add the new Starter Module in the **gwt-boot-dependencies** [pom.xml](https://github.com/gwtboot/gwt-boot-modules/blob/master/gwt-boot-dependencies/pom.xml). This is important so that you can use the dependencies as an import scope if you can't use the parent pom.xml. See: [Spring Boot without Parent POM](http://www.baeldung.com/spring-boot-dependency-management-custom-parent)
* The next step is to build an example to test your Starter Module. Please take a look at [GWT Boot Samples](https://github.com/gwtboot/gwt-boot-samples).
* After finishing the test of the Starter Module you need to add your Starter Module into the [documentation](https://github.com/gwtboot/gwt-boot-modules/blob/master/README.md).
* That's it!

Again, the main idea of GWT Boot Starter Modules is to offer the developers that **all the dependent libraries can work together seamlessly**, so we need to test them rigorously.