# Change log

## Release in-progress

## 1.0.1
* Updated the following dependencies:
  * com.github.bordertech.common:qa-parent from 1.0.19 to 1.0.26
  * commons-logging:commons-logging from 1.2 to 1.4.0
  * javax.servlet:javax.servlet-api from 3.1.0 to 4.0.1 (provided)
* Updated github actions as latest qa-parent generates json SBOM automatically.
* Improved constructors on AbstractComboFilter and AbstractComboServletListener to copy the list of filters/listeners to prevent the backing list being modified.
* Destroy ServletContextListeners in reverse order per Servlet specification.

## 1.0.0
* Extract taskmaster-servlet-tools submodule from taskmaster into its own repo #1.
* Make var arg constructors 1+N #2
