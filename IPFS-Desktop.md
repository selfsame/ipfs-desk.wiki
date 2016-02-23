## web client desktop

IPFS is easy to start playing with but feels like a black box.  I imagine a web client that acts as a GUI for the cli `ipfs` tool. It would be an interface for pinning/unpinning, inspecting, organizing, searching, and designing meta-data schemes that can be associated with files to integrate user concepts into general desktop system.

### meta data

Meta-data stores would let you associate links with data following user designed schemas.  For example, I would enjoy a personal schema for images along the lines of:

```
(def-schema :image-asset
{:mine boolean?
 :project keyword?
 :subject [#{keyword? string?}]
 :digital boolean?
 :screenshot boolean?
 :render boolean?
 :texture {:type #{:diffuse :normal :secular :emission :bump :alpha}
           :mapping #{:quad :uv}          
           :tileable boolean?}})
```

A build-in schema would likely auto record the mime type, file size, and image dimensions.  These meta stores would be separate objects, and could be combined and excluded when searching/filtering files.  Users could export/import meta stores along with their schema.

The desktop allows multi-selection of files which can be edited as a group when recording meta data.

### Directory Structues as Meta

When I start dumping all my files into IPFS, I will want to record the directory structures - as they have a historical significance. I imagine this as another meta-store that can be loaded onto the desktop. Users could create new hierarchies from scratch or by editing extant.

### Searching

The core feature of the desktop idea.  

* You should be able to specify searches for 1-n meta fields from 1-n meta-stores.
* file content searching
* regex patterns
* boolean AND OR NOT
* 0-n meta-directory paths to limit search
* custom filters/sorts/etc.
* a search specification itself should be something you can save/load/edit

Might want to use a DSL instead of some GUI interface, and will need to take a look at `datascript` before I think to much on it.

### User defined objects.

We will want to define schema for arbitrary concepts.  For example, I have a lot of "projects" going on, perhaps having a schema of:

```
(def-schema :project {
  :id           keyword?
  :description  #{string? nil?}
  :type         #{:game :tool :art :writing :idea :website keyword?}
  :git-repo     #{string? nil?}
  :files        [link?]
  :trees        [link?]
  :notes        [link? string?]
  :requirements [link? string? keyword?]})
```

I will want to create new projects based on that template, to be referred to by other meta-data.  

Perhaps the object is a simple IPFS hash based on a string identifier, and that hash is associated with the project meta-data.

When IPNS gets sorted out, it may be a better way to do a lot of this stuff.

