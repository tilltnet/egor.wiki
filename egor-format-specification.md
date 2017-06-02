The purpose of this page is to have and discuss the current detailed specification for `egor`'s internal representation.

# `egor` format as implemented

## Base class
An `egor` object is a subclass of `tibble` (`tbl_df`, to be precise) with certain special-purpose columns and additional attributes.

## Additional attributes

`attr(egor, "ego.design")` **(required)** is a `survey.design` or similar object containing information about how the egos were selected.

`attr(egor, "alter.design") **(required)** is a `list` containing information about who the data about alters were collected. Currently, this includes:
* `max` **(required)**: Maximum number of alters an ego was allowed to nominate. Set to `+Inf` if no limit.

## Special columns 

### Top-level

`egor$.alters` **(required)** column contains a (possibly 0-row) `tibble` for each row in the `egor` object. These `tibble`s must have identical column number and names, and contain information about nominations.

`egor$.aaties` **(optional)** column contains a (possibly 0-row) `tibble` for each row in the `egor` object. These `tibble`s must have identical column number and names, and contain information about alter--alter nominations.

### Second-level

#### `egor$.alters`

`egor$.alters[[1]]$alterID` **(optional)** column contains unique identifiers (`numeric` or `character`) of the nominations. This column is **required** if `egor$.aaties` is present.

#### `egor$.aaties`

`egor$.aaties[[1]]$Source` **(required)** column contains the alter identifier (that can be matched against `egor$.alters[[1]]$alterID`) of the tail of the alter--alter relation. 

`egor$.aaties[[1]]$Target` **(required)** column contains the alter identifier (that can be matched against `egor$.alters[[1]]$alterID`) of the head of the alter--alter relation. 

