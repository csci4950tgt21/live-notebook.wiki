#### This Page Contains Ideas For Future Features/Changes

###### Support The Common Data Model In The Sidebar
Currently the sidebar is set up to only support the whoisxml API. This change would allow users to define their own APIs for the sidebar in the configuration.

####### Multiple APIs In The Sidebar
Currently the sidebar is set up to be used with only one API at a time. This feature would allow multiple APIs to be displayed in the sidebar.

####### User Defined Data Models
Currently every API defined in the configuration must conform to the Common Data Model. This Feature would allow users to define their own data models in their API JSON, which would be dynamically loaded and displayed in the hover and potentially the sidebar.

######## Centralized Caching Server
If it turns out that users are making similar queries, or that users want better control over the lifecycle of their cache, a centralized caching server could be built to store and serve cached results. Strict lifecycle management of the data would be needed.