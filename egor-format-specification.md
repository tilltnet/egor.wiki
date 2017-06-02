The purpose of this page is to have and discuss the current detailed specification for `egor`'s internal representation.

# `egor` format as implemented

## Base class
An `egor` object is a subclass of `tibble` (`tbl_df`, to be precise) with certain special-purpose columns and additional attributes.

## Additional attributes

`attr(egor, "ego.design")` **(required)** is a `survey.design` or similar object containing information about how the egos were selected.

`attr(egor, "alter.design")` **(required)** is a `list` containing information about who the data about alters were collected. Currently, this includes:
* `max` **(required)**: Maximum number of alters an ego was allowed to nominate. Set to `+Inf` if no limit.

## Special columns 

### Top-level

`egor$.alters` **(required)** column contains a (possibly 0-row) `tibble` for each row in the `egor` object. These `tibble`s must have identical column number and names, and contain information about nominations.

`egor$.aaties` **(optional)** column contains a (possibly 0-row) `tibble` for each row in the `egor` object. These `tibble`s must have identical column number and names, and contain information about alter-alter nominations.

### Second-level

#### `egor$.alters`

`egor$.alters[[1]]$alterID` **(optional)** column contains unique identifiers (`numeric` or `character`) of the nominations. This column is **required** if `egor$.aaties` is present.

#### `egor$.aaties`

`egor$.aaties[[1]]$Source` **(required)** column contains the alter identifier (that can be matched against `egor$.alters[[1]]$alterID`) of the tail of the alter-alter relation. 

`egor$.aaties[[1]]$Target` **(required)** column contains the alter identifier (that can be matched against `egor$.alters[[1]]$alterID`) of the head of the alter-alter relation.

## Reserved names

In general, the end-user should not have persistent data columns whose names begin with a dot (`.`). This will help ensure that data columns will not accidentally mask variables when using non-standard evaluation like `subset.egor()` does. When using placeholder or ephemeral variables, the user should also be aware that the following have been reserved for `egor`'s use:
* Top-level: `.alters`, `.aaties`, `.egoIx`
* Second-level: `.alters$alterID`, `.alters$.alterIx`, `.aaties$Source`, `.aaties$Target`, `.aaties$.srcIx`, `.aaties$.tgtIx`

# See also
* Issue <https://github.com/tilltnet/egor/issues/8> about names in general
* Issue <https://github.com/tilltnet/egor/issues/7> about alter identifiers in particular