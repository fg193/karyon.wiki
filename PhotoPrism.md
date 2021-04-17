## PhotoPrism
https://github.com/photoprism/photoprism

### Tech Stack
Go, Vue

### Platform
* Progressive Web App (under active development)
* [Flutter App](https://github.com/photoprism/photoprism-mobile) (need updates to match the latest API)
* WebDAV compatible

### Storage Model
* Metadata: SQLite by default and MariaDB support included. YAML sidecars are also used to store image metadata. Multiple files could be treated as different versions of the same image.
* Data: Read-only mode supported. Upload / rename / delete could be enabled if desired. JPEG sidecar files may automatically be created for RAW, HEIF, TIFF, PNG, BMP, and GIFs during indexing.

### Taxonomy
Many different types of metadata were introduced, IMHO complicated but not flexible.

#### Category
Category is the namespace of collections. Different collection types such as albums, moments, folders etc. share the same set of categories. Each album could either be assigned to a single category or no category at all.

#### Albums
Flat directories only. Hierarchical arrangement is still [under discussion](https://github.com/photoprism/photoprism/issues/401).

#### Favorites
One flat directory.

#### Moments
Automatically generated topic groups.

#### Calendar
Grouped by months. [Cannot zoom in and out yet](https://github.com/photoprism/photoprism/issues/649).

#### Places
Built-in world map. Not connected to OSM so the map scale is way too small. Need more investigations about custom map providers.

#### Labels
Labels could be generated automatically via TensorFlow classification with a confidence score. You might also delete them later and add your own ones.

#### Keywords
Unlike tags in Piwigo, these are, well, just lightweight plain-text keywords that could be used in searches.

#### Library
Show individual files in their original file system hierarchy, just like a file explorer. But you may also hide some of them.

### Access Control
Not yet. Only single user support was already implemented.

#### File Formats
Support for RAW images and videos included, but not other file formats.

### Pros
* Promising architecture
* First class support for RAW images and EXIF / IPTC metadata
* Progressive web app
* Automatic classification
* Allow attaching multiple file versions to the same image entity

### Cons
* Lack support for more general and flexible taxonomy models
* Lack support for user access control
* Lack support for rating and comments
* Calendar support not complete yet
* I'd like to have a single photo view with optional metadata panels. It's now implemented as a separated "edit metadata" dialog, and there's no way to put some metadata such as date or tags on the slideshow screen.