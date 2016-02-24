# IPFS links in source code

## IPFS as a repository

IPFS could replace existing code repositories. I'm looking at `clojure` and `node.js` but assume any language that has tooling for remote repositories could easily be adapted to use IPFS.

To work with existing repository schemes, I assume usable links would have to provide a bare minimum of the language specific package structure. Publishing small pieces of code (think individual functions) that are combined into these packages would be desirable, and can be remixed into new libraries ad infinitum.

Packages are DAG structures populated with named file links. This is an easy drop-in for the relative path linking in namespaces / modules.



## IPFS links everywhere

A more exciting idea is to recognize that IPFS links inside of files are a declaration in themselves. 

Consider HTML. It's the most linkable file type we have, and there are a lot of vectors for IPFS to join in. (`href` and `src` urls, html includes, css `@import`s, js whatever-it-wants. 

### But what if we, you know, just put links *anywhere*? 

Naked IPFS links on top of the `html`|`css`|`js`|`svg` with no regards for specified boundaries because they are the first thing to resolve.

> You'd be surprised how fast it is to render a large page by setting `innerHTML`

###

```clj
(def cowsay Qmb9ENuatepEEBuvgi3pzmuVqYUDVhEKQsXoNeA9vpeG8H)

(cowsay QmTp2hEo8eXRp6wg7jXv1BLCMh5a4F3B7buAUZNZUu772j)
``` 


## Reading linked code
* Files should specify their encoding and any meta info for parsing the included links.
* A generic recursive reader could easily construct a naive de-linked file.
* How languages integrate linked code is a good question
  * We want to preserve links in our working code, while being able to view/edit the resolved code.
  * Each language will have it's own considerations as to how the linked code is stored and referred.

### Change how we edit code?
* Novel textual editing could attack the integration question from the bottom.
  * The editor manages the linked structure for the user. 
  * An expanded version is maintained for your language to run.
  * Fast universal readers could be integrated into langs and transform linked repositories.
* A smart editor would display a link as a demarcated section of inline code
  * Wouldn't need to be cached.
  * User edits a linked section, prompting the editor to:
    * begin keeping a local pinned file.
    * when saving edits, `ipfs add` the new file and update project links updated.
    * allow for reference management, perhaps the user only wants to edit a link for a subsection of usages.
  * Editor could provide organizational tools for navigating these new types of files.
    * linked code lives "outside" of the traditional project structure
      * a second project inspector could show links and visualize their usage relations alongside traditional files
      * relevant linked code displayed as an overlay on top of tabbed text files 
        * (early versions of lighttable had UI for compact code blocks, also see blenders node editor)
        * a culture of granular code parts would compliment this



## Separation of code and metadata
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