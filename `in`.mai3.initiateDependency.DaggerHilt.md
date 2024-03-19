This is the class used to add dependencies in build.gradle file.

Class expects the DependencyHandler in the constructor.

dependencies {
    DaggerHilt(this)
}

The functions which can be called on this class do what the name of the function tells. All the functions take version as parameter. If no parameter is given, then latest version is considered.

For example, 
DaggerHilt(this)
  .implementationWithKapt()


This function adds implementation of dagger hilt dependency along with kapt. 

The same thing can be added with two separate functions

DaggerHilt(this)
  .implementation()
  .kapt()