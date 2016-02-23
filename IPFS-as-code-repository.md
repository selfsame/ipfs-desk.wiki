## IPFS as a code repository

Imagining a code repository with minimal specification built directly with IPFS.  (looking at clojure but assuming anything) Publishing small pieces of code (think individual functions) is desirable. Larger libraries are built from immutable links.  IPFS DAGs serve the same purpose as namespaces and relative links.

* The reader (pre-reader) resolves IPFS links.

### Separation of code and metadata
* Files should specify their encoding
* how meta-data is associated with files is a good question
  * perhaps users will curate third party meta stores for well established code 
    * you search popular data stores by the file link to find documentation/authorship/etc.
  * maybe you store a IPNS link with the file?

### code sanitation/minification

When you publish code, it would be desirable to minify it with a standard algorithm.  For small code, the minified file might have already been published (not that the user has to know about this)

* minimal whitespace
* replace the local user symbols with generics (`a-z`)
  * User symbol names can be stored in the meta
  * sort unordered collections with a standard algo
* Reader would apply meta data and whitespace/indentation
* larger blocks of code could be automatically broken up

### clumsy cljs macro

![ipfs-orbit3](https://cloud.githubusercontent.com/assets/2467644/13242673/36339bf6-d9c5-11e5-9492-287a66759d2a.gif)
