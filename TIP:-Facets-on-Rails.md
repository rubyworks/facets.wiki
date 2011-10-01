## In config/application.rb

I recently was told that the preinitializer.rb approach no longer works and that the **solution** is in "config/application.rb" just before

    require 'rails/all'

add

    require 'facets'

or

    require 'facets/xxx'
    require 'facets/yyy'
    ...

This will ensure that Facets is loaded before ActiveSupport, giving ActiveSupport the last word in method definitions.

Please help keep this information updated.


## In config/preinitializer.rb (OLD WAY)

In "config/preinitializer.rb" add

    require 'facets'

or

    require 'facets/xxx'
    require 'facets/yyy'
    ...

This will ensure that Facets is loaded before ActiveSupport, giving ActiveSupport the last word in method definitions.
