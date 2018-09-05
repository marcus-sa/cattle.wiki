Now that you have Cattle installed, you can now start using Cattle. Here are some of the most common commands you'll need.

#### Initializing Cattle

`cattle ranch`

#### Installing all the dependencies of the project

`cattle feed`

#### Installing the dependencies of a category

`cattle feed --barn=[category]`

#### Adding a dependency

`cattle feed [package]`

#### Adding a dependency to different categories

`cattle feed [package] --barn=[category]`

#### Upgrading a dependency

`cattle breed [package]@[version]`

#### Removing a dependency

`cattle butcher [package]`

#### Audit installed dependencies

`cattle tend`