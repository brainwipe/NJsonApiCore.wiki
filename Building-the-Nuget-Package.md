These instructions are for building the nuget package.

* Open `./NJsonApiCore.Web.MVC5.HelloWorld.sln`
  * Update nuget packages
  * Select Release Build and build all. Close solution.
* Open `./NJsonApiCore.Web.MVCCore.HelloWorld.sln`
  * Update nuget packages
  * Select Release Build and build all. Close solution.
* Open `./Package.nuspec`
  * Update the version number 
  * Update Release note
  * Ensure that the reference nuget packages are the same as the ones as used in the two solutions
* Open a command line
* At the project root type `nuget pack package.nuspec`
