# How to generate documentation? 

## Doxygen C++ 

### Write 

Use the standard doxygen features to annotate header files.
Use one of the following paradigms:

```cpp
/// Brief description.
void myfun()
```

```cpp
/** \brief Brief description.
*   Detailed description.
*/
void myfun()
```

Latex formulas: `\\f$a+b\\f$` or `\\f[multiline expression\\f]`

To avoid duplication of documentation, try to use copydoc where possible:

```cpp
/** \defgroup MyBaseClass_
Here is some important remarks
*/

/**
* MyBaseClass does something useful.
* @copydoc MyBaseClass_
*/
class MyBaseClass {
...
}


/**
* MyDerivedClass is a fancy version of MyBaseClass
* @copydoc MyBaseClass_
*/
class MyDerivedClass : public MyBaseClass {
...
}
```

### Make 
Running `make doc` in the build directory will create documentation.
All results will be placed in /doc:
 * `html` contains the html output
 * `latex` contains helper files to interpret latex formulas 
 * `XML` contains the documentation in a parseable format

(Optional) You can generate the header information for options (see #108) by issuing:
`python extra/generate_options_doc.py` inside `/documentation/api-doc`. This will only run after Doxygen has already made a first pass. After this, Doxygen will need another pass.

(Optional) You can generate the [in-documentation-examples](indocumentationexamples) after [setup](indocumentationexamplessetup) by issuing:
`make` inside `/documentation/examples` and
`python extra/fetch_examples_pdf.py` inside `/documentation/api-doc` to put the example pdfs inside the documentation directories. This does not require Doxygen to already have made a first pass. After this, Doxygen will need another pass.
### Publish 
Run the `/documentation/api-doc/publish.py` script to publish to sourceforge.


## Python 

### Write 
There are several methods:
 * docstrings can be read in from Doxygen.
 * docstrings can be added in the swig files (`%feature("docstring")`).
 * Changing the Sphynx index file `/doc/sphinx/index.rst`
In any case, change the index file to add new classes/functions.

### Make 
 * Ensure you have made the Doxygen documentation first.
 * Generate `/swig/doc.i` from doxygen XML output with the help of `/documentation/extra/doc2swig.sh`
 * Do a `make rebuild-cache` in the builddir.
 * Do a `make python` in the builddir.
 * Do a `make html` in the `/doc/sphinx`.
 * Output is found in `/doc/sphinx/_build/html`

### Publish 
Run `make publish` inside `/documentation` publish to sourceforge.

## Latex 

There is a helper package available to have code snippets in your latex document that actually compile (and thus can be unittested) and run, so that output can be transcluded.

To insert a code snippet, do:
```
\begin{casadicpp}
\begin{verbatim}
#include "casadi/sx/sx.hpp"
using namespace CasADi;
int main(int argc, char* argv[]){
SX x("x");
cout << "x: " << x << endl;
}
\end{verbatim}
\end{casadicpp}
```

This will give you a fancy formatted, linenumbered output in html/pdf. 

Issue this command to calculate the last example and transclude the results in place.

`\\casadicppresult`

You can have the main construct and headers automatically by doing:

```
\begin{casadicpp}[main]
\begin{verbatim}
SX x("x");
cout << "x: " << x << endl;
\end{verbatim}
\end{casadicpp}
```


You can divide your code into multiple snippets with a label:

```
\begin{casadicpp}[main]
\begin{verbatim}
SX x("x");
\end{verbatim}
\label{firstpart}
\end{casadicpp}
```

```
\begin{casadicpp}[main]
\begin{verbatim}
SX expr;
\end{verbatim}
\label{secondpart}
\end{casadicpp}
```

Use a second optional argument to indicate dependance 
```
\begin{casadicpp}[main][firstpart,secondpart]
\begin{verbatim}
cout << "x: " << x << endl;
\end{verbatim}
\end{casadicpp}
```

Use `//@hide` to have lines that execute, but are not included in latex source:

```
\begin{casadicpp}[main]
\begin{verbatim}
SX x("x"); //@hide
cout << "x: " << x << endl;
\end{verbatim}
\end{casadicpp}
```


