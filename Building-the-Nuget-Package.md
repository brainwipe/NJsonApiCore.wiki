These instructions are for building the nuget package.

## Build

* Open `./NJsonApiCore.Web.MVC5.HelloWorld.sln`
  * Update nuget packages
  * Update the version number in all the `AssemblyInfo.cs`
  * Select Release Build and build all. Close solution.
* Open `./NJsonApiCore.Web.MVCCore.HelloWorld.sln`
  * Update nuget packages
  * Update the version number in all the `AssemblyInfo.cs`
  * Run the unit tests, ensure they pass and fix any failures.
  * Select Release Build and build all. 
  * Close solution.
* Open `./Package.nuspec`
  * Update the version number 
  * Update Release note
  * Ensure that the reference nuget packages are the same as the ones as used in the two solutions
* Open a command line
* At the project root type `nuget pack package.nuspec`

## Release
* Login to nuget.org and get your API Key
* In command line type `nuget push NJsonApiCore.<version here>.nupkg <your key here>`
* In GitHub, create a [Release](https://github.com/brainwipe/NJsonApiCore/releases) with a link to the milestone.

## Post Release
* Create a new Milestone (if there isn't one)
* Close old milestone